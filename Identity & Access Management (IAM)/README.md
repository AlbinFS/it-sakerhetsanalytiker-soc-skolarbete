# Identity & Access Management (IAM)

Kurs: Identity & Access Management (ITS25)

Rapport: [IAM Incidentrapport.pdf](IAM%20Incidentrapport.pdf)

## Om uppgiften

Scenariot utspelar sig på AcmeDataCorp, ett medelstort företag i finansbranschen som hanterar känsliga kunduppgifter, ekonomiska rapporter och kritiska IT-resurser. En intern revision har hittat sex allvarliga incidenter kopplade till företagets IAM och åtkomstkontroller. Uppgiften var att som säkerhetsanalytiker skriva en individuell incidentrapport till säkerhetschefen: analysera incidenterna, hitta orsakerna och föreslå förbättringar.

**Miljön i caset:**
- Roller och grupper i Active Directory: Finance, HR, IT-Admins, Managers och Interns.
- Åtkomstmodell med RBAC som grund, DACL för rättigheter och SACL för loggning. Least Privilege ska gälla.
- Lösenord enligt policy. MFA är krav bara för IT-Admins.
- Offboarding ska ske samma dag, men misslyckas ibland.

Rapporten är en analysuppgift: den förklarar, analyserar och motiverar, och beskriver inga konfigurationssteg.

## Rapportens delar

| Del | Innehåll |
|---|---|
| **1 – Miljöbeskrivning** | Roller och ansvar, skyddsvärda resurser, hur RBAC, DACL och SACL samverkar, autentiseringsmetoder och de hotbilder organisationen är mest utsatt för. |
| **2 – Incidentanalys** | Alla sex incidenter: vad som hände, roll, accessförsök, brutna IAM-principer, hur det kunde ske, konsekvenser, vad som syns i loggarna och varför det är ett IAM-problem. |
| **3 – Riskanalys** | Helhetsbilden: bristande privilegiekontroll, felaktig livscykelhantering, svag autentisering och loggning utan realtidsdetektion. |
| **4 – Förbättringsförslag** | Motiverade förslag inom IAM-policy, PAM/JIT och role reviews, automatiserad on-/offboarding, MFA med Conditional Access samt SIEM-integration. |

## De sex incidenterna

| # | Incident | Bruten princip |
|---|---|---|
| 1 | Interns hade Modify-rättighet på Finance-rapporter och ändrade en ekonomifil av misstag. | Least Privilege, Need-to-Know |
| 2 | En tidigare HR-anställd loggade in två veckor efter sista arbetsdagen. | Snabb återkallelse av åtkomst (offboarding) |
| 3 | 72 misslyckade inloggningar mot ett Finance-konto mellan 02:00 och 03:00. | Kontoövervakning, ingen lockout eller MFA |
| 4 | En IT-Admin loggade in från ett annat land under sin semester. | Ingen riskbaserad autentisering eller anomalidetektion |
| 5 | En Excel-fil med kunders personuppgifter låg i Common-mappen, där alla har Modify. | Dataklassificering, Least Privilege |
| 6 | En Manager lade till sig själv i Finance-gruppen på grund av felaktig delegering. | Separation of Duties, ingen självgodkännande |

## Viktigaste lärdomar

- **Incidenterna är symptom på processbrister.** Överprivilegiering, försenad offboarding och saknad approval-workflow beror på hur RBAC och livscykeln är designade, inte på enskilda misstag.
- **Loggning räcker inte utan detektion.** Alla sex incidenter syntes i loggarna, men ingen gav larm eftersom loggarna inte var kopplade till ett SIEM.
- **Förslagen knyts till standarder.** Analysen och åtgärderna förankras i NIST SP 800-53 och 800-63B, ISO 27001, CIS Controls och GDPR.

## Begrepp och ramverk

RBAC · DACL/SACL · Least Privilege · Separation of Duties · Need-to-Know · PAM/JIT · Conditional Access · MFA · SIEM · NIST SP 800-53 / 800-63B · ISO 27001 · CIS Controls · GDPR
