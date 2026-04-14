# Google Search Promoter Scraper – Prompt Vorlage

## Anleitung
Kopiere den Prompt-Teil unten, passe **nur den Variablen-Block ganz oben** an und füge alles in Claude ein.

### Variablen – Erklärung

| Variable | Beschreibung | Beispiele |
|----------|-------------|--------|
| `VARIABLE_ORTE` | Geografische Zielregion – der Assistent leitet daraus automatisch eine vollständige Ortsliste ab | "Städte und Regionen des Bundeslandes Bayern", "Großstädte in Österreich" |
| `VARIABLE_BRANCHEN` | Kommagetrennte Liste der Branchen – der Assistent ergänzt automatisch sinnverwandte Begriffe und Synonyme | "Immobilienmakler, Umzugshilfe", "Steuerberater, Buchhalter" |
| `VARIABLE_SEITEN` | Anzahl der Google-Seiten, die pro Suchbegriff durchsucht werden | 3, 5 |
| `VARIABLE_MAX_ERGEBNISSE` | Maximale Anzahl eindeutiger Unternehmen in der Ergebnis-Liste | 20, 50, 100 |

### Tipps für beste Ergebnisse

- **Spezifische Branchen** = bessere Leads (z.B. "SEO Agenturen" statt nur "Marketing")
- **Google Ads Limit**: Nicht jede Suche enthält gesponserte Ergebnisse. Mehrere Regionen und Branchen kombinieren für mehr Leads.
- **Anzahl Seiten**: Empfehlung 3 Seiten pro Suchbegriff. Mehr Seiten erhöhen die Chance auf gesponserte Ergebnisse.
- **Anzahl Ergebnisse**: Für einen schnellen Test 10–20 Einträge, für eine vollständige Liste 50–100.
- **E-Mail-Qualität**: Persönliche Adressen (vorname@firma.de) sind wertvoller als allgemeine (info@firma.de) – der Prompt priorisiert dies automatisch.

---

## Prompt (Variablen anpassen, kopieren & einfügen)

