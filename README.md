# FjordTek – Serverinfrastruktur

## Windows Server, Active Directory, nettverk, sikkerhet og drift

**Prosjekt – Uke 49**

## Sjekkpunkt 0 – Planlegging

<img width="212" height="452" alt="image" src="https://github.com/user-attachments/assets/68563b16-196a-43ab-9094-18352e368c31" />

### Nettverksplan

- **Servernavn:** SERVER01
- **Klientnavn:** CLIENT01
- **Domenenavn:** fjordtek.test
- **Intern IP-adresse:** 172.22.50.1
- **Ekstern IP-adresse:** 192.168.1.104
- **Subnettmaske:** 255.255.255.0
- **Gateway:** 192.168.1.1
- **DNS-server for CLIENT01:** 192.168.1.104

### Serverroller og klient

Jeg har installert AD DS og DNS på SERVER01.

Jeg har opprettet domenet `fjordtek.test`.

Jeg har installert Windows 10 på CLIENT01 i Hyper-V.

Jeg har koblet CLIENT01 til FjordTek-External.

Jeg har konfigurert CLIENT01 til å bruke SERVER01 som DNS-server (`192.168.1.104`).

Jeg har meldt CLIENT01 inn i domenet `fjordtek.test` og kontrollert at den finner domenekontrolleren.


### Sjekkpunkt 1 – Servergrunnmur, nettverk og domene

## Steg 1 – navn og fast IPv4

Jeg åpnet PowerShell på SERVER01 for å kontrollere servernavnet og nettverksinnstillingene. Først brukte jeg kommandoen hostname for å sjekke navnet på serveren. Resultatet var SERVER01.

Deretter brukte jeg ipconfig /all for å kontrollere IP-adressene. Serveren har to faste IP-adresser. Den interne IP-adressen er 172.22.50.1, og den eksterne IP-adressen er 192.168.1.104. Subnettmasken er 255.255.255.0, og standard gateway på det eksterne nettverket er 192.168.1.1.

Til slutt brukte jeg Get-Date for å kontrollere dato og klokkeslett. Dette er viktig fordi feil tid kan skape problemer med innlogging i domenet.

En server trenger fast IP-adresse slik at klientene alltid kan finne serveren og bruke tjenestene.

## Se skjermbildet nedenfor.

<img width="2560" height="1440" alt="Screenshot (1)" src="https://github.com/user-attachments/assets/a499af14-ee6b-455f-a238-d331d03bc4e8" />


## Steg 2 – installer AD DS og DNS


Jeg har installert Active Directory Domain Services (AD DS) og DNS på SERVER01.

Jeg har opprettet domenet fjordtek.test og konfigurert SERVER01 som domenekontroller.

Jeg brukte PowerShell for å kontrollere at rollene var installert:

Get-WindowsFeature AD-Domain-Services,DNS

Resultatet viste at begge rollene hadde status Installed.

## Se skjermbildet nedenfor.

<img width="2560" height="1440" alt="Screenshot (3)" src="https://github.com/user-attachments/assets/6d88a960-bdf8-4ec4-964b-18ce7fa96421" />

<img width="2560" height="1440" alt="Screenshot (4)" src="https://github.com/user-attachments/assets/d8714047-d80e-4f59-99af-9a45c7e0d52e" />


## Steg 3 – første helsesjekk etter omstart


Jeg brukte PowerShell på SERVER01 for å kontrollere tjenestene.

Jeg kjørte Get-Service DNS og Get-Service NTDS. Begge viste Running.

Deretter testet jeg domenet og DNS med nslookup. Jeg fant fjordtek.test, server01.fjordtek.test og LDAP SRV-posten.

Jeg kjørte også dcdiag for å kontrollere Active Directory.

Testene jeg kontrollerte viste Passed. Jeg så en advarsel i systemloggen og en DNS-timeout, men DNS-oppslagene ga svar.

Resultatet viser at de viktigste domenetjenestene fungerer.

## Se skjermbildet nedenfor.

<img width="2560" height="1440" alt="Screenshot (5)" src="https://github.com/user-attachments/assets/e17b8a68-b833-412a-8e25-54ccb79c8073" />

<img width="2560" height="1440" alt="Screenshot (8)" src="https://github.com/user-attachments/assets/9fbd8155-bb6d-4995-b083-e0d954880474" />

<img width="2560" height="1440" alt="Screenshot (9)" src="https://github.com/user-attachments/assets/d3297c0d-2502-4bfc-a618-615b00e58166" />


## Steg 4 – undersøk domenet med PowerShell

Jeg brukte PowerShell på SERVER01 for å undersøke Active Directory.

Jeg kjørte disse kommandoene:

Get-ADDomain

Get-ADForest

(Get-ADDomain).DNSRoot

(Get-ADDomain).DistinguishedName

Resultatene viste at domenet og forest heter fjordtek.test.

Distinguished Name var DC=fjordtek,DC=test.

Alle fire kommandoene fungerte.

## Se skjermbildet nedenfor.

<img width="2560" height="1440" alt="Screenshot (10)" src="https://github.com/user-attachments/assets/a7d33c97-0755-40be-8072-f0c410cd2d25" />

<img width="2560" height="1440" alt="Screenshot (11)" src="https://github.com/user-attachments/assets/8bba87f6-7c2e-4f41-a1e4-dc35187e2a6b" />

