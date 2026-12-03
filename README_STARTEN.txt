LERNATELIER - STARTANLEITUNG
===========================

Die App ist eine PWA (Progressive Web App), keine EXE-Datei.

1. ZIP entpacken.
2. Auf deinem PC einen lokalen Webserver im entpackten Ordner starten.
   Wenn Python installiert ist, im Ordner ein Terminal oeffnen und ausfuehren:
      python -m http.server 8000
   Alternativ VS Code mit Erweiterung "Live Server" verwenden.
3. In Chrome oder Edge http://localhost:8000 aufrufen.
4. Ueber das Installieren-Symbol in der Adresszeile die App installieren.
   Sie laeuft dann in einem eigenen Fenster.
5. Beim ersten Start werden 8 Faecher und 34 Lernbloecke geladen.

BEDIENUNG
- Stundenplan: Datum und Start-/Mittagszeiten einstellen, rechts Block ziehen
  oder auf + Einplanen klicken. Pausen und Planungsstunde sind vorgesehen.
- Lernpool: filtern, Block bearbeiten oder neue Einheit anlegen.
- Faecher: Namen, Ziele und Beschreibungen bearbeiten, neue Faecher hinzufuegen.
- KI & Hilfe: Fach waehlen, Prompt kopieren, KI-Antwort im Lernpool importieren.
- Backup: Links unten regelmaessig JSON-Backup exportieren.

WICHTIGE GRENZEN DER ERSTEN VERSION
- Kein direkter KI-Zugriff: Prompt kopieren, externes KI-Modell verwenden, JSON importieren.
- Keine Notion-Verbindung und keine automatische Synchronisation zwischen PCs.
- Daten werden nur im Browser-LocalStorage gespeichert. Browserdaten loeschen
  kann Daten loeschen. Backups deshalb unbedingt herunterladen.
- Die Pausen werden automatisch angezeigt. Die Mittagszeit ist einstellbar,
  aber individuelle weitere Pausen sind noch nicht als frei verschiebbare Bloecke umgesetzt.
- Die Planungsstunde ist als Erinnerung/Checkliste integriert.
- Der Lernpool ist ein inhaltlich sinnvoller Startbestand, kein vollstaendiger
  recherchierter Fachlehrplan. Genannte Buecher/Kurse werden nicht mit
  erfundenen Kapiteln versehen.
- Zum Installieren als PWA ist localhost oder HTTPS erforderlich.

SICHERHEIT
- Keine API-Schluessel in der App hinterlegen.
- Keine vertraulichen Unternehmensdateien in externe KI-Dienste kopieren.
