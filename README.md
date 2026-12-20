# 🌐 DNS Spoof

A **Python 3** network interception utility that monitors DNS responses via `NFQUEUE` and redirects a target domain to a custom IP address.

## ✨ What It Does

* **NFQUEUE Packet Inspection:** Intercepts live network traffic routed through Linux `iptables` queues.

* **DNS Response Targeting:** Monitors DNS replies matching a specified domain name (`-d` / `--domain`).

* **Custom IP Redirection:** Modifies matching DNS responses to point the target client to a chosen IP address (`-r` / `--redirect`).

## 🛠️ Requirements

* **🐍 Python:** Python 3

* **🐧 Operating System:** Linux with `iptables` and `NFQUEUE` support

* **🔐 Permissions:** Root / `sudo` privileges

* **📦 Dependencies:** Install required packages from `requirements.txt`

```
pip install -r requirements.txt

```

## 🔧 Setup

Configure an `iptables` rule to send traffic to `NFQUEUE` before starting the spoofer:

```
# For a remote target (after ARP spoofing):
sudo iptables -I FORWARD -j NFQUEUE --queue-num 0

# For local machine testing:
sudo iptables -I OUTPUT -j NFQUEUE --queue-num 0

```

## 🚀 Usage

Run the spoofer with `sudo`, specifying the domain to spoof and the redirect IP address:

```
sudo python3 dns_spoof.py -d www.example.com -r 192.168.1.100

```

| Flag | Option | Description | 
| ----- | ----- | ----- | 
| 🌐 `-d` | `--domain` | Domain to spoof (for example, `www.example.com`) | 
| 🎯 `-r` | `--redirect` | IP address to redirect the domain to | 

## 🧹 Cleanup

Flush the `iptables` rules when you finish testing:

```
sudo iptables --flush

```

## 📝 Notes

* ⚠️ **Root Required:** Must be executed with `sudo` / root privileges to bind to `NFQUEUE` and manage `iptables`.

* 🖥️ **Linux Only:** Relies on Linux `iptables` and `NFQUEUE`.

* 🔒 **Authorized Testing Only:** Use strictly in controlled lab environments or on networks where you have explicit permission.