FILAMENT MANAGER V10
====================
Stand: 23.12.2026
Basis: Filament Manager V9, bestehende Datenhaltung bleibt erhalten.

NEU
- Bestellen: offene, bestellte und gelieferte Positionen mit Mengen.
  Bei Wareneingang werden volle Rollen ins externe Lager eingebucht.
  Eine bereits gelieferte Position kann nicht erneut eingebucht werden.
- Mindestbestand: Anzahl voller Rollen (100 %) im externen Lager pro
  Produkt. Offene/bestellte Mengen werden bei Vorschlägen berücksichtigt.
- Hersteller-Barcodes: live scannen oder scharfes Foto aufnehmen.
  EAN-13, EAN-8, UPC-A und Code 128 sind ohne externe Scanner-Bibliothek
  implementiert. Andere Formate können je nach Browser per BarcodeDetector
  unterstützt werden. Unbekannte Codes bestehendem Produkt zuordnen oder
  neues Produkt anlegen. Mehrere Codes pro Produkt sind möglich.
  Gespeicherte Codes bleiben auch bei Bestand 0 erhalten.
  Bei einer bestehenden Rolle: Öffnen > Barcode hinzufügen > Speichern.
  Mehr > Produktdatenbank: Codes verwalten, Mindestbestand und Bestellung.
- Excel-Sicherung (.xlsx): Rollen, Drucker, Produkte, Barcodes, Bestellungen
  und Mindestbestände. JSON weiterhin exportierbar; alte JSON-Sicherungen
  lassen sich importieren. Excel-Sicherungen sind ebenfalls importierbar.
  Tabellenüberschriften, IDs und Barcode-Spalten (Text) nicht verändern.
  Formeln werden nicht importiert. Bei Geräten, die komprimierte
  Excel-Dateien nicht lesen können, original exportierte XLSX oder JSON nutzen.

UPDATE VON V9
1. Auf dem bisherigen Gerät in V9 unter Mehr JSON-Sicherung exportieren.
   Diese Datei sicher außerhalb der App aufbewahren.
2. Alle Dateien dieses ZIP-Archivs entpacken und in denselben Webspace
   hochladen (index.html und die JS-Dateien müssen im gleichen Ordner liegen).
3. App unter der bisherigen HTTPS-Adresse öffnen und aktualisieren.
   Der lokale Speichername ist unverändert. Bestand prüfen.
4. Bei einem neuen Host / anderer Domain (z. B. GitHub Pages) ist der
   Browser-Speicher getrennt: alte JSON-Sicherung unter Mehr importieren.
   Bei iOS kann auch der Home-Screen-Modus einen getrennten Speicher haben;
   die Sicherung dann innerhalb der installierten App importieren.
5. Nach Kontrolle der Daten eine neue Excel-Sicherung exportieren.
   Bei nicht erkannter Live-Kamera: Barcode fotografieren; gute Beleuchtung,
   vollständiger waagrechter Barcode mit weißem Rand.

GITHUB PAGES
- Ein eigenes Repository (z. B. filament-manager) verwenden.
- Entpackte Dateien ins Repository-Stammverzeichnis (main) übertragen.
  .nojekyll, manifest.webmanifest und sw.js ebenfalls mit übertragen.
- Settings > Pages > Deploy from a branch > main > / (root).
- HTTPS aktivieren. Die App auf dem iPhone in Safari aufrufen und über
  Teilen > Zum Home-Bildschirm hinzufügen.
- Die App enthält keine realen persönlichen Daten; nur den Programmcode.
  Bestände, Bestellungen und Codes bleiben im lokalen Browserspeicher.
  Keine automatische Synchronisierung zwischen Geräten.
  JSON-/Excel-Sicherungen NICHT ins Repository hochladen.
- GitHub Free: Pages für öffentliche Repositories. Bei einem Firmenkonto
  nur mit entsprechender Freigabe veröffentlichen.

TESTS
- Altes JSON, Produkt-Zuordnung, Bestellungen und Excel-Roundtrip mit
  synthetischen Testdaten erfolgreich. EAN-13- und Code-128-Testbilder
  wurden durch den lokalen Decoder erkannt.
- Der tatsächliche iPhone-Kamerazugriff wurde noch nicht auf einem
  physischen Gerät getestet. Ein kompletter Browser-Oberflächentest
  war in der Entwicklungsumgebung nicht möglich.
