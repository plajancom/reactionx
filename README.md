# ReactionX

Svensk träningsapp för Queling ReactionX-puckar (reaktionslampor). Körs i Chrome på Android eller dator via Web Bluetooth. På iPhone: använd webbläsaren Bluefy.

Live: https://plajancom.github.io/reactionx/

## Användarläge
- **Puckar:** lägg till varje puck en gång, sedan "Anslut alla igen". Batteriring, % och uppskattad tid kvar. Tryck på en puck för att identifiera den.
- **Träna:** nio övningar i kategorierna Reaktion, Snabbhet, Beslut och Flera. Resultatkort efter varje pass.
- **Manuellt:** tränaren tänder puckar från appen. Valet "Fast ljus" håller puck tänd tills man trycker igen.
- **Statistik:** historik sparas lokalt i webbläsaren.
- Guide vid första start (?-knappen öppnar den igen).

## Testläge
Tryck 10 gånger på rubriken. Ger alla tio lägena, färg/sensor/ljud, simulerade puckar, hex-testkonsol och Bluetooth-logg.

## Protokoll (verifierat på ReactionX-puckar)
Nordic UART Service `6e400001-b5a3-f393-e0a9-e50e24dcca9e`, skriv till `…0002`, notiser från `…0003`. Puckarna heter `$REACT-N-`.

| Skicka | Betydelse |
|---|---|
| `20` | Status/heartbeat var 3:e s. Svar `21 NN BB 01`, BB = batteri i % (kan visa upp till 102 när fulladdad) |
| `02 CC` | Tänd och aktivera närhetssensor. CC: bit 0 = 1, bit 1–2 färg (röd, gul, blå, grön), bit 3 startpip, bit 4 tyst, bit 5 blink, bit 6–7 sensorläge |
| `04 05`, `05` | Släck |

Träff: `03 00 TT xx`, TT = reaktionstid i hundradels sekunder. Baserat på [metis-reaction-protocol](https://github.com/cromagn/metis-reaction-protocol).
