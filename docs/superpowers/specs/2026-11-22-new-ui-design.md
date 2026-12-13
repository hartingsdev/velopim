# Neue Oberfläche für velopim

Stand: 22.11.2026. Status: Freigegeben durch den Betreiber am 13.12.2026. Fragen aus der Prüfung durch einen unabhängigen Leser sind eingearbeitet.

Entstanden im Gespräch mit dem Betreiber, der jede Seite an Skizzen mit Varianten ausgewählt hat. Was ohne seine ausdrückliche Wahl ergänzt wurde, ist als **Entscheidung von Claude** markiert.

## 1. Absicht

velopim bekommt eine neue Oberfläche, die schön und einfach ist und gern benutzt wird. Sie ist Teil des MVP: velopim gilt erst als „im Einsatz“, wenn der Betreiber es jeden Morgen gern öffnet.

Auslöser war ein Review aller heutigen Ansichten (22.11.2026). Die Oberfläche ist aus Sicht des Systems gebaut, nicht aus Sicht des Arbeitstags:
- Technik-Sprache und englische Reste
- keine Fotos
- Aufgaben ohne klare Handlung
- widersprüchliche Anzeigen
- Alltag und Einrichtung vermischt
- abgeschnittene Tabellen
- auf dem Handy kaum nutzbar

**Alltag des Betreibers:** morgens im Büro am großen Bildschirm zuerst die neuen Aufgaben durchgehen und entscheiden, dazu eine Übersicht über die Produkte. Gelegentlich unterwegs auf dem Handy.

## 2. Ziele, Nicht-Ziele, Anti-Ziele

**Ziele**
- Aufgaben stehen im Mittelpunkt. Jede Aufgabe sagt in einem Satz, worum es geht, und ihre Knöpfe sagen, was passiert.
- Fotos überall, wo Räder vorkommen.
- Sprache für Menschen. Kein Technikbegriff, wo der Betreiber arbeitet. Durchgehend Deutsch, auch Datum, Zahlen und Dateiauswahl.
- Ein Bedienmuster für alle Seiten: Liste, Auswahl, rechts Detail bzw. Unterseiten mit Übersicht.
- Neue Funktionen: eigene Aufgaben, eigene Produkte, Sammelfreigabe, Fotos verwalten.
- Gut am Bürobildschirm, brauchbar auf dem Handy.
- Eigene, wiedererkennbare Gestaltung im Stil von Fahrrad-Ass.

**Nicht-Ziele**
- Keine Änderung an Import-Pipeline, Regel-Engine, Kalkulation oder Sync-Logik, außer wo die neuen Funktionen es verlangen (Abschnitt 7).
- Keine Anmeldung, keine Rollen, keine Gruppen. Das bleibt bei OIDC „später“.
- Keine Anbindung von DST oder veloconnect in diesem Vorhaben. Die Lieferantenseiten sind nur so gestaltet, dass sie diese Quellen später aufnehmen können.
- Kein Startbildschirm bzw. Dashboard. Der Einstieg ist die Aufgaben-Seite.

**Anti-Ziele** (wäre ein Fehlschlag, selbst wenn alles funktioniert)
- Die neue Oberfläche wirkt wie ein Baukasten-Admin aus Standard-Karten und Formularen.
- Sichtbare Begriffe wie „Dry-Run“, „HTML“, „.env“, „Importlauf“, „Schutzregel“, Feldnamen aus Dateien wie „model_year“, interne Kürzel wie „example“.
- Eine Aktion löst etwas aus, ohne dass der Knopf es ankündigt (heute zum Beispiel: „Regel anlegen“ mit vorausgefüllten Werten legt sofort eine Regel an).
- Abgeschnittene Inhalte oder Tabellen, die nur seitlich scrollbar sind, wo eine andere Darstellung möglich wäre.
- Interne Daten (Notizen, EK, Marge, Lieferanteninfos) gelangen zu Shopify.

