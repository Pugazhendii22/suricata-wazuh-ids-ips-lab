# Suricata + Wazuh IDS/IPS Lab

A home lab project demonstrating network intrusion detection and prevention 
using Suricata IDS/IPS integrated with Wazuh SIEM for centralized monitoring 
and alerting.

## Objective
- Deploy Suricata as a Network IDS to detect malicious traffic
- Configure Suricata as an IPS to actively block threats using NFQ mode
- Integrate Suricata with Wazuh SIEM for real-time alert monitoring
- Practice SOC analyst skills through hands-on threat detection

---

## Lab Environment

| Component | Machine | OS | Specs |
|---|---|---|---|
| Wazuh Agent + Suricata | Laptop 1 | Linux Mint | Intel i3, 2GB RAM |
| Wazuh Manager + Indexer + Dashboard | Laptop 2 | Ubuntu 22.04.5 LTS | AMD Ryzen 5, 16GB RAM |

## Tools & Versions
| Tool | Version |
|---|---|
| Suricata | 6.0.4 |
| Wazuh | v4.7.5 |
| Emerging Threats Rules | 48,972 signatures |

---

## Architecture
```
Network Traffic
      ↓
Suricata IDS/IPS (Laptop 1 - Linux Mint)
      ↓
/var/log/suricata/eve.json
      ↓
Wazuh Agent (Laptop 1)
      ↓
Wazuh Manager (Laptop 2 - Ubuntu)
      ↓
Wazuh Indexer → Wazuh Dashboard
      ↓
Real-time Security Alerts
```

## How It Works
- Suricata monitors all network traffic on interface `wlp2s0`
- Suspicious traffic triggers rules from 48,972 Emerging Threats signatures
- Alerts are written to `eve.json` in JSON format
- Wazuh Agent reads `eve.json` and forwards alerts to Wazuh Manager
- Wazuh Dashboard displays real-time alerts for SOC analysis
- In IPS mode, Suricata uses iptables NFQ to actively block malicious packets

---

## Installation & Configuration

### 1. Install Suricata (Laptop 1)
```bash
sudo add-apt-repository ppa:oisf/suricata-stable
sudo apt update
sudo apt install suricata -y
```

### 2. Load Suricata Rules
```bash
sudo suricata-update
```

### 3. Fix Rule Path in suricata.yaml
By default Suricata looks for rules in `/etc/suricata/rules/suricata.rules`
but suricata-update saves them to `/var/lib/suricata/rules/suricata.rules`

Edit the config:
```bash
sudo vim /etc/suricata/suricata.yaml
```
Find `rule-files` section and update:
```yaml
rule-files:
  - /var/lib/suricata/rules/suricata.rules
  - /etc/suricata/rules/local.rules
```

### 4. Set Network Interface
Make sure Suricata monitors the correct interface:
```bash
ip route get 8.8.8.8
```
In `suricata.yaml` set:
```yaml
af-packet:
  - interface: wlp2s0
```

### 5. Configure Wazuh Agent to Read Suricata Logs
```bash
sudo vim /var/ossec/etc/ossec.conf
```
Add inside `<ossec_config>`:
```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>
```

### 6. Restart Both Services
```bash
sudo systemctl restart suricata
sudo systemctl restart wazuh-agent
```

---

## IPS Configuration

### 1. Load NFQ Kernel Module
```bash
sudo modprobe nfnetlink_queue
```

### 2. Configure iptables to Forward Traffic to Suricata
```bash
sudo iptables -I INPUT -j NFQUEUE --queue-num 0 --queue-bypass
sudo iptables -I OUTPUT -j NFQUEUE --queue-num 0 --queue-bypass
```

### 3. Start Suricata in IPS Mode
```bash
sudo pkill suricata
sudo rm /var/run/suricata.pid
sudo suricata -c /etc/suricata/suricata.yaml -q 0 -D
```

### 4. Verify IPS is Running
```bash
sudo tail -3 /var/log/suricata/suricata.log
```
Expected output:
```
binding this thread 0 to queue '0'
setting queue length to 4096
all 6 packet processing threads, 4 management threads initialized, engine started.
```

### 5. To Switch Back to IDS Mode
```bash
sudo iptables -F
sudo systemctl restart suricata
```

---

## Troubleshooting

### Issue 1: No alerts in Wazuh dashboard
**Symptom:** Suricata running but nothing appears in Wazuh

**Root Cause:** Suricata had 0 rules loaded

**How to identify:**
```bash
sudo grep "signatures processed" /var/log/suricata/suricata.log
```
Output showed: `0 signatures processed`

