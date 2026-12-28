---
layout: post
title: How to reduce AWS public IP usage
description: AWS charges per second for public IPs. If you only need one for a few minutes, you don't need to pay for a whole month.
---

AWS charges per second for public IPs. If you only need one for a few minutes, you don't need to pay for a whole month.

## Public IPv4 pricing and the goal

First, I'll show how AWS bills for public IPv4 addresses and suggest one alternative to paying.

AWS currently charges $0.005 per hour for a public IPv4 address. AWS bills each address per second with a 60-second minimum.

You can avoid paying for an IPv4 address if your instances only use IPv6. I don't think saving about $3.65 a month will be important for most people. I started experimenting with reducing public IPv4 usage because there are some things that still require IPv4.

In this post, I'll show how to attach an Elastic IP only when you need IPv4. The setup uses DNS64, a [Jool](https://nicmx.github.io/Jool/) NAT64 gateway, and `tcpdump`.

## How DNS64, Jool, and the EIGW work together

So far, I've explained AWS IPv4 pricing and the goal of this setup. Second, I'll show how the setup works.

This guide assumes you already have three pieces running in AWS:

- IPv6 EC2 instances using an Egress-Only Internet Gateway (EIGW)
- A subnet with DNS64 enabled to return `64:ff9b::/96` addresses for IPv4-only hosts
- A small EC2 instance with source/destination check disabled running Jool as a NAT64 gateway

You also need a VPC route sending `64:ff9b::/96` traffic to the Jool elastic network interface (ENI). Both the gateway and downstream instances reach the IPv6 internet through the EIGW. The gateway and downstream instances reach the IPv4 internet through an Elastic IP when needed. Jool translates the IPv6 traffic to private IPv4 before it leaves through the Elastic IP.

When a downstream instance looks up an IPv4-only site, traffic follows four steps:

1. DNS64 turns an IPv4-only domain like `github.com` into a `64:ff9b::/96` address.
2. Your VPC route sends that IPv6 packet to the Jool gateway.
3. A `tcpdump` script on the gateway spots the packet and calls AWS over IPv6.
4. AWS attaches an Elastic IP, then the script releases it after an idle timeout.

I use Elastic IPs for this workflow. You must release the Elastic IP when idle, because AWS still bills for unattached ones.

## Setting up an IAM role

So far, I've covered the goal and how the setup works. Third, I'll set up IAM permissions for the gateway instance.

Create a new IAM role for the gateway instead of reusing a shared role. Name the role something like `NAT64-Gateway-Role`.

Next, add an inline policy named `NAT64-EIP-Manager` to that role. This policy locks the gateway to its own instance, ENI, and tagged Elastic IPs. Replace `<region>`, `<account-id>`, `<instance-id>`, and `<eni-id>` with your gateway's values:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DescribeEIPs",
      "Effect": "Allow",
      "Action": "ec2:DescribeAddresses",
      "Resource": "*"
    },
    {
      "Sid": "AllocateTaggedEIPOnly",
      "Effect": "Allow",
      "Action": [
        "ec2:AllocateAddress",
        "ec2:CreateTags"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:RequestTag/ManagedBy": "nat64-eip-manager"
        }
      }
    },
    {
      "Sid": "AssociateToThisInstanceOnly",
      "Effect": "Allow",
      "Action": "ec2:AssociateAddress",
      "Resource": [
        "arn:aws:ec2:<region>:<account-id>:instance/<instance-id>",
        "arn:aws:ec2:<region>:<account-id>:network-interface/<eni-id>",
        "arn:aws:ec2:<region>:<account-id>:elastic-ip/*"
      ]
    },
    {
      "Sid": "DisassociateFromThisENIOnly",
      "Effect": "Allow",
      "Action": "ec2:DisassociateAddress",
      "Resource": "arn:aws:ec2:<region>:<account-id>:network-interface/<eni-id>"
    },
    {
      "Sid": "DisassociateAndReleaseOnlyOwnTaggedEIPs",
      "Effect": "Allow",
      "Action": [
        "ec2:DisassociateAddress",
        "ec2:ReleaseAddress"
      ],
      "Resource": "arn:aws:ec2:<region>:<account-id>:elastic-ip/*",
      "Condition": {
        "StringEquals": {
          "ec2:ResourceTag/ManagedBy": "nat64-eip-manager"
        }
      }
    }
  ]
}
```

This policy uses tags to block access to other Elastic IPs in your account. The gateway must add the `ManagedBy=nat64-eip-manager` tag when it allocates an IP. It can only detach or release Elastic IPs that carry that exact tag.

Look closely at the `network-interface` resource in the policy. AWS checks `ec2:DisassociateAddress` against both the Elastic IP and the gateway's ENI. If you leave out the ENI, AWS rejects the release call with an `UnauthorizedOperation` error.

Last, attach `NAT64-Gateway-Role` to your Jool gateway in the EC2 Console. Open Actions → Security → Modify IAM role and pick the new role.

## Preparing the gateway instance

So far, I've covered the design and set up IAM permissions. Fourth, I'll prepare the gateway instance to sit idle without a public IPv4 address.

First, test that the AWS CLI can reach the dual-stack EC2 endpoint over IPv6. Connect to the gateway and run these commands:

```bash
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
REGION=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/placement/region)

