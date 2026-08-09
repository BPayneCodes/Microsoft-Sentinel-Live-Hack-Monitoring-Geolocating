# 🛡️ SOC Analyst Project — Live Threat Logging/Hunting

## 📑 Project Navigation

| Section | Description |
|---|---|
| 📌 Overview| Project objectives and visualization |
| 🏗️ Lab Environment | Technologies and infrastructure |
| 🚨 Set Up| Azure and VM configuration |
| 🔎 Investigation | Log analysis and threat hunting |
| 🗺️ Attack Map | Visualization of attacker activity |
| 🕵️ Threat Hunting | Proactive threat investigation |
| ⚙️ Detection & Incidents | Rule tuning and incident creation |
---
<a name="overview"></a>
## 📌 Overview

<h2>Welcome to my SOC Analyst project! 👋</h2>

<p>This repository documents a hands-on cybersecurity investigation involving
security monitoring, alert triage, log analysis, threat intelligence,
incident response, and MITRE ATT&CK mapping. This is a LIVE hacking where a virtual machine will be vulnerable to outside attacks. Provided log information will be used to track the hacker from their IP.
After this, I will be geolocating their position with an app called GeoIP. This will NOT be a complete in-depth-guide but an understanding of how these core concepts work as one.

Below you can see the visualization that this project is going for
<br></br>
<img width="1163" height="693" alt="overviewSOC" src="https://github.com/user-attachments/assets/e3503df8-b863-44da-82da-c26ac0e1cc43" />



> 🚨 **SOC Analyst Rule #1:** If everything looks normal... investigate why. 😅

---

## 🏗️ Lab Environment

| Component | Technology |
|---|---|
| SIEM | Microsoft Sentinel / Azure / GeoIP |
| Endpoint | Windows 10 / Linux |
| Threat Intelligence | VirusTotal / AbuseIPDB / MITRE ATT&CK |
| Virtualization | Microsoft Azure |
---
<a name="set-up"></a>

## 🚨 Set Up

### Create Your Groups
### Resource Group
<p>You'll need to create a container to house your configurates and virtual machines in. This will be located in the resource directory that will house your resources</p>

<img width="1277" height="806" alt="image" src="https://github.com/user-attachments/assets/5263568c-b359-414a-a143-0713a1d03009" />

<br></br>

### Virtual Network

<p>We will need to get the device to be able to connect and communicate with outside devices. It is a essential building block
for our private network in Azure</p>
<img width="1292" height="847" alt="image" src="https://github.com/user-attachments/assets/c078fad2-5db6-4847-ba74-4d7b0daa3049" />


### Virtual Machine

<p>Of course we will need an actual virtual machine to be our honeypot. You will need to make sure you associate your configurations with your containers, and take not of its IP.</p>

<img width="1547" height="859" alt="image" src="https://github.com/user-attachments/assets/0635a250-50c8-4362-abb9-4d2c332b6e4c" />


### Initial Assessment

<p>Now you need to remote into your virtual machine via Remote Desktop from your host machine. Use the username and password created to authenticate. Open wf.msc and disable every profile with firewall rules.
This will allow outside hackers to try and access our honeypot.</p>


<img width="1187" height="829" alt="image" src="https://github.com/user-attachments/assets/b42a7aa3-05b7-4097-a86c-d16e60977e4b" />

<br></br>
> You can also open Event Viewer and see immediate logs after changing the firewall rules

<br></br>
<img width="1292" height="745" alt="image" src="https://github.com/user-attachments/assets/26498c1a-72b8-4b47-b720-ffeb3360cadf" />

---

## 🔎 Investigation

### Step 1 — Examine the Logs

<p>After this you need to install and configure Microsoft Sentinel. Make sure the settings have Windows Security Events via AMA from the content apps tab. This connector will inject Security Event Logs
into your Log Analytics Workspace that we are about to create.</p>

## Create Watchlist
### Creating our Attack Map
<p>Have ChatGPT create a .JSON file to create a attack map for Sentimental Watchlist. Copy and paste into advanced editor and save into a workbook, and you'll get a visual view of where the attacks are coming from.</p>

<img width="1389" height="498" alt="AttackMap" src="https://github.com/user-attachments/assets/113578eb-5079-4b96-80de-040bdbb86c1f" />

### Hunting the Hacker
<p>You can then take the IP from the above picture and go to virustotal.com to get more information about the unidentified user. No vendors has alerted this IP, but we can see more information about their location from the image below.</p>

<img width="659" height="698" alt="image" src="https://github.com/user-attachments/assets/02bfc284-27a1-490b-98f2-d7273c629959" />

<p>We now want to convert these alerts into logs we can troubleshoot and assign for further investigation.</p>

### Rule Tuning and Incident Creation

<p>Go back into Microsoft Sentinel and go to the Incident Tab. Create a new rule and add the Mitre Att&ck ID to categorize incoming attacks. Each attack is specified under a identifier that is classified via Mitre that we can categorize any rule using https://attack.mitre.org/matrices/enterprise/. We can then get solutions how to prevent a certain attack and can search up known attack IPs and the organization it belongs to.</p>

<img width="1454" height="904" alt="HackerDetected" src="https://github.com/user-attachments/assets/2edcf219-08fb-444b-a6d2-5f91439e30b2" />

<p>We can see from this image that new reports are now getting classified as "Failed login attempts" where we can take ownership of the incident and investigate the attempt. </p>

## What I've Learned

<p>This project is a culmination of my time that I've spent learning on hackthebox.com. I have gained a strong foundational start in Microsoft Azure and ticket creation. I was able to create rules that would generate an incident that I could investigate. I then created an attack map within Sentinel that would geolocate an attackers IP. I plan on expanding upon my Microsoft Azure knowledge as it really is an all in one machine. In my current role, I already use Azure extensively, and this project really showed me a glimpse of the power that Azure holds.</p>
