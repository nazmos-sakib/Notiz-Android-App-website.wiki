aktuelle Infrastruktur besteht aus:
- Raspberry Pi 4B mit Debian 13 (ARM64)
- Docker Compose zur Verwaltung der Container
- PostgreSQL 17 als Datenbank
- PostGIS für geografische Datentypen und Abfragen
- Parse Server 9.10.0 als Backend deiner Android-App
- SSD zur dauerhaften Speicherung der Daten

Der Datenfluss sieht so aus:
```text
Android-App
     |
     v
Parse Server (Port 1337)
     |
     v
PostgreSQL (Port 5432)
     |
     v
SSD-Speicher
```