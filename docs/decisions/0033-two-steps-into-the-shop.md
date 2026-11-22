# 33. Zwei Schritte in den Shop: „Ins Sortiment“ und „In den Shop“

**Status:** Angenommen (Wahl des Betreibers, 22.11.2026), noch nicht umgesetzt. Ersetzt [25](0025-publish-task.md).

## Kontext
Bisher kommt ein neues Rad in drei Schritten in den Shop. Die Freigabe des Modells legt das Produkt in velopim an. „In den Store“ schickt es als Entwurf zu Shopify und legt eine Aufgabe „Veröffentlichen“ an. Erst diese Aufgabe macht das Produkt sichtbar. Mit der neuen Oberfläche ([Entwurf](../superpowers/specs/2026-11-22-new-ui-design.md)) und der Sammelfreigabe würde eine Freigabe vieler Modelle hunderte Entwürfe in Shopify und hunderte Aufgaben „Veröffentlichen“ erzeugen.

## Entscheidung
- **„Ins Sortiment“:** Die Entscheidung über ein neues Modell legt das Produkt nur in velopim an, Zustand „Entwurf“. Shopify bleibt unberührt.
- **„In den Shop“:** Die bewusste Entscheidung auf der Produktseite. Das Produkt geht zu Shopify und ist sofort aktiv und im Kanal „Onlineshop“ veröffentlicht.
- **„Aus dem Shop nehmen“:** Das Produkt wird in Shopify wieder unsichtbar.
- Die Aufgabe „Veröffentlichen“ entfällt.

## Alternativen
- **Wie bisher, drei Schritte:** Die Prüfung findet doppelt statt (in velopim und in Shopify), und es entstehen Massen an Aufgaben.
- **Ein Schritt („Ins Sortiment“ = sofort sichtbar):** Eine Sammelfreigabe würde ungeprüfte Räder live schalten.

## Folgen
- Geprüft wird in velopim (Fotos, Texte, Preis) vor „In den Shop“. Die Vorschau „Was würde übertragen?“ bleibt dafür erhalten.
- Bestehende Aufgaben „Veröffentlichen“ müssen beim Umstellen aufgelöst werden.
- Die Sperre gegen das Schreiben in den Live-Shop bleibt unverändert.
