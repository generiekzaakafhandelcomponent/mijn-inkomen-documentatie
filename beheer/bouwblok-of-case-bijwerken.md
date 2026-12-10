---
description: >-
  Hoe je de configuratie van een bouwblok, case of global item aanpast, en
  wanneer dat een nieuwe versie vraagt.
---

# Een bouwblok of case bijwerken

Deze pagina beschrijft hoe je de configuratiebestanden van een bouwblok, een case of een global item wijzigt en versioneert: processen, subprocessen, beslistabellen, formulieren, process-links, documentdefinities en de rest. Voor de mappenstructuur zelf, zie [Configuratie](configuratie.md).

## In het kort

| Locatie | Nieuwe versie? | Doorzetten naar bovenliggende? | Definitief gemaakt |
| --- | --- | --- | --- |
| `config/building-block/…` | Ja, of gebruik het bestaande concept | Ja, met `version-cascade-parents.py` | Bij of na de MTP |
| `config/case/…` | Ja, of gebruik het bestaande concept | Nee, een case staat bovenaan de keten | Bij of na de MTP |
| `config/global/…` | Nee, niet geversioneerd | Nee | Niet van toepassing |

```mermaid
flowchart TD
    A{Is de laatste versie<br/>definitief?}
    A -- "nee (<code>#quot;final#quot;: false</code>)" --> B[Wijzig de bestanden<br/>in dat concept] --> K([Klaar])
    A -- "ja (<code>#quot;final#quot;: true</code>)" --> C[Kopieer naar een nieuwe versie]
    C --> D["Zet <code>#quot;final#quot;: false</code><br/>en pas de <code>versionTag</code> aan"]
    D --> E[Voer je wijzigingen door]
    E --> F{Bouwblok?}
    F -- ja --> G["Draai <code>version-cascade-parents.py</code>"]
    F -- nee --> H
    G --> H[Review en test]
```

## De vaste regels

<table data-header-hidden><thead><tr><th width="240"></th><th></th></tr></thead><tbody><tr><td><strong>Wijzig nooit een definitieve versie</strong></td><td>Staat in de definitie <code>"final": true</code>, kopieer dan de map naar een nieuwe versie en wijzig de kopie.</td></tr><tr><td><strong>Nieuwe versies blijven concept</strong></td><td>Ze houden <code>"final": false</code> tot de productierelease, en worden pas bij of na de MTP definitief gemaakt. Het precieze moment is nog niet vastgesteld.</td></tr><tr><td><strong>Eén conceptversie per release</strong></td><td>Staat er op <code>develop</code> al een concept van een case of bouwblok, zet je wijziging dan in dát concept. Maak geen nieuwe versie bovenop een concept; het cascadescript weigert dat ook.</td></tr><tr><td><strong>Bouwblokwijzigingen gaan door naar boven</strong></td><td>Elke wijziging aan een bouwblok moet door naar alle bovenliggende bouwblokken en cases die het gebruiken. Doe dat met <code>scripts/version-cascade-parents.py</code>, niet met de hand.</td></tr><tr><td><strong>Global items zijn niet geversioneerd</strong></td><td>Een wijziging is gelijk actief na de deployment.</td></tr></tbody></table>

{% hint style="danger" %}
**Definitieve versies zijn onveranderlijk.** Wijzig nooit een bestand in een versiemap met `"final": true`. Kopieer die naar een nieuwe conceptversie.
{% endhint %}

## Patch, minor of major?

Versies volgen *semantic versioning*: `MAJOR.MINOR.PATCH`.

{% hint style="info" %}
De **versiemap** gebruikt streepjes (`1-1-0`), de **`versionTag`** in de definitie punten (`1.1.0`).
{% endhint %}

<table><thead><tr><th width="110">Versie</th><th width="190">Voorbeeld</th><th>Wanneer</th></tr></thead><tbody><tr><td>Patch</td><td><code>1.0.0</code> → <code>1.0.1</code></td><td>Gemeentespecifieke bugfixes. Tijdelijk: wordt vervangen door een minor-release zodra de fix in het referentieproject zit.</td></tr><tr><td>Minor</td><td><code>1.0.0</code> → <code>1.1.0</code></td><td>Wijzigingen in bestaande configuratiebestanden (BPMN, DMN, formulieren, process-links …) zonder brekende wijzigingen.</td></tr><tr><td>Major</td><td><code>1.0.0</code> → <code>2.0.0</code></td><td>Wijzigingen in het documentschema, en elke andere brekende wijziging.</td></tr></tbody></table>