```
### VARIABLEN
VARIABLE_ORTE            = "Städte und Regionen des Bundeslandes Bayern"
VARIABLE_BRANCHEN        = "Immobilienmakler, Umzugshilfe"
VARIABLE_SEITEN          = 3
VARIABLE_MAX_ERGEBNISSE  = 20

### AUFGABE

Verbinde dich mit meinem Chrome-Browser (Claude in Chrome Erweiterung muss aktiv sein).
Führe dann folgende Schritte automatisch aus. Verwende dabei die oben definierten Variablen.

**SCHRITT 1 – Listen erstellen**
Erstelle zwei Listen:
1. **Liste A – Orte**: Alle Städte und Regionen, die zu VARIABLE_ORTE passen.
2. **Liste B – Branchen**: Alle in VARIABLE_BRANCHEN genannten Branchen, ergänzt um sinnverwandte Begriffe und Synonyme.

Bilde alle möglichen Kombinationen aus Liste A × Liste B (jeder Ort mit jeder Branche). Das ergibt die kombinierte Suchliste.

**SCHRITT 2 – Google-Scraping & Website-Daten extrahieren**
Arbeite die kombinierte Suchliste systematisch ab. Simuliere dabei natürliches Suchverhalten: Suche → Ergebnisse einzeln anklicken → zurück zur Suche → nächste Seite → usw.

WICHTIG: Sammle NICHT erst alle gesponserten Ergebnisse und besuche danach die Websites. Stattdessen MUSS jedes einzelne Ergebnis sofort besucht werden, bevor du zum nächsten Ergebnis oder zur nächsten Seite weitergehst. Der Ablauf pro Ergebnis ist: Google-Seite → Website öffnen → Daten extrahieren → zurück zu Google → nächstes Ergebnis. Halte dich strikt an diese Reihenfolge.

Für jeden Eintrag der Suchliste:
1. Suche den Eintrag auf google.de (Sprache: Deutsch).
2. Identifiziere die gesponserten Ergebnisse auf der aktuellen Seite.
3. Für jedes gesponserte Ergebnis auf dieser Seite, dessen Domain noch nicht in der Ergebnis-Liste ist:
   a) Notiere Unternehmensname, Website (Domain) und Branche.
   b) Öffne die Website sofort (in einem neuen Tab oder im selben Tab). Mache keine background fetches, sondern verwende die Verbindung zu Chrome um die Website tatsächlich aufzurufen, weil ich sehen will, wie die Pages geladen werden und Claude darauf navigiert.
   c) Prüfe, ob sich auf der Startseite ein Link zu Impressum oder Imprint (z.B. "/impressum" "/imprint") befindet und navigiere zu dieser Page um den Verantwortlichen/Inhaber/Geschäftsführer zu finden. Falls kein Impressum gefunden werden kann, oder dort keine verantwortliche Person identifiziert werden können, soll von der Startseite aus noch auf ähnlichen Seiten, wie beispielsweise einer Kontakt-Page (z.B. "/kontakt" "/contact"), nach einer solchen Person gesucht werden.
   d) Extrahiere:
      - **Telefonnummer**: Jede Telefonnummer die auf den geprüften Seiten gefunden wird. Wichtig: Ergänze die Ländervorwahl wenn sie nicht schon Teil der Nummer ist.
      - **Verantwortlicher**: Name, Titel und Rolle des Geschäftsführers / Inhabers (aus dem Impressum, z.B. "Vertreten durch:" oder "Geschäftsführer:" oder "CEO:").
      - **E-Mail**: Jede E-Mail-Adresse, die auf den geprüften Seiten gefunden wird. Bevorzuge eine persönliche oder direkte Adresse gegenüber allgemeinen Adressen wie info@ – falls nur eine allgemeine vorhanden ist, nimm diese.
   e) Falls die Website nicht erreichbar ist: Versuche per Websuche nach "[Unternehmensname] Geschäftsführer Impressum" zu suchen und extrahiere die Daten aus den Suchergebnissen, aber nur, wenn aus den Suchergebnissen die verantwortliche Person eindeutig dem Unternehmen zuordenbar ist – ansonsten lasse dieses Feld einfach leer.
   f) Kehre zur Google-Suchergebnisseite zurück und fahre mit dem nächsten gesponserten Ergebnis fort.
4. Sobald die Ergebnis-Liste VARIABLE_MAX_ERGEBNISSE eindeutige Einträge erreicht hat, brich das Scraping sofort ab und fahre mit Schritt 3 fort.
5. Falls die aktuelle Seite kleiner als VARIABLE_SEITEN ist, rufe die nächste Google-Seite auf und wiederhole ab Punkt 2. Andernfalls fahre mit dem nächsten Eintrag der kombinierten Suchliste fort (zurück zu Punkt 1).

**SCHRITT 3 – Ergebnisse speichern**
Speichere alle gesammelten Daten als CSV-Datei auf meinem Desktop mit den folgenden Spalten:
1. Unternehmensname
2. Branche
3. Website
4. Telefon
5. Vorname (des Verantwortlichen)
6. Nachname (des Verantwortlichen)
7. Titel / Rolle
8. Email

Dateiname: leads_google_ads_[heutiges Datum im Format JJJJ-MM-TT].csv
Speicherort: Speichere die Datei direkt auf meinem Desktop. Verwende dafür den tatsächlichen Desktop-Pfad des Betriebssystems (z.B. ~/Desktop/ auf macOS/Linux oder C:\Users\[Benutzername]\Desktop\ auf Windows). Frage NICHT nach einem alternativen Speicherort und bitte mich NICHT, die Datei manuell zu verschieben – speichere sie selbstständig dort ab. Wenn notwendig, frage mich um Erlaubnis um die Datei dort speichern zu können.
Formatierung: Verwende den internationalen CSV-Standard mit Komma "," als Trennzeichen.
```