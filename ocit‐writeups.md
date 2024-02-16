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

Um dieses Problem zu lösen, ist ein logischer Ausdruck erforderlich, der nach Paketen mit Kommentaren filtert.

SOLUTION: 

---
### 06 filters 4

SOLUTION: 

---
### 07 filters 5

SOLUTION: 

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



