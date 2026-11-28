# Lernoptik „Karoheft“

Gemeinsame Gestaltung aller Lernseiten (Mathe und Physik, Klasse 5–10). Ziel: Schülerinnen und Schüler erkennen auf jeder Seite sofort, was sie verändern können und was sich dadurch ändert.

## Farbe hat Bedeutung – auf jeder Seite gleich

| Farbe | Bedeutung | Beispiele |
|---|---|---|
| **Blau** | Das, was du veränderst | Schieberegler, Eingabefelder, Knöpfe, das passende Teil im Bild |
| **Orange** | Das, was sich dadurch ändert | Ergebnis, Rechnung, Textmarker nach einer Änderung |
| **Grün** | richtig | Rückmeldung „Richtig!“ |
| **Rot** | noch nicht richtig | Rückmeldung mit Tipp |
| **Gelb** | Merke | Merkkästen, „Das heißt“ |

Überschriften und Text sind dunkel (Tinte), nie blau – Blau bleibt dem vorbehalten, was man anfassen kann.

## Regler und Eingaben

- Jeder Schieberegler zeigt seinen aktuellen Wert groß daneben (falls die Seite ihn nicht schon anzeigt) und Anfang und Ende darunter.
- Die Spur füllt sich blau bis zum Griff; der Griff ist groß genug für Finger.
- Nach jeder Änderung leuchtet kurz orange auf, was sich verändert hat (Elemente mit `aria-live` oder `data-lo-ergebnis`).
- Einheit am Regler: `data-einheit="cm"` am `<input type="range">`.

## Schrift

Lexend für alles (für flüssiges Lesen entwickelt). Die Schrift liegt in diesem Ordner, es werden keine Google-Server abgefragt. Lizenz: SIL Open Font License, siehe `OFL-Lexend.txt`. Ohne den Ordner (z. B. nur `index.html` heruntergeladen) wird eine Ersatzschrift verwendet.

## Technik

In jeder Seite stehen drei Blöcke: `<style id="lernoptik">` (Kern, auf allen Seiten gleich), `<style id="lernoptik-seite">` (Anpassung dieser Seite) und `<script id="lernoptik-js">`. Zum Aktualisieren den Kernblock auf allen Seiten gleich ersetzen.