## 3. Rahmenbedingungen

- **Tech-Stack bleibt:** React mit TypeScript und Vite in `web/`, Ausgabe per `go:embed` im Go-Binary, zur Laufzeit kein Node. JSON-API unter `/api`.
- **Bestehende Leitplanken gelten weiter** (CLAUDE.md): nie in den Live-Shop schreiben, Sync nur aus der Projektion, Zugangsdaten nur in der `.env`, kein handgeschriebenes SQL im Go-Code, Tests für Regel-Engine, Normalisierung, Kalkulation, Gruppierung und Sync-Diff.
- **Kein Login:** velopim läuft auf localhost. Die Oberfläche kennt einen Nutzer.
- **Deutsch:** Sprache der Oberfläche ist Deutsch, Code und Bezeichner bleiben Englisch.
- **Fotos für Shopify:** Shopify lädt Bilder über eine Adresse. Eine Adresse auf localhost erreicht Shopify nicht. Eigene Fotos müssen deshalb über die Upload-Schnittstelle von Shopify gehen (staged uploads) oder einen anderen öffentlich erreichbaren Weg.
- **Betrieb auf einem VPS** (Vorgabe des Betreibers). So erreicht das Handy velopim. Der Betrieb auf dem VPS ist ein eigenes Vorhaben und nicht Teil dieses Entwurfs. Voraussetzung dafür: Der Zugriff ist von außen geschützt, entweder durch Authentik als vorgeschalteter Proxy oder durch ein privates Netz. velopim selbst bleibt ohne eigene Anmeldung. Bis dahin gilt [20](../../decisions/0020-no-login-localhost.md).

## 3a. Weg eines Rads in den Shop
Nach [33](../../decisions/0033-two-steps-into-the-shop.md), Wahl des Betreibers:
- **„Ins Sortiment“** (Aufgabe „Neues Modell“, Sammelfreigabe, Suche): legt das Produkt nur in velopim an, Zustand „Entwurf“. Shopify bleibt unberührt.
- **„In den Shop“** (Produktseite): überträgt das Produkt zu Shopify, sofort sichtbar.
- **„Aus dem Shop nehmen“:** in Shopify wieder unsichtbar.
- Die Aufgabe „Veröffentlichen“ entfällt.
- **Zustände in der Oberfläche:** Entwurf (nur in velopim), Im Shop, Nicht lieferbar, Ohne Preis.

## 3b. Eigene Änderungen und Lieferantenänderungen
Nach [34](../../decisions/0034-own-edits-win.md), Wahl des Betreibers:
- Was der Betreiber an Texten und Fotos geändert hat, wird nie still überschrieben.
- Ändert der Lieferant ein solches Feld, entsteht eine Aufgabe „Hartje hat den Text geändert“ mit vorher und nachher. Knöpfe: „Text von Hartje übernehmen“, „Meinen behalten“, „Neu formulieren lassen“. Bei „Neu formulieren lassen“ schreibt das Textmodell aus dem neuen Lieferantentext einen Vorschlag, der die bisherigen Abweichungen des Betreibers berücksichtigt. Gespeichert wird erst nach Prüfung. Ohne `ANTHROPIC_API_KEY` fehlt dieser Knopf.
- Neue Lieferantenfotos werden hinten angefügt. Reihenfolge, ausgeblendete und eigene Fotos bleiben.

## 4. Grundlayout

### Seitenleiste
- Links, ein- und ausklappbar. Sie klappt sich selbst ein, wenn eine Detailspalte aufgeht oder das Fenster schmal ist. Den Zustand von Hand merkt sich velopim im Browser.
- **Reihenfolge von oben nach unten**, in beiden Zuständen an derselben Stelle:
  1. Zeichen (Fahrrad-Symbol, schwarz-weiß wie das Fahrrad-Ass-Logo) mit dem Wort „velopim“
  2. Suche, ausgeklappt als Feld mit Hinweis „Strg K“
  3. Trennlinie
  4. Aufgaben mit Zähler der offenen
  5. Produkte
  6. Freiraum
  7. Shop-Status: Shop-Symbol, ausgeklappt mit „Shop, 07:02“ und grünem Punkt bzw. rot mit „2 Fehler beim Abgleich“. Ein Klick führt zur Einrichtung „Shop“ bzw. zu den Fehlern.
  8. Trennlinie
  9. Einrichtung und Einklapp-Knopf in einer Zeile
