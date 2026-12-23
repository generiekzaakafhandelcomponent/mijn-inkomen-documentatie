---
description: >-
  Een herzien informatieverzoek- en briefproces, het opruimen van verouderde
  configuratie en de voorbereiding op Valtimo 13.
---

# Release Inari

In Inari is het proces rond brieven en informatieverzoeken herzien en is een flinke hoeveelheid verouderde configuratie opgeruimd. Daarnaast is de overstap naar Valtimo 13 voorbereid; die overstap zelf is release [Kivu](kivu.md).

{% hint style="warning" %}
Deze notitie is achteraf samengesteld uit de commits van september en oktober 2026. Zie [Overzicht](overzicht.md#hoe-deze-notities-tot-stand-kwamen).
{% endhint %}

## Voorbereiding op Valtimo 13

Naast de lijn op Valtimo 12 is in deze periode een v13-versie van Mijn Inkomen opgebouwd. Die is in stappen meegegaan met de Inari-releases van het platform: eerst Inari-2, daarna versie 2.17.

De v13-versie is pas met [Kivu](kivu.md) in gebruik genomen. Zie daar voor wat de overstap voor de configuratie betekent.

{% hint style="info" %}
Bij het bijwerken naar een nieuwe platformrelease raken eigen wijzigingen soms overschreven. Dat gebeurde hier met de Socrates-koppeling: die is na de 2.17-update hersteld.
{% endhint %}

## Brieven en betrokkenen informeren

Het proces *Informeren betrokkenen met brief* is uitgebreid met nieuwe taken, onderbrekingen en statusovergangen. Daarbij zijn twee gegevens toegevoegd die eerder ontbraken: de sleutel van het mailsjabloon en de publieke referentie van de zaak, zodat de juiste brief bij de juiste zaak terechtkomt.

## Informatieverzoek

De informatieverzoekstroom is opgeschoond. Verouderde globale formulieren zijn verwijderd en er is een stap bijgekomen die de zaakdocumenten-plugin aanroept.

## Socrates

Naast het herstel van de koppeling na de 2.17-update is de mogelijkheid toegevoegd om het **opvoeren van de dienst over te slaan**. Dat geeft een uitweg wanneer de uitkeringsadministratie niet bereikbaar is, zodat de behandeling niet volledig vastloopt.

Zie [Werken met een dossier](../handleiding/werken-met-een-dossier.md) voor hoe dat er voor de behandelaar uitziet.

## Opruimen

* Verouderde configuratiebestanden verwijderd.
* Een vervallen rol uit de autorisatie gehaald.
* De externe-klanttaak-plugin bijgewerkt naar 3.0.5, de FreeMarker-plugin naar 8.6.0.

## Beheer en inzicht

Aan het Docker-image is een **OpenTelemetry-agent** toegevoegd. Daarmee kunnen beheerders zien waar tijd en geheugen blijven hangen — iets wat in deze release concreet is gebruikt bij het onderzoeken van een geheugenprobleem.
