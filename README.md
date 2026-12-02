# Voedselweb Oosterschelde

Een interactief overzicht van het voedselweb van de Oosterschelde: welke groepen organismen er zijn, wie wie eet en, waar dat bekend is, hoeveel. Het voedselweb is een gezamenlijk raamwerk van Wageningen Marine Research en Rijkswaterstaat. Het wordt stap voor stap aangevuld met gegevens uit literatuur en monitoring: eerst de verbindingen, daarna waar mogelijk de getallen.

## Het voedselweb bekijken

Bekijk het voedselweb online: [Voedselweb Oosterschelde](https://aliciahamer.github.io/FoodwebOosterschelde/voedselweb_oosterschelde_excel.html). Je kunt het HTML-bestand ook downloaden en in een webbrowser openen; het werkt ook zonder internet.

| Actie | Wat er gebeurt |
|---|---|
| Muis over een blokje of pijl | Toont biomassa, flux en bron |
| Klik op een blokje | Licht de directe verbindingen op en zet de rest op de achtergrond |
| Klik op een lege plek | Zet alles weer terug |
| Dubbelklik op een groep (bv. Filtreerders) | Klapt de groep uit in de onderdelen |
| Dubbelklik op een onderdeel | Klapt de groep weer in |
| Scrollen / slepen | Zoomen en verschuiven |
| Knop **Reset** | Klapt alle groepen in en zet het hele netwerk weer in beeld |

**Zo lees je het voedselweb**

- Van links naar rechts lopen de trofische niveaus: van zon, producenten en detritus naar de topconsumenten.
- Een pijl loopt van voedsel naar eter.
- De dikte van een pijl geeft de grootte van de stroom aan.
- De kleur van een blokje geeft de groep aan: geel voor de zon, groen voor producenten, beige voor detritus, blauw voor primaire consumenten, oranje voor secundaire consumenten en roze voor topconsumenten.

**Eenheden.** Biomassa staat in gram koolstof per m² (g C/m²) en stromen in gram koolstof per m² per jaar (g C/m²/jr). Gegevens in een andere eenheid, zoals natgewicht uit de WOT-schelpdiersurvey, worden waar mogelijk omgerekend. Dat staat dan in de tekst bij het blokje of de pijl.

**Let op:** dit is werk in uitvoering. Niet elke pijl heeft al een onderbouwde waarde, en waar die ontbreekt is de pijldikte indicatief. Gebruik de getallen daarom alleen in combinatie met de vermelde bron.

## Bijdragen via de invultabel

Alles wat je in het voedselweb ziet, komt uit de Excel-tabel `InvulTabellen/Voedselweb_InvulTabel_Render.xlsx`. Je hoeft dus niet te programmeren om iets toe te voegen of aan te passen. Het tabblad **Uitleg** in de tabel geeft een korte samenvatting.

**Tabblad R_Nodes** heeft één rij per groep (blokje).

| Kolom | Betekenis |
|---|---|
| `actief` | Vinkje aan = tonen, uit = verbergen (leeg telt als aan) |
| `id` | Korte, unieke code zonder spaties, bv. `fyto` |
| `label` | Naam in het blokje |
| `group` | Kleur: `sun`, `producent`, `detritus`, `primair`, `secundair` of `top` |
| `title` | Tekst bij muis-over; gebruik `<br>` voor een nieuwe regel |
| `level` | Trofisch niveau, de kolom van links (−1) naar rechts (3) |
| `widthConstraint`, `font.size` | Breedte van het blokje en lettergrootte |
| `shape` | Vorm, meestal `box` |
| `parent` | Alleen voor onderdelen van een uitklapbare groep: het `id` van die groep |

Zo maak je een groep uitklapbaar: geef elk onderdeel een eigen rij en vul bij `parent` het `id` van de groep in. Laat je `group` of `level` van een onderdeel leeg, dan neemt het die over van de groep.

**Tabblad R_Edges** heeft één rij per pijl.

| Kolom | Betekenis |
|---|---|
| `from` | `id` van het voedsel |
| `to` | `id` van de eter |
| `width` | Dikte van de pijl |
| `title` | Tekst bij muis-over, bv. flux en bron |
| `kleur` | Optionele pijlkleur als hexcode, bv. `#E24B4A`; leeg = grijs |

Een pijl is alleen zichtbaar als beide uiteinden zichtbaar zijn. Pijlen naar onderdelen zie je dus pas als de groep is uitgeklapt.

Je mag extra kolommen toevoegen, bijvoorbeeld voor opmerkingen of bronnen; het script gebruikt die niet. Ideeën voor nieuwe groepen kun je kwijt in het tabblad **Ideeen**.

Stuur de aangevulde tabel naar Alicia Hamer. Zij verwerkt hem in een nieuwe versie van het HTML-bestand. Een onvolledige tabel is geen probleem: openstaande punten pakken we samen op in de werksessies.

## Zelf het HTML-bestand maken

Dit deel is voor wie de code zelf wil draaien. Je hebt [R](https://www.r-project.org/), [RStudio](https://posit.co/download/rstudio-desktop/) en [Quarto](https://quarto.org/) nodig, met de R-packages `visNetwork`, `readxl` en `knitr`:

```r
install.packages(c("visNetwork", "readxl", "knitr"))
```

Open het project in RStudio en klik op **Render** in `voedselweb_oosterschelde_excel.qmd`. Het script leest de invultabel via een relatief pad, dus houd de mapstructuur van de repository aan.

## Bronnen

Bij elk blokje en elke pijl staat de bron in de tekst die verschijnt als je er met de muis overheen gaat. De volledige bronnenlijst staat onderaan het HTML-bestand.

## Auteurs en contact

Alicia Hamer, Jeroen Wijsman en Jildou Schotanus (Wageningen Marine Research); Kerst Buis en Silvana Ciarelli (Rijkswaterstaat).

Contact: Alicia Hamer, [alicia.hamer@wur.nl](mailto:alicia.hamer@wur.nl)
