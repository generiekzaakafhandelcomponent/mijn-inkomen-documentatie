---
description: Procesverloop, invoer en uitvoer van BS 217 vaststelling verblijfadres.
---

# BS 217 vaststelling verblijfadres

Bouwblok `bs-217-vaststelling-verblijfadres`.

## Invoer en uitvoer

**Invoer**

* `verblijfadresVastgesteld`
* `datumVastgesteld`
* `handmatigVaststellen`
* `toelichtingVerblijftElders`
* `verblijfadres`
* `brpWoonadres`
* `taakTitel`
* `vastgesteldVerblijfadres`
* `brpPostadres`
* `toelichtingConsulent`

**Uitvoer**

* `verblijfadresVastgesteld`
* `datumVastgesteld`
* `vastgesteldVerblijfadres`
* `toelichtingConsulent`

## Wie roept dit aan

| | |
| --- | --- |
| **Direct aangeroepen door** | `basisafhandelproces-bsb-217-vaststelling-verblijfadres-aanvrager`, `basisafhandelproces-bsb-217-vaststelling-verblijfadres-partner`, `bsb-217-vaststelling-verblijfadres-aanvrager`, `bsb-217-vaststelling-verblijfadres-partner` |
| **Binnen zaakproces** | Algemene bijstand aanvraag, Basisafhandelproces, Bijzondere bijstand aanvraag, IOAW aanvraag |

De volledige keten, met de technische procesnamen:

* `bs-217-vaststelling-verblijfadres` ← `basisafhandelproces-bsb-217-vaststelling-verblijfadres-aanvrager` ← `basisafhandelproces-uitvoeren-business-services` ← `basisafhandelproces-behandelen-zaak` ← `basisafhandelproces-afhandelen-aanvraag`
* `bs-217-vaststelling-verblijfadres` ← `basisafhandelproces-bsb-217-vaststelling-verblijfadres-partner` ← `basisafhandelproces-uitvoeren-business-services` ← `basisafhandelproces-behandelen-zaak` ← `basisafhandelproces-afhandelen-aanvraag`
* `bs-217-vaststelling-verblijfadres` ← `bsb-217-vaststelling-verblijfadres-aanvrager` ← `bijzondere-bijstand-uitvoeren-business-services` ← `bijzondere-bijstand-behandelen-zaak` ← `bijzondere-bijstand-afhandelen-aanvraag`
* `bs-217-vaststelling-verblijfadres` ← `bsb-217-vaststelling-verblijfadres-aanvrager` ← `uitvoeren-business-services` ← `ab-afhandelen-aanvraag-dcm`
* `bs-217-vaststelling-verblijfadres` ← `bsb-217-vaststelling-verblijfadres-aanvrager` ← `uitvoeren-business-services` ← `ioaw-afhandelen-aanvraag-dcm`
* `bs-217-vaststelling-verblijfadres` ← `bsb-217-vaststelling-verblijfadres-partner` ← `bijzondere-bijstand-uitvoeren-business-services` ← `bijzondere-bijstand-behandelen-zaak` ← `bijzondere-bijstand-afhandelen-aanvraag`
* `bs-217-vaststelling-verblijfadres` ← `bsb-217-vaststelling-verblijfadres-partner` ← `uitvoeren-business-services` ← `ab-afhandelen-aanvraag-dcm`
* `bs-217-vaststelling-verblijfadres` ← `bsb-217-vaststelling-verblijfadres-partner` ← `uitvoeren-business-services` ← `ioaw-afhandelen-aanvraag-dcm`

## Het procesmodel

![Procesmodel: BS 217 vaststelling verblijfadres](../../.gitbook/assets/bpmn/bs-217-vaststelling-verblijfadres.svg)

Gegenereerd uit het BPMN-model. Open de afbeelding apart om in te zoomen.

## Het proces

| Soort | Stap |
| --- | --- |
| Beslistabel | Vergelijken opgegeven verblijfadres met adres in BRP |
| Beslistabel | Bepalen gegevens kwalitatief voldoende aanwezig |
| Beslistabel | Bepalen vastgesteld verblijfadres |
| Keuze | Opgegeven verblijfadres conform BRP |
| Keuze | Gegevens kwalitatief voldoende aanwezig? |
| Systeemstap | Samenstellen output variabelen |
| Gebruikerstaak | ${taakTitel} |

## Onderdelen

**Formulieren**

* `bs-217-vaststelling-verblijfadres.selecteren-verblijfadres`

**Beslistabellen**

* `bs-217-vaststelling-verblijfadres`

Dit bouwblok heeft een eigen documentdefinitie.

---

Terug naar [Business services](../business-services.md).
