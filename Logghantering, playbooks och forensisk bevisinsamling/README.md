# Logghantering, playbooks och forensisk bevisinsamling

Kurs: Logghantering, playbooks och forensisk bevisinsamling (ITS25), våren 2026

Rapport: [incidentrapport-klar.pdf](incidentrapport-klar.pdf)

Om attackskriptet och den fiktiva organisationen: [README.txt](README.txt)

## Om uppgiften

Uppgiften var att genomföra en simulerad säkerhetsincident i en egen Wazuh-labbmiljö, utreda den som SOC-analytiker och dokumentera arbetet. Jag var både angripare och försvarare, men rapporten skrivs ur försvararens perspektiv.

Dokumentationen följer två ramverk:
- **SANS Incident Handler's Handbook** för den interna utredningen.
- **Cybersäkerhetslagen (NIS2)** för rapporteringen till myndigheter.

**Mitt scenario:** den fiktiva vårdgivaren *SveaMed e-Hälsa AB* (sektor hälso- och sjukvård). Den har en patientportal byggd på OWASP Juice Shop bakom en Nginx reverse proxy och en Debian-server med SSH. Allt körs i Docker och övervakas av Wazuh.

## Rapportens delar

| Del | Innehåll |
|---|---|
| **A – Intern incidentrapport (SANS)** | Alla sex faserna: förberedelse, identifikation, inneslutning, utrotning, återställning och lärdomar. Innehåller kronologi, hypoteser med Wazuh-queries, bevismaterial med SHA-256-hashar och en rotorsaksanalys. |
| **B – Rapporter enligt cybersäkerhetslagen** | Upplysning (24 h), incidentanmälan (72 h) och slutrapport (en månad) till MCF, med parallell GDPR-anmälan till IMY. |
| **C – Playbook** | Playbook för intern lateral movement (SSH/RDP brute force): triage, inneslutning, utredning, eskalering, bevarande av bevis och vanliga fallgropar. |
| **Bilagor** | Loggutdrag med hashar, sex Wazuh-queries med kommentarer, skärmdumpar och källhänvisningar. |

## Angreppskedjan

1. **Rekognosering:** skriptade anrop med curl mot API:t och FTP-katalogen.
2. **SQL-injektion i sökfunktionen** (GET). Wazuh larmade med en Level 7-regel (31103).
3. **Login bypass** med SQL-injektion i en POST-body mot `/rest/user/login`. Inget larm.
4. **Dataläckage** via `/rest/user/authentication-details`. Inget larm.
5. **Lateral movement:** brute force mot den interna SSH-servern från webbcontainern. Wazuh larmade med Level 10 (5712).

## Utredningen

Larmet som syntes först var SSH-attacken. Jag arbetade med hypoteser:

| Hypotes | Query | Resultat |
|---|---|---|
| Externt angrepp mot SSH | `rule.id:5712 OR rule.id:5710` | Källan var en intern IP. Hypotesen föll, och det pekade på lateral movement. |
| Webbappen är komprometterad | `agent.name:nginx-proxy AND rule.level:>=5` | SQLi-larmet hittades före SSH-attacken. Den lyckade inloggningen syntes bara i rå-loggen. |
| Data har läckt via API:t | `agent.name:nginx-proxy AND url:"/rest/user/authentication-details"` | 0 träffar i larmen. Dataläckaget bekräftades manuellt i `access.log`. |

## Viktigaste lärdomar

- **Rotorsaken var en kedja med flera länkar:**
  - Inloggningen saknade prepared statements.
  - Det fanns ingen SAST i CI/CD.
  - Nginx loggade inte POST-bodies, så payloaden nådde aldrig Wazuh.
  - Level 7-larmet riskerade att drunkna i bakgrundsbrus.
  - Webb och SSH låg på samma nätverk.
- **En query utan träff är också ett resultat.** Den visade exakt var Wazuh var blind och tvingade fram manuell logganalys.
- **Förbättringsförslagen är prioriterade med kostnad och nytta:**
  - WAF (ModSecurity) med loggar till Wazuh.
  - Nätverkssegmentering.
  - Egna Wazuh-regler för upprepade HTTP 500-svar och känsliga API-endpoints.
- **Parallella regelverk:** en incident med personuppgifter kräver både rapportering till MCF och en anmälan till IMY inom 72 timmar enligt GDPR.

## Verktyg och tekniker

Wazuh (SIEM/HIDS) · Docker · Nginx · OWASP Juice Shop · SSH/auth.log · SHA-256 / chain of custody · MITRE ATT&CK · SANS IR · Cybersäkerhetslagen (NIS2) · GDPR
