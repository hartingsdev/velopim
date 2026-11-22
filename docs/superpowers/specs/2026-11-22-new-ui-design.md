# Neue Oberfläche für velopim (in Arbeit)

Status: Entscheidungen werden gesammelt. Noch nicht freigegeben, noch kein Plan.

## Ziel
Eine schöne, einfache Oberfläche, die gern benutzt wird. Sie ist für den Alltag des Betreibers gebaut und gehört zum MVP. Auslöser war das Review aller Ansichten am 22.11.2026: zu viel Technik-Sprache, keine Fotos, abgeschnittene Tabellen, schlecht auf dem Handy, Alltag und Einrichtung vermischt.

Alltag des Betreibers: morgens im Büro am großen Bildschirm zuerst neue Aufgaben durchgehen und entscheiden, dazu eine Übersicht über die Produkte.

## Neue Anforderungen
- Eigene Aufgaben anlegen (ohne Import), zum Beispiel „Fotos fürs Lastenrad, bis Freitag“, optional mit einem Produkt verknüpft.
- Eigene Produkte anlegen und pflegen, die nicht von einem Lieferanten kommen (Gebrauchträder, Eigenaufbauten).
- Sammelfreigabe: mehrere Aufgaben markieren und gemeinsam entscheiden.

## Entscheidungen

### Grundlayout
- Seitenleiste links, ein- und ausklappbar. Sie klappt sich selbst ein, wenn eine Detailspalte aufgeht oder das Fenster schmal ist. Der Zustand wird gemerkt.
- Inhalt von oben nach unten: Zeichen, Suche (Strg+K), Trennlinie, Aufgaben (mit Zähler der offenen), Produkte, Freiraum, Shop-Status (grün mit Uhrzeit des letzten Abgleichs, rot mit Anzahl der Fehler, Klick führt zu den Fehlern), Trennlinie, Einrichtung und Einklappen in einer Zeile.
- Eingeklappt: dieselben Symbole an derselben Stelle. Die Einrichtung wird eingeklappt nicht gezeigt. Der Zähler wird zum Abzeichen, der Shop-Status zum farbigen Punkt am Shop-Symbol.
- Gerüst jeder Seite: Kopf mit Titel und höchstens einer klar benannten Hauptaktion, optional eine Unterleiste, optional eine Detailspalte rechts.
- Handy: Leiste unten (Aufgaben, Produkte, Suche, Mehr). Die Einrichtung liegt unter „Mehr“.
- Der Reiter „Shopify“ verschwindet aus dem Alltag: Sein Status steht in der Seitenleiste, seine Einstellungen kommen in die Einrichtung.

### Aufgaben-Seite (Variante A)
- Liste mit Detailspalte. Jede Zeile zeigt Kästchen zum Markieren, Foto, Name, das Wichtigste in einem Satz und die Art der Aufgabe als Etikett.
- Unterleiste: Themen (Alle, Neue Modelle, Preise, Meine …), bezogen auf offene Aufgaben. Rechts sitzen „In Liste suchen“ und ein Umschalter für Zurückgestellte und Erledigte.
- Nach einer Entscheidung springt die Auswahl zur nächsten Aufgabe. Bedienung per Tastatur ist möglich.
- Die Detailspalte richtet sich nach der Art der Aufgabe. Die Knöpfe sagen, was passiert:
  - Neues Modell: Foto, Größen mit Lieferbarkeit, EK und eigenem Preis (Vorschlag aus der Kalkulation), „Im Shop: ein Rad mit Größenauswahl. Ändern“ (ersetzt „Eigene Produkte je …“). Knöpfe „Ins Sortiment“, „Nicht aufnehmen“, „Später“.
  - Einkaufspreis geändert: bisher und neu für EK, eigenen Preis und Marge, dazu Verkäufe im Shop. Knöpfe „Neuen Preis übernehmen“, „Preis halten“.
  - Wieder lieferbar und andere Verfügbarkeiten: nur zur Info. Knöpfe „Gesehen“, „Rad öffnen“.
  - Fehler im Shop: verständliche Ursache. Knöpfe „Ohne das Bild übertragen“, „Noch mal versuchen“.
  - Fehler in der Lieferung: gruppiert in Alltagssprache. Knöpfe „Gesehen“, „Liste an Hartje schicken“.
  - Eigene Aufgabe: Termin, verknüpftes Rad. Knöpfe „Erledigt“, „Bearbeiten“, „Später“.
- Sammelfreigabe: Sobald Zeilen markiert sind, erscheint unten eine Leiste. Ihre Knöpfe passen sich der Art der markierten Aufgaben an.
- Leerer Zustand: „Nichts mehr offen“ mit der nächsten Lieferung und den Zurückgestellten.
- Handy: dieselbe Seite als Karten.

### Produkt-Übersicht (Variante B)
- Tabelle mit Fotospalte: Rad (mit Lieferant oder „eigenes“), Größen, Preis, Marge, Zustand. Die Spalten lassen sich sortieren.
- Unterleiste: Alle, Im Shop, Entwurf, Ohne Preis, Eigene, rechts „In Liste suchen“. Hauptaktion „Produkt anlegen“.
- Ein Klick auf ein Rad öffnet seine Produktseite.