<img width="2560" height="1440" alt="Screenshot (12)" src="https://github.com/user-attachments/assets/2584e633-5dfe-4f48-88fc-6cdc2a77a913" />



## Steg 5 – forbered CLIENT01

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

## Se skjermbildet nedenfor.

<img width="1870" height="2409" alt="image" src="https://github.com/user-attachments/assets/0d6f32a5-ff53-416c-abcc-888a020a5eb8" />

## Oppfølging av DNS-feil 

Jeg undersøkte hvorfor nslookup viste DNS-timeout og «Server: Unknown».

Jeg oppdaget at SERVER01 manglet en Reverse Lookup Zone og en PTR-record.

Jeg opprettet en Active Directory-integrert Reverse Lookup Zone for nettverket 192.168.1.0/24 og valgte kun sikre dynamiske oppdateringer.

Deretter opprettet jeg en PTR-record som kobler IP-adressen 192.168.1.104 til server01.fjordtek.test.

Jeg testet DNS på CLIENT01 med følgende kommandoer:

nslookup 192.168.1.104

nslookup server01.fjordtek.test

Begge testene fungerte uten timeout. DNS-serverens navn vises nå riktig, og både forward og reverse DNS-oppslag fungerer i testen.

Resultatet viser at DNS-feilen ble løst.

## Se skjermbildet nedenfor.

<img width="1047" height="856" alt="image" src="https://github.com/user-attachments/assets/9b799213-2365-441d-a7e0-46a7d7d1187e" />


## Steg 6 – meld CLIENT01 inn i domenet

Jeg meldte CLIENT01 inn i domenet fjordtek.test og startet klienten på nytt.

Deretter åpnet jeg PowerShell på SERVER01 og kjørte:

Get-ADComputer CLIENT01

Get-ADComputer CLIENT01 -Properties DistinguishedName

Resultatet viste at CLIENT01 finnes i Active Directory.

Datamaskinen var aktivert (Enabled: True).

Distinguished Name var CN=CLIENT01,CN=Computers,DC=fjordtek,DC=test.

Begge kommandoene fungerte.

## Se skjermbildet nedenfor.

<img width="2560" height="1440" alt="Screenshot (14)" src="https://github.com/user-attachments/assets/7fd9e4da-a908-4865-b9fb-2f0b791dff05" />

## Stoppregel – Sjekkpunkt 1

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

## Se skjermbildet nedenfor.

<img width="1870" height="2273" alt="image" src="https://github.com/user-attachments/assets/0aebdb65-e08c-4b56-a5c1-5b72a4a680c9" />

<img width="2560" height="1440" alt="Screenshot (15)" src="https://github.com/user-attachments/assets/5e9efba5-719d-45e1-940c-31920ddac69b" />



## Videre utforskning – sjekkpunkt 1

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

## Se skjermbildet nedenfor.

<img width="2560" height="1440" alt="Screenshot (17)" src="https://github.com/user-attachments/assets/776df7d5-91af-43b3-803a-a4f90b96dc66" />


## Sjekkpunkt 2 – bygg katalogen

## Steg 1 – OU-struktur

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

## Se skjermbildet nedenfor.

<img width="2560" height="1440" alt="Screenshot (18)" src="https://github.com/user-attachments/assets/5ecc8d15-292b-4f4b-a430-91a5021be26d" />


## Steg 2 – brukere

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

Jeg brukte også to ekstra testbrukere, adm03 og support03, til å gjennomføre positive og negative tilgangstester i sjekkpunkt 3. Formålet var å kontrollere at brukerne fikk riktig tilgang basert på gruppemedlemskap.

Resultat:

Alle fire brukerne ligger i riktig OU og er bare medlemmer av Domain Users. Ingen av testbrukerne er medlemmer av privilegerte administratorgrupper.

## Se skjermbildet nedenfor.

<img width="2554" height="1379" alt="image" src="https://github.com/user-attachments/assets/211346d8-a7dd-4fcf-a983-8379f9ad6beb" />

## Steg 3 – globale grupper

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

## Se skjermbildet nedenfor.

<img width="2560" height="1382" alt="image" src="https://github.com/user-attachments/assets/7608e0e9-49ab-49ac-b8ab-c165bccda516" />

<img width="2551" height="1388" alt="image" src="https://github.com/user-attachments/assets/325dcacb-48cf-4e42-a3b7-43aa5ae9aa1e" />

<img width="2560" height="1400" alt="image" src="https://github.com/user-attachments/assets/3007549d-53cb-4bce-86cb-bfe9c11c1b39" />



## Stoppregel – sjekkpunkt 2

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

## Se skjermbildet nedenfor.

<img width="2555" height="1370" alt="image" src="https://github.com/user-attachments/assets/520deca1-33a0-4fc6-9bc2-4b5e9089a454" />


## Videre utforskning – sjekkpunkt 2

### Ny avdeling – Økonomi (planlagt)

Jeg har planlagt en ny avdeling som heter Økonomi.

OU: Økonomi
Testbrukere: okonomi01 og okonomi02
Sikkerhetsgruppe: GG-Økonomi

Avdelingen er ikke opprettet i Active Directory. Planen kan brukes i prøveeksamen.

## Sjekkpunkt 3 – gruppebasert filtilgang og AGDLP

## Steg 1 – domenelokale ressursgrupper

Jeg opprettet to domenelokale sikkerhetsgrupper i Active Directory:

