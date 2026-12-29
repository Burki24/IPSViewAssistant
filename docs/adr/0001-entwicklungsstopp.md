# ADR 0001 – Aktive Weiterentwicklung des IPSView Assistant einstellen

- Status: Angenommen
- Datum: 2026-12-29
- Entscheider: Burki24
- Geltungsbereich: IPSViewAssistant

## Entscheidung

Die aktive Weiterentwicklung endet. Der vorhandene Stand bleibt als Referenz für das
IPSView-6.5-Format erhalten. Ein Ausbau des Schnellstarts, ein Navigationsgenerator
und eine Portierung der Dokumentbearbeitung auf IPSView 7 sind nicht geplant.
Die Entscheidung ändert weder bestehende Installationen noch exportierte Profile.
Sie löst keine Archivierung, Veröffentlichung oder Änderung der Helper-Verteilung aus.

## Gründe

Anwender berichten, dass sie mit KI bereits [Views erstellen und mehrere Seiten anpassen](https://community.symcon.de/t/chatgpt-erstellt-und-bearbeitet-ipsview-dateien-neue-moeglichkeiten/144066/5).
In der [Diskussion zur Navigation](https://community.symcon.de/t/neue-view-und-komme-nicht-weiter/145059/9)
wird zugleich der Wunsch deutlich, die Funktionsweise selbst zu verstehen.
Ein geführter Einstieg hat damit weiterhin einen Nutzen.

Die [Ankündigung zu IPSView 7](https://community.symcon.de/t/ipsview-7-0-closed-beta/145097/1)
beschreibt native Themes, Seitenvorlagen und die Bearbeitung über die IPSViewAPI.
Die [Grfldt KI Tools 1.8](https://community.symcon.de/t/beta-modul-ipsview-durch-ki-steuern-ueber-mcp-grfldt-ki-tools-fuer-ipsview/144829/10)
ergänzen laut Entwickler Sicherungen, Vergleiche und die Wiederherstellung einzelner Seiten.
Beide Beiträge stammen aus dem Beta-Bereich. Diese Beispiele belegen verfügbare
Alternativen. Über die Verbreitung von KI unter allen Anwendern geben sie keine Auskunft.

Für den verbleibenden Bedarf lohnt sich die parallele Pflege zweier Dokumentformate
einschließlich Schreibzugriffen, Designer-Tests und Schutz bestehender Kopien aus
Projektsicht nicht. Der Nutzen eines einheitlichen Stils für mehrere Module bleibt bestehen.

## Was andere Libraries bereits nutzen können

Die gemeinsame Quelle ist [Symcon_ModuleHelper](https://github.com/Burki24/Symcon_ModuleHelper).
Die Module beziehen ihre Helper über den regulären Sync nach `libs/helper`.
Eine zusätzliche installierbare Library würde eine weitere Abhängigkeit und einen
eigenen Veröffentlichungszyklus schaffen. Für die folgenden Aufgaben reichen die
vorhandenen Helper ohne laufende Assistant-Instanz aus.

| Aufgabe | Zentrale Bausteine | Anwendung |
|---|---|---|
| Portablen Stil austauschen | `IPSViewStyleProfileHelper` | Style Profile V1 mit 46 Basiswerten validieren, normalisieren, lesen und schreiben. |
| IPSView-HTML gestalten | `IPSViewStyleHelper`, `IPSViewStyleConfigurationHelper` | Stilquelle auswählen, Werte im Formular bearbeiten und als CSS-Variablen für die Ausgabe bereitstellen. |
| Farbrollen und Vorgaben verwenden | `IPSViewControlThemeHelper`, `IPSViewStylePresetHelper` | 109 bekannte native Farbfelder in 15 Gruppen den gemeinsamen Rollen zuordnen. View- und Seitenhintergrund getrennt halten und individuelle Abweichungen erhalten. |
| Schrift auswählen | `IPSViewFontCatalogHelper` | Einheitliche Familiennamen und verfügbare Schriftschnitte prüfen. |
| HTML-SDK-Kacheln gestalten | `VisualizationThemeHelper`, `VisualizationThemeConfigurationHelper` | Symcon-Farben und Hell-/Dunkel-Wechsel beibehalten. Bei Bedarf einzelne Farbrollen überschreiben. |
| HTML ausliefern und anpassen | `IPSViewHTMLPageHelper`, `ResponsiveVisualizationHelper` | Gemeinsame HTML-Ressourcen für Kachel und IPSView nutzen und die Kacheldarstellung an die verfügbare Breite anpassen. |

**Beispiel OpenCalendar.** Die Kalenderansicht kann ein vorhandenes Profil als
Dokumentmedium lesen. Das [Referenzprofil und der zugehörige Test](https://github.com/Burki24/OpenCalendar/blob/dev/tests/style-profile-e2e.php)
prüfen unter anderem getrennte Hintergründe, Deckkräfte, Typografie und die Verwendung
der CSS-Variablen. Ein Profil enthält einen festen Stand. Änderungen an einer View
aktualisieren dieses Profil nicht automatisch. Die Kachel behält ihre eigene Stilquelle.

## Was im Assistant bleibt

| Bestandteil | Nutzen für spätere Arbeiten |
|---|---|
| [Color Palette V1](../../libs/IPSViewColorPaletteExchange.php) und [Tests](../../tests/color_palette.php) | Referenz für den Austausch von 21 universellen und 109 nativen Farben ohne Änderung von Typografie oder Deckkraft. Der ältere zentrale `IPSViewColorPaletteHelper` verwaltet neun HTML-Farben und liest dieses Format nicht. |
| [Profilimport und -export](../../libs/IPSViewStyleProfileExchange.php) und [Tests](../../tests/style_profile.php) | Beispiele für validierte Dateieingaben und den Erhalt aller Profilwerte beim unveränderten Import und Export. Die Zuordnung zu den Feldern des Assistant bleibt lokal. |
| [Stilzuordnung](../../libs/IPSViewSharedStyleAdapter.php), [Vorschau](../../libs/IPSViewThemePreview.php) und [Farbtests](../../tests/native_preview.php) | Testfälle für Vererbung, gezielte Abweichungen und getrennte Hintergründe. Jede Modulvorschau muss die tatsächlich dargestellten Elemente ihres Moduls abbilden. |
| [Dokument](../../libs/IPSViewDocument.php), [Kopierlogik](../../libs/IPSViewCopyFactory.php) und [Kopiertests](../../tests/existing_view.php) | Beispiele für den Erhalt von Sonderfarben, unbekannten Feldern und späteren Designer-Änderungen in 6.5. Schnellstart, Vorlagen, Medienverwaltung und Designer-Übergabe bleiben projektspezifisch. |

## Grenzen und spätere Wiederverwendung

Das 6.5-Verfahren prüft beim Einlesen nicht zuverlässig, ob das Dokumentformat
unterstützt wird. Auch die Zielkopie kann inzwischen im 7er-Format vorliegen.
Die [Stilintegration](../../libs/IPSViewSharedStyleIntegration.php) schreibt nach
der Gestaltung nochmals direkt in das Medium. Diese Schreibwege sind für native
7er-Views ungeeignet. Der Entwicklungsstopp fügt keine technische Sperre hinzu.

Falls andere Module künftig ein natives 7er-Theme als Stilquelle benötigen,
sollte zuerst die **lesende** Zuordnung der Hell- und Dunkelwerte zu den bestehenden
Rollen geprüft werden. Dafür gibt es bisher keinen Praxisnachweis. Aus dieser
Entscheidung folgt kein Umsetzungsauftrag.

Für neue gemeinsame Funktionen gilt die [zentrale Helper-Regel](https://github.com/Burki24/SymconDevelopment/blob/main/adr/0003-use-symcon-modulehelper.md).
Zuerst den bestehenden Vertrag prüfen. Erst bei tatsächlicher Nutzung in mindestens
zwei verschiedenen Libraries wird eine fehlende Funktion mit Tests, Übersetzungen
und Ressourcen in `Symcon_ModuleHelper/src` aufgenommen und im selben Arbeitspaket
in beide Libraries eingebunden. Mehrere Module einer Library zählen einmal.
Bis dahin bleibt die Funktion bei ihrer Library. Synchronisierte Dateien unter
`libs/helper` werden weder lokal geändert noch in andere Projekte kopiert.