aws ec2 describe-addresses \
  --region "$REGION" \
  --endpoint-url "https://ec2.${REGION}.api.aws"
```

You should see a JSON list such as `{ "Addresses": [] }`. That shows your IAM role works over IPv6 without needing public IPv4.

Second, turn off auto-assigned public IPv4 addresses on the gateway. Open the instance in the EC2 Console under Actions → Networking → Manage IP addresses. Turn off Auto-assign public IP and save your changes.

If your gateway still has an ephemeral public IP, you do not need to drop it by hand. AWS drops that ephemeral IP the first time the script attaches an Elastic IP. You can also turn off auto-assign public IPv4 in your VPC subnet settings.

Third, if you use `amazon-ssm-agent`, make sure to configure it to use IPv6. The agent may generate background traffic and reset your idle timer over and over. Check for other services on your machine, like `chrony`, that you can switch to IPv6 endpoints.

## Writing the tcpdump manager script

So far, I've covered the design and prepared the gateway instance. Fifth, I'll write the script that watches for traffic and manages the Elastic IP.

Install `tcpdump` and the AWS CLI on the gateway first. Then create `/usr/local/bin/nat64-eip-manager.sh` with the code below and make it executable:

```bash
sudo tee /usr/local/bin/nat64-eip-manager.sh > /dev/null << 'EOF'
#!/bin/bash
set -euo pipefail

# Idle timeout in seconds before releasing the Elastic IP
IDLE_TIMEOUT=300
CHECK_INTERVAL=10

get_imds() {
    local token
    token=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" \
        -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
    curl -s -H "X-aws-ec2-metadata-token: $token" \
        "http://169.254.169.254/latest/meta-data/$1"
}

INSTANCE_ID=$(get_imds "instance-id")
REGION=$(get_imds "placement/region")
ENDPOINT="https://ec2.${REGION}.api.aws"

log() {
    echo "[$(date -Is)] $*"
}

get_current_eip() {
    aws ec2 describe-addresses \
        --region "$REGION" \
        --endpoint-url "$ENDPOINT" \
        --filters "Name=instance-id,Values=$INSTANCE_ID" \
        --query "Addresses[0].[AllocationId,AssociationId,PublicIp]" \
        --output text 2>/dev/null || echo "None"
}

attach_eip() {
    local alloc_id pub_ip
    alloc_id=$(aws ec2 allocate-address \
        --domain vpc \
        --region "$REGION" \
        --endpoint-url "$ENDPOINT" \
        --tag-specifications 'ResourceType=elastic-ip,Tags=[{Key=ManagedBy,Value=nat64-eip-manager}]' \
        --query "AllocationId" \
        --output text)

    aws ec2 associate-address \
        --instance-id "$INSTANCE_ID" \
        --allocation-id "$alloc_id" \
        --region "$REGION" \
        --endpoint-url "$ENDPOINT" > /dev/null

    pub_ip=$(aws ec2 describe-addresses \
        --allocation-ids "$alloc_id" \
        --region "$REGION" \
        --endpoint-url "$ENDPOINT" \
        --query "Addresses[0].PublicIp" \
        --output text)

    log "Allocated and attached Elastic IP: $pub_ip ($alloc_id)"
}

release_eip() {
    local eip_info alloc_id assoc_id pub_ip
    eip_info=$(get_current_eip)
    if [[ "$eip_info" == "None" || -z "$eip_info" ]]; then
        return
    fi
    read -r alloc_id assoc_id pub_ip <<< "$eip_info"
    if [[ "$assoc_id" != "None" && -n "$assoc_id" ]]; then
        aws ec2 disassociate-address \
            --association-id "$assoc_id" \
            --region "$REGION" \
            --endpoint-url "$ENDPOINT" > /dev/null
    fi
    if [[ "$alloc_id" != "None" && -n "$alloc_id" ]]; then
        aws ec2 release-address \
            --allocation-id "$alloc_id" \
            --region "$REGION" \
            --endpoint-url "$ENDPOINT" > /dev/null
    fi
    log "Released Elastic IP: $pub_ip ($alloc_id)"
}