- **Eingeklappt:** nur Symbole. Der Zähler wird zum Abzeichen am Aufgaben-Symbol, der Shop-Status zum farbigen Punkt am Shop-Symbol. Die **Einrichtung wird eingeklappt nicht gezeigt**. Darunter sitzt nur der Ausklapp-Knopf.

### Seitengerüst
Jede Seite hat:
- einen Kopf mit Titel (bei Unterseiten als Pfad, z. B. „Produkte / Trekking 5.4 Wave“) und höchstens einer klar benannten Hauptaktion („Aufgabe anlegen“, „Produkt anlegen“, „Speichern“)
- optional eine Unterleiste mit Bereichen bzw. Unterseiten, rechts davon optional „In Liste suchen“ und Umschalter
- optional eine Detailspalte rechts

### Handy
- Unten eine Leiste mit Aufgaben, Produkte, Suche und „Mehr“. Die Einrichtung liegt unter „Mehr“.
- Die Unterleisten lassen sich seitlich wischen, zweispaltige Seiten werden einspaltig.

## 5. Seiten

### 5.1 Aufgaben (Einstieg)
**Liste mit Detailspalte.**
- **Unterleiste:** Themen mit Zählern, immer bezogen auf offene Aufgaben: Alle, Neue Modelle, Preise, Meine sowie weitere Themen nach den vorhandenen Aufgabenarten. Rechts „In Liste suchen“ und ein Umschalter „Offen / Zurückgestellt / Erledigt“.
- **Zeile:** Kästchen zum Markieren, Foto (bzw. Symbol bei Aufgaben ohne Rad), Name, das Wichtigste in einem Satz (z. B. „EK +40 €, Preis 1.299 → 1.339 €“), Etikett für die Art (Neu, Preis, Lieferbar, Meine, Daten, Shop).
- **Auswahl:** Ein Klick öffnet die Detailspalte, die Seitenleiste klappt ein. Nach einer Entscheidung springt die Auswahl zur nächsten Aufgabe.
- **Tastatur:** Pfeiltasten wählen, Enter öffnet. Für jede Hauptentscheidung gibt es eine Taste. Die Belegung legt der Bauende fest, sie wird im Detail angezeigt.
- **Detailspalte je Art der Aufgabe.** Knöpfe nennen, was passiert:

  | Art | Inhalt | Knöpfe |
  |---|---|---|
  | Neues Modell | Foto, Name, Modelljahr, Farbe. Tabelle der Größen mit Lieferbarkeit, EK und „Dein Preis“ (Vorschlag aus der Kalkulation, änderbar). Zeile „Im Shop: ein Rad mit Größenauswahl. Ändern“ statt der heutigen Trennmerkmal-Kästchen. | Ins Sortiment · Nicht aufnehmen · Später |
  | Einkaufspreis geändert | Satz „Hartje verlangt 40 € mehr …“. Bisher und neu für EK, eigenen Preis (änderbar) und Marge. Verkaufszahlen erst nach dem Livegang (**Entscheidung von Claude**: der Testshop hat keine echten Bestellungen). | Neuen Preis übernehmen · Preis halten |
  | Verfügbarkeit (z. B. wieder lieferbar) | Was sich geändert hat und was jetzt im Shop steht. „Nur zur Info, nichts zu entscheiden.“ | Gesehen · Rad öffnen |
  | Fehler im Shop | Verständliche Ursache, was trotzdem übertragen wurde. | Kontextabhängig, z. B. Ohne das Bild übertragen · Noch mal versuchen |
  | Fehler in der Lieferung | Zeitpunkt, Anzahl, gruppiert in Alltagssprache („3 Räder ohne Strichcode (EAN)“) mit „ansehen“. | Gesehen · Liste an Hartje schicken |
  | Angehaltene Lieferung | Erklärung, warum angehalten. | Ist richtig, übernehmen · Verwerfen |
  | Eigene Aufgabe | Titel, Notiz, Termin, verknüpftes Rad (Link). | Erledigt · Bearbeiten · Später |
  | Lieferant hat selbst geänderten Text geändert (3b) | Vorher (dein Text), neu (Lieferant). | Text von Hartje übernehmen · Meinen behalten · Neu formulieren lassen |
  | Lieferantenfotos weggefallen (3b) | Welche Fotos, ob sie im Shop sind. | Entfernen · Behalten |

  Für Aufgabenarten, die hier nicht genannt sind (z. B. Änderungen an Texten, Bildern, UVP, EAN), gilt dasselbe Muster: Satz, vorher und nachher, Knöpfe „Übernehmen“ und „Nicht übernehmen“.