DL-Felles-Administrasjon-RW

DL-Felles-Support-RW

Begge gruppene ble opprettet under Bedrift → Grupper med Group scope = Domain local og Group type = Security.

Jeg brukte AGDLP-prinsippet:

Account → Global Group → Domain Local Group → Permission

Jeg la GG-Administrasjon inn i DL-Felles-Administrasjon-RW og GG-Support inn i DL-Felles-Support-RW.

Jeg kontrollerte medlemskapene med PowerShell:

Get-ADGroupMember DL-Felles-Administrasjon-RW

Get-ADGroupMember DL-Felles-Support-RW

Resultat:

Begge kommandoene viste riktig global gruppe som medlem av den domenelokale gruppen.

## Se skjermbildet nedenfor.

<img width="2555" height="1391" alt="image" src="https://github.com/user-attachments/assets/0bc6c5c0-738e-48be-8961-59ddd4e69ad8" />


## Steg 2 – opprett og del en ressurs

Jeg opprettet en delt mappe på SERVER01 for å teste gruppebasert filtilgang med AGDLP-prinsippet.

Dette har jeg gjort:

Opprettet mappen C:\Felles på SERVER01.

Delt mappen på nettverket som `\\SERVER01\Felles`.

Opprettet og brukt domenelokale sikkerhetsgrupper:

DL-Felles-Administrasjon-RW

DL-Felles-Support-RW

Tildelt gruppene Change og Read i delingstillatelsene.

Tildelt gruppene Modify i NTFS-tillatelsene.

Kontrollert at globale grupper er medlemmer av riktige domenelokale grupper.

Testet tilgang fra CLIENT01 med domenebrukerne adm03 og support01.

Resultat:

Begge brukerne fikk åpnet den delte mappen og opprettet testmapper. Brukeren adm03 kunne også slette testmappen.

Tilgangen ble gitt gjennom sikkerhetsgrupper i stedet for direkte til enkeltbrukere.

AGDLP:

Account → Global Group → Domain Local Group → Permission

## Se skjermbildet nedenfor.

<img width="1061" height="903" alt="image" src="https://github.com/user-attachments/assets/fde0e835-50e8-45dc-a37d-b7de79147602" />

<img width="2560" height="1379" alt="image" src="https://github.com/user-attachments/assets/ba3dc9a9-b5cd-477b-825d-3897004908e6" />

<img width="1018" height="857" alt="image" src="https://github.com/user-attachments/assets/52e93550-ad1b-4f5b-8be7-598637105bf8" />


## Steg 3 – test både tillatelse og avslag

Jeg testet tilgang til den delte mappen `\\SERVER01.fjordtek.test\Felles` fra CLIENT01.

Tillatt tilgang:

adm03 fikk tilgang til mappen og kunne opprette og slette en testmappe.

support01 fikk tilgang til mappen og kunne opprette en testmappe.

Avvist tilgang:

support03 var kun medlem av Domain Users.

support03 fikk feilmeldingen om manglende tillatelse ved forsøk på å åpne Felles.

Resultat:

Testene viser at gruppebasert tilgang fungerer. Brukere i riktige ressursgrupper får tilgang, mens brukeren uten nødvendig gruppemedlemskap blir avvist.

## Se skjermbildet nedenfor.

<img width="1080" height="960" alt="image" src="https://github.com/user-attachments/assets/f4b8c817-f631-4a1e-99c7-58d11eaa1122" />


## Steg 4 – les rettighetskjeden

Jeg har brukt AGDLP-prinsippet for å styre tilgangen til den delte mappen Felles på SERVER01.

Rettighetskjede for Support:

support01 → GG-Support → DL-Felles-Support-RW → Modify → `\\SERVER01.fjordtek.test\Felles`

Account: support01 er en domenebruker i fjordtek.test.

Global Group: GG-Support samler brukere som tilhører Support-avdelingen.

Domain Local Group: DL-Felles-Support-RW er ressursgruppen som får tilgang til den delte mappen.

Permission: DL-gruppen har Change og Read som delingstillatelser og Modify som NTFS-tillatelse.

Delt mappe: Felles ligger på SERVER01 og er tilgjengelig via `\\SERVER01.fjordtek.test\Felles`.

Rettighetskjede for Administrasjon:

adm03 → GG-Administrasjon → DL-Felles-Administrasjon-RW → Modify → `\\SERVER01.fjordtek.test\Felles`

Test av tilgang:

Jeg testet mappen fra CLIENT01. Brukerne support01 og adm03 fikk tilgang. support03 var ikke medlem av de nødvendige gruppene og fikk derfor avslag.

Konklusjon:

Brukerne får ikke rettigheter direkte. Tilgangen styres gjennom globale grupper og domenelokale ressursgrupper. Dette gjør administrasjon av rettigheter enklere og mer oversiktlig.

## Se skjermbildet nedenfor.

<img width="252" height="712" alt="image" src="https://github.com/user-attachments/assets/091eee52-97a9-4ca3-9099-d99c94b149a3" />

## Stoppregel – sjekkpunkt 3

Positiv test:

Jeg logget inn på CLIENT01 med domenebrukeren support01 og åpnet \\SERVER01.fjordtek.test\Felles.

Brukeren fikk tilgang og kunne opprette en testmappe.

Negativ test:

Jeg logget inn med support03 og forsøkte å åpne den samme delte mappen.

