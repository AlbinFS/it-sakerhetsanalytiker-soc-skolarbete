# Linux och Bash

Kurs: Linux och Bash (ITS25)

Dokumentation: [README (MD).md](LinuxBash/README%20%28MD%29.md) · [README (PDF).pdf](LinuxBash/README%20%28PDF%29.pdf)

Skript: [LinuxBash/Scripts](LinuxBash/Scripts) · Skärmdumpar: [LinuxBash/Skärmdumpar](LinuxBash/Sk%C3%A4rmdumpar)

## Om uppgiften

Scenariot: som junior systemadministratör på det lilla företaget "Kaos AB" skulle jag sätta upp en säker Linux-server, automatisera återkommande uppgifter med Bash-skript och se till att det finns fungerande backuper.

Uppgiften hade fem delar:

| Del | Krav |
|---|---|
| **1 – Installation och konfiguration** | Linux i Hyper-V, brandvägg (ufw/iptables), ingen root-inloggning via SSH och nyckelbaserad SSH-autentisering. |
| **2 – Användare och grupper** | Tre grupper (`developers`, `admins`, `users`), fem användare, sudo för `admins` och en delad mapp per grupp med korrekta rättigheter. |
| **3 – Bash-skript** | Ett backupskript, ett menybaserat skript för användarhantering och en systemrapport med logganalys (`grep`, `tail`, `awk`/`sed` och pipes). |
| **4 – Fjärranslutning och säkerhet** | Säker SSH-åtkomst från en annan dator och minst två säkerhetsåtgärder. |
| **5 – Dokumentation** | En README med översikt, installationsinstruktioner, skriptbeskrivningar med exempel, säkerhetskonfiguration och reflektion. |

## Vad jag gjorde

**Server och nätverk**
- Ubuntu Server i Hyper-V på min laptop, administrerad via SSH från min stationära dator.
- En extern switch gav 60–70 % paketförlust, så jag bytte till en intern switch med statiska IP-adresser. Trafiken skickas vidare med `netsh interface portproxy` på laptopen.
- Ett stabilitetstest med 600 pingar åt båda hållen bekräftade att anslutningen var stabil.

**Säkerhet**
- SSH flyttad från port 22 till en annan port, öppnad i både UFW och Windows brandvägg.
- Nyckelbaserad inloggning med en ed25519-nyckel. Lösenordsinloggning är avstängd (`PasswordAuthentication no`) och root får bara logga in med nyckel (`PermitRootLogin prohibit-password`).
- Ett host-alias i `~/.ssh/config`, så att anslutningen blir ett kort kommando.

**Användare och grupper**
- Grupperna `developers`, `admins` och `users` med fem användare.
- Sudo för `admins` via `visudo`.
- Delade mappar under `/srv` med ägare `root:<grupp>` och rättigheten `2770` (setgid, så att nya filer ärver gruppen).

**Skript**

| Skript | Funktion |
|---|---|
| `backup.sh` | Komprimerar en vald mapp med datum i filnamnet, raderar backuper äldre än 7 dagar och loggar varje körning. |
| `user_manager.sh` | Meny för att skapa, ta bort och lista användare och lägga till dem i grupper, med felhantering och tydliga meddelanden. |
| `system_report.sh` | De 10 senaste misslyckade inloggningarna, de 5 senast skapade användarna, sudo-användning de senaste 24 timmarna, SSH-anslutningar per IP och diskutrymme med varning över 80 %. Rapporten sparas med datum i filnamnet. |
| `system_report_colorcode.sh` | Extra: samma rapport med färgkodning (röd för varning, grön för OK). |
| `monitor_disk.sh` | Extra: övervakar diskutrymmet och varnar på två nivåer. |

Skripten är kontrollerade med ShellCheck. De kan schemalägga sig själva med argumentet `--setup-cron`, utan att skapa dubbletter:
- backup och systemrapport körs dagligen kl. 00:00
- diskövervakningen körs var tredje timme mellan 06:00 och 20:00

## Viktigaste lärdomar

- **Nätverket först.** Instabil uppkoppling via den externa switchen gjorde SSH oanvändbart. En intern switch med portproxy löste det.
- **Rättigheter och `$HOME`.** Skript som körs med `sudo` får `/root` som hemkatalog, vilket påverkade var backuperna hamnade.
- **Relativa sökvägar i `tar`** tar bort varningen "Removing leading '/'".
- **Numeriska jämförelser** (`-gt`/`-lt`) i stället för strängjämförelser när procentvärden kontrolleras.
- **Långa pipes byggs steg för steg** i terminalen, så att de går att felsöka.

## Verktyg och tekniker

Ubuntu Server · Hyper-V · Bash · OpenSSH · UFW · cron · grep / awk / sed / tail · journalctl · ShellCheck · PowerShell (portproxy, brandvägg)
