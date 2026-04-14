# Google Maps Scraper – Prompt Vorlage

## Anleitung
Kopiere den Prompt Teil unten, passe **nur den Variablen-Block ganz oben** an und füge alles in Claude ein.

### Variablen – Erklärung

| Variable | Beschreibung | Beispiele |
|----------|-------------|---------|
| `VARIABLE_SUCHBEGRIFF` | Was & Wo auf Google Maps suchen | "Steuerberater Hamburg", "IT-Firmen Berlin", "Webagenturen Wien" |
| `VARIABLE_MAX_EINTRÄGE` | Wie viele Unternehmen gesammelt werden sollen | 20, 50, 100 |

### Tipps für beste Ergebnisse

- **Spezifischer Suchbegriff** = bessere Leads (z.B. "SEO Agenturen München" statt nur "Unternehmen München")
- **Google Maps Limit**: Pro Suche werden maximal ca. 60–120 Einträge angezeigt. Für mehr Leads mehrere Stadtteile oder PLZ-Gebiete kombinieren.
- **Anzahl Einträge**: Für einen schnellen Test empfehlen sich 10–20 Einträge. Für eine vollständige Liste 50–100.
- **E-Mail-Qualität**: Persönliche Adressen (vorname@firma.de) sind wertvoller als allgemeine (info@firma.de) – der Prompt priorisiert dies automatisch.

---

## Prompt (Variablen anpassen, kopieren & einfügen)

```
### VARIABLEN
VARIABLE_SUCHBEGRIFF    = "Unternehmen Salzburg"
VARIABLE_MAX_EINTRÄGE  = 20

### AUFGABE

Verbinde dich mit meinem Chrome-Browser (Claude in Chrome Erweiterung muss aktiv sein).
Führe dann folgende Schritte automatisch aus. Verwende dabei die oben definierten Variablen.

**SCHRITT 1 – Google Maps öffnen & suchen**
Öffne Google Maps (maps.google.com) und suche nach dem Wert von VARIABLE_SUCHBEGRIFF.

**SCHRITT 2 – Ergebnisliste scrapen**
Scrape jeden geladenen Eintrag. Verwende dazu nur die Liste links. Klicke nicht auf die Einträge um die Details zu öffnen, sondern versuche alle Informationen direkt aus der Liste zu ziehen. Wenn das nicht immer möglich ist, weil z.B. die URL eine google redirect url ist, dann darfst du außnahmsweise den Eintrag anklicken und die Details öffnen, um dort nochmal nachzusehen ob die URL dort direkt verfügbar ist. Wenn das für alle geladenen Einträge erledigt ist, dann scrolle die Ergebnisliste auf der linken Seite nach unten um neue Einträge nachzuladen und auch diese zu bearbeiten. Wiederhole Solange bis du mindestens VARIABLE_MAX_EINTRÄGE eindeutige Einträge gesammelt hast oder keine neuen Einträge mehr nachladen. Sammle dabei für jeden Eintrag:
- Name des Unternehmens
- Branche / Kategorie
- Website (echte Domain, keine Google-Redirect-URLs – extrahiere den Hostname direkt aus dem href des Website-Links)
- Telefonnummer (Wichtig: Ergänze die Ländervorwahl wenn sie nicht schon Teil der Nummer ist)

Technischer Hinweis: Verwende JavaScript im Browser mit den Selektoren div[role="feed"], .fontHeadlineSmall und a[aria-label*="Website"]. Warte nach jedem Scroll-Schritt 2–3 Sekunden, damit neue Einträge nachladen können. Zähle nur eindeutige Einträge (keine Duplikate).

**SCHRITT 3 – Websites besuchen & Daten extrahieren**
Besuche für jeden Eintrag die Website und extrahiere folgende Informationen. Mache keine background fetches, sondern verwende die Verbindung zu chrome um die Websites in unserem tab tatsächlich aufzurufen, weil ich sehen will, wie die Pages geladen warden und claude darauf navigiert. Prüfe dafür, ob sich auf der Startseite ein Link zu Impressum oder Imprint (z.B. "/impressum" "/imprint") befindet und navigiere zu dieser page um den Verantwortlichen/Inhaber/Geschäftsführer zu finden. Falls kein Impressum gefunden warden kann, oder dort keine verantwortliche Person identifiziert warden können, soll von der Startseite aus noch auf ähnlichen Seiten, wie beispielsweise einer Kontakt page (z.B. "/kontakt" "/contact"), nach einer solchen Person gesucht warden.

Extrahiere:
a) **Verantwortlicher**: Name, Titel und Rolle des Geschäftsführers / Inhabers (aus dem Impressum, z.B. "Vertreten durch:" oder "Geschäftsführer:" oder "CEO:").
b) **E-Mail**: Jede E-Mail-Adresse, die auf den geprüften Seiten gefunden wird. Bevorzuge eine persönliche oder direkte Adresse gegenüber allgemeinen Adressen wie info@ – falls nur eine allgemeine vorhanden ist, nimm diese.

Falls die Website nicht erreichbar ist: Versuche per Websuche nach "[Unternehmensname] Geschäftsführer Impressum" zu suchen und extrahiere die Daten aus den Suchergebnissen, aber nur, wenn aus den Suchergebnissen die verantwortliche Person eindeutig dem Unternehmen zuordenbar ist - ansonsten lasse dieses Feld einfach leer.

**SCHRITT 4 – Ergebnisse speichern**
Speichere alle gesammelten Daten als CSV Datei auf meinem Desktop mit den folgenden Spalten:
1. Unternehmensname
2. Branche
3. Website
4. Telefon
5. Vorname (des Verantwortlichen)
6. Nachname (des Verantwortlichen)
7. Titel / Rolle
8. Email

Dateiname: leads_[VARIABLE_SUCHBEGRIFF in Kleinbuchstaben, Leerzeichen durch Unterstriche ersetzen]_[heutiges Datum im Format JJJJ-MM-TT].csv
Speicherort: Speichere die Datei direkt auf meinem Desktop. Verwende dafür den tatsächlichen Desktop-Pfad des Betriebssystems (z.B. ~/Desktop/ auf macOS/Linux oder C:\Users\[Benutzername]\Desktop\ auf Windows). Frage NICHT nach einem alternativen Speicherort und bitte mich NICHT, die Datei manuell zu verschieben – speichere sie selbstständig dort ab. Wenn notwendig, frage mich um Erlaubnis um die Datei dort speichern zu können.
Formatierung: Verwende den internationalen CSV-Standard mit Komma "," als Trennzeichen.
```