Brukeren fikk feilmeldingen om manglende tilgang.

Hvorfor ble resultatene forskjellige?

support01 er medlem av GG-Support, som er medlem av DL-Felles-Support-RW. Den domenelokale gruppen har tilgang til Felles.

support03 er bare medlem av Domain Users og mangler medlemskap i gruppene som gir tilgang.

Dette viser at AGDLP-prinsippet fungerer som forventet.

## Se skjermbildet nedenfor.

<img width="1013" height="870" alt="image" src="https://github.com/user-attachments/assets/cadf9fda-a262-4a87-9987-370123319287" />

<img width="1080" height="960" alt="image" src="https://github.com/user-attachments/assets/7ab905c9-0a78-44eb-bad8-75a55f999501" />


### Videre utforskning – Sjekkpunkt 3

#### Rettighetsmatrise

| Ressursgruppe | Share permissions | NTFS permissions | Effektiv tilgang |
|---|---|---|---|
| DL-Felles-Administrasjon-RW | Change, Read | Modify | Lese, opprette, endre og slette |
| DL-Felles-Support-RW | Change, Read | Modify | Lese, opprette, endre og slette |
| Bruker uten medlemskap i ressursgruppene | Ingen tildelt tilgang | Ingen tildelt tilgang | Avvist |

#### Forskjellen mellom Share og NTFS

Share permissions gjelder når en delt mappe åpnes over nettverket.

NTFS permissions styrer tilgang til filer og mapper på filsystemet.

Ved tilgang over nettverket gjelder begge tillatelsessettene. Den mest begrensende kombinasjonen avgjør hva brukeren får gjøre.

#### Resultat

Jeg har dokumentert rettighetene for Felles-mappen på SERVER01 og testet at en bruker med riktig gruppemedlemskap får tilgang, mens en bruker uten medlemskap får avslag.

## Sjekkpunkt 4 – Group Policy og sentral administrasjon

## Steg 1 – lag en tydelig GPO

Jeg opprettet en Group Policy Object (GPO) på SERVER01 for å administrere CLIENT01 sentralt.

Dette har jeg gjort:

Opprettet GPO-en GPO-CLIENT01-Sikkerhet.

Koblet GPO-en til OU-en Bedrift → Datamaskiner.

Konfigurert Interactive logon: Machine inactivity limit til 600 sekunder (10 minutter).

Kjørte gpupdate /force på CLIENT01.

Kontrollerte med gpresult /r /scope computer at GPO-en ble brukt på CLIENT01.

Kontrollerte innstillingen med reg query og fikk verdien 0x258, som tilsvarer 600 sekunder.

Resultat:

GPO-en ble brukt på CLIENT01, og innstillingen for automatisk låsing etter 10 minutter uten aktivitet ble bekreftet.

Dette viser at CLIENT01 kan administreres sentralt gjennom Group Policy i domenet fjordtek.test.

Skjermbilder:

gpresult /r /scope computer – viser at GPO-CLIENT01-Sikkerhet er brukt.

reg query – viser InactivityTimeoutSecs = 0x258.

## Se skjermbildet nedenfor.

<img width="2556" height="1366" alt="image" src="https://github.com/user-attachments/assets/dc61a6c7-c1d4-4d06-9beb-bbaa4747b9b2" />

<img width="1056" height="884" alt="image" src="https://github.com/user-attachments/assets/4de37cf8-09a6-498c-8cd1-0662cb6c7709" />

<img width="1052" height="915" alt="image" src="https://github.com/user-attachments/assets/fb27e76f-1381-4b89-93a8-9a17a524186c" />

## Steg 2 – verifiser fra klienten

Jeg kontrollerte Group Policy på CLIENT01.

Dette har jeg gjort:

Kjørte gpupdate /force for å oppdatere Group Policy.

Fikk bekreftet at både Computer Policy og User Policy ble oppdatert.

Kjørte gpresult /r /scope computer for å kontrollere hvilke GPO-er som gjelder.

Bekreftet at GPO-CLIENT01-Sikkerhet stod under Applied Group Policy Objects.

Kontrollerte at CLIENT01 ligger i OU-en Bedrift → Datamaskiner.

Resultat:

GPO-en GPO-CLIENT01-Sikkerhet ble brukt på CLIENT01.

gpresult bekrefter at policyen gjelder for datamaskinen.

Ved feil kontrolleres:

DNS → riktig bruker/maskin → riktig OU → GPO-link → User/Computer Configuration → gpresult.

## Se skjermbildet nedenfor.

<img width="1071" height="907" alt="image" src="https://github.com/user-attachments/assets/b3ee3edd-64e2-4b65-a6c5-ca814943e2e0" />



## Steg 3 – se på kontosikkerhet

Jeg undersøkte domenets passordpolicy, kontolåsepolicy og medlemskap i Domain Admins på SERVER01.

Dette har jeg gjort:

Åpnet Default Domain Policy i Group Policy Management.

Kontrollerte passordpolicyen:

Passordhistorikk: 24 passord.

Maksimal passordalder: 42 dager.

Minimal passordalder: 1 dag.

Minimum passordlengde: 7 tegn.

Krav til passordkompleksitet: Aktivert.

Reversibel passordlagring: Deaktivert.

Kontrollerte Account Lockout Policy og fant at terskelen var satt til 0 ugyldige påloggingsforsøk.

