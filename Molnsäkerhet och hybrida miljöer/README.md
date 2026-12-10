# Molnsäkerhet och hybrida miljöer

Kurs: Molnsäkerhet och hybrida miljöer (ITS25) · Grupparbete (Grupp 2) med personlig fördjupning

Rapporten på GitHub: [Northstar care group 2 -- Albin Sulejmani.md](Northstar%20care%20group%202%20--%20Albin%20Sulejmani.md)

Som PDF: [Molnsäkerhet och hybrida miljöer (Northstar Care Group) Albin Sulejmani.pdf](Molns%C3%A4kerhet%20och%20hybrida%20milj%C3%B6er%20%28Northstar%20Care%20Group%29%20Albin%20Sulejmani.pdf)

## Om uppgiften

Caset handlar om Northstar Care, som flyttar sina IT-system till Azure. Fokus ligger på en intern webbportal för kundärenden, dokument och interna rutiner, med en AI-assistent som svarar på frågor utifrån interna dokument. Efter migreringen fanns misstankar om felkonfigurationer och bristande skydd.

Vi arbetade som utvecklings- och säkerhetsteam. Uppgiften var att:
- ta applikationen från repository till drift i Azure
- använda säkerhetskontroller och Defender for Cloud för att hitta, analysera och åtgärda säkerhetsproblem

**Applikationen:** en fullstack-portal med React/Vite som frontend, Node.js/Express som backend och SQLite som databas. Den körs som en process i Azure App Service (Linux).

## Vad vi byggde

| Område | Innehåll |
|---|---|
| **Azure-resurser** | Resursgrupp, App Service (Basic B1, Linux), lagringskonto med blob-container för dokument och en Service Connection från Azure DevOps. |
| **CI/CD-pipeline** | `azure-pipelines.yml` i Azure DevOps med `npm ci`, SAST (Semgrep), secrets scanning (Gitleaks), en hälsokontroll mot `/health`, API-säkerhet och DAST light, tester (Vitest) och en rapport (`ci-report`). |
| **Secrets** | Miljövariabler i App Service i stället för hemligheter i koden. Managed identity för webbappen. |
| **Defender for Cloud** | Rekommendationer för webbappen (managed identity, diagnostikloggar) och lagringskontot (shared key, Private Link, nätverksregler). |
| **Åtgärder** | Uppdaterade beroenden efter npm audit, managed identity, diagnostikloggar, livscykelregel som raderar dokument efter 365 dagar och geo-redundant lagring (GRS). |

## Säkerhetsfynd

- **Ingen rate-limiting** vid inloggning eller tokenverifiering, vilket öppnar för brute force.
- **Ingen inputvalidering** i AI-assistentens endpoint: en payload på 1 000 000 tecken gav HTTP 500. Ett belastningstest med k6 gav kraftigt ökad latens.
- **Trust boundary violation:** en användare kunde skapa ärenden åt en annan användare.
- **Hårdkodad JWT-hemlighet som reservvärde** i koden. Det är kvar som det mest kritiska öppna problemet.
- **Lagringskontot** var publikt exponerat och använde shared key-åtkomst.

## Personlig fördjupning

Min del fördjupar två risker:
- **Den hårdkodade JWT-hemligheten.** Den visar skillnaden mellan *fail-open* och *fail-safe*: en känd hemlighet gör att vem som helst kan förfalska en admin-token.
- **Denial of Wallet.** I molnet kan saknad inputvalidering och rate-limiting, tillsammans med automatisk skalning, ge stora kostnader utan att tjänsten går ner.

## Viktigaste lärdomar

- **Identitet och behörigheter var det svåraste.** Två olika domäner gav gruppmedlemmarna olika roller och stoppade viktiga moment. En RBAC-matris från början hade sparat mycket tid.
- **DevSecOps är ett tankesätt.** Säkerhetsgaten ska sitta i pipelinen och köras vid varje ändring, inte manuellt i efterhand.
- **Rätt resursnivå är en tillgänglighetsfråga.** Free-planens kvoter tog ner appen tills vi bytte till Basic B1.

## Verktyg och tekniker

Azure App Service · Azure Blob Storage · Azure DevOps (Repos, Pipelines) · Microsoft Defender for Cloud · Managed Identity · Semgrep · Gitleaks · npm audit · Vitest · k6 · Node.js / Express / React
