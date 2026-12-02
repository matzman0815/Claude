# Homepage-Entwurf Queens 45 BC (Divi)

Entwurf einer neuen Startseite für queens45.de auf Basis des Divi-Themes. Texte, Farben, Schriften und Bilder stammen von der bestehenden Seite.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | Eigenständige Vorschau zum Öffnen im Browser, mit Kopf, Fuß, SEO-Tags und JSON-LD. Bilder aus `bilder/`. |
| `divi-code-modul.html` | Nur der Seiteninhalt (7 Sektionen) plus `<style>`, zum Einfügen in ein Divi-Code-Modul. Bilder verweisen auf die bestehende Mediathek (`https://queens45.de/wp-content/uploads/2026/10/…` und `…/2026/12/…`). |
| `bilder/` | Verkleinerte WebP-Fassungen der Fotos (50–150 KB statt 110–550 KB) und das Logo. |

Es gibt **keine Divi-Import-Datei (JSON)**. Das Exportformat von Divi 5 ließ sich nicht an echten Daten prüfen, deshalb wurde keine erzeugt.

## Weg A: Schnell einfügen (Code-Modul)

1. Seite in WordPress anlegen oder die Startseite duplizieren, mit dem Divi-Builder öffnen.
2. Eine Sektion anlegen, Innenabstand oben und unten auf `0`.
3. Darin eine Zeile mit einer Spalte: Breite `100 %`, maximale Breite `keine`, Innenabstand `0`.
4. Modul „Code“ einfügen und den gesamten Inhalt von `divi-code-modul.html` hineinkopieren.
5. Vorschau prüfen, dann veröffentlichen.

Nachteil: Der Inhalt lässt sich danach nur im HTML ändern, nicht per Klick im Builder.

## Weg B: Im Builder nachbauen (empfohlen)

Das HTML folgt der Divi-Struktur Sektion → Zeile → Spalte → Modul und nutzt die Klassen, die Divi 5.18 auf der Live-Seite ausgibt (`et_pb_section`, `et_pb_row`, `et_pb_column_1_2`, `et_pb_text`, `et_pb_heading`, `et_pb_button`, `et_pb_image`, `et_pb_blurb`). Über jeder Sektion steht ein Kommentar mit Modultypen und Spaltenlayout:

| Nr. | Sektion | Spalten | Module |
|---|---|---|---|
| 1 | Hero | 4_4 | Text, Überschrift (H1), Text, Button |
| 2 | Anlässe | 1_2 + 1_2 | Bild / Überschrift, Text, 2 × Blurb (Catering, Technik), Button |
| 3 | Hochzeit | 1_2 + 1_2 | Überschrift, Text, Button / Bild |
| 4 | Räume | 4_4, dann 1_4 × 4, dann 4_4 | Überschrift / je Bild, Überschrift (H3), Text, Button / Text mit Tabelle |
| 5 | Geschichte | 1_2 + 1_2 | Bild / Text, Überschrift, Text |
| 6 | Anfrage | 4_4 | Überschrift, Text, Button |
| 7 | Kontakt | 1_3 × 3 | je Blurb |

Das CSS aus dem `<style>`-Block gehört dann nach Divi → Theme-Optionen → Benutzerdefiniertes CSS. Alle Regeln beginnen mit `.q45`; diese Klasse der Seite oder den Sektionen als CSS-Klasse geben (Erweitert → CSS-ID & Klassen). Die eigenen Klassen (`q45-hero`, `q45-rahmen`, `q45-raum`, `q45-kompakt` …) an den jeweiligen Modulen eintragen. Die Kapazitäts-Tabelle samt `<details>`, `<summary>` und dem kurzen `<script>` gehört im Text-Modul in den Reiter „Code“ (Text-Ansicht). Entfernt WordPress das `<script>`, bleibt die Tabelle auch auf dem Handy offen; sonst funktioniert alles. Die Zeile mit den vier Raumkarten bekommt die Klasse `q45-raumreihe` (Zeileneinstellungen → Erweitert → CSS-Klasse); sie ordnet die Karten zu 4 nebeneinander ab 1160 px, 2 × 2 darunter und untereinander unter 640 px, damit nie 3 + 1 entsteht.

## Farben und Schriften

Übernommen aus den Divi Global Colors und Button-Presets der Live-Seite:

