# Nätverkssäkerhet

Kurs: Nätverkssäkerhet (ITS25)

Rapport: [Nätverksattackanalys.pdf](N%C3%A4tverksattackanalys.pdf)

## Om uppgiften

Uppgiften var att analysera en nätverksattack. Den kombinerade teori med en praktisk analys av en PCAP-fil i Wireshark. Fångsten kommer från labben *PoisonedCredentials*: en angripare stjäl inloggningsuppgifter i ett Windows-nätverk.

## Rapportens delar

| Del | Innehåll |
|---|---|
| **1 – Teoretisk analys av MITM** | Hur Man-in-the-Middle via ARP poisoning fungerar, vilka protokoll och OSI-lager som utnyttjas, förutsättningar, konsekvenser för organisationen och hur IDS/IPS kan upptäcka attacken. |
| **2 – PCAP-analys i Wireshark** | Inblandade IP-adresser, tidsperiod, protokoll (LLMNR, NBNS, SMB2, NTLMSSP), filter, en tidslinje över attackkedjan och IOC:er. |
| **3 – Skyddsåtgärder med IDS/IPS** | Varför NIDS passar bäst, vad som ska övervakas, två Snort/Suricata-regler för LLMNR- och NBT-NS-poisoning och kompletterande skydd. |
| **4 – Kortfrågor** | Trådlös säkerhet (WEP mot WPA2/WPA3), GDPR vid dataintrång och ISO 27001. |
| **5 – Incidentrapport** | Sammanfattning, tidslinje, påverkade system, allvarlighetsgrad och rekommendationer, skrivna för en icke-teknisk läsare. |

## Attackkedjan i PCAP-filen

1. En klient slår upp den felstavade resursen `FILESHAARE` via NBNS och LLMNR.
2. Angriparen svarar med ett spoofat LLMNR-svar och utger sig för att vara resursen.
3. Klienten skickar NTLM-autentisering till angriparen. Användarnamnet och NTLM-hashen läcker.
4. Angriparen försöker göra en SMB relay mot en tredje maskin (`ACCOUNTINGPC`).
5. Relay-försöket fullföljs inte, men inloggningsuppgifterna har redan läckt.

Wireshark-filter som användes: `nbns`, `llmnr`, `frame contains "NTLM"` och `smb2`.

## Viktigaste lärdomar

- **Äldre namnuppslagsprotokoll är en attackyta.** LLMNR och NBT-NS saknar autentisering, så vem som helst i nätet kan svara.
- **Det bästa skyddet är att stänga av protokollen.** Stäng av LLMNR och NBNS och aktivera SMB-signering, så att stulna NTLM-uppgifter inte kan reläas.
- **Detektion sker i nätet.** Spoofingen syns bara i trafiken mellan maskinerna, så ett NIDS behövs. Ett HIDS fångar den inte.

## Verktyg och tekniker

Wireshark · PCAP-analys · LLMNR / NBT-NS · NTLM · SMB2 · Snort / Suricata-regler · MITRE ATT&CK T1557.001 · IOC