Kontrollerte gruppen Domain Admins i Active Directory Users and Computers.

Bekreftet at Administrator var det eneste direkte medlemmet av Domain Admins.

Resultat:

Passordpolicyen stiller krav til passord og bidrar til å beskytte brukerkontoer.

Kontolåsepolicyen har terskel 0, som betyr at automatisk kontolåsing ved feil passordforsøk ikke er aktivert gjennom denne innstillingen.

Kontrollen av Domain Admins viser at vanlige testbrukere ikke er direkte medlemmer av gruppen.

Dette støtter prinsippet om minste privilegium, der brukere bare skal ha rettighetene de trenger.

Ingen policyverdier ble endret.

## Se skjermbildet nedenfor.

<img width="2558" height="1378" alt="image" src="https://github.com/user-attachments/assets/b534ff41-3e2e-401b-839d-d5315eef7636" />

<img width="2553" height="1374" alt="image" src="https://github.com/user-attachments/assets/9321c462-e5c3-43ba-b5cb-4eb018726c24" />

<img width="2547" height="1355" alt="image" src="https://github.com/user-attachments/assets/717226c8-6180-4d15-a77c-a61fefe1b2bd" />


## Stoppregel – sjekkpunkt 4

Jeg opprettet GPO-en GPO-CLIENT01-Sikkerhet på SERVER01 og koblet den til OU-en Bedrift → Datamaskiner.

Jeg kjørte gpupdate /force på CLIENT01 og kontrollerte resultatet med gpresult /r /scope computer.

GPO-en ble vist under Applied Group Policy Objects.

Jeg bekreftet også at innstillingen for automatisk låsing var satt til 600 sekunder (10 minutter).

Hvorfor er OU-plassering viktig?

En GPO gjelder for datamaskiner eller brukere innenfor området den er koblet til, med hensyn til arv og filtrering.

CLIENT01 ligger i OU-en Datamaskiner og mottar derfor GPO-en som er koblet til denne OU-en.

Hvis CLIENT01 flyttes til en OU der GPO-en ikke gjelder, kan maskinen miste denne innstillingen.

Resultat:

GPO-en er verifisert fra CLIENT01, og betydningen av riktig OU-plassering er forklart.

Stoppregelen for Sjekkpunkt 4 er oppfylt.

## Se skjermbildet nedenfor.

<img width="1031" height="892" alt="image" src="https://github.com/user-attachments/assets/810eced7-2943-4fd8-84d5-2c37790352df" />

## Videre utforskning – sjekkpunkt 4

Jeg opprettet en HTML-rapport på CLIENT01 med kommandoen:

gpresult /h C:\GPO-Rapport.html /f

Jeg åpnet rapporten i Microsoft Edge uten internettforbindelse.

Resultat:

Rapporten viste CLIENT01 i domenet fjordtek.test.

CLIENT01 lå i OU-en Bedrift → Datamaskiner.

GPO-CLIENT01-Sikkerhet og Default Domain Policy var registrert under brukte gruppepolicyobjekter.

Gruppepolicybehandlingen viste status «Vellykket».

HTML-rapporten bekrefter at GPO-en gjelder for CLIENT01.

## Se skjermbildet nedenfor.

<img width="1038" height="893" alt="image" src="https://github.com/user-attachments/assets/fac20538-d63f-40e4-a814-e2198446e1d5" />


## Sjekkpunkt 5 – logging, sikkerhet og systematisk feilsøking

## Steg 1 – Event Viewer

Jeg undersøkte sikkerhetslogger på både SERVER01 og CLIENT01.

Dette har jeg gjort:

Åpnet Event Viewer på SERVER01 via Server Manager → Tools.

Gikk til Windows Logs → Security og undersøkte påloggingshendelser.

Åpnet Hendelsesliste (Event Viewer) på CLIENT01.

Gikk til Windows-logger → Sikkerhet.

Brukte Filtrer gjeldende logg for å finne hendelses-ID 4624.

Kontrollerte kontonavn, tidspunkt, datamaskin og påloggingstype.

Resultat:

Datamaskin: CLIENT01.fjordtek.test

Bruker: FJORDTEK\Administrator

Hendelses-ID: 4624

Tidspunkt: 03.12.2026 kl. 11:45:04

Påloggingstype: 7 (opplåsing av en eksisterende Windows-økt)

Status: Vellykket pålogging

Konklusjon:

Sikkerhetsloggen viste hvilken konto som låste opp Windows-økten, når hendelsen skjedde og at den var vellykket.

Event Viewer gir sporbarhet og er nyttig ved sikkerhetskontroll og systematisk feilsøking.

## Se skjermbildet nedenfor.

<img width="1038" height="885" alt="image" src="https://github.com/user-attachments/assets/45a5e992-eb1d-4a96-8664-7005f45b6387" />

<img width="1047" height="873" alt="image" src="https://github.com/user-attachments/assets/4c6f034b-257e-453f-9c71-8c0a3376917d" />

## Steg 2 – enkel sikkerhetskontroll

Medlemskap i privilegerte grupper

Jeg kontrollerte gruppen Domain Admins på SERVER01 ved hjelp av PowerShell. Resultatet viste at kun Administrator var medlem av gruppen.

Windows Firewall-profil

Jeg kontrollerte Windows Firewall på SERVER01. Alle tre brannmurprofilene (Domain, Private og Public) var aktivert.

