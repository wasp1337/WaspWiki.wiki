### [TryHackMe Industrial Intrusion CTF](https://tryhackme.com/room/industrial-intrusion):
# Task 5 OSINT 1
Walkthrough by WASP1337 aka CyberWasp

“Hexline, we need your help investigating the phishing attack from 3 months ago. We believe the threat actor managed to hijack our domain virelia-water.it.com and used it to host some of their infrastructure at the time. Use your OSINT skills to find information about the infrastructure they used during their campaign.”

## virelia-water.it.com

![image](https://github.com/user-attachments/assets/fea4e648-d4cc-4a8f-9c9e-99abeafaef7f)
![image](https://github.com/user-attachments/assets/d2acb3fb-6c98-4f12-b5a0-fb8b65884ed5)
![image](https://github.com/user-attachments/assets/b30238da-790e-4992-9fee-e99e557e7e36)
![image](https://github.com/user-attachments/assets/51230f10-0a18-471c-a2ab-5263a9d87228)

## ViewDNS Reverse IP
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153

## SynapsInt
```
**Subdomains**

Search:
ID	Subdomain	              IP
0	stage0.virelia-water.it.com   185.199.110.153
Showing 1 to 1 of 1 entry
```

## https://stage0.virelia-water.it.com 
![image](https://github.com/user-attachments/assets/805f5b76-54dd-47a5-a0a1-1e72a05cb1cd)

In the body of the html file there are some interesting lines:
```
<body>
  <div class="header">**ICS Operator Console v3.1**</div>
  <div class="warning">[SESSION INVALID] Remote operator access denied. Session token expired or not recognized.</div>
  <div class="panel">
    <div class="field">
      <label for="opid">Operator ID</label>
      <input type="text" id="opid" value="**readonly_user_14**" disabled />
    </div>
    <div class="field">
      <label for="zone">Control Zone</label>
      <input type="text" id="zone" value="**WTR-GATE-03-A**" disabled />
    </div>
    <div class="field">
      <label for="status">Node Uplink</label>
      <input type="text" id="status" value="Pending / fallback enabled" disabled />
    </div>
  </div>
 ** <script src="https://raw.githubusercontent.com/SanTzu/uplink-config/refs/heads/main/init.js"></script>**
</body>
```

The only valuable information is the link to the JavaScript file.

## https://raw.githubusercontent.com/SanTzu/uplink-config/refs/heads/main/init.js 

![image](https://github.com/user-attachments/assets/96e1cd0c-e4cb-492a-b89e-f27600ae500c)

The uplink-fallback is a dead link. First I thought the Token `JBSWY3DPEBLW64TMMQQQ==` is important, using Cyberchef and form Base32 you get Hello World! But it is only there for obfuscation.

## crt.sh

If you can't find more subdomains, one way to get this information is to check if there are some old certificates: 
`https://crt.sh/?q=%25.virelia-water.it.com `

![image](https://github.com/user-attachments/assets/9720e918-b36f-4d34-b75f-79f26ec2f08c)

You notice one subdomain, which is a HEX string - put it into Cyberchef and get the FLAG.