- **„Später“:** Zurückstellen wie heute die Wiedervorlage (morgen, in 3 Tagen, in einer Woche, Datum), Datum im deutschen Format.
- **Sammelfreigabe:** Sobald Zeilen markiert sind, erscheint unten eine Leiste („3 Preisänderungen markiert“). Ihre Knöpfe richten sich nach der Art der markierten Aufgaben: gleiche Art gibt deren Hauptentscheidung („Alle 3 übernehmen“, „Alle ins Sortiment“), gemischte Arten geben nur „Gesehen“ bzw. „Später“. Bei neuen Modellen gilt jeweils der vorgeschlagene Preis.
  - **Entscheidungen von Claude:**
    - „Alle markieren“ erfasst alle Aufgaben, die zum gewählten Thema und Suchbegriff passen, auch nicht geladene. Vor dem Ausführen zeigt velopim die Anzahl zur Bestätigung.
    - Neue Modelle ohne Preisvorschlag werden übersprungen und bleiben offen, mit Hinweis („12 ohne Preis übersprungen“).
    - Die Liste lädt beim Scrollen nach, statt bei 200 abzuschneiden.
- **Leer:** „Nichts mehr offen“ mit Zeitpunkt der nächsten erwarteten Lieferung und Anzahl der Zurückgestellten.
- **Aufgabe anlegen:** Die Hauptaktion öffnet das Formular in der rechten Spalte, also dort, wo sonst die gewählte Aufgabe steht. Felder: Titel (Pflicht), Termin, Rad (Suche über Produkte), Notiz. Eigene Aufgaben lassen sich später bearbeiten.
- **Handy:** dieselbe Seite als Karten, eine Karte je Aufgabe mit den Knöpfen darin.

### 5.2 Produkt-Übersicht
**Tabelle mit Fotospalte.**
- **Spalten:** Foto, Rad (Name, darunter Lieferant oder „eigenes“), Größen (Anzahl), Preis (Spanne, wenn uneinheitlich), Marge, Zustand (Im Shop, Entwurf, Nicht lieferbar, Ohne Preis). Spalten lassen sich sortieren.
- **Unterleiste:** Alle, Im Shop, Entwurf, Ohne Preis, Eigene. Rechts „In Liste suchen“.
- Ein Klick auf eine Zeile öffnet die Produktseite.
- **Hauptaktion:** „Produkt anlegen“.
- **Handy:** Liste mit Foto, Name, Preis, Zustand.

