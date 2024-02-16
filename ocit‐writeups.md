# Olicyber Writeups
## Network Security

### 01 pcap
In dieser Challenge-Serie werden einige der Themen vorgestellt, die zur Lösung von Netzwerksicherheitsproblemen erforderlich sind. Um diese Aufgabe zu lösen, ist es notwendig zu verstehen, was eine pcap-Datei ist und wie man sie analysiert. Unter den verschiedenen Möglichkeiten, pcap-Dateien zu analysieren, ist Wireshark eine sehr empfehlenswerte Software mit einer grafischen Oberfläche. Um Wireshark auf Linux zu installieren, installieren Sie einfach das Paket aus den Standard-Repositories (z. B. sudo apt install wireshark). Windows- und macOS-Versionen sind ebenfalls verfügbar.

Das Flag für diese Challenge ist im TCP-Paket nach dem Handshake zu finden.

### 02 details
In dieser Herausforderung werden einige Pakete aufgefordert, genauer analysiert zu werden. Im Einzelnen hat die Kennzeichnung das folgende Format: flag{Source_MAC_address/data_bytes_length}

Die für die Flags erforderlichen Informationen werden dem Frame Nummer 4 entnommen, dem ersten, der die Daten der TCP-Sitzung enthält.

### 03 filters 1

### 04 filters 2

### 05 filters 3

### 06 filters 4

### 07 filters 5

### 08 filters 6

### 09 filters 7

### 10 filters 8

