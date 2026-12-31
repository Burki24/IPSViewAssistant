# IPSView Assistant

[![Symcon](https://img.shields.io/badge/Symcon-PHPModul-555555.svg)](https://www.symcon.de)
[![Modul Version](https://img.shields.io/badge/Modul%20Version-1.136-blue.svg)](library.json)
[![Symcon Version](https://img.shields.io/badge/Symcon%20Version-9.1%2B-brightgreen.svg)](https://www.symcon.de)<br>
[![License](https://img.shields.io/badge/License-PolyForm--Noncommercial--1.0.0-brightgreen.svg)](LICENSE)
[![Check Style](https://github.com/Burki24/IPSViewAssistant/actions/workflows/style.yml/badge.svg?branch=main)](https://github.com/Burki24/IPSViewAssistant/actions/workflows/style.yml?query=branch%3Amain)
[![Run Tests](https://github.com/Burki24/IPSViewAssistant/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Burki24/IPSViewAssistant/actions/workflows/tests.yml?query=branch%3Amain)

[![PayPal.Me](https://img.shields.io/badge/PayPal-Me-lightblue.svg)](#spenden)

> **Die aktive Weiterentwicklung wurde am 29. Dezember 2026 eingestellt.**
> Der Assistant arbeitet mit Views im **IPSView-6.5-Format**. Verwende ihn weder für native IPSView-7-Views noch für Designkopien, die inzwischen im 7er-Format gespeichert wurden.
> Bereits exportierte **Style Profiles V1** lassen sich in kompatiblen Modulen wie OpenCalendar auch ohne installierten Assistant verwenden.

[Projektentscheidung und Wiederverwendung](docs/adr/0001-entwicklungsstopp.md) · [Änderungsverlauf](CHANGELOG.md)

![IPSViewAssistant – Deine View. Dein Design.](docs/images/ipsviewassistant-readme-hero.png)

IPSView Assistant erleichtert das Erstellen und Gestalten von IPSView-Projekten direkt in Symcon.

Ein nativer vierseitiger Schnellstart-Wizard führt mit Einsatzprofilen für Wandtablet, Tablet, Smartphone und Browser, einem optionalen zwei- oder dreispaltigen Start-Raster und einem wählbaren Design durch die grundlegenden Einstellungen. Ein Startcheck prüft die Konfiguration vor der Erstellung und erlaubt das bewusste Überschreiben einer eindeutig erkannten gleichnamigen IPSView; im Expertenmodus können bestehende Views als separate Designkopie neu gestaltet werden. Das Original bleibt unverändert.

Im Expertenmodus können Designs außerdem als portables **Style Profile V1** exportiert und wieder importiert werden. Der Assistant unterstützt vollständiges JSON sowie wiederverwendbare Symcon-Dokumentmedien. Ein importiertes Profil befüllt den Designeditor und kann anschließend angepasst und erneut exportiert werden.

Für den reinen Farbaustausch steht zusätzlich **Color Palette V1** zur Verfügung. Eine Farbpalette enthält ausschließlich die **21 universellen Farben des gemeinsamen Stils** sowie die **109 nativen IPSView-Farben in 15 Gruppen**. Typografie, Deckkraft, Schattengeometrie und -deckkraft, Verläufe, Rahmen, Ecken und Hintergrundbilder bleiben beim Import unverändert. Farbpaletten können als JSON oder als wiederverwendbares Symcon-Dokumentmedium exportiert und importiert werden.
Beim Speichern von Style Profiles oder Farbpaletten als Symcon-Dokumentmedium wird ein noch nicht vorhandenes gleichnamiges Dokument automatisch angelegt; vorhandene kompatible Dokumente werden sicher aktualisiert.

Zusätzlich bildet der gemeinsame IPSView-Stileditor die **109 nativen IPSView-Farbfelder in 15 Gruppen** ab. Die nativen Farben erben standardmäßig aus den portablen semantischen Designrollen; einzelne Felder können im benutzerdefinierten Stil gezielt als **Abweichend** überschrieben werden. Eine manuelle Farbänderung aktiviert die betreffende Abweichung automatisch. Die Live-Vorschau verwendet die aufgelösten nativen Farben, wobei `ColorView` und `ColorPage` bewusst getrennte View- und Seitenhintergründe bleiben.

Folgende Module enthält die Bibliothek:

- **IPSView Assistant** ([Dokumentation](IPSView%20Assistant/README.md)) – Erstellt neue IPSView-Projekte oder gestaltet bestehende Views über eine sichere Kopie.

## Voraussetzungen

- Symcon ab Version 9.1
- Installiertes und lizenziertes IPSView (Standard oder Professional)
- IPSView Designer zum Öffnen, Bearbeiten und Speichern der erzeugten View; ohne erkannten Designer bleibt die Erstellung mit einem gelben Startcheck-Hinweis möglich

Debug-Ausgaben im Symcon-Debugfenster erläutern Aktionen und Ergebnisse auf Deutsch mit Funktions- und Zeilenangabe. Inhalte Ihrer Views und importierten Dokumente werden dabei geschützt.

## Spenden

Wenn dir der IPSView Assistant geholfen hat, kannst du dich mit einer freiwilligen Spende bedanken.

[![PayPal.Me](https://img.shields.io/badge/PayPal-Me-lightblue.svg)](https://www.paypal.me/BurkhardKneiseler)