### 5.3 Produktseite
**Unterseiten.**
- **Kopf:** Pfad „Produkte / Name“, Zustand, „Im Shop ansehen“ (nur wenn im Shop), „Speichern“. Speichern sichert die Änderungen aller Unterseiten auf einmal. Beim Wechsel der Unterseite gehen ungespeicherte Änderungen nicht verloren, beim Verlassen der Seite fragt velopim nach.
- **Unterseiten:** Übersicht, Fotos, Texte, Größen und Preise, Lieferant (bei eigenen Produkten entfällt sie), Verlauf.
- **Übersicht:** zwei Spalten.
  - Links Fotos (Vorschau, „Alle N“), Texte (Name, Anfang der Beschreibung, „Bearbeiten“) sowie Größen und Preise (Größe, Lieferbar, Preis, Marge, „Bearbeiten“).
  - Rechts „Im Shop“ (Zustand, letzter Abgleich, „In den Shop“ bzw. „Aus dem Shop nehmen“, siehe 3a), Lieferant (Kurzinfo), Notizen (nur intern, mit dem Hinweis „Nur für dich, nie im Shop“), „Zuletzt geändert“ (zwei bis drei Einträge).
- **Fotos:** alle Fotos groß. Reihenfolge per Ziehen ändern, eigene hochladen, einzelne ausblenden. Herkunft je Foto („von Hartje“, „eigenes“).
- **Texte:** Name im Shop, Beschreibung in einem Texteditor mit Fett, Kursiv, Liste und Absatz statt rohem HTML. Herkunft je Feld („von Hartje“, „von dir geändert“).
- **Größen und Preise:** volle Breite. Spalten Größe, Farbe, eigene Artikelnummer, Lieferbarkeit, EK, UVP, Dein Preis, Streichpreis, Marge. Preise direkt editierbar. „Größe hinzufügen“ bei eigenen Produkten. Darunter die Aufteilung im Shop („Im Shop: ein Rad mit Größenauswahl. Ändern“).
- **Eigene Produkte:**
  - Die Lieferbarkeit stellt der Betreiber je Größe von Hand ein (Wahl des Betreibers): „Auf Lager“, „Lieferbar in X bis Y Tagen“, „Lieferbar ab Datum“, „Nicht lieferbar“.
  - Größen sind optional. Ein eigenes Produkt kann auch nur eine Ausführung haben, etwa Zubehör oder eine Inspektion (**Entscheidung von Claude**).
  - EK ist optional. Ohne EK keine Marge.
- **Lieferant:** zugeordnete Lieferantenartikel, was der Lieferant zuletzt geliefert hat, welche Daten übernommen werden.
- **Verlauf:** Tabelle Wann, Was, Änderung (vorher → nachher), Durch („dich“, „Hartje“, „Regel …“).
- **Handy:** Unterleiste wischbar, Übersicht einspaltig (rechte Spalte unter die linke).

### 5.4 Produkt anlegen
**Schritt für Schritt**, für eigene Produkte ohne Lieferant:
1. Leer oder Kopie von einem vorhandenen Rad (**Entscheidung von Claude**). Danach Fotos.
2. Name und Marke.
3. Größen und Preise.
4. Prüfen und als Entwurf speichern.

Danach öffnet die Produktseite. Gespeichert wird immer als Entwurf. In den Shop kommt es erst über „In den Shop“.

### 5.5 Suche
**Fenster in der Mitte.**
- Strg+K oder Klick auf die Lupe öffnet es. Ergebnisse erscheinen beim Tippen, gruppiert in Produkte, Aufgaben, „Bei Lieferanten, noch nicht im Sortiment“ und Aktionen („Produkt anlegen“, „Aufgabe anlegen“, die Bereiche der Einrichtung).
- Pfeiltasten und Enter, Esc schließt. Der Suchbegriff wird in den Treffern hervorgehoben.
- „Alle Treffer zeigen“ führt zu einer Ergebnisseite mit denselben Gruppen.
- Ein Treffer unter „Bei Lieferanten, noch nicht im Sortiment“ öffnet dieselbe Ansicht wie die Aufgabe „Neues Modell“, mit „Ins Sortiment“. Das gilt auch für früher abgelehnte Modelle (**Entscheidung von Claude**).

