# Terugleverkosten 2027 per energieleverancier

Salderen stopt op 1 januari 2027. Wat rekent jouw leverancier daarna voor stroom die je teruglevert?
Deze map bewaart per leverancier wat die zelf op zijn eigen website schrijft: het letterlijke citaat,
de bron-URL en, als de leverancier een rekenvoorbeeld geeft, het bedrag. Geen vergelijkingssite als bron.

Stand: 1 december 2026. Gemaakt voor [Zonsom](https://zonsom.nl/terugleverkosten-per-leverancier.html),
waar je met je eigen aantal panelen kunt uitrekenen wat het kost. Vrij te gebruiken (CC0); een link
naar Zonsom is welkom, niet verplicht.

| bestand | inhoud |
|---|---|
| `data/leveranciers.csv` | één rij per leverancier |
| `data/leveranciers.json` | hetzelfde als JSON |

Kolommen: `leverancier`, `soort`, `netto_cent_per_kwh`, `rekenvoorbeeld`, `citaat`, `bron_url`, `stand`.

`soort`: `regel` (de leverancier legt het verschil tussen vergoeding en kosten vast, bijvoorbeeld
0,25 cent), `voorbeeld` (de leverancier geeft een rekenvoorbeeld), `geen` (de pagina noemt geen bedrag
voor 2027, dus ook hier niet) of `dynamisch` (marktprijs van het uur of kwartier).

Let op: bij `voorbeeld` is `netto_cent_per_kwh` vergoeding min kosten uit dat voorbeeld, afgerond. Het is
een indicatie van de leverancier, geen toezegging. Een leeg veld betekent: de leverancier noemt geen bedrag.

```python
import csv, urllib.request
url = "https://raw.githubusercontent.com/clardale/terugleverkosten-2027/main/data/leveranciers.csv"
rijen = list(csv.DictReader(urllib.request.urlopen(url).read().decode().splitlines()))
for r in rijen:
    if r["netto_cent_per_kwh"]:
        print(r["leverancier"], r["netto_cent_per_kwh"], "cent/kWh")
```

Fouten of een leverancier die zijn voorwaarden aanpast: open een issue met de bron-URL.