| Rolle | Wert | Herkunft |
|---|---|---|
| Primär (Dunkelrot) | `#680909` | Divi Global Color „primary“ |
| Sekundär (Gold) | `#e09900` | Divi Global Color „secondary“ |
| Button | `#780000` | Button-Preset der Live-Seite |
| Button Hero | `#c1121f` | Button-Preset der Live-Seite |
| Dunkel | `#0e0c19` | Flächenton der Live-Seite |
| Text | `#0a0a0a` | Divi Global Color „heading“ |
| Heller Grund | `#f7f1f0` | aufgehellter Ton aus dem Logo (`#e6d4d3`) |

Schriften: Cormorant Garamond (Überschriften), Proza Libre (Text), beide bereits im Theme eingebunden.

## Wohin mit Title, Meta-Description, Open Graph und JSON-LD?

Diese Angaben stehen nur in `index.html`, nicht im Code-Modul.

- **Title und Meta-Description:** im SEO-Plugin (Rank Math oder Yoast) an der Startseite eintragen.
  - Title: `Eventlocation Berlin-Charlottenburg im 20er-Stil | Queens 45 BC`
  - Description: `Eventlocation in Berlin-Charlottenburg im Stil der Goldenen 20er: Ballsaal für bis zu 300 Gäste, Champagner-Bar & Salon. Jetzt unverbindlich anfragen.`
- **Open Graph:** erzeugt das SEO-Plugin automatisch; dort nur das Vorschaubild wählen.
- **JSON-LD (`EventVenue`):** entweder über das Schema-Modul des SEO-Plugins oder den `<script type="application/ld+json">`-Block aus `index.html` in Divi → Theme-Optionen → Integration → „Code in den `<head>` einfügen“ kopieren.

## Design-Überarbeitung (Dezember 2026)

Geprüft mit dem Skill `apple-design` (nur die plattformneutralen Grundlagen: Barrierefreiheit, Farbe, Typografie, Layout, Texte).

- **Fokusring:** Gold auf Weiß hatte nur 2,4:1 (nötig 3:1). Jetzt Dunkelrot auf hellem Grund (12,9:1), Gold nur auf dunklem Grund (5,4:1 bis 8,0:1).
- **Kapazitäts-Tabelle:** Auf dem Handy erscheint jeder Raum als Karte mit beschrifteten Werten statt einer 620 px breiten Tabelle zum Querscrollen.
- **Navigation:** Größere Klickfläche der Menüpunkte.
- **Buttons:** Kein Umweg mehr über den Anfrage-Bereich; Beschriftungen sagen, wohin der Klick führt. Die zwei Buttons unter „Ausstattung“ sind entfallen, weil die Anfrage-Sektion direkt folgt.
- **Dachzeilen:** Nur noch im Hero und bei „Seit Mai 2000“. Die übrigen wiederholten nur die Überschrift.
- **Rot nur für die Anfrage:** Die Geschichte-Sektion hat jetzt den hellen Grund. Vorher folgten zwei rote Flächen aufeinander, und der Anfrage-Bereich hob sich nicht ab.
- **Ausstattung zusammengelegt:** Catering und Technik stehen als zwei kompakte Blurbs in der Sektion „Anlässe“. Die eigene Sektion entfällt; die Seite hat jetzt 7 Sektionen, Hell und Weiß wechseln sich ab.
- **Vier Raumkarten:** Grüner Salon und Destille haben je eine eigene Karte mit Foto aus der Mediathek. Die Buttons in den Karten sind kompakter und bleiben bei jeder Breite einzeilig (geprüft von 320 bis 1920 px in 10-px-Schritten).
- **Foto Champagner-Bar korrigiert:** Das bisherige Bild (`2026/10/Bild-2.jpeg`, grüne Stühle) zeigte den Grünen Salon. Jetzt: `2026/12/Champagne-Bar-scaled.jpg`. Damit ist auch das Bild mit dem Fotografen-Wasserzeichen von der Startseite verschwunden.
- **Anfrage-Button:** „Jetzt Wunschtermin anfragen“ heißt nun „Wunschtermin anfragen“; das Füllwort ließ den Button auf kleinen Handys umbrechen.
- **Kapazitäten aufklappbar:** Die Tabelle steckt in einem aufklappbaren Bereich (`<details>`). Am Desktop ist er offen, auf dem Handy (bis 640 px) zugeklappt; das spart dort etwa 1100 px Scrollweg. Die Gästezahl beim Stehempfang steht ohnehin in jeder Raumkarte. Ohne JavaScript bleibt die Tabelle überall offen.
- **Hochzeitsbild auf dem Handy:** im Querformat 3 : 2 statt 4 : 5, damit es nicht fast eine ganze Bildschirmhöhe einnimmt.