### 5.6 Einrichtung
Eine Seite wie die anderen, **mit Unterleiste:** Lieferanten, Regeln, Kalkulation, Importe, Shop.

**Lieferanten**
- **Liste:** je Lieferant Name, Quelle, letzte Lieferung, Zustand. Hauptaktion „Lieferant anlegen“.
- **Lieferant anlegen:** Assistent in fünf Schritten.
  1. Art der Quelle (Datei; DST und veloconnect sind sichtbar, aber als „bald“ gekennzeichnet, solange sie nicht gebaut sind)
  2. Beispieldatei laden bzw. Abrufadresse
  3. Felder zuordnen mit Live-Vorschau
  4. Verfügbarkeit
  5. Was übernommen wird, fertig
- **Bestehender Lieferant:** Unterseiten.
  - **Übersicht:** letzte Lieferungen, ein Beispielartikel „wie velopim ihn versteht“, rechts Quelle und Übernahme.
  - **Quelle und Abruf:** Adresse, Abstand, Anmeldung. Weiterhin nur Namen von Umgebungsvariablen mit `VELOPIM_FETCH_`, aber erklärt statt als Fachbegriff. Kann später mehrere Quellen je Lieferant zeigen.
  - **Zuordnung der Felder:** links „In der Datei“ → „Bei velopim“, rechts Live-Vorschau eines echten Artikels der letzten Lieferung. Nicht zugeordnete Felder sind markiert, eine andere Zeile lässt sich wählen.
  - **Verfügbarkeit:** die Regeln als verständliche Sätze, Namen auf Deutsch.
  - **Was übernommen wird:** die Nutzungsrichtlinie (Bilder, Texte, Preise, Merkmale; verwenden, nur intern, ignorieren) mit Ausnahmen je Marke.
  - **Kopf:** „Jetzt abholen“, „Speichern“.

**Regeln**
- Jede Regel ist ein Satz mit anklickbaren Teilen, z. B. „Wenn der [EK steigt] bei [Hartje] um [bis 5 %], [automatisch übernehmen].“ Dazu ein Schalter für an und aus.
- „Regel“ legt eine neue an, auch aus Vorlagen wie heute.
- Fachbegriffe wie „Schutzregel“ verschwinden aus der Oberfläche. Wo die Unterscheidung nötig ist, steht ein verständlicher Satz („gilt auch, wenn eine genauere Regel etwas anderes sagt“).

**Kalkulation**
- Regeln als Sätze, von genau nach allgemein: „Für [Cube]: EK × [1,7], zzgl. MwSt., auf [,99], höchstens UVP.“
- Jede Regel klappt auf zu einem **Rechner bzw. Simulator**: ein echtes Rad wählen oder einen EK eintippen. Der Rechner zeigt Schritt für Schritt EK × Faktor, + MwSt., Rundung und UVP-Grenze. Ändert man eine Einstellung, ändert sich das Ergebnis sofort, vor dem Speichern.
- Eine neue Regel wird nur über einen ausdrücklichen Knopf gespeichert. Nichts entsteht durch vorausgefüllte Felder.

**Importe**
- Zeitleiste aller Lieferungen von neu nach alt, je eine Zeile in Alltagssprache mit farbigem Punkt (grün ok, gelb mit Fehlern, rot fehlgeschlagen).
- Angehaltene Lieferungen stehen oben mit Erklärung und „Ist richtig, übernehmen“ bzw. „Verwerfen“.
- Ein Klick auf eine Lieferung zeigt Zusammenfassung und Datenprobleme in Alltagssprache. „Datei hochladen“ für den Import von Hand.

**Shop**
- Eine Zustandsseite.
  - **Verbindung:** Shopname; ein Hinweis, wenn es ein Testshop ist bzw. das Übertragen ausgeschaltet ist, in Alltagssprache; letzter Abgleich; Anzahl der Räder im Shop.
  - **Knöpfe:** „Jetzt abgleichen“ und „Was würde übertragen?“ (die heutige Vorschau).
  - Darunter die offenen Fehler, ganz unten die seltenen Einstellungen (z. B. das Lieferzeit-Feld).