**Bovenliggende onderdelen volgen het onderliggende.** Het cascadescript geeft elke ouder die een nieuwe versie nodig heeft hetzelfde soort ophoging als jouw bouwblok: patch → patch, minor → minor, major → major.

{% hint style="warning" %}
**Eén release, meerdere wijzigingen.** De ophoging van een concept is de zwaarste wijziging in die release. Heeft een ouder al een patch-concept (bijvoorbeeld `1.0.1`) en maak jij nu een minor-wijziging, dan werkt het script alleen de verwijzingen in dat bestaande concept bij. Het maakt er géén `1.1.0` van.

Overleg dan eerst met het team. Meestal moet het concept hernoemd worden naar de hogere versie: de map, de `versionTag` en alle verwijzingen ernaar.
{% endhint %}

## Hoe versies aan elkaar vastzitten

Een case of bovenliggend bouwblok wijst op **twee plekken** naar een exacte versie van een bouwblok. Die twee moeten altijd naar dezelfde versie wijzen.

{% tabs %}
{% tab title="BPMN (call activity)" %}
```xml
<bpmn:callActivity id="..." calledElement="uitvoeren-business-services"
    camunda:calledElementBinding="versionTag"
    camunda:calledElementVersionTag="BB:uitvoeren-business-services:1.0.0">
```
{% endtab %}

{% tab title="Process-link" %}
```json
{
  "activityId": "...",
  "processLinkType": "building-block",
  "buildingBlockDefinitionKey": "uitvoeren-business-services",
  "buildingBlockDefinitionVersionTag": "1.0.0"
}
```
{% endtab %}
{% endtabs %}

Al het andere — formulieren, beslistabellen, subprocessen, process-links, de documentdefinitie — staat ín de versiemap van de case of het bouwblok. Een wijziging aan een van die bestanden betekent dus altijd een nieuwe versie van de case of het bouwblok waar het bestand bij hoort.

### Voorbeeld: de keten van `bs-211-vaststelling-persoon`

```
bs-211-vaststelling-persoon
├── uitvoeren-business-services
│   ├── aanvraag-algemene-bijstand-dcm
│   └── aanvraag-ioaw-uitkering-dcm
├── basisafhandelproces
└── bijzondere-bijstand
```

Een wijziging in `bs-211-vaststelling-persoon` leidt tot nieuwe versies van alle onderdelen in deze boom.

### Indeling van een versiemap

```
config/building-block/<bouwblok>/<x-y-z>/
├── bpmn/                     processen en subprocessen
├── dmn/                      beslistabellen
├── form/                     formulieren
├── form-flow/                formulierstromen (optioneel)
├── process-link/             process-links
├── document/definition/      documentschema
└── building-block/definition/<bouwblok>.building-block-definition.json   ← versionTag + final

config/case/<case>/<x-y-z>/
├── bpmn/ dmn/ form/ process-link/ document/ template/ zgw/ ...
└── case/definition/<case>.case-definition.json                          ← versionTag + final
```

## Een bouwblok bijwerken

Gebruik dit voor elke wijziging aan een proces, subproces, beslistabel, formulier, process-link of documentdefinitie onder `config/building-block/<bouwblok>/`.

### Stap 0: is er al een concept?

Open de laatste versiemap van het bouwblok en bekijk `building-block/definition/<bouwblok>.building-block-definition.json`.

* **`"final": false`**\
  Er is al een concept voor deze release, en dat is al doorgezet naar de bovenliggende onderdelen. Voer je wijziging in die map door en je bent klaar. Geen nieuwe versie, geen cascade.

* **`"final": true`**\
  Ga door met stap 1.

### Stap 1: kopieer de laatste definitieve versie

