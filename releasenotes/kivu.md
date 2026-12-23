---
description: >-
  De overstap van Mijn Inkomen naar Valtimo 13. Een platformrelease met
  nauwelijks functionele wijzigingen.
---

# Release Kivu

Kivu is een **platformrelease**: Mijn Inkomen gaat over van Valtimo 12 naar **Valtimo 13**. Functioneel verandert er voor behandelaars vrijwel niets; de processen, formulieren en business services werken zoals in [Junin](junin.md).

{% hint style="info" %}
Dit is de **huidige release**. Zie [Overzicht](overzicht.md) voor alle releases op een rij.
{% endhint %}

## In het kort

| Onderdeel | Wat er is gebeurd |
| --- | --- |
| **Platform** | Valtimo/GZAC bijgewerkt van 12.47.0 naar versie 13 (13.57.1). |
| **Configuratie** | Gelijkgetrokken met de Kivu-release van het Sociaal Domein. |
| **Plugins** | Bijgewerkt naar hun versies voor Valtimo 13. |
| **Functionaliteit** | Nauwelijks gewijzigd. |

## Overstap naar Valtimo 13

De grootste wijziging van deze release is de upgrade van het onderliggende platform van Valtimo **12.47.0** naar Valtimo **13**, op het moment van schrijven versie **13.57.1**.

Voor beheerders verandert daarmee de configuratie-indeling: alles wat bij één business service hoort staat in bouwblokken, en de procesengine is Operaton in plaats van Camunda. Zie [Configuratie](../beheer/configuratie.md) en [Een bouwblok of case bijwerken](../beheer/bouwblok-of-case-bijwerken.md).

## Configuratie gelijkgetrokken met het Sociaal Domein

De configuratie van Mijn Inkomen is gesynchroniseerd met de Kivu-release van het Sociaal Domein. Wijzigingen die eerder alleen in de v12-lijn zaten, zijn daarbij meegenomen, zodat beide lijnen functioneel gelijk lopen.

## Plugins

De plugins zijn bijgewerkt naar hun versies voor Valtimo 13, waaronder de Suwinet-, Haal Centraal-, HTTP-client-authenticatie- en Graph Mail-plugin.

{% hint style="info" %}
**Versienummers verschillen per repository.** Ga voor de exacte versie van het platform en de plugins in jouw omgeving uit van de `gradle.properties` en `package.json` daarvan; zie [Configuratie](../beheer/configuratie.md#technische-stack).
{% endhint %}
