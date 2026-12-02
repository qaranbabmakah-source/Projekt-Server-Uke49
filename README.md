# Prosjekt Server – Uke 49
## Infrastruktur, Active Directory og drift

## Sjekkpunkt 0 – Planlegging

<img width="201" height="453" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/599ad189-4037-468d-b0fd-65faba55a135" />

### Nettverksplan

Servernavn:** SERVER01
Klientnavn:** CLIENT01
Domenenavn:** fjordtek.test
Intern IP-adresse:** 172.22.50.1
Ekstern IP-adresse:** 192.168.1.104
Subnettmaske:** 255.255.255.0
Gateway:** 192.168.1.1

### Serverroller og klient

Jeg har installert AD DS og DNS på SERVER01.

Jeg har opprettet domenet `fjordtek.test`.

Jeg har installert Windows 10 på CLIENT01 i Hyper-V.

Jeg har koblet CLIENT01 til FjordTek-External.

Jeg har konfigurert CLIENT01 til å bruke SERVER01 som DNS-server (`192.168.1.104`).

Jeg har meldt CLIENT01 inn i domenet `fjordtek.test` og kontrollert at den finner domenekontrolleren.


### Sjekkpunkt 1 – Servergrunnmur, nettverk og domene

## Steg 1 – navn og fast IPv4

<img width="2560" height="1440" alt="Screenshot (1)" src="https://github.com/user-attachments/assets/a499af14-ee6b-455f-a238-d331d03bc4e8" />

Jeg åpnet PowerShell på SERVER01 for å kontrollere servernavnet og nettverksinnstillingene. Først brukte jeg kommandoen hostname for å sjekke navnet på serveren. Resultatet var SERVER01.

Deretter brukte jeg ipconfig /all for å kontrollere IP-adressene. Serveren har to faste IP-adresser. Den interne IP-adressen er 172.22.50.1, og den eksterne IP-adressen er 192.168.1.104. Subnettmasken er 255.255.255.0, og standard gateway på det eksterne nettverket er 192.168.1.1.

Til slutt brukte jeg Get-Date for å kontrollere dato og klokkeslett. Dette er viktig fordi feil tid kan skape problemer med innlogging i domenet.

En server trenger fast IP-adresse slik at klientene alltid kan finne serveren og bruke tjenestene.

## Steg 2 – installer AD DS og DNS

<img width="2560" height="1440" alt="Screenshot (3)" src="https://github.com/user-attachments/assets/6d88a960-bdf8-4ec4-964b-18ce7fa96421" />

<img width="2560" height="1440" alt="Screenshot (4)" src="https://github.com/user-attachments/assets/d8714047-d80e-4f59-99af-9a45c7e0d52e" />

Jeg har installert Active Directory Domain Services (AD DS) og DNS på SERVER01.

Jeg har opprettet domenet fjordtek.test og konfigurert SERVER01 som domenekontroller.

Jeg brukte PowerShell for å kontrollere at rollene var installert:

Get-WindowsFeature AD-Domain-Services,DNS

Resultatet viste at begge rollene hadde status Installed.

## Steg 3 – første helsesjekk etter omstart

<img width="2560" height="1440" alt="Screenshot (5)" src="https://github.com/user-attachments/assets/e17b8a68-b833-412a-8e25-54ccb79c8073" />

<img width="2560" height="1440" alt="Screenshot (8)" src="https://github.com/user-attachments/assets/9fbd8155-bb6d-4995-b083-e0d954880474" />

<img width="2560" height="1440" alt="Screenshot (9)" src="https://github.com/user-attachments/assets/d3297c0d-2502-4bfc-a618-615b00e58166" />

Jeg brukte PowerShell på SERVER01 for å kontrollere tjenestene.

Jeg kjørte Get-Service DNS og Get-Service NTDS. Begge viste Running.

Deretter testet jeg domenet og DNS med nslookup. Jeg fant fjordtek.test, server01.fjordtek.test og LDAP SRV-posten.

Jeg kjørte også dcdiag for å kontrollere Active Directory.

Testene jeg kontrollerte viste Passed. Jeg så en advarsel i systemloggen og en DNS-timeout, men DNS-oppslagene ga svar.

Resultatet viser at de viktigste domenetjenestene fungerer.

## Steg 4 – undersøk domenet med PowerShell

<img width="2560" height="1440" alt="Screenshot (10)" src="https://github.com/user-attachments/assets/a7d33c97-0755-40be-8072-f0c410cd2d25" />