Passord-/kontolåsepolicy

Jeg kontrollerte domenets passordpolicy. Minimum passordlengde var 7 tegn, og kompleksitetskrav var aktivert. LockoutThreshold var satt til 0, noe som betyr at brukerkontoer ikke blir låst etter gjentatte mislykkede påloggingsforsøk.

Vurdering av funn

Jeg anbefaler å endre kontolåsepolicyen slik at brukerkontoer låses midlertidig etter for eksempel fem mislykkede påloggingsforsøk. Dette kan redusere risikoen for passordangrep. Jeg dokumenterer funnet og anbefalingen uten å endre innstillingene før det er godkjent.

## Se skjermbildet nedenfor.

<img width="1113" height="1064" alt="image" src="https://github.com/user-attachments/assets/43a93d7b-1da0-4107-a5c5-364c47514c0f" />

## Steg 3 – kontrollert feil

Figur: Feilsøking av simulert DNS-feil på CLIENT01, før og etter bruk av riktig DNS-server.

Jeg valgte å simulere en DNS-feil på CLIENT01 ved hjelp av PowerShell.

Symptom:
DNS-oppslaget mislyktes, og jeg fikk feilmeldingen «DNS request timed out».

Hypotese:
Jeg antok at problemet skyldtes bruk av feil DNS-server.

Test:
Jeg utførte et DNS-oppslag mot feil DNS-server med IP-adressen 192.0.2.1.

Funn:
DNS-serveren svarte ikke, og oppslaget returnerte ingen IP-adresser for SERVER01.

Løsning:
Jeg brukte riktig DNS-server med IP-adressen 192.168.1.104 i kommandoen.

Ny test:
Jeg utførte DNS-oppslaget på nytt. Oppslaget returnerte IP-adressene 192.168.1.104 og 172.22.50.1 for SERVER01. Dette viser at navneoppslaget fungerer med riktig DNS-server, selv om det fortsatt vises en innledende timeout.

Konklusjon:
Den simulerte DNS-feilen ble løst ved å bruke riktig DNS-server i testen. Nettverksinnstillingene på CLIENT01 ble ikke endret.

## Se skjermbildet nedenfor.

<img width="1035" height="884" alt="image" src="https://github.com/user-attachments/assets/0285239e-02f6-4195-924d-0392e59a189b" />

### Videre feilsøking og løsning 

**Symptom:** DNS-oppslag viste timeout og «Server: Unknown».

**Hypotese:** SERVER01 manglet Reverse Lookup Zone eller PTR-record.

**Test:** Jeg brukte nslookup på CLIENT01 og undersøkte DNS Manager på SERVER01.

**Funn:** Reverse Lookup Zones var tom.

**Løsning:** Jeg opprettet en Reverse Lookup Zone og en PTR-record for 192.168.1.104 med vertsnavnet server01.fjordtek.test.

**Retest:** Jeg testet både forward og reverse DNS-oppslag på CLIENT01. Begge testene fungerte uten timeout.

**Konklusjon:** DNS-feilen ble løst i begge testene. Jeg har gjennomført systematisk feilsøking fra symptom til løsning og retest.

## Stoppregel – sjekkpunkt 5

Jeg har gjennomført og dokumentert følgende:

En relevant logghendelse med hendelses-ID 4624 på CLIENT01.

En sikkerhetskontroll av privilegerte grupper, Windows Firewall og passord-/kontolåsepolicy.

Systematisk feilsøking av en simulert DNS-feil på CLIENT01.

Feilsøkingen ble dokumentert med symptom, hypotese, test, funn, løsning og ny test. Den nye testen bekreftet at navneoppslaget fungerte med riktig DNS-server, selv om en innledende timeout fortsatt ble vist. Nettverksinnstillingene ble ikke endret.

## Se skjermbildet nedenfor.

<img width="1035" height="884" alt="image" src="https://github.com/user-attachments/assets/2760b788-aab3-4d8f-905d-2b1ee0933b5a" />


## Videre utforskning – sjekkpunkt 5

Get-WinEvent – filtrering av hendelser

Jeg brukte PowerShell på SERVER01 for å filtrere sikkerhetsloggen med kommandoen Get-WinEvent. Jeg filtrerte på hendelses-ID 4624, som viser vellykkede pålogginger.

Resultatet viste tidspunkt, hendelses-ID, kontonavn og påloggingstype. Jeg fant blant annet en nettverkspålogging (Logon Type 3) med Kerberos-autentisering.

Dette viser hvordan PowerShell kan brukes til å undersøke sikkerhetshendelser uten å åpne Event Viewer.

 PowerShell-rapport over brukere

Jeg brukte følgende kommando på SERVER01:

Get-ADUser -Filter * | Select-Object Name, SamAccountName, Enabled

Resultatet viste 10 brukerkontoer i Active Directory. Åtte kontoer var aktivert, mens Guest og krbtgt var deaktivert.

Rapporten gir en enkel oversikt over brukerkontoer, brukernavn og kontostatus. Dette er nyttig for administrasjon og sikkerhetskontroll.

 Kontrollert DNS-feil og teknisk fasit

Jeg simulerte en DNS-feil på CLIENT01 uten å endre nettverksinnstillingene.

Symptom: DNS-oppslaget mislyktes.

Hypotese: Feil DNS-server ble brukt.