Kies het soort ophoging (zie [Patch, minor of major?](#patch-minor-of-major)) en kopieer de map:

```bash
cd src/main/resources/config/building-block/<bouwblok>
cp -r <laatste-definitieve-versie> <nieuwe-versie>   # bijv. cp -r 1-0-0 1-1-0
```

### Stap 2: maak de nieuwe versie een concept

In `<nieuwe-versie>/building-block/definition/<bouwblok>.building-block-definition.json`:

| Veld | Oude waarde | Nieuwe waarde |
| --- | --- | --- |
| `versionTag` | `1.0.0` | `1.1.0` |
| `final` | `true` | `false` |

{% hint style="info" %}
Vergeet je dit, dan zet het cascadescript `versionTag` en `final` alsnog goed. Wel moet de map bestaan en mag er geen `"final": true` in staan.
{% endhint %}

### Stap 3: voer je wijzigingen door

Wijzig de BPMN, DMN, het formulier, de process-link of de documentdefinitie **alleen in de nieuwe versiemap**.

### Stap 4: zet de nieuwe versie door naar alle bovenliggende onderdelen

Doe vanuit de projectroot altijd eerst een proefrun:

```bash
DRY_RUN=1 python3 scripts/version-cascade-parents.py <bouwblok>
```

Ziet de uitvoer er goed uit, draai het dan echt:

```bash
python3 scripts/version-cascade-parents.py <bouwblok>
```

Kloppen de standaardwaarden niet, geef dan de versies expliciet mee:

```bash
python3 scripts/version-cascade-parents.py <bouwblok> [nieuwe-versie] [--from <oude-versie>]
# nieuwe-versie  standaard de laatste versiemap
# --from         standaard de versie vóór nieuwe-versie
```

Wat het script doet:

1. Het controleert dat de oude versie (`--from`) definitief is en de nieuwe versie een concept.
2. Het zoekt elk bouwblok en elke case dat naar de oude versie verwijst: in BPMN via `calledElementVersionTag="BB:<naam>:<versie>"`, in process-links via `buildingBlockDefinitionKey` en `buildingBlockDefinitionVersionTag`.
3. Per bovenliggend onderdeel:
   * **laatste versie is definitief** → kopiëren naar een nieuwe versie met hetzelfde soort ophoging, `versionTag` en `"final": false` zetten, verwijzingen bijwerken;
   * **laatste versie is een concept** → verwijzingen ter plekke bijwerken.
4. Het herhaalt dit voor de ouders van die ouders, tot en met de cases.
5. Het toont een samenvatting van wat er is aangemaakt en bijgewerkt.

{% hint style="info" %}
**Claude Code:** je kunt ook de skill `/version-cascade-parents <bouwblok>` gebruiken. Die doet de proefrun en de echte run voor je.
{% endhint %}

#### Voorbeeld: `bs-211-vaststelling-persoon` van 1.0.0 naar 1.1.0

Uitgaande van definitieve 1.0.0-versies overal:

```
bs-211-vaststelling-persoon                1-0-0 → 1-1-0   (jij: kopiëren, concept, wijzigen)
│
├── uitvoeren-business-services (BB)       1-0-0 → 1-1-0   (script: kopiëren, concept)
│   ├── bpmn/business-service-bouwblok/bsb-211-vaststelling-persoon-aanvrager.bpmn
│   ├── bpmn/business-service-bouwblok/bsb-211-vaststelling-persoon-partner.bpmn
│   │     calledElementVersionTag: BB:bs-211-vaststelling-persoon:1.0.0 → 1.1.0
│   ├── process-link/business-service-bouwblok/bsb-211-vaststelling-persoon-aanvrager.process-link.json
│   └── process-link/business-service-bouwblok/bsb-211-vaststelling-persoon-partner.process-link.json
│         buildingBlockDefinitionVersionTag: 1.0.0 → 1.1.0
│   │
│   ├── aanvraag-algemene-bijstand-dcm (case)   1-0-0 → 1-1-0   (script: kopiëren, concept)
│   │     bpmn/ab-afhandelen-aanvraag-dcm.bpmn
│   │       calledElementVersionTag: BB:uitvoeren-business-services:1.0.0 → 1.1.0
│   │     process-link/ab-afhandelen-aanvraag-dcm.process-link.json
│   │       buildingBlockDefinitionVersionTag: 1.0.0 → 1.1.0
│   │
│   └── aanvraag-ioaw-uitkering-dcm (case)      1-0-0 → 1-1-0   (script: kopiëren, concept)
│         bpmn/ioaw-afhandelen-aanvraag-dcm.bpmn
│         process-link/ioaw-afhandelen-aanvraag-dcm.process-link.json
│           (dezelfde verwijzingen als hierboven)
│
├── basisafhandelproces (case)             1-0-0 → 1-1-0   (script: kopiëren, concept)
│     bpmn/basisafhandelproces-bsb-211-vaststelling-persoon-{aanvrager,partner}.bpmn
│     process-link/basisafhandelproces-bsb-211-vaststelling-persoon-{aanvrager,partner}.process-link.json
│       verwijzingen naar bs-211-vaststelling-persoon: 1.0.0 → 1.1.0
│
└── bijzondere-bijstand (case)             1-0-0 → 1-1-0   (script: kopiëren, concept)
      bpmn/bijzondere-bijstand-bsb-211-vaststelling-persoon-{aanvrager,partner}.bpmn
      process-link/bijzondere-bijstand-bsb-211-vaststelling-persoon-{aanvrager,partner}.process-link.json
        verwijzingen naar bs-211-vaststelling-persoon: 1.0.0 → 1.1.0
```

{% hint style="info" %}
**Toch met de hand?** Volg dezelfde boom: kopieer voor elk bovenliggend onderdeel de laatste definitieve versie naar een nieuw concept, werk zowel de `calledElementVersionTag` in de BPMN als de `buildingBlockDefinitionVersionTag` in de process-link bij, en herhaal dat voor de ouders daarvan.
{% endhint %}

### Stap 5: review en test

```bash
git status --short src/main/resources/config
git diff src/main/resources/config
```

* Elke nieuwe map heeft `"final": false`.
* Er is geen bestand in een definitieve map gewijzigd: `git diff` toont alleen nieuwe mappen of conceptmappen.
* De applicatie start op en het gewijzigde verloop werkt op de nieuwe versie van de case.

{% hint style="info" %}
**Een subproces binnen hetzelfde bouwblok** is gewoon een bestand in die versiemap. Dat is dus een normale bouwblokwijziging: stap 0 tot en met 5. Alleen bouwblokken die met `BB:<naam>:<versie>` worden aangeroepen hebben de cascade nodig.
{% endhint %}

## Een case bijwerken

Gebruik dit voor elke wijziging aan een zaakproces, subproces, beslistabel, formulier, process-link, sjabloon, documentdefinitie of ZGW-configuratie onder `config/case/<case>/`.

Een case staat bovenaan de keten: niets verwijst naar een versie van een case. Er is dus geen cascade nodig.

### Stap 0: is er al een concept?

Bekijk `case/definition/<case>.case-definition.json` in de laatste versiemap.

* **`"final": false`**\
  Er is al een concept voor deze release, bijvoorbeeld doordat een bouwblokwijziging ernaar is doorgezet. Voer je wijziging in die map door en je bent klaar.

* **`"final": true`**\
  Ga door met stap 1.

### Stap 1: kopieer de laatste definitieve versie

```bash
cd src/main/resources/config/case/<case>
cp -r <laatste-definitieve-versie> <nieuwe-versie>   # bijv. cp -r 1-0-0 1-1-0
```

### Stap 2: maak de nieuwe versie een concept

In `<nieuwe-versie>/case/definition/<case>.case-definition.json`:

| Veld | Oude waarde | Nieuwe waarde |
| --- | --- | --- |
| `versionTag` | `1.0.0` | `1.1.0` |
| `final` | `true` | `false` |

### Stap 3: wijzigen en testen

Wijzig de bestanden alleen in de nieuwe versiemap. Controleer daarna met `git status` en `git diff`, en test zoals in [stap 5 van een bouwblok](#stap-5-review-en-test).

## Global items bijwerken

Global items staan onder `config/global/`:

| Onderdeel | Locatie |
| --- | --- |
| Processen en subprocessen | `config/global/bpmn/` |
| Formulieren | `config/global/form/` |
| Process-links | `config/global/process-link/` |
| Beslistabellen | `config/global/dmn/` |

In Mijn Inkomen staan er op dit moment alleen formulieren en process-links in `global/`.

{% hint style="warning" %}
Global items zijn **niet geversioneerd**: er is geen versiemap en geen `final`-vlag, en een wijziging is direct actief na de deployment. Zorg dus dat een wijziging achterwaarts compatibel is, en test hem in alle cases die het onderdeel gebruiken.
{% endhint %}

## Definitief maken (alleen bij MTP of productierelease)

Nieuwe versies blijven `"final": false` op `develop` en in alle testomgevingen, tot de productierelease. Bij of na de MTP (het precieze moment is nog niet vastgesteld) worden de versies van die release definitief gemaakt:

```bash
DRY_RUN=1 python3 scripts/version-finalize.py <bouwblok-of-case> [versie]
python3 scripts/version-finalize.py <bouwblok-of-case> [versie]
```

Het script zet `"final": true` op het onderdeel en op alle bovenliggende onderdelen: dezelfde keten die het cascadescript afloopt. Zonder versie neemt het de laatste versiemap.

{% hint style="warning" %}
Het script loopt alleen **omhoog** en controleert niet of onderliggende bouwblokken al definitief zijn. Begin daarom bij het laagste gewijzigde bouwblok van de release. Doe altijd eerst de proefrun en controleer of er geen concept achterblijft waar een definitieve versie naar verwijst.
{% endhint %}

{% hint style="info" %}
**Claude Code:** je kunt ook de skill `/version-finalize <naam>` gebruiken. Die doet de proefrun, controleert of er na het definitief maken geen definitieve versie naar een concept verwijst, en vraagt om bevestiging vóór de echte run.
{% endhint %}

Na het definitief maken begint de volgende wijziging weer bij stap 1 van [een bouwblok](#een-bouwblok-bijwerken) of [een case](#een-case-bijwerken) bijwerken.

## Problemen oplossen

### Meldingen van `version-cascade-parents.py`

| Melding | Oorzaak | Oplossing |
| --- | --- | --- |
| `New version folder not found` | De nieuwe versiemap bestaat nog niet. | Kopieer eerst de map (stap 1). |
| `There is no source ...` of `the source ... has final=true` | De nieuwe map is leeg of heeft nog `"final": true`. | Zet `"final": false` in de nieuwe definitie (stap 2). |
| `Base version ... is not final` | De versie waarvan je kopieerde is een concept. Waarschijnlijk heb je een tweede nieuwe versie gemaakt bovenop een bestaand concept. | Verwijder je nieuwe map en zet je wijziging in het bestaande concept (stap 0). Of geef de juiste `--from` mee. |
| `Nothing to change. All parents already reference v...` | Alle ouders wijzen al naar de nieuwe versie, of je draaide het voor een case (die heeft geen ouders). | Niets te doen. |
| `Component ... not found` | De naam komt niet overeen met een map in `config/building-block/` of `config/case/`. | Gebruik de mapnaam van het bouwblok. |

### Meldingen van `version-finalize.py`

| Melding | Oorzaak | Oplossing |
| --- | --- | --- |
| `Component ... not found in building-block/ or case/` | De naam komt niet overeen met een map in `config/building-block/` of `config/case/`. | Gebruik de mapnaam van het bouwblok of de case. |
| `Version folder not found` | De opgegeven versie bestaat niet als map. | Geef de versie met punten op (`1.1.0`), of laat hem weg voor de laatste versie. |

## Controlelijst vóór een pull request

* Er is geen bestand gewijzigd in een map met `"final": true`.
* Het soort ophoging (patch, minor, major) past bij de wijziging.
* Bij een bouwblokwijziging: `version-cascade-parents.py` is gedraaid, en alle ouders en cases wijzen naar de nieuwe versie — zowel `calledElementVersionTag` in de BPMN als `buildingBlockDefinitionVersionTag` in de process-link.
* Alle nieuwe versies hebben `"final": false` en de juiste `versionTag`.
* Er is geen extra versie bovenop een bestaand concept gemaakt.
* Bij een globale wijziging: de wijziging is achterwaarts compatibel en getest in alle cases die het onderdeel gebruiken.
* Lokaal getest op de nieuwe versie van de case.
