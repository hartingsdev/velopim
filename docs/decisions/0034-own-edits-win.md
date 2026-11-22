# 34. Eigene Änderungen gewinnen, Lieferantenänderungen werden erfragt

**Status:** Angenommen (Wahl des Betreibers, 22.11.2026), noch nicht umgesetzt.

## Kontext
Bisher überschreibt eine freigegebene Text- oder Bildänderung des Lieferanten, was der Betreiber selbst geändert hat (bekannte Schwäche). Mit der neuen Oberfläche pflegt der Betreiber Fotos (Reihenfolge, ausblenden, eigene) und Texte gezielt.

## Entscheidung
- **Herkunft je Feld:** velopim merkt sich für Texte und Fotos, ob der aktuelle Stand vom Lieferanten kommt oder vom Betreiber geändert wurde.
- **Felder ohne eigene Änderung:** Hier gilt wie bisher die Regel-Engine (automatisch oder Aufgabe).
- **Vom Betreiber geänderte Felder:** Eine Lieferantenänderung wird nie still übernommen. Es entsteht eine Aufgabe mit vorher und nachher und drei Möglichkeiten:
  - „Text von Hartje übernehmen“
  - „Meinen behalten“
  - „Neu formulieren lassen“: Das Textmodell schreibt aus dem neuen Lieferantentext einen Vorschlag und berücksichtigt dabei die bisherigen Abweichungen des Betreibers. Der Vorschlag wird vor dem Speichern geprüft, wie bei [32](0032-description-drafts.md).
- **Fotos:** Neue Fotos des Lieferanten werden hinten angefügt. Reihenfolge, ausgeblendete und eigene Fotos bleiben erhalten. Fallen Fotos des Lieferanten weg, entsteht eine Aufgabe.

## Alternativen
- **Überschreiben wie bisher:** Gepflegte Arbeit geht verloren.
- **Feld sperren ohne Rückfrage:** Spätere Verbesserungen des Lieferanten gehen unbemerkt verloren.

## Folgen
- Fotos brauchen ein eigenes Datenmodell (Herkunft, Position, Sichtbarkeit, stabiler Schlüssel je Lieferantenfoto) statt einer Liste von Adressen.
- „Neu formulieren lassen“ braucht `ANTHROPIC_API_KEY`. Ohne Schlüssel fehlt der Knopf, die anderen beiden bleiben.
