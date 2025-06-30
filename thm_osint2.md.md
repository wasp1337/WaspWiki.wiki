### [TryHackMe Industrial Intrusion CTF](https://tryhackme.com/room/industrial-intrusion):
# Task 6 OSINT 2
Walkthrough by WASP1337 aka CyberWasp

“Great work on uncovering that suspicious subdomain, Hexline. However, your work here isn’t done yet, we believe there is more.” 

## Sublist3r

```
sublist3r -d virelia-water.it.com
[-] Total Unique Subdomains Found: 2
54484d7b5375357373737d.virelia-water.it.com 
stage0.virelia-water.it.com
```

At the beginning I lost a lot of time exploring the token and making the init.js run. All this was unnecessary.

`dig txt uplink-fallback.virelia-water.it.com` finally gave me a Base64 string, which I used in Cyberchef to get the FLAG.
