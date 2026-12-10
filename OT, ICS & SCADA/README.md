# OT, ICS & SCADA

Kurs: OT, ICS & SCADA (ITS25)

Säkerhetsstudie: [ICS_OT_SCADA_Vattenreningsverk.pdf](ICS_OT_SCADA_Vattenreningsverk.pdf)

## Om uppgiften

Uppgiften var en individuell säkerhetsstudie av ett ICS/OT-system. Jag valde ett **vattenreningsverk**, som är kritisk samhällsinfrastruktur. Studien skulle:
- identifiera hot och attackytor
- analysera verkliga attacker mot kritisk infrastruktur
- göra hotmodellering och riskanalys
- föreslå och utvärdera säkerhetsåtgärder

Attacken mot vattenreningsverket i **Oldsmar, Florida (2021)** är en röd tråd i studien. Där höjdes halten natriumhydroxid till en livsfarlig nivå via fjärråtkomst. Studien tar också upp att FBI:s utredning senare ifrågasatte om det verkligen var en extern attack, och att det visar på samma sårbarhet oavsett orsak.

## Studiens delar

| Avsnitt | Innehåll |
|---|---|
| **Begrepp** | OT mot IT, ICS, SCADA, PLC, HMI och DMZ. Safety mot security: i OT är det processen som skyddas, inte bara data. |
| **Systembeskrivning** | Arkitektur enligt Purdue-modellen i fem zoner, från kontorsnät via DMZ och kontrollrum till PLC:er och fältenheter. Kommunikation via Modbus TCP och PROFINET. |
| **Kritiska tillgångar** | PLC för kemikaliedosering, SCADA-servern, Engineering Workstation (med Stuxnet som jämförelse) och pH-sensorer. |
| **Attackytor** | Fjärråtkomst och VPN, även för leverantörer, HMI och arbetsstationer, okrypterade industriprotokoll och fysisk åtkomst till fältenheter. |
| **Hotbild och kill chain** | Statliga aktörer, cyberkriminella, hacktivister och insiders, med verkliga fall. En kill chain i sju steg kopplad till MITRE ATT&CK for ICS. |
| **Riskanalys** | Riskmatris med åtta hot, bedömda efter sannolikhet och konsekvens. |
| **Säkerhetsåtgärder** | Prioriterade åtgärder: MFA på all fjärråtkomst, segmentering mellan IT och OT, OT-brandvägg med protokollfiltrering, anomalidetektion i OT-trafiken, kontohantering, utbildning och fysisk åtkomstkontroll. |
| **Utvärdering** | Defense in depth, kvarstående risker och en kritisk reflektion. |

## Viktigaste lärdomar

- **De farligaste hoten är PLC-manipulation och False Data Injection tillsammans.** Modbus saknar autentisering, så operatören kan se normala värden medan doseringen stiger.
- **MFA och segmentering är de viktigaste åtgärderna**, men False Data Injection, supply chain-attacker och den mänskliga faktorn går inte att eliminera helt.
- **De största bristerna är organisatoriska, inte tekniska.** Resurs- och kompetensbrist är grundorsaker. Sverige saknar nationella minimikrav på OT-säkerhet för kommunala vattenverk, motsvarande amerikanska AWIA.

## Begrepp och ramverk

Purdue-modellen · SCADA / PLC / HMI · Modbus TCP · DMZ · MITRE ATT&CK for ICS · riskmatris · defense in depth · False Data Injection · CISA-rådgivning
