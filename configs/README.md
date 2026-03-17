# Netzwerk Grundkonfigurationen

## Topologie-Uebersicht

```
Client --> Aruba Access-Switch --> Distribution1/2 (VOSS Fabric Connect)
                                       |
                                  Core1 / Core2  (VOSS Fabric Connect)
                                       |
                                  VDX1 / VDX2  (VCS Cluster)
                                       |
                                     Server (NIC1/NIC2)
```

## Geraete und CLI-Sprachen

| Geraet        | Modell               | CLI-Sprache             | Datei                              |
|---------------|----------------------|-------------------------|------------------------------------|
| Access-Switch | Aruba 2930F 24G 4SFP | ArubaOS-Switch          | aruba/aruba-2930f-access.cfg       |
| Distribution1 | VOSS 5420F-24T-4XE   | VOSS (NOS)              | distribution/dist1-voss-5420f.cfg  |
| Distribution2 | VOSS 5420F-24T-4XE   | VOSS (NOS)              | distribution/dist2-voss-5420f.cfg  |
| Core1         | VOSS 5520-24X-BF     | VOSS (NOS)              | core/core1-voss-5520.cfg           |
| Core2         | VOSS 5520-24X-BF     | VOSS (NOS)              | core/core2-voss-5520.cfg           |
| VDX1          | Brocade VDX 6740-24  | Brocade NOS             | vdx/vdx1-6740.cfg                  |
| VDX2          | Brocade VDX 6740-24  | Brocade NOS             | vdx/vdx2-6740.cfg                  |

## VLANs

| VLAN | Name        | Subnetz          | Bereich              |
|------|-------------|------------------|----------------------|
| 10   | Client-Netz | 10.10.10.0/24    | Client-Seite         |
| 20   | Core-Netz   | 10.10.20.0/24    | Core/Distribution    |
| 30   | Server-Netz | 10.10.30.0/24    | VDX/Server-Seite     |
| 99   | Management  | 10.10.99.0/24    | Alle Switches        |

## Management-IPs

| Geraet        | IP-Adresse    |
|---------------|---------------|
| Access-Switch | 10.10.99.10   |
| Distribution1 | 10.10.99.21   |
| Distribution2 | 10.10.99.22   |
| Core1         | 10.10.99.31   |
| Core2         | 10.10.99.32   |
| VDX1          | 10.10.99.41   |
| VDX2          | 10.10.99.42   |
| Default GW    | 10.10.99.1    |

## Hardening-Massnahmen (alle Geraete)

- Telnet deaktiviert, nur SSH (Version 2)
- HTTP deaktiviert
- SNMP deaktiviert
- Login-Banner konfiguriert
- CLI-Timeout: 300 Sekunden
- Ungenutzte Ports deaktiviert
- BPDU-Guard auf Access-Ports
- Starke Passwortrichtlinien

## Fabric Connect (VOSS)

- Protokoll: IS-IS SPB (Shortest Path Bridging / IEEE 802.1aq)
- B-VLANs: 4051 (primaer), 4052 (sekundaer)
- IS-IS Area: 00.1234.5678
- Nick-names und System-IDs sind eindeutig pro Switch

| Switch        | Nick-name | System-ID (IS-IS) |
|---------------|-----------|-------------------|
| Distribution1 | 2.21.21   | 0014.0000.0021    |
| Distribution2 | 2.22.22   | 0014.0000.0022    |
| Core1         | 1.31.31   | 0014.0000.0031    |
| Core2         | 1.32.32   | 0014.0000.0032    |

## VCS Cluster (VDX)

- VCS-ID: 1
- VDX1 RBridge-ID: 1
- VDX2 RBridge-ID: 2
- ISL-Links: Ports 23/24 (physisch, entspricht Netzplan-Ports 47/48)

## Wichtige Hinweise

1. **Passwoerter**: In allen Configs sind Passwoerter als Platzhalter belassen.
   Beim ersten Login das Admin-Passwort interaktiv setzen.

2. **VDX VCS**: VCS-Konfiguration erfordert einen Neustart des Switches.
   Erst VCS konfigurieren, dann neu starten, dann restliche Config einspielen.

3. **VOSS Fabric Connect**: IS-IS System-IDs muessen der echten Chassis-MAC
   entsprechen oder eindeutig manuell gesetzt werden.

4. **NTP-Server**: 10.10.99.1 als Platzhalter - auf den echten NTP/Syslog-
   Server in der Umgebung anpassen.