## 6. Gestaltung: „Werkstatt“ in Fahrrad-Ass-Grün

- **Charakter:** ruhige, kühle Flächen, fast schwarze Schrift, ein einziger Akzent für das, was zu tun ist. Wirkt wie ein gutes Werkzeug.
- **Farben (hell):**

  | Rolle | Wert |
  |---|---|
  | Fläche | `#F2F3F1` (Kreidegrau) |
  | Karten, Detailspalte | `#FFFFFF` |
  | Schrift und Seitenleiste | `#1C211F` |
  | Zweitschrift | `#5E6A66` |
  | Akzent (Knöpfe, Auswahl, aktiver Reiter) | `#1E7B1E`, aus dem Shop-Grün `#228B22` abgeleitet und für Kontrast abgedunkelt |
  | Akzent hell | `#E3F1E3` |
  | Linien | `#DADDD9` |

  Dazu Zustandsfarben (Erfolg, Warnung, Fehler) passend abgestimmt, ohne zweiten Markenakzent.
- **Seitenleiste:** dunkel (`#1C211F`) mit hellen Symbolen. Das aktive Element ist hell hervorgehoben.
- **Akzent sparsam:** nur gewählte Zeile (Balken links), aktiver Reiter, Hauptaktion, Zeichen. Alles andere neutral.
- **Schrift:** Archivo (Überschriften halbfett, Text normal). Zahlen in Tabellen mit gleich breiten Ziffern. Die Schriftdateien liegen in velopim selbst, nicht bei Google, damit nichts von außen nachgeladen wird (**Entscheidung von Claude**).
- **Zeichen:** Fahrrad-Symbol weiß auf schwarzem Grund, in Anlehnung an das Fahrrad-Ass-Logo.
- **Dunkle Fassung:** folgt der Systemeinstellung (**Entscheidung von Claude**, angekündigt, aber nicht als Variante gezeigt).
- **Bewegung:** nur als Rückmeldung auf Handlungen (Detail öffnet sich, Zeile verschwindet nach Entscheidung). Keine Einblend-Effekte beim Laden.
- **Symbole:** eine einheitliche Umriss-Symbolfamilie, in den Skizzen Tabler Icons.

## 7. Was dafür im Backend nötig ist

Die Oberfläche braucht Daten und Funktionen, die es heute nicht gibt:

