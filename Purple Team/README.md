# Purple Team

Kurs: Purple Team (ITS25), hösten 2026 · Betyg: IG / G / VG
Portfölj: [Purple Team inlämning Albin Sulejmani.pdf](Purple%20Team%20inl%C3%A4mning%20Albin%20Sulejmani.pdf)
Körloggar från Atomic Red Team: [root-korlogg_2026-11-30.csv](root-korlogg_2026-11-30.csv) · [webapp-korlogg_2026-11-30.csv](webapp-korlogg_2026-11-30.csv)

## Om uppgiften

I förra kursen (Detection & Response) byggde vi ett SOC. I den här kursen var uppgiften att ta reda på om ett sådant försvar håller, genom ett säkerhetstest av en egen server från uppdrag till rapport.

Testet utgår från att angriparen redan är inne på maskinen. Fokus ligger på vad som händer sedan:
- hur angriparen håller sig kvar
- hur hen skaffar högre behörighet
- hur hen letar efter värden och sopar igen spåren
- om försvaret ser det

**Miljö:** en egen testmaskin (Ubuntu Server 24.04 i Hyper-V) med Atomic Red Team, kopplad till gruppens gemensamma Wazuh-server. Allt kördes bara mot den egna maskinen. Före varje test som ändrade systemet togs en checkpoint, och efter varje test kördes städning.

Varje testfall klassades efter vad försvaret uppfattade:

| Utfall | Betydelse |
|---|---|
| **Blockerat** | Tekniken stoppades. |
| **Larmat** | Tekniken lyckades, men ett larm gick. |
| **Loggat** | Spåren finns i en logg, men inget larmade. |
| **Osynligt** | Inga spår alls. |

## Portföljens delar

| Del | Innehåll |
|---|---|
| **A – Testplan** | Scenario: en angripare har kommit in som tjänstekontot `webapp` via en sårbar webbapplikation och vill bli root, skaffa flera vägar tillbaka och dölja sina spår. Testlistan har 12 tekniker i angriparens ordning, och 8 av dem är egna (ingen annan i gruppen testade dem). Delen innehåller också avgränsning, spelregler och ändringar i planen. |
| **B – Baslinje och härdning** | CIS Ubuntu 24.04-skanning i Wazuh (SCA): 50 % i baslinjen. Tre riskprioriterade kontroller valdes, kopplade till testfallen: `cron.allow` (blockerar T1053.003), `/tmp` med `noexec` (blockerar T1574.006) och auditd `perm_mod` med en egen regel (gör T1222.002 synlig). Delen motiverar också vilka kontroller som medvetet lämnades. |
| **C – Loggbok** | En post per teknik. Varje post har förutsägelse före körning, kommando och tid i UTC, utfall med bevis, åtgärd och omtest. |
| **D – Purple-utbyten** | Utbyten i grupp där jag var lila (protokollförare), röd (angripare) och blå (försvarare av min egen regel), med egna reflektioner efter varje omgång. |
| **E – Angriparens tänkande och etik** | Angriparens väg före och efter root, analys av tre egna tekniker och ett verkligt etiskt gränsfall från labbet. |
| **F – Rapport till ledningen** | Är vi utsatta, hur illa är det och vad föreslår jag, som en prioriterad försvarsstrategi med uppskattad insats. |

## Testade tekniker (MITRE ATT&CK)

| # | Teknik | Taktik | Utfall |
|---|---|---|---|
| 1 | T1082 System Information Discovery | Discovery | Loggat |
| 2 | T1069.001 Local Groups | Discovery | Loggat |
| 3 | T1552.003 Shell History | Credential Access | Loggat |
| 4 | T1574.006 Dynamic Linker Hijacking | Privilege Escalation / Stealth | Loggat → **Larmat** (egen regel 100302) + **Blockerat** (`noexec`) |
| 5 | T1136.001 Local Account | Persistence | **Larmat** (5902) |
| 6 | T1053.003 Cron | Persistence | **Larmat** (2833) + **Blockerat** för `webapp` (`cron.allow`) |
| 7 | T1053.006 Systemd Timers | Persistence | Loggat |
| 8 | T1037.004 RC Scripts | Persistence | Loggat |
| 9 | T1222.002 File Permissions Modification | Defense Impairment | Loggat → **Larmat** (egen regel 100303) |
| 10 | T1686 Disable System Firewall | Defense Impairment | Loggat |
| 11 | T1070.003 Clear Command History | Stealth | Osynligt → Loggat → **Larmat** (regel 100300) |
| 12 | T1070.006 Timestomp | Stealth | **Larmat** (egen regel 100301) |

## Egna Wazuh-regler

| Regel | Teknik | Vad den gör |
|---|---|---|
| 100300 | T1070.003 | Larmar när `.bash_history` raderas med `rm` (bygger på auditd). |
| 100301 | T1070.006 | Larmar på `touch` med tidsflaggor. Purple-utbytet visade en svaghet: ihopskrivna flaggor som `-acmr` missas. |
| 100302 | T1574.006 | Larmar när `/etc/ld.so.preload` ändras (FIM i realtid + regel 550). Robust, eftersom den larmar oavsett vilket verktyg som skriver filen. |
| 100303 | T1222.002 | Larmar på `chmod`, `chown` och `chattr` (bygger på auditd). Bred täckning, men ger ett känt falsklarm från systemet självt. |

Alla regler testades i Wazuhs Ruleset Test innan de laddades in, och de verifierades med omtest.

## Viktigaste lärdomar

- **Avstängt försvar syntes inte.** Root kunde stänga av brandväggen, släcka loggningen och rensa alla iptables-regler helt utan larm (T1686). Dessutom döljs namnen: `ufw` syns som `python3` och `iptables` som `xtables-nft-multi`.
- **Skyddet mot persistens var ojämnt.** Nya konton och cron larmade direkt, men timers i systemd och `/etc/rc.local` var helt tysta. Filövervakningen (FIM) var inte aktiv i realtid på `/etc`.
- **Bevaka beteende, inte verktygsnamn.** Regler som hänger på ett programnamn missas lätt med ett annat verktyg eller ett eget program. Regler som bevakar själva händelsen, till exempel att en fil ändras eller ett systemanrop görs, är robusta (Pyramid of Pain).
- **Två lager ger mest.** För T1574.006 blev resultatet både upptäckt (regel 100302) och förhindrat (`noexec` på `/tmp`).
- **Etik i praktiken.** Ett registreringslösenord för gruppens Wazuh-server hamnade i klartext i loggar på min egen maskin. Rätt hantering var att rapportera det öppet, byta lösenordet och rensa spåren.

## Verktyg och tekniker

Atomic Red Team (Invoke-AtomicTest) · Wazuh (SCA/CIS, FIM, egna regler, Ruleset Test) · auditd · MITRE ATT&CK · Ubuntu Server 24.04 · Hyper-V · UFW/iptables · CIS Benchmark
