# Olicyber Writeups
## Introduction - Network Security

### 01 pcap
In dieser Challenge-Serie werden einige der Themen vorgestellt, die zur Lösung von Netzwerksicherheitsproblemen erforderlich sind. Um diese Aufgabe zu lösen, ist es notwendig zu verstehen, was eine pcap-Datei ist und wie man sie analysiert. Unter den verschiedenen Möglichkeiten, pcap-Dateien zu analysieren, ist Wireshark eine sehr empfehlenswerte Software mit einer grafischen Oberfläche. Um Wireshark auf Linux zu installieren, installieren Sie einfach das Paket aus den Standard-Repositories (z. B. sudo apt install wireshark). Windows- und macOS-Versionen sind ebenfalls verfügbar.

Das Flag für diese Challenge ist im TCP-Paket nach dem Handshake zu finden.

SOLUTION: Frame 6 enthält 30B Daten --> Follow TCP-Stream --> Flag

---

### 02 details
In dieser Challenge sollen einige Pakete genauer analysiert werden. Im Einzelnen hat die Kennzeichnung das folgende Format: flag{Source_MAC_address/data_bytes_length}

Die für die Flags erforderlichen Informationen werden dem Frame Nummer 4 entnommen, dem ersten, der die Daten der TCP-Sitzung enthält.

SOLUTION: Follow TCP-Stream ergibt die Anleitung für die Bildung der Flag: The flag is in the format ... Erforderliche Daten zusammensetzen --> Flag.

---

### 03 filters 1

Dies ist die erste einer Reihe von Herausforderungen, die sich mit der Verwendung von Ausdrücken zum Filtern von pcap/pcapng-Dateien befassen, um eine reduzierte und interessantere Menge von Paketen zu erhalten.

Um die Flag für diese erste Herausforderung zu erhalten, filtern Sie einfach die Pakete nach dem Protokoll. Wenn Sie nur Pakete filtern, die das HTTP-Protokoll verwenden, finden Sie die Flagge in einem benutzerdefinierten Request-Header.

Um besser zu lernen, wie man diesen Satz von Herausforderungen löst, wird empfohlen, die entsprechende Wireshark-Dokumentation über Filterung zu lesen.

SOLUTION: Filter: `http` --> Frame 176 --> Flag

---
### 04 filters 2

Die Lösung dieses Problems erfordert einen logischen Ausdruck, der nach der Quell-IP-Adresse (192.168.100.3) und dem Protokoll (DNS) filtert.

SOLUTION: Filter: `dns and ip.src == 192.168.100.3` --> Flag

---
### 05 filters 3

Um diese Challenge zu lösen, ist ein logischer Ausdruck erforderlich, der nach Paketen mit Kommentaren filtert.

SOLUTION: Filter: `frame.comment` --> Flag

---
### 06 filters 4
Die Lösung dieser Challenge erfordert einen logischen Ausdruck, der nur die Pakete auswählt, die die Zeichenfolge "Pwn all the things!!!" enthalten.

Die Flag muss dann standardmäßig wie folgt formatiert werden: flag{...}.

SOLUTION: Filter: `frame contains "Pwn all the things!!!"` --> Flag

---
### 07 filters 5
Diese Challenge konzentriert sich auf TCP-Konversationen (TCP Streams). Die Flag wird Zeichen für Zeichen in mehrere TCP-Pakete unterteilt, die zur selben Sitzung gehören.

Da die pcap-Datei groß ist und auch viele verstreute ICMP-Pakete enthält, besteht die effizienteste Lösung darin, die betreffende Sitzung zu filtern und vollständig anzuzeigen.

SOLUTION: follow TCP Stream --> `The flag is incoming...` --> Flag

---
### 08 filters 6

SOLUTION: 

---
### 09 filters 7

SOLUTION: 

---
### 10 filters 8

SOLUTION: 

---

---
## Olimpiadi Italiane di Cybersecurity

---
### Bright_sun - Misc(picture)

---
### G4hetto - Network(Wireshark)

---
### No_Robots_Here - Web(robots.txt)
SOLUTION: 

-->No robots? -> robots.txt?

http://no-robots.challs.olicyber.it/robots.txt

-->Try to open .html

http://no-robots.challs.olicyber.it//I77p0mhKjr.html

---
### Tutte le strade portano a Roma - Crypto (Caesar) 
SOLUTION:
-->cixd{xsb_zxbpxo_jlofqrof_qb_pxirqxkq} Looks like Shifted /Rotated letters

-->Cixd -> flag?...would be rotated +3 ?

-->Try Rot brute force 1…26:

-->eg. Try withc cyberchef:
https://gchq.github.io/CyberChef/#recipe=ROT13(true,true,false,3/disabled)ROT13_Brute_Force(true,true,false,100,0,true,'')&input=Y2l4ZHt4c2JfenhicHhvX2psb2Zxcm9mX3FiX3B4aXJxeGtxfQ

---


