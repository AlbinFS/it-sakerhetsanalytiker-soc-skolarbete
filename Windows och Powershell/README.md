# Windows och PowerShell

Kurs: Windows och PowerShell (ITS25), våren 2025

Rapport: [Skriftlig rapport.pdf](PowerShell_Final/Documentation/Skriftlig%20rapport.pdf)

Skript: [PowerShell_Final/Scripts](PowerShell_Final/Scripts) · Körinstruktioner: [README.txt](PowerShell_Final/README.txt)

## Om uppgiften

Scenariot: som junior IT-administratör på ett litet företag skulle jag sätta upp en grundläggande IT-labbmiljö. Det innebar en organiserad filstruktur, en virtuell maskin för tester och PowerShell-skript som automatiserar vanliga uppgifter.

| Del | Krav |
|---|---|
| **1** | Skapa en filstruktur under `C:\ITLab` med behörigheter, välkomstfiler och en logg (`setup-log.txt`). |
| **2** | Ett skript som samlar systeminformation, varnar om kritiska tjänster är stoppade och skriver en rapport. |
| **3** | Skapa `TestLab-VM` i Hyper-V (Generation 2, 2 GB minne, 25 GB dynamisk disk, Default Switch), installera ett OS och hämta status och minnesanvändning med PowerShell. |
| **4** | Ett skript som skapar tio användarfiler, läser dem och skriver en sammanfattning. |
| **5** | En rapport på 2–3 sidor: processdokumentation, teknisk förklaring och lärandereflektion. |

## Skripten

| Skript | Vad det gör |
|---|---|
| `Part1-Setup.ps1` | Skapar mappstrukturen i en loop och loggar varje steg. Sätter behörigheter på `Scripts` via ACL (med arv avstängt) och lägger en välkomstfil i varje mapp. |
| `Part2-SystemInfo.ps1` | Samlar användare, datornamn, Windows-version, diskar med ledigt utrymme i GB och körande tjänster. Varnar om någon av de kritiska tjänsterna `Spooler`, `Dhcp` eller `Dnscache` inte körs och sparar en rapport (`system-report.txt`). |
| `Part3-VMSetup.ps1` | Skapar `TestLab-VM` (Generation 2) på Default Switch med disk och DVD-enhet, monterar en Ubuntu Desktop-ISO, sätter boot-ordningen och Secure Boot-mallen. Allt ligger i `try/catch` med en egen `Write-Log`-funktion. |
| `Part4-FileProcessor.ps1` | Skapar tio användarfiler och går sedan igenom dem. Räknar filerna och skriver en sammanfattning (`user-summary.txt`). |

På VM:en skapades en textfil som test, dokumenterat i `vm-commands.txt`. Körningarnas loggar och resultat ligger i [`Documentation`](PowerShell_Final/Documentation), [`VMLogs`](PowerShell_Final/VMLogs) och [`UserData`](PowerShell_Final/UserData).

**Krav för att köra:**
- PowerShell som administratör.
- Hyper-V aktiverat (för del 3).
- En Ubuntu-ISO. Ändra `$isoPath` i `Part3-VMSetup.ps1` till var din ISO ligger.

## Viktigaste lärdomar

- **VM:en var svårast.** En Generation 2-VM bootar inte från ISO utan rätt boot-ordning (`Set-VMFirmware`) och Secure Boot-mallen `MicrosoftUEFICertificateAuthority`. `try/catch` och loggning gjorde felsökningen möjlig.
- **ACL kräver att arvet stängs av** (`SetAccessRuleProtection`), annars slår inte de nya behörigheterna igenom.
- **Återanvändbara skript:** tydliga variabler, loopar i stället för upprepning och dynamisk data från cmdlets i stället för hårdkodade värden.

## Verktyg och tekniker

PowerShell · Hyper-V (New-VM, New-VHD, Set-VMFirmware) · ACL · here-strings · try/catch · Get-ComputerInfo / Get-PSDrive / Get-Service · Where-Object / Select-Object
