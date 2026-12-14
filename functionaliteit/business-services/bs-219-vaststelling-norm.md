---
description: Procesverloop, invoer en uitvoer van BS 219 vaststelling norm.
---

# BS 219 vaststelling norm

Bouwblok `bs-219-vaststelling-norm`.

## Invoer en uitvoer

**Invoer**

* `aantalBelanghebbende`
* `leeftijdJongsteBelanghebbende`
* `leeftijdOudsteBelanghebbende`
* `tenlasteKomendeKinderenAanwezig`
* `leeftijdPersoonAanvrager`
* `leeftijdPersoonPartner`
* `vastgesteldeLeefsituatie`
* `aantalKostendelers`
* `vastgesteldeWoonsitutatie`

**Uitvoer**

* `isNormVastgesteld`
* `datumNormVastgesteld`
* `isAutomatischVastgesteld`
* `vastgesteldeBasisnorm`
* `vastgesteldNormbedrag`
* `vastgesteldeKostendelersnorm`
* `vastgesteldeKostendelersfactor`
* `vastgesteldKostendelersNormbedragIndividueel`
* `vastgesteldKostendelersNormbedragGezamenlijk`

## Wie roept dit aan

| | |
| --- | --- |
| **Direct aangeroepen door** | `bsb-219-vaststelling-norm` |
| **Binnen zaakproces** | Algemene bijstand aanvraag, IOAW aanvraag |

De volledige keten, met de technische procesnamen:

* `bs-219-vaststelling-norm` ← `bsb-219-vaststelling-norm` ← `uitvoeren-business-services` ← `ab-afhandelen-aanvraag-dcm`
* `bs-219-vaststelling-norm` ← `bsb-219-vaststelling-norm` ← `uitvoeren-business-services` ← `ioaw-afhandelen-aanvraag-dcm`

## Het procesmodel

![Procesmodel: BS 219 vaststelling norm](../../.gitbook/assets/bpmn/bs-219-vaststelling-norm.svg)

Gegenereerd uit het BPMN-model. Open de afbeelding apart om in te zoomen.

## Het proces

| Soort | Stap |
| --- | --- |
| Keuze | zijn er kostendelers? |
| Beslistabel | bepalen basis-normbedrag |
| Aanroep | Bepalen kostendelers-normbedrag (individueel) → `bs-219-bepalen-individueel-kostendelersnormbedrag` |
| Beslistabel | Bepaal Basisnorm |
| Aanroep | Bepalen kostendelers-normbedrag (individueel) → `bs-219-bepalen-individueel-kostendelersnormbedrag` |
| Aanroep | Bepalen kostendelers-normbedrag (individueel) → `bs-219-bepalen-individueel-kostendelersnormbedrag` |
| Keuze | Aantal belanghebbende |
| Systeemstap | Bepalen kostendelers-normbedrag (gezamelijk) |
| Gebruikerstaak | Vaststellen aantal rechthebbenden |

## Normbedragen

De beslissing *Bijstandsnorm bedragen* in beslistabel `bs-219-bepalen-basisnormbedrag` kiest de periode op de peildatum en geeft per leefsituatie het maandbedrag. De nieuwste periode staat links; de laatste regel in de tabel heeft geen einddatum en geldt tot de volgende indexering.