cleanup_on_exit() {
    # Release on real shutdown/reboot, but keep the EIP during a service restart
    if systemctl list-jobs 2>/dev/null | grep -Eq 'shutdown\.target|reboot\.target|halt\.target|poweroff\.target'; then
        log "System shutdown/reboot detected. Releasing Elastic IP before exit..."
        release_eip || log "Warning: Failed to release Elastic IP during shutdown."
    else
        log "Service stopping/restarting (not a system shutdown). Keeping any attached Elastic IP."
    fi
    exit 0
}

trap cleanup_on_exit SIGTERM SIGINT

log "Starting NAT64 EIP Manager for $INSTANCE_ID in $REGION (idle timeout: ${IDLE_TIMEOUT}s)"

IFACE=$(ip -6 route show default | awk '{for(i=1;i<=NF;i++) if($i=="dev") {print $(i+1); exit}}')
if [[ -z "$IFACE" ]]; then
    IFACE=$(ip -o link show | awk -F': ' '{print $2}' | grep -v lo | head -n1)
fi
log "Monitoring interface: $IFACE"

# Initialize idle timer if an Elastic IP is already attached on startup
EXISTING_EIP=$(get_current_eip)
if [[ "$EXISTING_EIP" != "None" && -n "$EXISTING_EIP" ]]; then
    LAST_SEEN=$(date +%s)
    log "Existing Elastic IP detected on startup ($(echo "$EXISTING_EIP" | tr '\t' ' ')). Starting ${IDLE_TIMEOUT}s idle timer."
else
    LAST_SEEN=0
fi

# Watch for NAT64 traffic (64:ff9b::/96) and self-initiated public IPv4 traffic
FILTER="(ip6 and dst net 64:ff9b::/96) or (ip and not dst net 10.0.0.0/8 and not dst net 172.16.0.0/12 and not dst net 192.168.0.0/16 and not dst net 169.254.0.0/16)"

while true; do
    if PKT=$(timeout "$CHECK_INTERVAL" tcpdump -i "$IFACE" -c 1 -n -q "$FILTER" 2>/dev/null); then
        LAST_SEEN=$(date +%s)
        EIP_INFO=$(get_current_eip)
        if [[ "$EIP_INFO" == "None" || -z "$EIP_INFO" ]]; then
            log "NAT64/IPv4 trigger packet: $PKT"
            log "Attaching Elastic IP..."
            attach_eip
        fi
    else
        NOW=$(date +%s)
        if (( LAST_SEEN > 0 && NOW - LAST_SEEN >= IDLE_TIMEOUT )); then
            EIP_INFO=$(get_current_eip)
            if [[ "$EIP_INFO" != "None" && -n "$EIP_INFO" ]]; then
                log "No NAT64/IPv4 traffic for ${IDLE_TIMEOUT}s. Releasing Elastic IP..."
                release_eip
            fi
            LAST_SEEN=0
        fi
    fi
done
EOF

