# Prosjekt Server – Uke 49
## Infrastruktur, Active Directory og drift

## Sjekkpunkt 0 – Planlegging

<img width="201" height="453" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/599ad189-4037-468d-b0fd-65faba55a135" />

### Serverroller og klient

SERVER01 skal brukes som domenekontroller med AD DS og DNS.

Jeg skal også lage en delt mappe og konfigurere Group Policy.

CLIENT01 skal kobles til domenet `fjordtek.test` og bruke SERVER01 som DNS-server for å finne domenet.

DNS-adressen må kontrolleres før CLIENT01 meldes inn i domenet.


Jeg bruker SERVER01 som server og CLIENT01 som klient.

## Nettverksplan

Servernavn: SERVER01
Klientnavn: CLIENT01
Domenenavn: fjordtek.test
Intern IP-adresse på serveren: 172.22.50.1
Ekstern IP-adresse på serveren: 192.168.1.104
Subnettmaske: 255.255.255.0
Gateway på eksternt nettverk: 192.168.1.1


### Sjekkpunkt 1 – Servergrunnmur, nettverk og domene

<img width="2560" height="1440" alt="Screenshot (1)" src="https://github.com/user-attachments/assets/a499af14-ee6b-455f-a238-d331d03bc4e8" />
01-server01-nettverk.png