<table><thead><tr><th>Situatie</th><th>Code</th><th>Vanaf 1 jan 2027</th><th>Vanaf 1 jul 2026</th><th>Vanaf 1 jan 2026</th><th>Vanaf 1 jul 2025</th><th>Vanaf 1 jan 2025</th><th>Vanaf 1 jul 2024</th></tr></thead><tbody>
<tr><td>Alleenstaand, 21 tot AOW</td><td><code>M</code></td><td>€ 1.448,05</td><td>€ 1.419,46</td><td>€ 1.401,50</td><td>€ 1.369,06</td><td>€ 1.345,45</td><td>€ 1.308,45</td></tr>
<tr><td>Alleenstaande ouder, 21 tot AOW</td><td><code>MK</code></td><td>€ 1.448,05</td><td>€ 1.419,46</td><td>€ 1.401,50</td><td>€ 1.369,06</td><td>€ 1.345,45</td><td>€ 1.308,45</td></tr>
<tr><td>Met partner, beiden 21 tot AOW</td><td><code>MM</code></td><td>€ 2.068,63</td><td>€ 2.027,79</td><td>€ 2.002,13</td><td>€ 1.955,80</td><td>€ 1.922,07</td><td>€ 1.869,21</td></tr>
<tr><td>Met partner en kind, beiden 21 tot AOW</td><td><code>MMK</code></td><td>€ 2.068,63</td><td>€ 2.027,79</td><td>€ 2.002,13</td><td>€ 1.955,80</td><td>€ 1.922,07</td><td>€ 1.869,21</td></tr>
<tr><td>Met partner, aanvrager 21 tot AOW, partner AOW</td><td><code>MO</code></td><td>€ 2.223,80</td><td>€ 2.176,10</td><td>€ 2.144,16</td><td>€ 2.094,98</td><td>€ 2.053,48</td><td>€ 1.976,64</td></tr>
<tr><td>Met partner en kind, aanvrager 21 tot AOW, partner AOW</td><td><code>MOK</code></td><td>€ 2.223,80</td><td>€ 2.176,10</td><td>€ 2.144,16</td><td>€ 2.094,98</td><td>€ 2.053,48</td><td>€ 1.976,64</td></tr>
<tr><td>Met partner, aanvrager 21 tot AOW, partner 18–20</td><td><code>MJ</code></td><td>€ 1.391,78</td><td>€ 1.364,32</td><td>€ 1.347,06</td><td>€ 1.315,88</td><td>€ 1.293,21</td><td>€ 1.257,64</td></tr>
<tr><td>Met partner en kind, aanvrager 21 tot AOW, partner 18–20</td><td><code>MJK</code></td><td>€ 1.805,51</td><td>€ 1.769,88</td><td>€ 1.747,49</td><td>€ 1.707,04</td><td>€ 1.677,62</td><td>€ 1.631,48</td></tr>
<tr><td>Alleenstaand, 18–20</td><td><code>J</code></td><td>€ 357,46</td><td>€ 350,42</td><td>€ 345,99</td><td>€ 337,98</td><td>€ 332,17</td><td>€ 323,03</td></tr>
<tr><td>Alleenstaande ouder, 18–20</td><td><code>JK</code></td><td>€ 357,46</td><td>€ 350,42</td><td>€ 345,99</td><td>€ 337,98</td><td>€ 332,17</td><td>€ 323,03</td></tr>
<tr><td>Met partner, beiden 18–20</td><td><code>JJ</code></td><td>€ 714,92</td><td>€ 700,84</td><td>€ 691,98</td><td>€ 675,96</td><td>€ 664,34</td><td>€ 646,06</td></tr>
<tr><td>Met partner en kind, beiden 18–20</td><td><code>JJK</code></td><td>€ 1.128,65</td><td>€ 1.106,40</td><td>€ 1.092,41</td><td>€ 1.067,12</td><td>€ 1.048,75</td><td>€ 1.019,90</td></tr>
<tr><td>Met partner, aanvrager 18–20, partner AOW</td><td><code>JO</code></td><td>—</td><td>—</td><td>€ 1.347,06</td><td>€ 1.315,88</td><td>€ 1.293,21</td><td>€ 1.257,64</td></tr>
<tr><td>Met partner en kind, aanvrager 18–20, partner AOW</td><td><code>JOK</code></td><td>—</td><td>—</td><td>€ 1.747,49</td><td>€ 1.707,04</td><td>€ 1.677,62</td><td>€ 1.631,48</td></tr>
<tr><td>Alleenstaand, AOW</td><td><code>O</code></td><td>€ 1.621,78</td><td>€ 1.587,34</td><td>€ 1.564,69</td><td>€ 1.530,21</td><td>€ 1.501,07</td><td>€ 1.456,85</td></tr>
<tr><td>Alleenstaande ouder, AOW</td><td><code>OK</code></td><td>€ 1.621,78</td><td>€ 1.587,34</td><td>€ 1.564,69</td><td>€ 1.530,21</td><td>€ 1.501,07</td><td>€ 1.456,85</td></tr>
<tr><td>Met partner, beiden AOW</td><td><code>OO</code></td><td>€ 2.223,80</td><td>€ 2.176,10</td><td>€ 2.144,16</td><td>€ 2.094,98</td><td>€ 2.053,48</td><td>€ 1.976,64</td></tr>
<tr><td>Met partner en kind, beiden AOW</td><td><code>OOK</code></td><td>€ 2.223,80</td><td>€ 2.176,10</td><td>€ 2.144,16</td><td>€ 2.094,98</td><td>€ 2.053,48</td><td>€ 1.976,64</td></tr>
<tr><td>In een inrichting</td><td><code>I</code></td><td>€ 458,47</td><td>€ 449,44</td><td>€ 443,76</td><td>€ 433,49</td><td>€ 426,03</td><td>€ 414,31</td></tr>
<tr><td>Met partner, beiden in een inrichting</td><td><code>II</code></td><td>€ 713,16</td><td>€ 699,11</td><td>€ 690,27</td><td>€ 674,29</td><td>€ 662,69</td><td>€ 644,45</td></tr>
</tbody></table>

Vóór 1 jul 2024: alle bedragen nul.

Gegenereerd uit de beslistabel in dit bouwblok. Hoe je een nieuwe periode toevoegt staat bij [Normbedragen indexeren](../../beheer/configuratie.md#veelvoorkomende-wijzigingen).

## Onderdelen

**Formulieren**

* `bs-219-vaststellen-norm.vaststellen-aantal-rechthebbenden`

**Beslistabellen**

* `bs-219-bepalen-basisnormbedrag`
* `bs-219-vaststelling-norm`

Dit bouwblok heeft een eigen documentdefinitie.

---

Terug naar [Business services](../business-services.md).