### Verwendete Raumfotos (Mediathek, Dezember 2026)

| Karte | Mediathek-Datei (ID) | im Code-Modul eingebunden als | Vorschau |
|---|---|---|---|
| Champagner-Bar | `Champagne-Bar-scaled.jpg` (225) | `Champagne-Bar-1024x683.jpg` | `bilder/champagner-bar.webp` |
| Grüner Salon | `Gruenersalon1-scaled.jpg` (220) | `Gruenersalon1-1024x683.jpg` | `bilder/gruener-salon.webp` |
| Destille | `Destille-Barbereich.jpg` (231) | `Destille-Barbereich.jpg` | `bilder/destille.webp` |

Beim Nachbau im Builder diese Bilder im Bild-Modul aus der Mediathek wählen; Divi gibt dann automatisch passende Größen aus.

## Vor dem Livegang prüfen

- **Foto Champagner-Bar auf der Live-Seite:** Dort ist der Champagner-Bar noch das Foto des Grünen Salons (`Bild-2.jpeg`, mit Fotografen-Wasserzeichen) zugeordnet. Mit dem neuen Entwurf entfällt es; falls es anderswo genutzt wird, Nutzungsrecht klären.
- **Destille, Fläche:** Auf der Website steht keine m²-Angabe, deshalb nennt die Karte keine.
- **Großer Saal, Steh-Sitz-Kombination:** Auf der Website steht keine Zahl, in der Tabelle steht „auf Anfrage“.
- **Buttons:** Es gibt noch keine eigenen Raumseiten. „Hochzeit im Großen Saal“ führt zur Hochzeitsseite, alle Anfrage-Buttons direkt zur Kontaktseite. Sobald es Raumseiten gibt, die Raum-Buttons dorthin umstellen.
- **Links:** Sie zeigen auf die heutigen Adressen (`?page_id=141`, `?page_id=183`, `?page_id=128`). Nach der Umstellung der Permalinks anpassen.

## Hochzeitsseite (`page_id=141`, Dezember 2026)

| Datei | Zweck |
|---|---|
| `hochzeit.html` | Vorschau mit Kopf, Fuß, SEO-Tags und FAQ-JSON-LD. Nutzt dasselbe CSS wie die Startseite plus einen Ergänzungsblock am Ende. |
| `hochzeit-divi-code-modul.html` | Nur der Seiteninhalt (8 Sektionen) plus `<style>`, Bilder aus der Mediathek. |
| `bilder/tafeln-im-saal.webp`, `bilder/saal-buehne-licht.webp` | Neu, aus `2026/10/Tafeln-im-Saal.jpeg` und `2026/10/Runde-Tische-Palmen.jpeg`. |

### Was sich gegenüber der Live-Seite ändert

