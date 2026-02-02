# 🔐 Firewall Configuration & Testing

## 📌 Task Overview
This project demonstrates hands-on firewall configuration and testing using **UFW (Uncomplicated Firewall)** on a Linux system.  
The objective is to control inbound and outbound traffic, block insecure services, test connectivity, and analyze firewall logs.

> **Internship Task:** Cyber Security Internship – Task 10  
> **Focus Area:** Firewall Management & Network Security

---

## 🛠 Tools & Environment
- **Firewall Tool:** UFW (Uncomplicated Firewall)
- **Operating System:** Linux (Kali / Ubuntu)
- **Alternatives (Conceptual):** iptables, Windows Firewall

---

## 🎯 Objectives
- Understand firewall concepts
- Configure allow/deny rules
- Secure system by blocking unnecessary ports
- Test allowed and blocked traffic
- Enable logging and observe firewall events
- Document firewall rules professionally

---

## 🔧 Firewall Configuration Summary

| Rule Type | Port / IP | Action | Purpose |
|---------|----------|--------|--------|
| Inbound | 22 (SSH) | Allow | Secure remote access |
| Inbound | 80 (HTTP) | Deny | Block insecure web traffic |
| Inbound | 21 (FTP) | Deny | Prevent plaintext authentication |
| Inbound | Malicious IP | Deny | Block suspicious source |
| Outbound | All | Allow | Normal system communication |
| Default | Incoming | Deny | Reduce attack surface |

---

## 🧪 Practical Implementation Steps

### 1️⃣ Enable Firewall
```bash
sudo ufw enable
```
2️⃣ Configure Default Policies
```
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

3️⃣ Allow Secure Services
```
sudo ufw allow 22
```
4️⃣ Block Insecure Services
```
sudo ufw deny 80
sudo ufw deny 21
```
5️⃣ Block Malicious IP
```
sudo ufw deny from 192.168.1.100
```
6️⃣ Verify Firewall Rules
```
sudo ufw status numbered
```
🔍 Connectivity Testing

Allowed Port Test (SSH):
```
ssh localhost

```
Blocked Port Test (HTTP):
```
curl http://localhost
```

✔ Allowed connections succeeded
❌ Blocked connections were refused

📊 Firewall Logging & Monitoring
```
sudo ufw logging on
sudo tail -f /var/log/ufw.log
```

Observation: Blocked traffic attempts were logged successfully, enabling monitoring and forensic analysis.

📁 Repository Structure
Task-10-Firewall-Configuration/
│
├── README.md

├── firewall_rules.txt

├── screenshots/

│   ├── 01_ufw_version.png

│   ├── 02_ufw_enable.png

│   ├── 03_ufw_status.png

│   ├── 04_rules_list.png

│   ├── 05_testing.png

│   └── 06_logs.png

🧠 Key Learnings

Firewall rule management

Port-based access control

IP-based traffic filtering

Traffic testing & validation

Security logging & monitoring

⚠ Limitations

Firewalls cannot stop phishing attacks

Malicious traffic over allowed ports may bypass rules

Must be combined with IDS/IPS, antivirus, and user awareness

🔚 Conclusion

This task provided practical exposure to firewall configuration, testing, and documentation.
Firewall implementation is a critical first line of defense in securing systems against unauthorized network access.

👨‍💻 Author

Parijat Das
Cyber Security Intern
