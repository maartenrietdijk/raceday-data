# Formula E circuitcontrole — 29 november 2026

Alle 13 locaties op de gepubliceerde 2027-kalender vergeleken met de bestaande catalogus. Daarnaast Mexico 2026 apart toegevoegd, omdat die officiële route afwijkt van de al aanwezige voorlopige 2027-route.

## Toegevoegd of ingevuld

| Circuit | Laatste officiële bronkaart | Lengte | Bochten | Selectie |
|---|---|---|---|---|
| Mexico City | 2026 | 2,608 km | 16 | Aparte layout voor seizoen 2025-2026 |
| Jeddah | 2026 | 3,001 km | 19 | Bestaande lege FE-layout ingevuld en gekoppeld |
| Miami | 2026 | 2,320 km | 14 | Nieuwe FE-layout onder Miami |
| Shanghai | 2026 | 3,051 km | 12 | Nieuwe FE-layout onder Shanghai |
| Madrid Jarama | 2026 | 3,934 km | 14 | Nieuwe FE-layout inclusief laatste chicane |
| Sanya / Haitang Bay | 2026 | 2,520 km | 12 | Circuitlijn ingevuld; dubbele lege locatie samengevoegd |
| Tokyo | 2026 | 2,575 km | 18 | Circuitlijn ingevuld; Tokyo Big Sight als alias |
| Berlin Tempelhof | 2026 | 2,374 km | 15 | Actuele route, geen oude of omgekeerde variant |
| São Paulo Anhembi | december 2025 | 2,933 km | 11 | Circuitlijn ingevuld |

Kaarten en bochtposities volgen de officiële Formula E-afbeeldingen. Pitstraat en Attack Mode-detours zijn niet als baanlijn gebruikt. De kleine rondingen zijn begrensd om krappe chicanes te behouden. Timingsectoren zonder gepubliceerde grenspunten zijn verborgen.

## Bestaande layouts behouden

- COTA en Mexico City 2027: eerder overgenomen voorlopige 2027-spectatorkaarten blijven behouden; onbekende definitieve lengte niet verzonnen.
- Monaco: Formula E bevestigt de volledige 3,337-km-route. Geen onnodige kopie.
- Brands Hatch: de officiële aankondiging citeert de exploitant en noemt expliciet de Grand Prix-route. Geen Indy-layout gekozen.
- Zandvoort: locatie bevestigd, maar de geraadpleegde officiële aankondiging publiceert geen afwijkende detailkaart. Geen FE-route verzonnen; bestaande kaart behouden.

**De 2026-bronkaarten gelden niet als bevestiging van een definitief gehomologeerde 2027-configuratie.** Bij nieuwe officiële 2027-kaarten moeten deze worden vergeleken. De kalenderdata zijn tijdens deze controle niet gewijzigd.

## App en editor

Afwijkende routes gebruiken `layoutGroup` en `formulaELayoutID`, zodat de editor één circuit in de lijst toont met een layoutkiezer. Alleen Formula E-races schakelen naar de FE-route; GP-profielen en hun oriëntaties blijven behouden.

Mexico heeft daarnaast `formulaELayoutIDsBySeason`: seizoen 2025-2026 selecteert de 16-bochtenroute; 2026-2027 de bestaande voorlopige 22-bochtenroute. De app gebruikt `resolvedSeasonId`, ook voor oudere kalenderbestanden zonder expliciete seizoenssleutel. De editor valideert en bewaart deze koppelingen bij import, opslaan en hernoemen.

## Bronnen

- [2027 kalender](https://www.fiaformulae.com/en/news/races/season-13-calendar-where-will-formula-e-be-racing-in-202627)
- [Mexico 2026](https://www.fiaformulae.com/en/news/races/track-map-what-does-the-mexico-city-e-prix-circuit-look-like)
- [Jeddah](https://www.fiaformulae.com/en/news/races/track-map-what-does-the-jeddah-e-prix-circuit-look-like)
- [Miami](https://www.fiaformulae.com/en/news/races/track-map-what-does-the-miami-e-prix-circuit-look-like)
- [Shanghai](https://www.fiaformulae.com/en/news/races/track-map-what-does-the-shanghai-e-prix-look-like)
- [Madrid](https://www.fiaformulae.com/en/news/races/track-map-what-does-the-madrid-e-prix-circuit-look-like)
- [Sanya](https://www.fiaformulae.com/en/news/races/track-map-what-does-the-sanya-e-prix-look-like)
- [Tokyo](https://www.fiaformulae.com/en/news/races/track-map-what-does-the-tokyo-e-prix-look-like)
- [Berlin](https://www.fiaformulae.com/en/news/races/track-map-what-does-the-berlin-e-prix-circuit-look-like)
- [São Paulo](https://www.fiaformulae.com/en/news/races/track-map-what-does-the-sao-paulo-e-prix-circuit-look-like)
- [Monaco](https://www.fiaformulae.com/en/news/races/monaco-preview)
- [Brands Hatch GP](https://www.fiaformulae.com/en/news/races/inside-formula-es-historic-move-to-brands-hatch-for-202627)
- [Zandvoort](https://www.fiaformulae.com/en/news/races/a-new-dutch-chapter-zandvoort-welcomes-formula-es-gen4-era)

## Validatie

App-build geslaagd. Beide catalogi slagen voor editorvalidatie, gesloten lijnen zonder kruisingen, bochtentellingen en layoutkoppelingen. De productiecode voor het opzoeken van banen is getest voor FE, F1, Mexico per seizoen en de samengevoegde locatienamen. Geen wijzigingen aan overige banen of bestaande GP-profielen.
