# Webbsäkerhet

Kurs: Webbsäkerhet (ITS25), våren 2026

Rapporter: [Webbsäkerhet Rapporter workshops 1-4 Albin Sulejmani.pdf](Webbs%C3%A4kerhet%20Rapporter%20workshops%201-4%20Albin%20Sulejmani.pdf)

Riskbedömning: [Riskbedömning OWASP Risk Rating Methodology.pdf](Riskbed%C3%B6mning%20OWASP%20Risk%20Rating%20Methodology.pdf)

Extra: [Dokumentation kod och screenshots.pdf](Dokumentation%20kod%20och%20screenshots.pdf) · Om filerna: [README.txt](README.txt)

## Om uppgiften

Under kursen genomförde jag fyra praktiska workshoppar. I varje workshop attackerade jag en sårbar webbapplikation (Node.js) och säkrade sedan koden. Inlämningen samlar arbetet i en rapport per workshop: attack, payload, sårbarhet, OWASP-kategori, försvar, verifiering och riskbedömning. Riskbedömningen görs med OWASP Risk Rating Methodology. Rapporten avslutas med en sammanfattning för en icke-teknisk uppdragsgivare, där sårbarheterna rangordnas och åtgärderna prioriteras.

För VG krävdes en djupare analys, till exempel flerlagrat försvar (defense in depth) och begränsningar i de egna åtgärderna.

## Workshopparna

| Workshop | Attacker | Försvar |
|---|---|---|
| **1 – SQL-injektion** | UNION SELECT mot `sqlite_master` för att lista tabeller och struktur, dump av användare med lösenordshashar och `OR 1=1` i en DELETE som raderade alla produkter. | Prepared statements, inputvalidering, least privilege mot databasen och rate-limiting på DELETE. |
| **2 – XSS** | Stored XSS via namnfältet vid registrering, som körs i superadmins panel. Privilege escalation till superadmin genom att ändra `userRole` via REST-API:t. | Output encoding, inputvalidering, Content Security Policy och blockering av känsliga fält (403). |
| **3 – Path traversal** | Directory listing via `/api/photolist?folder=` och läsning av godtyckliga filer via `/api/photo?file=`, även URL-kodat (`%2e%2e`). | Normalisering av sökvägar med kontroll mot rotkatalogen och allowlist för mappar och filtyper. |
| **4 – MITM / monkey-patching** | Ersatte `fetch()` i webbläsaren för att godkänna valfri rabattkod och sätta valfritt pris på alla produkter. | Affärslogik och prisvalidering måste ligga i backend. Klienten går aldrig att lita på. |

## Riskbedömning

Varje sårbarhet bedömdes med **OWASP Risk Rating Methodology** (threat agent, sårbarhetsfaktorer samt teknisk påverkan, som ger likelihood × impact):

| Sårbarhet | Risk |
|---|---|
| SQL-injektion | Kritisk |
| XSS och privilege escalation | Kritisk |
| Monkey-patching | Kritisk, eftersom backend inte validerar priser |
| Path traversal | Hög |

## Viktigaste lärdomar

- **Användarinput ska aldrig tolkas som kod eller sökväg.** Prepared statements, output encoding och normalisering av sökvägar stänger hela kategorier av attacker.
- **Allowlist slår blocklist.** Det gäller både tillåtna filtyper, mappar och fält som får ändras via API:t.
- **Frontend är inte en säkerhetsgräns.** Allt som avgör pris, roll eller behörighet måste kontrolleras på servern.
- **Flerlagrat försvar:** validering, least privilege, rate-limiting, loggning och övervakning tillsammans.

## Verktyg och tekniker

OWASP Top 10 (2025) · OWASP Risk Rating Methodology · Node.js / Express / SQLite · webbläsarens DevTools · Thunder Client · CSP · prepared statements · express-rate-limit
