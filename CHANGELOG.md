# Änderungen

Neueste oben. Die Versionsnummer vergibt GitHub beim Bauen (`1.0.<Laufnummer>`).
Der oberste Abschnitt erscheint als Text im Release und in der Update-Meldung der App.

## Grundtemperaturen

- Neuer Bereich **Grundtemperaturen** auf dem Startbildschirm: hausweite Werte wie Komfort, Nacht und Abwesend direkt mit − und + verstellen.
- Welche Regler erscheinen, bestimmt Home Assistant (`haus.grundwerte` in der Status-Antwort, siehe `homeassistant/FORMAT.md`). Ohne Eintrag bleibt der Bereich ausgeblendet – ältere Vorlagen funktionieren unverändert.

## Kleines Update

- In den Einstellungen steht jetzt, wo man Fehler und Ideen meldet (GitHub-Issues).
- Erstes Update mit dem neuen Signierschlüssel – prüft den Update-Weg in der App.

## Automatische Erkennung

- Die Vorlage für Home Assistant **findet Thermostate, Fensterkontakte, Feuchte und Wetter selbst** – gruppiert nach Bereichen. Nichts mehr anpassen nötig.
- Per **HACS** installierbar (benutzerdefiniertes Repository, Kategorie *Template*).
- Zwei Thermostate in einem Raum werden **gemeinsam** gestellt.
- In den Einstellungen steht, wo man Fehler und Ideen meldet.

## Erste öffentliche Test-Version

- Alle Räume auf einen Blick, **Farbe = Zustand**: heizt (orange), warm genug, Absenkung, Fenster offen, aus.
- Raumseite in der Zustandsfarbe mit Drehregler für die Wunschtemperatur, Fakten und dem Grund in einem Satz.
- **Himmel nach Wetter**: Sonne, Wolken, Regen, Schnee, Gewitter, Nacht – aus der Wetter-Entität in Home Assistant.
- Die App kennt keine Entitäten fest: Alles kommt aus `script.heizung_app_status` (Vorlage in `homeassistant/`).
  Sie bedient nur Helfer, Thermostate und Skripte, die Home Assistant ihr nennt.
- Zwei Adressen (zuhause/unterwegs) mit automatischem Wechsel bei Netzwechsel.
- **Selbst-Update** aus den GitHub-Releases mit Installieren-Knopf; „Später“ wird gemerkt.
- Szenario-Tests laufen vor jedem Release.
