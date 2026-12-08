# BG auf Zack · Von der Angebotsanfrage bis zur Rückmeldung

Für die BG Umzug und Reinigung GmbH habe ich die Website und die interne Anfragenverwaltung entwickelt. Wer einen Umzug oder eine Reinigung plant, kann den Auftrag direkt auf der Website beschreiben. Das Team sieht anschließend, welche Anfragen noch eine Rückmeldung brauchen.

**Erste dokumentierte Version** · 17. September 2026

[Zur Website](https://bg-auf-zack.de/) · [Read in English](README.md)

## Eingesetzte Technologien

| Bereich | Technologien | Einsatz im Projekt |
| --- | --- | --- |
| Frontend | JavaScript, React, React Router, CSS, Vite | React stellt Formulare und Anfragenübersicht dar. React Router steuert die Navigation, CSS passt das Layout an Handys und große Bildschirme an. Vite erstellt die Dateien für die Auslieferung. |
| Backend | Node.js, Express | Die API prüft die Formulareingaben und verarbeitet Änderungen am Bearbeitungsstatus. |
| Datenbank | PostgreSQL | Speichert Anfragen mit ihrem aktuellen Status, damit das Team die Bearbeitung später fortsetzen kann. |
| Bereitstellung | Docker Compose, Nginx | Compose startet Frontend, API und Datenbank als getrennte Dienste. Nginx liefert die Website aus und leitet API-Anfragen an Express weiter. |

![Startseite von BG auf Zack mit Firmenfahrzeug und Schaltfläche für eine kostenlose Angebotsanfrage.](images/home.webp)

## Ein Angebot anfragen

Bei einem Umzug sind andere Angaben wichtig als bei einer Fensterreinigung. Im Formular wählen Interessierte die Leistung, geben den Einsatzort an und beschreiben mit eigenen Worten, was zu tun ist. Für Rückfragen hinterlassen sie eine Telefonnummer. Die E-Mail-Adresse ist freiwillig. Hinweise direkt am jeweiligen Feld helfen, fehlende oder fehlerhafte Angaben vor dem Absenden zu korrigieren.

![Angebotsformular mit Feldern für Leistung, Einsatzort, Beschreibung und Kontaktdaten.](images/quote.webp)

## Anfragen im Team bearbeiten

Nach der Anmeldung sieht das Team Angebots- und Kontaktanfragen in einer gemeinsamen Übersicht. Der Server prüft die Sitzung, bevor er Kundendaten ausliefert. Das Team kann neue Anfragen filtern, die Beschreibung öffnen und nach einem Rückruf den Status auf „Kontaktiert“ setzen. Meldet sich jemand erneut, lässt sich die Anfrage über Namen, Kontaktdaten oder Leistung wiederfinden.

Die Abbildung stammt aus einer lokalen Demo. Alle Namen, Kontaktdaten, Anfragen und Besuchszahlen im Bild sind frei erfunden.

![Lokale Demo der Anfragenverwaltung mit drei fiktiven Anfragen in den Status Neu, In Bearbeitung und Abgeschlossen.](images/dashboard.webp)

Entwickelt von [Walid Rafiq](https://github.com/walid-dev16).