**Fix:**
```bash
sudo suricata-update
sudo systemctl restart suricata
```

---

### Issue 2: Rules not loading after suricata-update
**Symptom:** suricata-update succeeded but rules still not loading

**Root Cause:** Wrong rule path in `suricata.yaml`. Suricata was looking for
rules in `/etc/suricata/rules/suricata.rules` but suricata-update saves
them to `/var/lib/suricata/rules/suricata.rules`

**How to identify:**
```bash
sudo tail -20 /var/log/suricata/suricata.log
```
Output showed:
```
No rule files match the pattern /etc/suricata/rules/suricata.rules
1 rule files specified, but no rules were loaded!
```

**Fix:** Edit `suricata.yaml` rule-files section:
```yaml
rule-files:
  - /var/lib/suricata/rules/suricata.rules
```

---

### Issue 3: IPS mode NFQ queue creation failed
**Symptom:** Suricata fails to start in IPS mode

**How to identify:**
```bash
sudo tail -3 /var/log/suricata/suricata.log
```
Output showed:
```
nfq_create_queue failed
nfq thread failed to initialize
```

**Root Cause 1:** NFQ kernel module not loaded

**Fix:**
```bash
sudo modprobe nfnetlink_queue
```

**Root Cause 2:** Old Suricata process still holding queue 0

**How to identify:**
```bash
sudo cat /proc/net/netfilter/nfnetlink_queue
```

**Fix:**
```bash
sudo kill -9 <PID shown in output>
sudo rm /var/run/suricata.pid
sudo suricata -c /etc/suricata/suricata.yaml -q 0 -D
```

---

### Issue 4: Wazuh dashboard shows no results
**Symptom:** Alerts exist in eve.json but not visible in Wazuh dashboard

**Root Cause:** Wrong time range filter in dashboard

**Fix:** Change time range to "Today" or "Last 24 hours" in Wazuh dashboard
and click Refresh

---

## Testing & Results

### IDS Testing

#### Test 1: Custom HTTP Alert Rule
Created a custom rule in `/etc/suricata/rules/local.rules`:
```
alert http any any -> any any (msg:"TEST HTTP Traffic Detected"; sid:9000001; rev:1;)
```

**Triggered with:**
```bash
curl http://neverssl.com
```

**Result in eve.json:**
```json
{
  "event_type": "alert",
  "src_ip": "172.20.10.3",
  "dest_port": 80,
  "alert": {
    "action": "allowed",
    "signature_id": 9000001,
    "signature": "TEST HTTP Traffic Detected"
  }
}
```

#### Test 2: Nmap SYN Scan Detection
```bash
sudo nmap -sS 127.0.0.1
```
Suricata detected the scan and generated alerts using Emerging Threats rules.

---

### IPS Testing

#### Test: HTTP Traffic Blocking
Created a drop rule in `/etc/suricata/rules/local.rules`:
```
drop http any any -> any any (msg:"IPS TEST Block HTTP"; sid:9000002; rev:1;)
```

**Triggered with:**
```bash
curl http://neverssl.com
```

**Result:** Connection timed out — traffic blocked by Suricata IPS ✅

**Confirmed in eve.json:**
```json
{
  "event_type": "alert",
  "alert": {
    "action": "blocked",
    "signature_id": 9000002,
    "signature": "IPS TEST Block HTTP"
  }
}
```

---

### Wazuh Dashboard
- Alerts visible under **Security Events**
- Filter used: `rule.groups: suricata`
- Real-time alerts showing Suricata detections

## Screenshots
### Wazuh Dashboard - Suricata Alerts
![Wazuh Dashboard](screenshots/wazuh-dashboard.png)

### Signatures Loaded
![Signatures](screenshots/signatures-loaded.png)

### IPS Blocked Traffic
![IPS Blocked](screenshots/ips-blocked.png)

---

## Key Learnings
- Suricata requires rules to be loaded via `suricata-update` before detecting anything
- Rule file paths must match exactly between `suricata.yaml` and actual file locations
- IPS mode requires `nfnetlink_queue` kernel module and iptables NFQ rules
- NFQ queue can only be bound by one process at a time
- iptables rules must be set before starting Suricata in IPS mode
- `--queue-bypass` flag prevents network disruption if Suricata is busy

---

## Author
**Pugazhendi**
- GitHub: [Pugazhendii22](https://github.com/Pugazhendii22)
- LinkedIn: [pugazhendii22](https://linkedin.com/in/pugazhendi-pugal-b18b443a4)