### Produktseite (Unterseiten)
- Kopf: Brotkrume, Name, Zustand, „Im Shop ansehen“, „Speichern“ (sichert alle Unterseiten auf einmal).
- Unterseiten: Übersicht, Fotos, Texte, Größen und Preise, Lieferant, Verlauf.
- Übersicht: links eine Zusammenfassung von Fotos, Texten und Größen und Preisen mit Links zum Bearbeiten. Rechts eine Spalte mit Shop-Status samt „Aus dem Shop nehmen“, Lieferant, Notizen (nur intern) und den letzten Änderungen.
- Größen und Preise über die volle Breite: Größe, Farbe, eigene Artikelnummer, Lieferbarkeit, EK, UVP, eigener Preis, Streichpreis, Marge, „Größe hinzufügen“, Aufteilung im Shop.
- Herkunft je Feld: „von Hartje“ oder „von dir geändert“.
- Beschreibung in einem Textfeld mit Fett, Kursiv und Liste statt rohem HTML. Fotos lassen sich ordnen, eigene kommen hinzu.

### Anlegen
- Aufgabe anlegen (Variante C): Das Formular öffnet in der rechten Spalte der Aufgaben-Seite. Felder: Titel, Termin, Rad (optional), Notiz.
- Produkt anlegen (Variante B): Schritt für Schritt (Fotos; Name und Marke; Größen und Preise; Prüfen). Ergänzung von Claude: Der erste Schritt fragt „Leer oder Kopie von …“. Gespeichert wird als Entwurf.

### Suche (Variante A)
- Strg+K oder Klick auf die Lupe öffnet ein Fenster in der Mitte. Ergebnisse erscheinen beim Tippen, gruppiert: Produkte, Aufgaben, „Bei Hartje, noch nicht im Sortiment“, Aktionen (z. B. „Produkt anlegen“, „Kalkulation öffnen“).
- Bedienung mit Pfeiltasten und Enter, Esc schließt. Treffer werden hervorgehoben.
- Gibt es mehr Treffer, führt „Alle Treffer zeigen“ zu einer Ergebnisseite.

### Einrichtung: Aufbau (Variante A)
- Eine Seite wie Aufgaben und Produkte. Die Bereiche stehen in der Unterleiste: Lieferanten, Regeln, Kalkulation, Importe, Shop.

### Einrichtung: Lieferanten (Kombination C, A, B)
- Neuer Lieferant: Assistent in fünf Schritten. 1. Art der Quelle (Datei, DST, veloconnect), 2. Beispiel laden bzw. Zugang prüfen, 3. Felder zuordnen mit Live-Vorschau, 4. Verfügbarkeit, 5. was übernommen wird und fertig.
- Bestehender Lieferant: Unterseiten wie beim Produkt. Übersicht (letzte Lieferungen, ein Beispielartikel „wie velopim ihn versteht“, rechts Quelle und Übernahme), dann Quelle und Abruf, Zuordnung der Felder, Verfügbarkeit, Was übernommen wird.
- Zuordnung der Felder: links „In der Datei“ → „Bei velopim“. Rechts die Live-Vorschau eines echten Artikels der letzten Lieferung, nicht zugeordnete Felder sind markiert, eine andere Zeile lässt sich wählen.
- „Quelle und Abruf“ kann mehrere Quellen eines Lieferanten zeigen (Hartje: DST für den Katalog, veloconnect für Preise und Lieferbarkeit). Das hängt an der offenen Anbindungsentscheidung.
- Kopf: „Jetzt abholen“ und „Speichern“.

### Einrichtung: Regeln (Variante A)
- Jede Regel ist ein lesbarer Satz mit anklickbaren Teilen: „Wenn der [EK steigt] bei [Hartje] um [bis 5 %], [automatisch übernehmen].“ Ein Schalter schaltet sie an und aus. „Regel“ legt eine neue an.
- Begriffe wie „Schutzregel“ oder „genaueste passende Regel“ erscheinen nicht in der Oberfläche. Die Vorrangregeln bleiben im Hintergrund.

### Einrichtung: Kalkulation (Variante A mit Rechner)
- Regeln als Sätze, von genau nach allgemein: „Für [Cube]: EK × [1,7], zzgl. MwSt., auf [,99], höchstens UVP.“
- Jede Regel klappt auf zu einem Rechner bzw. Simulator. Mit einem echten Rad (wählbar) oder einem eingetippten EK rechnet er Schritt für Schritt vor (EK × Faktor, + MwSt., Rundung, UVP-Grenze). Ändert man eine Einstellung, ändert sich das Ergebnis sofort, bevor gespeichert wird.

### Einrichtung: Importe (Variante A)
- Zeitleiste aller Lieferungen von neu nach alt, je eine Zeile in Alltagssprache („3 neue Räder, 12 Änderungen“, „7 Artikel mit Fehlern“) mit farbigem Punkt.
- Angehaltene Lieferungen stehen oben mit Erklärung und den Knöpfen „Ist richtig, übernehmen“ und „Verwerfen“.
- „Datei hochladen“ für den Import von Hand.

### Einrichtung: Shop (Variante A)
- Eine Zustandsseite: Verbindung (Shopname, Testshop-Hinweis in Alltagssprache, letzter Abgleich, Anzahl Räder), „Jetzt abgleichen“, „Was würde übertragen?“ (heutige Vorschau). Darunter offene Fehler, ganz unten die seltenen Einstellungen (z. B. Lieferzeit-Feld).
- Keine Begriffe wie „Dry-Run“ oder Umgebungsvariablen.

## Noch offen
- Gestaltung: Farben, Schrift, Zeichen
- Neu für Backend und Daten: eigene Aufgaben, eigene Produkte, Fotos hochladen und ordnen, Verkäufe aus Shopify lesen (nur Stückzahlen, keine Kundendaten; Recht `read_orders`), Mail-Entwurf an den Lieferanten
