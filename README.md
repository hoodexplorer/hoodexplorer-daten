# HoodExplorer – Daten

Vorberechnete Kacheln für [HoodExplorer](https://hoodexplorer.github.io/hoodexplorer/), ausgeliefert über GitHub Pages.
Dieses Repo hat absichtlich keine Versionsgeschichte: Bei jedem Neubau ersetzt ein einzelner Commit den alten Stand.

| Ordner | Inhalt | Quelle / Lizenz |
|---|---|---|
| `osm/` | Gebäudemerkmale, Punkte, Gebäudeteile, Flächen | OpenStreetMap-Mitwirkende, ODbL (Geofabrik-Auszug) |
| `strassen/` | Straßenbreite, Spuren, Gehwege, Parken | abgeleitet aus OpenStreetMap, ODbL |
| `baeume/` | Baumbestand | ESA WorldCover 2021, CC BY 4.0 |
| `zensus/` | Baujahr je Rasterzelle | Zensus 2022, Statistisches Bundesamt, dl-de/by-2-0 |

Format: regionale Pakete `pak/<rx>_<ry>.pak` (16 × 16 Kacheln), siehe Kommentar „tile packs“ in `worker.js` des Spiels.
