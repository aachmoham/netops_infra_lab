# Project Scope & Takenpakket

In dit project was ik medeverantwoordelijk voor het opzetten en operationeel houden van de IT-infrastructuur in het labo en de serverruimte.

## Kernverantwoordelijkheden

### 1. Fysieke Opbouw & Infrastructuur Management
- **Studentenpods & Serverruimte:** Fysiek monteren van routers, switches, verdeelstekkers (PDU's) en opslagplateaus in de racks.
- **Capaciteitsplanning & Rackstructuur:** Racks opgebouwd volgens een structuur geschikt voor 4 studenten per rack (inclusief hoofdlayer), met flexibiliteit om uit te breiden naar 6 studenten.
- **Hardware-onderhoud & Uitbreiding:** Server-PC's voorzien van extra SSD's (schroefloos/kliksysteem) en nieuwe moederbordbatterijen. Routers uitgebreid met extra Ethernet- en seriële poorten.
- **Kabelbeheer & Structurele Netheid:** Het herstructureren en netjes bundelen van bekabeling (met behulp van klittenband/velcro) om storingen te voorkomen en overzicht te behouden.
- **Opruim & Afvoer (Lifecycle):** Scheiden van werkend en defect materiaal; afvoeren van verouderde apparatuur.
- **Lesruimtes klaarmaken:** Installeren van labomateriaal in meerdere leslokalen.

### 2. Netwerkconfiguratie & Inter-VLAN / Serverroom Connectiviteit
- **Netwerksegmentatie & VLAN-inrichting:** Switches geconfigureerd met gescheiden VLAN's voor beheer, studentenpods en serverinfrastructuur, inclusief trunk-poorten (802.1Q) voor een stabiele datadoorvoer naar de hoofdlayer.
- **Routing & Serverroom Communicatie:** Routers en Layer 3-switches voorzien van de benodigde IP-adressering, subinterfaces (Router-on-a-Stick / SVI's) en statische/dynamische routering om directe en betrouwbare communicatie tussen de studentenracks en de serverruimte te garanderen.
- **Remote Beheer (SSH) & Basisbeveiliging:** Toestellen voorzien van hostnames, domeinnamen, RSA-sleutels en SSH-toegang zodat beheerders en automatisering-scripts veilig verbinding kunnen maken vanuit het managementnetwerk.

### 3. Netwerkinventarisatie & Automatisering
- **Automatische Inventarisatie:** Schrijven en debuggen van automatisering-scripts (Python / Batch) om de complete netwerkinfrastructuur uit te lezen.
- **Data-conversie:** Scripts geconfigureerd om opgehaalde gegevens automatisch te exporteren naar een centraal Excel-overzicht.
- **Physical Tracking:** Implementatie van QR-codes om hardware fysiek snel te scannen en te identificeren.

### 4. Firmware Lifecycle, Security & Target OS Management
- **SSH-Enablement & Security Upgrades:** Verouderde firmware op diverse routers en switches geüpgraded naar het veilige *Target OS* omdat deze toestellen nog geen versleuteld beheer via SSH ondersteunden. Hiermee is het netwerkbeheer gemoderniseerd en volledig beveiligd voor remote toegang en automatisering.
- **TFTP Server Setup & Uitrol:** Zelfstandig een dedicated TFTP-server opgezet en geconfigureerd om nieuwe OS-images snel, stabiel en schaalbaar over het netwerk uit te rollen naar zowel routers als switches.
- **Hardware Reset & Bootmanager Recovery:** HP-switches via de bootmanager hersteld naar fabrieksinstellingen wanneer inloggegevens ontbraken.
- **Labeling & Overdracht:** Post-its en labels op apparatuur aangebracht met de nieuwe OS-status en inloggegevens om het team direct te informeren.

### 5. Systeembeheer, Console-PC's & Testing
- **Alpine Linux Console-PC's:** Inrichten van Alpine Linux (64-bit) op console-PC's om via `picocom` en de seriële poort apparatuur te beheren.
- **Probleemoplossing Seriële Poort:** Seriële poortconflicten opgelost door de `getty`-dienst op `ttyS0` in `/etc/inittab` uit te schakelen.
- **Offline Package Deployment:** Zorgen voor offline installatie van benodigde `.apk`-bestanden via USB-stick op systemen zonder internet.
- **Connectiviteitstesten & Troubleshooting:** Uitvoeren van ping-testen, firewall-controles en netwerkdiagnostiek bij time-out problemen.
