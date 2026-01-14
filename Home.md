Welcome to the Wirth-Fibu-2030 wiki!

🏠 1. Home (Die Vision)
Titel: Willkommen bei Wirth-Fibu-2030

„Die Buchhaltung der Zukunft ist unsichtbar, lokal und blitzschnell.“

Dieses Wiki dokumentiert die Entwicklung eines minimalistischen Buchhaltungssystems, das ohne schwere Datenbanken auskommt und den Nutzer direkt zum Ziel führt: Buchen und Exportieren.

Kernprinzipien:

Privacy First: Alle Daten bleiben im Browser des Nutzers (LocalStorage).

Zero Learning Curve: Wer Excel bedienen kann, versteht dieses Tool in 10 Sekunden.

Flat-Data-Structure: Optimiert für den nahtlosen Übergang zu Google Sheets und Excel.

🗺️ 2. Roadmap (Der Weg zu 2030)

Phase 1: MVP (Aktueller Status ✅)
[x] Minimalistisches Dashboard (Bento-Design)

[x] Mobile-optimierte Eingabemaske

[x] LocalStorage-Anbindung

[x] CSV/XLSX-Export für den Steuerberater

Phase 2: Smart Features (Q2 2026)
[ ] OCR-Scan: Integration einer Kamera-Funktion zum automatischen Auslesen von Beträgen.

[ ] Kategorien-Analyse: Kleine Charts (Kuchendiagramme) für die Ausgabenverteilung.

[ ] Dark-Mode Toggle: Dynamischer Wechsel zwischen Tag- und Nachtansicht.

Phase 3: Cloud-Light & Automation (2027+)
[ ] Google Sheets API Sync: Automatischer Upload am Monatsende.

[ ] Backup-Funktion: Verschlüsselter Export der Datenbank als JSON-Datei.

🏗️ 3. Architektur & Datenmodell

Das „Flat-Record“-Konzept
Wir speichern keine relationalen Tabellen, sondern jeden Beleg als autarkes Objekt.

Vorteil: Jede Zeile in Excel enthält alle Informationen (Jahr, Quartal, USt-Betrag), ohne dass Formeln nötig sind.

Verwendete Technologien:
Tailwind CSS: Für das moderne UI ohne CSS-Chaos.

SheetJS: Für den direkten .xlsx Export.

Vanilla JS: Keine schweren Frameworks (React/Vue) nötig – das hält die Ladezeit unter 1 Sekunde.

📖 4. Benutzerhandbuch (Dokumentation)
Wie benutze ich Wirth-Fibu?

Erfassung: Klicke auf „+ Buchen“. Wähle Einnahme oder Ausgabe.

Speichern: Die Daten werden sofort in deinem Browser gesichert. Du kannst den Tab schließen, die Daten bleiben da.

Monatsabschluss: Klicke auf „Excel Export“. Die Datei ist so formatiert, dass sie direkt an den Steuerberater gemailt werden kann.

Datenpflege: Über das Löschen-Icon im mobilen Menü kannst du die Datenbank zurücksetzen (Achtung: Vorher exportieren!).