Test: Jeg utførte et DNS-oppslag mot 192.0.2.1.

Funn: DNS-serveren svarte ikke, og forespørselen fikk timeout.

Løsning: Jeg brukte riktig DNS-server, 192.168.1.104.

Ny test: DNS-oppslaget returnerte IP-adressene 192.168.1.104 og 172.22.50.1. Det kom først en timeout-melding, men navneoppslaget ga deretter riktig resultat.

Den tekniske fasiten til medeleven er å kontrollere hvilken DNS-server som brukes, benytte riktig DNS-server og gjennomføre et nytt DNS-oppslag.

Konklusjon

Gjennom disse oppgavene har jeg fått erfaring med filtrering av sikkerhetslogger, rapportering av brukerkontoer og systematisk feilsøking. Jeg har også dokumentert hvordan en kontrollert DNS-feil kan undersøkes og testes på nytt uten å endre systemets nettverksinnstillinger.

## Se skjermbildet nedenfor.

<img width="2549" height="1377" alt="image" src="https://github.com/user-attachments/assets/5fd87ba7-d21b-4bc2-8139-c843a454bc57" />

<img width="2540" height="1401" alt="image" src="https://github.com/user-attachments/assets/2cdd5894-4b7e-4ef0-ad3b-a7bef46e108b" />

<img width="1047" height="866" alt="image" src="https://github.com/user-attachments/assets/9824395c-555d-4d27-a432-2c79bef4254d" />



## Sjekkpunkt 6 – kontrollert restart og helsesjekk

## Steg 1 – dokumenter status før restart

Jeg kontrollerte DNS, domenepålogging, filressurs og GPO på CLIENT01 før omstart av SERVER01.

DNS:

Jeg brukte nslookup server01.fjordtek.test. Det kom en DNS-timeout i starten, men oppslaget returnerte de riktige IP-adressene 192.168.1.104 og 172.22.50.1.

Domenepålogging:

Jeg brukte whoami og nltest /dsgetdc:fjordtek.test. Resultatet viste at jeg var logget inn som fjordtek\adm02, og at CLIENT01 fant domenekontrolleren SERVER01.

Filressurs:

Jeg åpnet \\SERVER01\Felles fra CLIENT01. Jeg fikk tilgang til den delte mappen og kunne se mappen Test-Support01.

GPO:

Jeg brukte gpresult /r /scope computer for å kontrollere Group Policy. Resultatet viste at GPO-CLIENT01-Sikkerhet og Default Domain Policy var brukt på CLIENT01.

Resultat:

Alle fire kontrollene er gjennomført før omstart. DNS-oppslaget fungerte til tross for en timeout i starten. Jeg har dokumentert resultatene med skjermbilder, slik at jeg kan sammenligne status før og etter omstart av SERVER01.

## Se skjermbildet nedenfor.

<img width="1031" height="896" alt="image" src="https://github.com/user-attachments/assets/44e4aa12-d020-4aa7-9183-c2511711ead7" />

<img width="1031" height="880" alt="image" src="https://github.com/user-attachments/assets/1beed88e-c14a-4e66-9271-de7c40743813" />

<img width="1057" height="878" alt="image" src="https://github.com/user-attachments/assets/4c84672e-f9e1-4e4e-b73f-6f1a9072dd9a" />


## Steg 2 – restart SERVER01

Jeg kontrollerte først servernavnet med kommandoen hostname. Resultatet viste SERVER01.

Deretter brukte jeg kommandoen Restart-Computer i PowerShell for å starte serveren kontrollert på nytt.

Jeg ventet til serveren hadde startet opp igjen og logget inn som Administrator.

Server Manager åpnet seg etter omstart. Jeg installerte ikke noe på nytt og endret ingen konfigurasjoner.

Resultat: SERVER01 startet opp igjen, og jeg kunne logge inn. Serveren er klar for videre helsesjekk.

## Se skjermbildet nedenfor.

<img width="1080" height="1440" alt="image" src="https://github.com/user-attachments/assets/64e3461b-a44b-4829-9ff8-0f42fffeb722" />

<img width="2550" height="1376" alt="image" src="https://github.com/user-attachments/assets/39fb43f0-3952-4429-86df-341651bd74b0" />


## Steg 3 – helsesjekk etter restart


Etter at SERVER01 startet på nytt, kontrollerte jeg at serveren og klienten fortsatt fungerte.

IP-adresse: SERVER01 hadde fortsatt IP-adressene 192.168.1.104 og 172.22.50.1.

DNS-tjenesten: Jeg brukte Get-Service DNS. Status var Running.

Active Directory: Jeg brukte Get-Service NTDS. Status var Running.

DNS-oppslag: Jeg brukte nslookup server01.fjordtek.test på CLIENT01. Jeg fikk riktig IP-adresse, 192.168.1.104, selv om det først kom en timeout.

Domenepålogging: Jeg kunne logge inn på CLIENT01 med domenebrukeren adm02.

Filressurs: Jeg åpnet \\SERVER01\Felles og kunne fortsatt se mappen Test-Support01.

GPO: Jeg kjørte gpupdate /force og gpresult /r /scope computer. Både GPO-CLIENT01-Sikkerhet og Default Domain Policy var brukt på CLIENT01. Gruppepolicyen ble oppdatert klokken 15:01:48 etter omstart.