sudo chmod +x /usr/local/bin/nat64-eip-manager.sh
```

The script includes four details that avoid common bugs later. I'll walk through each one below.

First, the script finds the network interface by reading the word right after `dev`. Grabbing a fixed column from `ip -6 route show default` can pick the gateway's `fe80::` address instead. That makes `tcpdump` fail silently on every loop.

Second, the `tcpdump` filter watches two kinds of traffic. It catches forwarded NAT64 packets headed to `64:ff9b::/96`. It also catches outbound public IPv4 traffic from the gateway while skipping private networks and `169.254.0.0/16`.

That second rule lets the gateway grab an Elastic IP if you run `curl -4` on it later. If you only want downstream NAT64 traffic to wake the IP, shorten `FILTER` to `ip6 and dst net 64:ff9b::/96`.

Third, the script runs `tcpdump` with `-n` and logs the matching packet line. Skipping reverse DNS lookups keeps triggers fast and avoids extra DNS traffic. Logging the packet shows you which host woke up the Elastic IP.

Fourth, the script treats service restarts differently from full reboots. On startup, it checks for an existing Elastic IP and starts the idle timer right away. On exit, it checks `systemctl list-jobs` for a shutdown or reboot target before releasing the IP.

This split keeps active connections alive during a normal `systemctl restart`. It also frees the Elastic IP cleanly before the machine powers off.

## Running the script with systemd

So far, I've prepared the gateway and written the manager script. Sixth, I'll run it in the background with `systemd`.

Create `/etc/systemd/system/nat64-eip-manager.service` with the unit file below. Then reload `systemd` and start the service:

```bash
sudo tee /etc/systemd/system/nat64-eip-manager.service > /dev/null << 'EOF'
[Unit]
Description=On-demand Elastic IP Manager for Jool NAT64
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/local/bin/nat64-eip-manager.sh
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now nat64-eip-manager.service
```

The `After=network-online.target` and `Wants=network-online.target` lines matter on shutdown. Systemd stops this service before it tears down networking during a reboot or power-off. That gives the script time to call AWS and release the Elastic IP.

## Testing and debugging the setup

So far, I've built the full gateway setup. Seventh, I'll test the gateway and show how to check what triggers it.

Start on a downstream IPv6 instance. Ping an IPv4-only host like `github.com`:

```bash
ping github.com
```

DNS64 turns `github.com` into a `64:ff9b::/96` address. From an idle state, I saw only two missed ping replies before traffic flowed. The whole wake-up cycle took about two seconds.

Normal TCP apps like `curl`, `git`, and `apt` survive a two-second pause well. Standard TCP retries hide the delay while AWS attaches the Elastic IP.

Next, check the service log on the gateway. Run this command to watch allocations and releases in real time:

```bash
journalctl -u nat64-eip-manager.service -f
```

Wait five minutes without sending NAT64 or public IPv4 traffic. The log should show the script releasing the Elastic IP. In the EC2 Console, the gateway's Public IPv4 address field should go blank.

If the idle timer never finishes, run the same `tcpdump` filter in your terminal. You do not need to stop the service to do this:

```bash
sudo tcpdump -i ens5 -n -q "(ip6 and dst net 64:ff9b::/96) or (ip and not dst net 10.0.0.0/8 and not dst net 172.16.0.0/12 and not dst net 192.168.0.0/16 and not dst net 169.254.0.0/16)"
```

Every packet that prints here resets the idle timer in the service. If you see outbound IPv4 traffic from the gateway, run `sudo ss -tunp`. That output usually names the exact process talking over IPv4, such as SSM or NTP.

## Other ways to detect NAT64 traffic

So far, I've built and tested the `tcpdump` setup. Eighth, I'll look at other tools you could use instead.

Running `tcpdump` in a loop is easy to read and debug. Still, Linux and AWS offer other ways to watch for `64:ff9b::/96` packets. Here is how six options compare:

| Method | How it works | Main upside | Main downside |
| --- | --- | --- | --- |
| nftables with NFLOG | Firewall rule sends matches to a listener | Low CPU overhead | Takes more setup |
| nftables with LOG | Firewall writes matches to the kernel log | Built into every Linux kernel | Needs rate limiting |
| conntrack events | Watches kernel connection tracking | Tracks full session state | Jool can bypass conntrack |
| Jool session polling | Runs `jool session display` on a timer | Shows real Jool sessions | Better for idle than wake-up |
| NFQUEUE | Holds the first packet until the IP attaches | Stops first-packet drops | Complex and needs bypass flag |
| VPC Flow Logs + Lambda | Triggers Lambda from ENI flow logs | Nothing runs on the gateway | At least a one-minute delay |

Two of these options stand out if you want to upgrade later. Using `nftables` with `NFLOG` or rate-limited `LOG` cuts CPU overhead. Using `NFQUEUE` holds the first packet in memory so even those two dropped pings disappear.

## Alternative approaches to enabling and disabling public IPs

So far, I've covered the Elastic IP setup and other detection tools. Ninth, I'll look at another way to toggle public IPv4 addresses.

Since 2024 AWS has allowed users to add and remove auto-assigned public IPs on running instances. You can look into `ModifyNetworkInterfaceAttribute` for more information about the feature.

## Costs and limits

So far, I've walked through the full setup and a few alternative approaches. Last, I'll look at what this saves and where it falls short.

AWS charges $0.005 per hour for public IPv4 addresses. It bills each address per second with a 60-second minimum. Here is how those numbers break down:

| Usage pattern | Approximate cost |
| --- | --- |
| One Elastic IP kept all month | $3.65 |
| One five-minute on-demand burst | $0.00042 |
| One 60-second minimum allocation | $0.00008 |

Keep three limits in mind before you use this setup:

- Your public IPv4 address changes on every allocation.
- The first packet pauses for about two seconds.
- One gateway only saves about $3.65 per month.

Because the IP changes each time, use this only for outbound NAT64 traffic. Do not use it for inbound services that need a fixed IPv4 address. Even if the savings stay small, keeping machines off public IPv4 until they need it is a neat trick.