- **Kaputtes behoben:** Das englische Formular (Name, Email Address, Message, Submit), die Überschrift „Address“ und die Links `mailto:#` und `#` („Folgen“) sind ersetzt durch eine Anfrage-Sektion mit Button zur Kontaktseite und die Kontaktzeile der Startseite. Die Buttons der Live-Seite haben kein Linkziel; jetzt führen alle zur Kontaktseite.
- **Fehlendes Bild:** Neben „Charlottenburger Festsäle mit Geschichte“ stand ein leerer grauer Platzhalter (800 × 800). Jetzt steht dort das Foto des Eingangs.
- **Kapazitäts-Tabelle:** Der Große Saal fehlte, obwohl er der Hauptraum ist (Zahlen stammen aus den FAQ der Live-Seite). Die vier Füllspalten „Räume kombinieren“, „Bestuhlungsarten“, „Feierablauf“ und „Planungshinweise“ entfallen; ihr einziger Fakt (Champagner-Bar und Grüner Salon zusammen ca. 210 m²) steht im Hinweis unter der Tabelle. Aufklappbar wie auf der Startseite.
- **Überschriften:** Vorher zwei H1, eine H4 vor der H1 und H3/H4/H5 durcheinander. Jetzt eine H1, darunter H2 je Sektion und H3 für Karten und Fragen.
- **Raumkarten:** Destille, Grüner Salon und Champagner-Bar mit Foto in der Reihenfolge des Abends (Empfang, Lounge, Ausklang). Drei nebeneinander, unter 861 px untereinander.
- **Großer Saal:** Die Kennzahlen (300 / 180 / 120 Gäste, 9,60 m) stehen als Liste neben dem Bild statt im Fließtext.
- **Technik:** Vier Blurbs ohne die vier Buttons „Bühne anfragen“, „Ton besprechen“, „Licht planen“, „Feier gestalten“. Alle führten zum selben Ziel; ein Anfrage-Button folgt weiter unten.
- **Häufige Fragen:** Aufklappbar (`<details>`), Antworten unverändert in der Sache, „qm“ einheitlich als „m²“. Im Builder alternativ je Frage ein Modul „Umschalten“ (Toggle).
- **Title und Description:** Die Live-Description ist abgeschnittener Fließtext („…Vor einer Bühne mit&hellip;“). Neu, im SEO-Plugin eintragen:
  - Title: `Hochzeitslocation Berlin im 20er-Stil | Queens 45 BC`
  - Description: `Hochzeit im Stil der Goldenen 20er in Berlin-Charlottenburg: Ballsaal mit Bühne für bis zu 300 Gäste, Empfang in Destille oder Champagner-Bar. Jetzt anfragen.`
- **FAQ-JSON-LD:** steht in `hochzeit.html`. Google zeigt FAQ-Rich-Results seit 2023 nur noch für Behörden- und Gesundheitsseiten; das Markup hilft trotzdem KI-Suchen beim Verstehen. Einbinden über das SEO-Plugin oder Divi → Theme-Optionen → Integration (nur für diese Seite).

### Im Builder nachbauen

| Nr. | Sektion | Spalten | Module |
|---|---|---|---|
| 1 | Hero | 4_4 | Text, Überschrift (H1), Text, Button |
| 2 | Großer Saal | 1_2 + 1_2 | Bild / Überschrift, Text, Text mit `<dl>` (Klasse `q45-fakten`) |
| 3 | Räume | 4_4, dann 1_3 × 3, dann 4_4 | Überschrift, Text / je Bild, Überschrift (H3), Text, Text / Text mit Tabelle, Button |
| 4 | Technik | 1_2 + 1_2 | Überschrift, 4 × Blurb (Spalte mit Klasse `q45-zweier`) / Bild; Zeile mit Klasse `q45-bild-oben`, damit das Bild unter 900 px über dem Text steht |
| 5 | Geschichte | 1_2 + 1_2 | Bild / Text, Überschrift, Text |
| 6 | Häufige Fragen | 4_4 | Überschrift, Text mit 6 × `<details>` (Sektion mit Klasse `q45-faq`) |
| 7 | Anfrage | 4_4 | Überschrift, Text, Button |
| 8 | Kontakt | 1_3 × 3 | je Blurb |

Die Zeile mit den Raumkarten bekommt die Klassen `q45-raumreihe q45-drei`. Die Dachzeile im Hero im Text-Modul (Reiter „Code“) so eintragen: `<span>Hochzeitslocation in <span class="q45-nur-breit">Berlin-</span>Charlottenburg</span>`. Auf dem Handy entfällt „Berlin-“, sonst bräche die Zeile am Bindestrich um. Das Ergänzungs-CSS (Block „Hochzeitsseite“ am Ende des `<style>`) gehört ebenfalls nach Divi → Theme-Optionen → Benutzerdefiniertes CSS.

**Geprüft:** 320–1920 px in 10-px-Schritten: kein Querscrollen, keine umbrechenden Buttons, Karten nie 2 + 1, Unterzeilen höchstens zwei Zeilen, Fließtext in den Karten auf gleicher Höhe, keine abgeschnittenen Überschriften.

**Offen:** Die Gold-Schrift für die Live-Tabelle (CSS-Snippet aus dem Chat) wird mit diesem Entwurf überflüssig, weil die alte 6-Spalten-Tabelle entfällt.
