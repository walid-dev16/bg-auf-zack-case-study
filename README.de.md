# BG auf Zack · Von der Angebotsanfrage bis zur Rückmeldung

Für die BG Umzug und Reinigung GmbH habe ich die Website und die interne Anfragenverwaltung entwickelt. Wer einen Umzug oder eine Reinigung plant, kann den Auftrag direkt auf der Website beschreiben. Das Team sieht anschließend, welche Anfragen noch eine Rückmeldung brauchen.

[Zur Website](https://bg-auf-zack.de/) · [Read in English](README.md)

![Startseite von BG auf Zack mit Firmenfahrzeug und Schaltfläche für eine kostenlose Angebotsanfrage.](images/home.webp)

## Ein Angebot anfragen

Bei einem Umzug sind andere Angaben wichtig als bei einer Fensterreinigung. Im Formular wählen Interessierte die Leistung, geben den Einsatzort an und beschreiben mit eigenen Worten, was zu tun ist. Für Rückfragen hinterlassen sie eine Telefonnummer. Die E-Mail-Adresse ist freiwillig. Hinweise direkt am jeweiligen Feld helfen, fehlende oder fehlerhafte Angaben vor dem Absenden zu korrigieren.

![Angebotsformular mit Feldern für Leistung, Einsatzort, Beschreibung und Kontaktdaten.](images/quote.webp)

## Anfragen im Team bearbeiten

Angebots- und Kontaktanfragen landen in einer gemeinsamen Übersicht. Das Team kann neue Anfragen filtern, die Beschreibung öffnen und nach einem Rückruf den Status auf „Kontaktiert“ setzen. Meldet sich jemand erneut, lässt sich die Anfrage über Namen, Kontaktdaten oder Leistung wiederfinden.

Die Abbildung stammt aus einer lokalen Demo. Alle Namen, Kontaktdaten, Anfragen und Besuchszahlen im Bild sind frei erfunden.

![Lokale Demo der Anfragenverwaltung mit drei fiktiven Anfragen in den Status Neu, In Bearbeitung und Abgeschlossen.](images/dashboard.webp)

## Technische Umsetzung

- **Website und interne Oberfläche** — React, React Router und Vite. Beide Formulare nutzen denselben Übermittlungsweg. Im Posteingang bleibt erkennbar, ob es um ein Angebot oder eine allgemeine Anfrage geht.
- **Verarbeitung** — Node.js und Express prüfen die Eingaben. PostgreSQL speichert die Anfragen mit ihrem jeweiligen Bearbeitungsstand.
- **Zugang für Mitarbeitende** — Das Team meldet sich an, um Kundendaten einzusehen und Anfragen zu bearbeiten. Der Server prüft die Sitzung, bevor er die Daten ausliefert.

Entwickelt von [Walid Rafiq](https://github.com/walid-dev16).
