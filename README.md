# 🔐 SOC Analyst Project: SIEM Lab using Splunk & Suricata

## 📌 Project Overview
This project demonstrates a complete SOC (Security Operations Center) lab setup using Splunk SIEM and Suricata IDS to detect and analyze real-world cyber attacks.

## 🚀 Tools Used
- Splunk Enterprise (SIEM)
- Suricata (IDS/IPS)
- Kali Linux (Attacker Machine)
- DVWA (Vulnerable Web App)
- Apache Web Server

## ⚙️ Lab Setup
- Windows Machine: Splunk Server
- Kali Linux: Log Generator + Attacker
- Suricata: Network Intrusion Detection
- Logs forwarded using Splunk Universal Forwarder

## 🔍 Attacks Detected
### 1. SSH Brute Force Attack
- Multiple failed login attempts detected from attacker IP
- Logs analyzed from `/var/log/auth.log`

### 2. FTP Brute Force Attack
- Unauthorized login attempts monitored and detected

### 3. SQL Injection (SQLi)
- Detected malicious payloads like `' OR '1'='1`
- Logs analyzed from Apache access logs

### 4. Cross-Site Scripting (XSS)
- Detected `<script>` based payloads in web traffic

### 5. Nmap Scan Detection
- Identified network scanning activity using Suricata alerts

## 📊 Splunk Queries (SPL)

### 🔐 SSH Brute Force