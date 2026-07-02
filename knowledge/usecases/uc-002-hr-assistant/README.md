# UC-003: Automatisierte Bewerbungsanalyse & Matching

**Erstellt:** 2025-12-11  
**Autor:** Basti  
**Status:** Draft  
**Priorität:** High

---

## Geschäftskontext

### Problem / Herausforderung

Der HR-Bereich erhält täglich viele Bewerbungen per E-Mail. Die Bearbeitung erfolgt vollständig manuell: Dokumente werden heruntergeladen, sortiert und abgelegt; Inhalte der Bewerbungen müssen gelesen und bewertet werden; offene Stellen werden einzeln durchgesehen. Die Prozessdauer ist lang, fehleranfällig und wenig standardisiert. Rückmeldungen an Bewerber:innen kommen oft verspätet.

### Ziele

- Automatisierte Verarbeitung eingehender Bewerbungen  
- Extraktion und strukturierte Ablage der Dokumente  
- Inhaltliche Analyse von CV und Motivationsschreiben  
- Analyse aller offenen Stellen und automatisches Matching  
- Berechnung eines objektiven Match Scores  
- Automatisiertes Buchen eines Interviews bei gutem Match  
- Versand einer höflichen Absage bei schlechtem Match

### Erfolgskriterien

- Durchlaufzeit pro Bewerbung < 24 Stunden  
- >80 % End-to-End automatisierte Bearbeitung  
- Objektive und nachvollziehbare Matching-Logik  
- Deutliche Zeitersparnis im HR-Team  

---

## Beschreibung

### Ausgangssituation (AS-IS)

- Bewerbungen kommen per E-Mail in einer zentralen HR-Mailbox an.  
- HR öffnet jede E-Mail und lädt die Dokumente einzeln herunter.  
- Ablage erfolgt manuell in Google Drive.  
- CVs und Motivationsschreiben werden manuell geprüft und bewertet.  
- Offene Stellen liegen im Google Drive als PDFs und müssen händisch gesichtet werden.  
- Ein Matching zwischen Stellen und Bewerbungen existiert nicht oder ist subjektiv.  
- Einladungen oder Absagen werden manuell versendet.  
- Terminvereinbarungen (Google Calendar) erfolgen manuell.

### Gewünschtes Verhalten (TO-BE)

- Robot überwacht die HR-Mailbox automatisch.  
- Bei einer Bewerbung werden alle Anhänge extrahiert und strukturiert in Google Drive abgelegt.  
- Ein Agent analysiert die Inhalte der CVs und Motivationsschreiben.  
- Stellenausschreibungen werden automatisch aus Google Drive geladen und analysiert.  
- Ein Match Score (0–100) wird berechnet.  
- Score ≥ 60 → automatische Einladung + Terminbuchung.  
- Score < 60 → automatische Absage per E-Mail.  
- Vollständiges Logging aller Schritte.

---

## Beteiligte Systeme

- Gmail  
- Google Drive  
- Google Calendar  
- UiPath Orchestrator  
- UiPath Studio / Assistant  
- UiPath Document Understanding  
- UiPath Agentic Framework (LLM-basierte Analyse)  
- PDF Reader (UiPath)

---

## Anforderungen

### Funktionale Anforderungen

1. Überwachung der HR-Mailbox auf eingehende Bewerbungen  
2. Extraktion sämtlicher Dokumente aus der E-Mail  
3. Ablage in Google Drive nach definiertem Ordnerschema  
4. Analyse von Bewerbungsunterlagen  
5. Analyse der Stellenausschreibungen (PDF)  
6. Berechnung eines Match Scores (0–100)  
7. Automatische Entscheidung basierend auf Score  
8. Versand von Einladungen oder Absagen  
9. Automatische Terminbuchung im Google Calendar  
10. Logging aller Verarbeitungsschritte im Orchestrator

### Nicht-funktionale Anforderungen

- Verarbeitung einer Bewerbung innerhalb von < 5 Minuten  
- Hohe OCR-Qualität bei schlechten PDFs  
- DSGVO-konforme Speicherung  
- Hohe Stabilität trotz unterschiedlicher Dateiformate

---

## Input / Output

### Input

- E-Mail mit Bewerbungsunterlagen (PDF, DOCX, ZIP usw.)  
- Stellenausschreibungen als PDF im Google Drive  

### Output

- Strukturierte Ablage in Google Drive  
- Match Score pro Bewerbung  
- Automatische Absage oder Einladung  
- Kalendertermin für Interviews  

---

## Besonderheiten / Randbedingungen

### Bekannte Probleme oder Einschränkungen

- Bewerbungsdokumente können unterschiedliche Formate und Qualität haben  
- Manche Dokumente benötigen OCR  
- ZIP-Dateien müssen entpackt werden  
- Rechte und API-Zugriffe für Google Workspace müssen eingerichtet sein  
- Stellenausschreibungen sind nicht standardisiert aufgebaut  

### Offene Punkte

- Welche LLM-Plattform soll verwendet werden (OpenAI, Google, UiPath Autopilot)?  
- Wer soll als Teilnehmer im Interviewtermin eingetragen werden?  
- Welche E-Mail-Texte sollen genutzt werden?  
- Wie soll mit fehlenden Dokumenten umgegangen werden?

---

## Notizen

- HR wünscht ein Reporting über alle Bewerbungsprozesse  
- Optionale spätere Integration eines ATS  
- Möglichkeit zur Erweiterung um ein Bewertungs-Dashboard für HR  