<img width="2560" height="1440" alt="Screenshot (11)" src="https://github.com/user-attachments/assets/8bba87f6-7c2e-4f41-a1e4-dc35187e2a6b" />

<img width="2560" height="1440" alt="Screenshot (12)" src="https://github.com/user-attachments/assets/2584e633-5dfe-4f48-88fc-6cdc2a77a913" />

Jeg brukte PowerShell på SERVER01 for å undersøke Active Directory.

Jeg kjørte disse kommandoene:

Get-ADDomain

Get-ADForest

(Get-ADDomain).DNSRoot

(Get-ADDomain).DistinguishedName

Resultatene viste at domenet og forest heter fjordtek.test.

Distinguished Name var DC=fjordtek,DC=test.

Alle fire kommandoene fungerte.

## Steg 5 – forbered CLIENT01

<img width="1870" height="2409" alt="image" src="https://github.com/user-attachments/assets/0d6f32a5-ff53-416c-abcc-888a020a5eb8" />

Jeg åpnet PowerShell på CLIENT01 for å kontrollere nettverket og DNS.

Jeg kjørte tre kommandoer:

ipconfig /all

nslookup fjordtek.test

nslookup server01.fjordtek.test

Resultat:

CLIENT01 hadde IP-adressen 192.168.1.109.

DNS-serveren var 192.168.1.104 (SERVER01).

Begge DNS-oppslagene fant riktige adresser.

Det kom en DNS-timeout før svarene, men oppslagene fungerte.

Dette viser at CLIENT01 kan finne domenet fjordtek.test og SERVER01 via DNS.

## Steg 6 – meld CLIENT01 inn i domenet

<img width="2560" height="1440" alt="Screenshot (14)" src="https://github.com/user-attachments/assets/7fd9e4da-a908-4865-b9fb-2f0b791dff05" />

Jeg meldte CLIENT01 inn i domenet fjordtek.test og startet klienten på nytt.

Deretter åpnet jeg PowerShell på SERVER01 og kjørte:

Get-ADComputer CLIENT01

Get-ADComputer CLIENT01 -Properties DistinguishedName

Resultatet viste at CLIENT01 finnes i Active Directory.

Datamaskinen var aktivert (Enabled: True).

Distinguished Name var CN=CLIENT01,CN=Computers,DC=fjordtek,DC=test.

Begge kommandoene fungerte.

## Stoppregel – Sjekkpunkt 1

<img width="1870" height="2273" alt="image" src="https://github.com/user-attachments/assets/0aebdb65-e08c-4b56-a5c1-5b72a4a680c9" />

<img width="2560" height="1440" alt="Screenshot (15)" src="https://github.com/user-attachments/assets/5e9efba5-719d-45e1-940c-31920ddac69b" />

Jeg kontrollerte at CLIENT01 kunne finne domenet fjordtek.test og SERVER01.

Jeg sjekket følgende:

IP: CLIENT01 hadde IP-adressen 192.168.1.109.

DNS: CLIENT01 brukte SERVER01 (192.168.1.104) som DNS-server.

Tid: Jeg brukte Get-Date på begge maskinene.

Tidssynkronisering: Jeg brukte w32tm /query /source på CLIENT01. Resultatet var VM IC Time Synchronization Provider.

Kontakt med server: Jeg brukte nltest /dsgetdc:fjordtek.test. Kommandoen fant SERVER01.

Domenenavn: nslookup fjordtek.test fant domenet.

Domenemedlemskap: Jeg brukte Get-ADComputer CLIENT01 på SERVER01 og fant klienten i Active Directory.

Resultat:

CLIENT01 er medlem av domenet fjordtek.test og kan finne SERVER01 via DNS.

Stoppregelen for Sjekkpunkt 1 er oppfylt.

## Videre utforskning – sjekkpunkt 1

<img width="2560" height="1440" alt="Screenshot (17)" src="https://github.com/user-attachments/assets/776df7d5-91af-43b3-803a-a4f90b96dc66" />

Jeg brukte PowerShell på SERVER01 for å kontrollere domenetjenestene.

Jeg kjørte Get-Service DNS,NTDS. Begge tjenestene hadde status Running.

Deretter kjørte jeg Get-ADDomainController for å se informasjon om domenekontrolleren.

Jeg brukte også:

Get-ADDomainController | Select-Object HostName,Domain,IPv4Address,IsGlobalCatalog

Resultatet viste:

HostName: SERVER01.fjordtek.test

Domain: fjordtek.test

IPv4Address: 172.22.50.1

IsGlobalCatalog: True

