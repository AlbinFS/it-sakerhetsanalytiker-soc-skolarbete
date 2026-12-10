# Nätverkskommunikation och konfiguration

Kurs: Nätverkskommunikation och konfiguration (ITS25)

Analys: [Analys av Virtuell Nätverksmiljö i VyOS.pdf](Analys%20av%20Virtuell%20N%C3%A4tverksmilj%C3%B6%20i%20VyOS.pdf)

Konfiguration: [VyOS Kommandon.pdf](VyOS%20Kommandon.pdf) · [VyOS Kommandon text fil.txt](VyOS%20Kommandon%20text%20fil.txt)

## Om uppgiften

Uppgiften var att konfigurera en virtuell nätverksmiljö som är både användarvänlig och säker. Sedan skulle jag analysera säkerhetsriskerna och motivera åtgärderna. Den exporterade konfigurationen lämnades in, så att miljön kan återskapas.

| Del | Krav |
|---|---|
| **1 – Grundläggande uppsättning** | Router med WAN och LAN, subnätet 192.168.0.0/24, DHCP med lease time 86400 s och pool .20–.50, DNS, och klienter som verifierar att allt fungerar. |
| **2 – Säkerhet** | Brandvägg. |
| **3 – Fördjupning** | Minst ett av följande: logging och monitoring, SSH till routern, mer detaljerad brandvägg eller port forwarding. |

## Min miljö

- **Router:** VyOS i Hyper-V med tre interface: `eth0` mot WAN (DHCP), `eth1` mot LAN1 (192.168.0.0/24) och `eth2` mot LAN2 (192.168.1.0/24).
- **Klienter:** två Ubuntu-klienter per LAN, var och en på en privat Hyper-V-switch.
- **DHCP:** för båda subnäten, med lease time 1 dygn, pool .20–.50 och routern som gateway och DNS.
- **DNS-forwarding:** lyssnar bara på LAN-interfacen och tar bara emot förfrågningar från de interna näten.
- **NAT:** source NAT (masquerade) ut mot WAN för båda LAN-näten.

## Säkerhet

| Risk | Åtgärd |
|---|---|
| Oskyddad WAN-trafik | Zonbaserad brandvägg (WAN_IN, WAN_LOCAL, LAN_IN, LAN_LOCAL) med default-deny på WAN |
| Ogiltiga paket | Gemensam stateful-kedja som släpper igenom etablerad och relaterad trafik och droppar ogiltiga paket |
| IP-spoofing | Bogon-filter som blockerar privata adresser (RFC 1918) från WAN |
| ICMP-flood | Rate-limit på ICMP från WAN |
| DNS-missbruk (amplification) | DNS bara för interna nät |
| Brist på insyn | Loggning av droppad WAN-trafik och monitoring via Telegraf |
| Ingen automatisk incidenthantering | Event-handler som reagerar när WAN-interfacet går ner |

## Viktigaste lärdomar

- **Separata subnät** ger tydligare zoner, mindre broadcast och enklare brandväggsregler.
- **Default-deny och en gemensam stateful-kedja** är grunden. Resten av reglerna bygger på dem.
- **Ett säkert nät måste också övervakas.** Monitoring och event-handling gör att nätet kan reagera på problem, inte bara filtrera trafik.

## Verktyg och tekniker

VyOS · Hyper-V · Ubuntu · DHCP · DNS-forwarding · NAT (masquerade) · zonbaserad brandvägg · Telegraf · event-handler
