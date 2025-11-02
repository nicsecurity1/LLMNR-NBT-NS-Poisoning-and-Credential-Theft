# 🔒 Incident Response Case Study: LLMNR/NBT-NS Poisoning and Credential Theft

## 🚀 Project Overview

This project simulates an **Incident Response (IR)** investigation into a network security incident involving **Link-Local Multicast Name Resolution (LLMNR)** and **NetBIOS Name Service (NBT-NS) Poisoning** attacks. These attacks exploit misconfigured name resolution protocols to intercept network traffic and potentially compromise user credentials, often leading to lateral movement.

This case study demonstrates practical **network forensics** and log analysis skills using a Packet Capture (PCAP) file to identify the attacker, victim(s), and compromised credentials, focusing on the critical initial steps of the incident analysis process.

---

## 🎯 Key Learning Objectives

* **Protocol Analysis:** Understanding the exploitation mechanism of **LLMNR/NBT-NS Poisoning**.
* **Network Forensics:** Utilizing tools like NetworkMiner or Wireshark to analyze PCAP data for malicious activity.
* **Incident Triage:** Identifying the **rogue machine** (attacker) and the **affected machines** (victims).
* **Credential Harvesting Detection:** Extracting compromised usernames from captured NTLM challenge-response traffic.
* **Host Identification:** Mapping IP addresses to hostnames to scope the attack.

---

## 🛠️ Tools and Technologies Used

| Tool / Technology | Purpose in Project |
| :--- | :--- |
| **Packet Capture (PCAP)** | The raw data source for the investigation (`PoisonedCredentials.pcap`). |
| **NetworkMiner** | Used for automated extraction of artifacts (hosts, credentials, files) from the PCAP. |
| **Wireshark** | Used for deep inspection and following specific TCP/SMB streams. |
| **Protocols Investigated** | LLMNR, NBT-NS, NetBIOSSessionService, SMB | Exploited and observed protocols. |

---

## 🔍 Incident Investigation and Findings

The investigation focused on determining the full scope of the poisoning attack, as detailed by analyzing the provided network capture data.

### Q1: The Attacker's Initiating Action

The attacker initiated their action by taking advantage of **misdirected network traffic**—specifically, a **mistyped query** made by a legitimate machine.

* **Source IP of Mistyped Query:** `192.168.232.162`
* **Specific Mistyped Query:** **`fileshaare`** (A clear misspelling of a legitimate file share).

> *Note: This mistyped query, when sent via LLMNR/NBT-NS, allows the attacker's machine to fraudulently claim it knows the resource's location.*

<img width="1103" height="115" alt="image" src="https://github.com/user-attachments/assets/a96ddfbc-a91b-4817-aad8-bfc23e191c50" />

### Q2: Identifying the Rogue Machine

The rogue machine is the one intercepting the LLMNR/NBT-NS request and sending a malicious response, leading the victim to connect to it instead of the correct server.

* **IP Address of the Rogue Machine (Attacker):** **`192.168.232.162`**

<img width="662" height="236" alt="image" src="https://github.com/user-attachments/assets/d830c65a-19ed-406b-9fc9-d5b785275adf" />

### Q3: Identifying Affected Machines

This is the second machine that successfully connected to the rogue machine after the poisoning attack and sent a credential hash (NTLM challenge-response).

* **IP Address of the Second Affected Machine:** **`192.168.232.176`**

<img width="642" height="79" alt="image" src="https://github.com/user-attachments/assets/30e4104a-714a-4d67-ab6f-ee29024e9b04" />

<img width="639" height="327" alt="image" src="https://github.com/user-attachments/assets/a0effc2d-cadb-40ad-ac9c-e1d5e8a0b01c" />

### Q4: Compromised Account Username

The core goal of a credential poisoning attack is to capture user credentials. By viewing the extracted NTLM challenges in NetworkMiner, the compromised account was identified.

* **Compromised Username:** **`janesmith`**

### Q5: Hostname of the Machine Accessed via SMB

To understand the attacker's post-exploitation activity, an analysis of the subsequent **SMB (Server Message Block)** traffic was performed to identify what resources the attacker was attempting to access.

* **Hostname Accessed via SMB:** **`AccountingPC`**

> *This finding is critical as it indicates the attacker was attempting lateral movement, specifically targeting a machine likely containing financial or sensitive data.*

<img width="1621" height="194" alt="image" src="https://github.com/user-attachments/assets/4bfa8238-27d3-46d3-9b13-3206e7f6cd27" />

---

## 📝 Analyst Notes and Reflection

The investigation successfully mapped the attack flow from the initial poisoning request to the credential capture and subsequent lateral movement attempt.

* **Effectiveness of Tools:** **NetworkMiner** proved invaluable for quickly triaging the incident by automatically extracting the hosts, credentials, and filtering the traffic by protocol.
* **Deep Dive Techniques:** Questions 1 and 5 required deeper inspection (following the TCP stream for SMB traffic) to confirm the specific query and the accessed hostname, demonstrating the need for tools like Wireshark or the stream viewer in NetworkMiner.
* **Initial Triage Conclusion:** The threat is confirmed: a rogue machine successfully intercepted a name resolution request, captured the credentials of user `janesmith`, and attempted to use those credentials to access the `AccountingPC` via SMB.
* **Next Steps (Mitigation):** Immediate action must include forcing a password reset for `janesmith` and configuring host firewalls to block outbound LLMNR/NBT-NS traffic, or disabling the protocols entirely if not required.