Dette viser at SERVER01 er en domenekontroller og Global Catalog-server.

## Sjekkpunkt 2 – bygg katalogen

## Steg 1 – OU-struktur

<img width="2560" height="1440" alt="Screenshot (18)" src="https://github.com/user-attachments/assets/5ecc8d15-292b-4f4b-a430-91a5021be26d" />

Jeg åpnet Active Directory Users and Computers på SERVER01.

Jeg opprettet OU-en Bedrift med følgende struktur:

Brukere

Administrasjon

Support

Datamaskiner

Grupper

Deretter flyttet jeg CLIENT01 fra Computers til Bedrift → Datamaskiner.

Jeg kontrollerte at CLIENT01 vises i riktig OU.

Resultat: OU-strukturen er opprettet, og CLIENT01 ligger i Datamaskiner.

## Steg 2 – brukere

<img width="2554" height="1379" alt="image" src="https://github.com/user-attachments/assets/211346d8-a7dd-4fcf-a983-8379f9ad6beb" />

Jeg opprettet fire testbrukere i Active Directory på SERVER01.

## Administrasjon:

Test Admin01 (adm01)

Test Admin02 (adm02)

## Support:

Test Support01 (support01)

Test Support02 (support02)

Jeg brukte en fast navnestandard og valgte at brukerne må endre passord ved første pålogging.

Jeg kontrollerte brukerne og OU-plasseringen med Get-ADUser.

Deretter brukte jeg Get-ADPrincipalGroupMembership for å kontrollere gruppemedlemskap.

Resultat:

Alle fire brukerne ligger i riktig OU og er bare medlemmer av Domain Users. Ingen av testbrukerne er medlemmer av privilegerte administratorgrupper.

## Steg 3 – globale grupper

<img width="2560" height="1382" alt="image" src="https://github.com/user-attachments/assets/7608e0e9-49ab-49ac-b8ab-c165bccda516" />

<img width="2551" height="1388" alt="image" src="https://github.com/user-attachments/assets/325dcacb-48cf-4e42-a3b7-43aa5ae9aa1e" />

<img width="2560" height="1400" alt="image" src="https://github.com/user-attachments/assets/3007549d-53cb-4bce-86cb-bfe9c11c1b39" />

Jeg opprettet to globale sikkerhetsgrupper i Active Directory på SERVER01.

Gruppene ble opprettet i Bedrift → Grupper.

GG-Administrasjon:

Test Admin01 (adm01)

Test Admin02 (adm02)

GG-Support:

Test Support01 (support01)

Test Support02 (support02)

Jeg la brukerne til i riktig gruppe via Active Directory Users and Computers.

Deretter kontrollerte jeg gruppemedlemmene med PowerShell:

Get-ADGroupMember GG-Administrasjon

Get-ADGroupMember GG-Support

Resultat:

Begge kommandoene fungerte. Hver gruppe inneholder de to riktige testbrukerne.

## Stoppregel – sjekkpunkt 2

<img width="2555" height="1370" alt="image" src="https://github.com/user-attachments/assets/520deca1-33a0-4fc6-9bc2-4b5e9089a454" />

Stoppregel – Sjekkpunkt 2

Jeg har opprettet en OU-struktur i Active Directory.

## Forskjellen mellom OU og sikkerhetsgruppe:

En OU brukes til å organisere brukere og datamaskiner og til å knytte Group Policy til riktig sted.

En sikkerhetsgruppe brukes til å samle brukere og tildele tilgang til ressurser.

En OU gir ikke tilgang til filer i seg selv.

## Plassering i Active Directory:

CLIENT01 ligger i Bedrift → Datamaskiner.

adm01 og adm02 ligger i Bedrift → Brukere → Administrasjon.

support01 og support02 ligger i Bedrift → Brukere → Support.

GG-Administrasjon og GG-Support ligger i Bedrift → Grupper.

Jeg kontrollerte gruppemedlemmene med Get-ADGroupMember.

Resultat: OU-strukturen, brukerne og gruppene er opprettet og kontrollert. Stoppregelen for Sjekkpunkt 2 er oppfylt.

## Videre utforskning – sjekkpunkt 2

### Ny avdeling – Økonomi (planlagt)

Jeg har planlagt en ny avdeling som heter Økonomi.

OU: Økonomi
Testbrukere: okonomi01 og okonomi02
Sikkerhetsgruppe: GG-Økonomi

Avdelingen er ikke opprettet i Active Directory. Planen kan brukes i prøveeksamen.
























