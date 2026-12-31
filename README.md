# tobel-schnee

Verschlüsselte Schneekarten für Tobel, einzeln zum Nachladen. `lage.json` ist die Schneelage für ganz Vorarlberg, offen lesbar:
Wetter © [Open-Meteo](https://open-meteo.com/), Schneehöhe SNOWGRID © [GeoSphere Austria](https://data.hub.geosphere.at/), bearbeitet, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de).
`hang.json` und `hang_*.bin` sind Schneewerte für Musterhänge in ganz Vorarlberg, ebenfalls offen und mit denselben Quellen: Daraus zeigt Tobel jeden Berg.
`lawinenlage.json` und `lawinenlage_*.webp` sind die Lawinenlage für heute und morgen rund um die Skitouren, ein Entwurf und kein Ersatz für den Lawinenbericht: gerechnet aus den
Berichten der Lawinenwarndienste ([avalanche.report](https://avalanche.report/), [Vorarlberg](https://warnung.vorarlberg.at/), [Bayern](https://lawinenwarndienst.bayern.de/), [SLF](https://www.slf.ch/)), Gelände von [Mapterhorn](https://mapterhorn.com/attribution) und Wald.
`lawinenlage_ausblick.json` schätzt aus dem letzten Bericht und der Wetterprognose NOAA GFS, ob die Gefahrenstufe in den zwei Tagen danach fällt, bleibt oder steigt, in Prozent je Region, dazu Schnee mal Wind.
`lawinen.json` und `lawinen_*.webp` sind Wald und Warnregionen dazu: Wald © [ESA WorldCover](https://esa-worldcover.org/) 2021, enthält veränderte Copernicus-Sentinel-Daten, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de), Regionen [EAWS](https://regions.avalanches.org/), CC0.

Diese Dateien werden erzeugt (`web/schnee.py` und `lawinen/` in tobel), Änderungen hier würden überschrieben.