1. **Eigene Aufgaben:** Aufgaben ohne Aktion, mit Titel, Notiz, Termin und optional einem Produkt. Anlegen, bearbeiten, erledigen.
2. **Eigene Produkte:** Produkte und Varianten ohne Lieferantenartikel. Anlegen (auch als Kopie), Größen hinzufügen, eigene Artikelnummer wie bisher. Kalkulation und Shop-Sync müssen damit umgehen. Ohne EK keine Marge, der Preis kommt von Hand.
3. **Fotos verwalten:** eigene Fotos hochladen und in velopim ablegen, Reihenfolge und Sichtbarkeit je Produkt speichern, Herkunft je Foto. Übertragung zu Shopify über deren Upload-Schnittstelle (siehe Abschnitt 3). Die Projektion bleibt die einzige Quelle für den Sync.
4. **Sammelentscheidungen:** eine Entscheidung für mehrere Aufgaben auf einmal, nach IDs oder nach Filter (Thema und Suchbegriff), mit Ergebnis je Aufgabe. Dazu eine Aufgabenliste mit Nachladen statt fester Obergrenze.
5. **Aufgabenart „nur zur Info“:** „Gesehen“ schließt ohne Wirkung. Das gibt es heute schon für Verfügbarkeit und Datenprobleme, es heißt nur anders.
6. **Weg in den Shop (3a, [33](../../decisions/0033-two-steps-into-the-shop.md)):** „Ins Sortiment“ ohne Shopify. „In den Shop“ überträgt und macht sofort sichtbar, „Aus dem Shop nehmen“ macht wieder unsichtbar. Die Aufgabe „Veröffentlichen“ entfällt, bestehende werden aufgelöst.
6a. **Eigene Änderungen ([34](../../decisions/0034-own-edits-win.md)):** Herkunft je Text und Foto, eigenes Fotomodell (Herkunft, Position, Sichtbarkeit, stabiler Schlüssel je Lieferantenfoto). Neue Aufgabenarten für geänderte Lieferantentexte und weggefallene Lieferantenfotos. „Neu formulieren lassen“ über das vorhandene Paket `describe`.
6b. **Lieferbarkeit eigener Produkte:** von Hand je Variante. Die Projektion für Shopify muss sie statt der Lieferantendaten verwenden. Der Positivlisten-Test ([6](../../decisions/0006-shopify-projection-allowlist.md)) wird erweitert.
6c. **Ins Sortiment ohne Aufgabe:** Ein Produkt lässt sich direkt aus Lieferantenartikeln anlegen (Suche), auch nach früherer Ablehnung.
7. **Suche erweitert:** Lieferantenartikel, die noch nicht im Sortiment sind, und Aktionen. Ergebnisse gruppiert.
8. **Kalkulation simulieren:** Preis für einen gegebenen EK bzw. ein Rad mit einer (auch ungespeicherten) Regel berechnen, mit Zwischenschritten.
9. **Live-Vorschau der Zuordnung:** einen Rohdatensatz der letzten Lieferung mit einer (auch ungespeicherten) Zuordnung normalisieren. Die Vorschau einer Beispieldatei gibt es heute schon.
10. **Mail an den Lieferanten:** fertigen Mailtext mit den fehlerhaften Artikeln erzeugen und im Mailprogramm öffnen (`mailto:`). Kein Versand durch velopim.
11. **Lesbare Texte:** Datenprobleme, Aufgabensätze und Verlaufseinträge in Alltagssprache. Die Texte entstehen in der Oberfläche aus strukturierten Daten, nicht als fertige Sätze in der Datenbank (**Entscheidung von Claude**, damit Formulierungen ohne Migration änderbar bleiben).
12. **Shop-Status für die Seitenleiste:** letzter Abgleich, Anzahl offener Fehler.

## 8. Dem Bauenden überlassen

- Aufbau der Komponenten, Zustandsverwaltung, Datenabruf.
- Ob eine kleine Bibliothek für barrierearme Grundbausteine (Fenster, Menü, Befehlsfenster, Ziehen und Ablegen) genutzt wird. Sie muss leichtgewichtig sein und ohne Node zur Laufzeit auskommen.
- Wahl des Texteditors für die Beschreibung. Ausgabe muss bereinigtes HTML sein, das Shopify annimmt.
- Tastaturbelegung im Detail.
- Reihenfolge der Umsetzung. Empfehlung: Gestaltungsgrundlagen und Grundlayout zuerst, dann Aufgaben, Produkte, Produktseite, Suche, Einrichtung, zuletzt die neuen Funktionen aus Abschnitt 7, soweit sie nicht vorher gebraucht werden.
- Wie die heutige Oberfläche abgelöst wird (schrittweise oder auf einmal). Bedingung: Zu keinem Zeitpunkt fehlt eine Funktion, die es heute gibt.

## 9. Abnahme

- Jede Seite wird auf Desktop (1440 px) und Handy (390 px) per Screenshot geprüft, in heller und dunkler Fassung.
- Prüfung gegen die Anti-Ziele aus Abschnitt 2: keine Technikbegriffe, nichts abgeschnitten, keine Aktion ohne Ankündigung.
- Alle bestehenden Funktionen der heutigen Oberfläche sind erreichbar.
- Für die neuen Backend-Funktionen gelten die Testpflichten aus CLAUDE.md.
