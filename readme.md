# Team To-Do App

Eine schlanke, mobile **Progressive Web App (PWA)** zur Verwaltung von Aufgaben, Terminen/Deadlines und Infonotizen für mehrere Teams – inklusive **Google-Drive-Synchronisation**, **Rechtematrix**, **Deadline-Benachrichtigungen** und **Druckansicht**.

Die App läuft vollständig im Browser (Single-File-Architektur) und kann kostenlos über **GitHub Pages** gehostet werden.

---

## ✨ Funktionen

- **Mehrere Teams**: Beliebig viele Teams anlegen, umbenennen, wechseln oder entfernen (z. B. *Orga-Team*, *Technik*, *Festausschuss*).
- **Drei Eintragstypen**:
  - **To-Do**: Aufgaben mit Status-Umschaltung (*Offen → In Arbeit → Erledigt*).
  - **Termin / Deadline**: Termine mit Datum, Uhrzeit und automatischer Hervorhebung.
  - **Infonotiz**: Freies Textfeld für Hinweise, Telefonnummern oder Checklisten (oben anpinnbar).
- **Zwei Zuständige**: Pro Aufgabe oder Termin können bis zu **2 verantwortliche Personen** zugewiesen werden.
- **Deadline-Benachrichtigungen**: Visuelle Warnungen (*Überfällig* in Rot, *Bald fällig* in Orange) sowie optionale Browser-Benachrichtigungen.
- **Admin-Maske & Rechtematrix**: Mitarbeiter mit Name und Gmail-Adresse verwalten und Zugriffsrechte (*Zugriff*, *Lesen*, *Schreiben*, *Team-Admin*) je Team steuern.
- **Google-Drive-Synchronisation**: Automatischer Abgleich aller Teams über JSON-Dateien im Google Drive (per Zeitstempel-Merge) mit lokalem Offline-Fallback (`localStorage`).
- **Drucken & Teilen**:
  - Saubere A4-Druckansicht mit Vereinslogo (`@media print`).
  - Teilen per E-Mail/Messenger oder Kopieren als formatierter Text.
  - CSV-Export für Excel.
- **Datensicherung**: Kompletter JSON-Export und -Import aller Teams, Benutzer und Aufgaben.
- **PWA & Dark Mode**: Installierbar auf dem Smartphone-Startbildschirm, offline nutzbar und mit automatischem Dunkelmodus.

---

## 📁 Projektdateien

Für das Hosting auf GitHub Pages werden folgende Dateien im Hauptverzeichnis (*Root*) benötigt:

| Datei | Beschreibung |
| :--- | :--- |
| `index.html` | Komplette Web-App (HTML, CSS & JavaScript in einer Datei) |
| `manifest.json` | PWA-Manifest (Name, Farben, Icons für die Installation) |
| `sw.js` | Service Worker für Offline-Unterstützung & Caching |
| `icon-192.png` | App-Logo / Icon (192×192 Pixel, auch für Header & Druckansicht) |

---

## 🚀 Einrichtung auf GitHub Pages

1. Erstelle ein neues, öffentliches Repository auf GitHub (z. B. `team-todo`).
2. Lade `index.html`, `manifest.json`, `sw.js` und `icon-192.png` in das Hauptverzeichnis hoch.
3. Öffne **Settings → Pages**.
4. Wähle unter *Build and deployment*:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` / `(root)`
5. Klicke auf **Save**. Nach ca. 1–2 Minuten ist die App unter `https://<DEIN-NAME>.github.io/<REPO-NAME>/` erreichbar.

---

## ☁️ Google Drive Synchronisation einrichten

1. Öffne die [Google Cloud Console](https://console.cloud.google.com/) und wähle dein Projekt (oder erstelle ein neues).
2. Aktiviere die **Google Drive API**.
3. Konfiguriere den **OAuth-Zustimmungsbildschirm** (Typ *Extern*, Scope `.../auth/drive`).
   - Im Status *Testen* alle Gmail-Adressen der Teammitglieder als **Testnutzer** hinzufügen.
4. Erstelle unter **Anmeldedaten** eine **OAuth-Client-ID** (Typ *Webanwendung*).
   - **Autorisierte JavaScript-Quellen**: `https://<DEIN-NAME>.github.io` (ohne Unterordner).
5. Trage die Client-ID in der `index.html` bei `DEFAULT_CLIENT_ID` ein – oder direkt in der App unter **Menü → Synchronisation (Google Drive)**.

---

## 💾 Datenspeicherung

- **Lokal (`localStorage`)**: Jede Änderung wird sofort im Browser gespeichert, damit die App auch offline nutzbar ist.
- **Google Drive**: Bei aktiver Verbindung speichert die App für jedes Team eine eigene JSON-Datei mit dem Präfix `teamtodo-` (z. B. `teamtodo-orga-team-tm_orga.json`) im Google Drive.

---

## 🔄 Updates ausrollen

Wenn du Änderungen an der `index.html` hochlädst, erhöhe in der `sw.js` einfach die Versionsnummer des Caches (z. B. von `team-todo-v1` auf `team-todo-v2`), damit alle installierten Smartphones beim nächsten Start automatisch die neue Version laden.