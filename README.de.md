[English](README.md) | **Deutsch**

# Außenbeleuchtung mit Sonderterminen

Ein Blueprint für Home Assistant, der die Außenbeleuchtung nach fester Uhrzeit oder nach Sonnenuntergang und Sonnenaufgang schaltet. An Sonderterminen wie Silvester gilt eine eigene Ausschaltzeit, damit das Licht nicht um Mitternacht ausgeht.

## Installation

[![Blueprint in Home Assistant importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FDrSchiduwi%2Fha-outdoor-lighting%2Fblob%2Fmain%2Faussenbeleuchtung_de.yaml)

Auf den Knopf klicken, den Import bestätigen, dann aus dem Blueprint eine Automation erstellen und die Lampen auswählen. Nötig ist Home Assistant 2024.10 oder neuer.

Blueprints können die Sprache nicht umschalten, deshalb gibt es pro Sprache eine Datei. Beide funktionieren gleich. [Englische Version](README.md)

## Einstellungen

| Einstellung | Was sie macht | Voreinstellung |
| --- | --- | --- |
| Lampen | Beliebig viele Lichter oder Schalter | – |
| Einschalten | Bei Sonnenuntergang oder zu fester Uhrzeit | Sonnenuntergang |
| Ausschalten | Zu fester Uhrzeit oder bei Sonnenaufgang | 00:00 |
| Versatz | Bis zu 2 Stunden vor oder nach Sonnenuntergang oder Sonnenaufgang | 0 Minuten |
| Pause in der Nacht | Nachts aus, danach wieder an bis zur Ausschaltzeit | Aus (00:00 bis 04:00) |
| Sondertermine | Andere Ausschaltzeit an bestimmten Abenden, jedes Jahr | `31.12. 03:00` |

### Sondertermine

Jeder Eintrag hat das Format `TT.MM. HH:MM`. Es zählt das Datum des Abends: `31.12. 03:00` lässt das Licht bis 3 Uhr am Neujahrsmorgen an.

### Pause in der Nacht

„Ausschalten“ muss nach der Pause liegen, zum Beispiel bei Sonnenaufgang. Mit der Voreinstellung Mitternacht geht das Licht nach der Pause nicht wieder an.

An einem Sondertermin beginnt die Pause erst zu der dort eingetragenen Zeit. Liegt diese Zeit am oder nach dem Ende der Pause, entfällt die Pause und das Licht bleibt an.

## Gut zu wissen

- Andere Automationen für dieselben Lampen abschalten.
- Nach einem Neustart und immer, wenn Automationen gespeichert oder neu geladen werden, stellt der Blueprint den Zustand laut Zeitplan her. Von Hand geschaltete Lampen können dabei umspringen.
