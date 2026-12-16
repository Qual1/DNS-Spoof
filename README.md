# DNS Spoof

A Python 3 tool to intercept DNS responses and redirect a target domain to a custom IP address.

## Requirements

```
pip install -r requirements.txt
```

## Usage

First set up the iptables rule to intercept traffic:

```bash
# For a remote target (after ARP spoofing):
sudo iptables -I FORWARD -j NFQUEUE --queue-num 0

# For local machine:
sudo iptables -I OUTPUT -j NFQUEUE --queue-num 0
```

Then run the spoofer:

```bash
sudo python3 dns_spoof.py -d www.example.com -r 192.168.1.100
```

| Argument | Description |
|---|---|
| `-d`, `--domain` | Domain to spoof (e.g. `www.example.com`) |
| `-r`, `--redirect` | IP address to redirect the domain to |

## Cleanup

```bash
sudo iptables --flush
```

## Notes

- Must be run as root (`sudo`)
- Linux only