Resultatene viser at de viktigste funksjonene fortsatt fungerer etter omstart. DNS-oppslaget viste en timeout, men returnerte riktig IP-adresse. Jeg trengte ikke å bygge opp eller konfigurere miljøet på nytt.

## Se skjermbildet nedenfor.

<img width="2557" height="1395" alt="image" src="https://github.com/user-attachments/assets/1fd8db09-f1b2-433a-a7c3-e6ce840b3b9d" />

<img width="1040" height="899" alt="image" src="https://github.com/user-attachments/assets/6f0304c1-c483-4d1b-be03-e89ed62748e1" />

<img width="1026" height="849" alt="image" src="https://github.com/user-attachments/assets/0b90b519-15c9-4dbb-b125-00d79f64ce01" />

<img width="1029" height="894" alt="image" src="https://github.com/user-attachments/assets/38e420d8-ecd0-48c7-9d7f-f66eeb50f6fd" />

<img width="1047" height="875" alt="image" src="https://github.com/user-attachments/assets/6920d745-30f1-4962-b134-8bfe74697f25" />

## Stoppregel – sjekkpunkt 6

Etter omstart av SERVER01 kontrollerte jeg at grunnmiljøet fortsatt fungerte. DNS, Active Directory, domenepålogging, filressurs og gruppepolicy fungerte etter omstart.

DNS-oppslaget viste en timeout, men returnerte riktig IP-adresse. Dette skjedde også før omstart.

Jeg trengte ikke å bygge opp domenet, gruppene eller policyene på nytt.

Stoppregelen er derfor oppfylt.

## Videre utforskning – sjekkpunkt 6

PowerShell-sjekkliste og oppstartstype

Jeg laget en enkel sjekkliste i PowerShell for å sjekke viktige tjenester på SERVER01.

Først brukte jeg denne kommandoen for å sjekke status:

Get-Service DNS, NTDS, Netlogon, KDC, LanmanServer | Select-Object Name, DisplayName, Status

Deretter brukte jeg denne kommandoen for å sjekke oppstartstype:

Get-Service DNS, NTDS, Netlogon, KDC, LanmanServer | Select-Object Name, Status, StartType

Alle fem tjenestene hadde status Running og oppstartstype Automatic.

DNS: Hjelper klientene med å finne serveren.

NTDS: Gjør at Active Directory og domenet fungerer.

Netlogon: Hjelper brukerne med å logge inn på domenet.

KDC: Kontrollerer identiteten til brukerne med Kerberos.

LanmanServer: Gir tilgang til delte mapper.

Disse tjenestene bør starte automatisk slik at systemet fungerer etter en omstart. Da slipper administratoren å starte tjenestene manuelt.

Jeg trengte ikke å endre noe fordi alle tjenestene allerede kjørte og var satt til Automatic.

## Se skjermbildet nedenfor.

<img width="2552" height="1396" alt="image" src="https://github.com/user-attachments/assets/4d08e75a-d113-4583-9607-1e39d5cf8711" />

## Backup før større endringer

Før jeg gjør større endringer i et produksjonsmiljø, ville jeg tatt backup av:

Active Directory, inkludert brukere og grupper.

DNS-innstillinger.

Gruppepolicyer (GPO).

Delte mapper, filer og tilgangsrettigheter.

System State på serveren.

Virtuelle maskiner i Hyper-V.

Jeg ville også sjekket at backupen fungerer og at dataene kan gjenopprettes.

Backup er viktig fordi jeg kan gjenopprette systemet hvis noe går galt under en endring. Dette kan redusere nedetid og hindre tap av data.


## Sjekkpunkt 7 – sluttkontroll 

## Oppdatert arkitekturdiagram

Jeg har oppdatert arkitekturdiagrammet slik at det viser miljøet jeg har bygget. Diagrammet viser SERVER01, CLIENT01, nettverket, IP-adressene, domenet og de viktigste tjenestene.

## Se skjermbildet nedenfor.

<img width="582" height="1072" alt="image" src="https://github.com/user-attachments/assets/4525509a-e7c2-4c28-86ee-a5bfe67539cd" />

### Sluttkontroll av grunnprosjektet

Jeg har gjennomført en sluttkontroll av servermiljøet.

- SERVER01 har faste IP-adresser.
- Active Directory og DNS fungerer.
- CLIENT01 er medlem av domenet fjordtek.test.
- OU-er, brukere og sikkerhetsgrupper er organisert.
- Filtilgang styres gjennom AGDLP-prinsippet.
- Positiv og negativ tilgangstest er gjennomført.
- Group Policy er verifisert på CLIENT01.
- Sikkerhetskontroll og loggkontroll er gjennomført.
- DNS-feilen er feilsøkt og løst.
- Forward og reverse DNS-oppslag er testet uten timeout.
- Grunnmiljøet fungerer etter kontrollert restart.

### Konklusjon

Jeg har bygget, konfigurert, testet og dokumentert et fungerende Windows Server-miljø.

Gjennom prosjektet har jeg lært å administrere Active Directory, DNS, nettverk, sikkerhetsgrupper, filtilgang og Group Policy. Jeg har også lært å feilsøke problemer systematisk og kontrollere resultatene etter endringer.

Jeg har oppdatert arkitekturdiagrammet og satt av plass til webserver og database. Disse tjenestene er ikke installert ennå.

Grunnprosjektet er klart for videre arbeid i prøveeksamen.






















































