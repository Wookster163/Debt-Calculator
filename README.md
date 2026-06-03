# Schuldentracker

PWA-App zum Tracken von Darlehen, Tilgung und Schuldenfreiheit.

## Installation via GitHub Pages (kein Drittanbieter nötig)

### 1. GitHub Repository anlegen

1. [github.com/new](https://github.com/new) → Name: `schulden-tracker`
2. Sichtbarkeit: **Public**
3. **Create repository**

### 2. Code hochladen

**Option A – Web-Interface (kein Git nötig):**
- Im leeren Repo auf **"uploading an existing file"** klicken
- Alle Dateien aus dem ZIP hochladen (**Ordnerstruktur beibehalten!**)
- Wichtig: `.github/workflows/deploy.yml` muss mit hochgeladen werden
- Commit: "Initial commit"

**Option B – Terminal:**
```bash
cd schulden-tracker
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/DEIN-USERNAME/schulden-tracker.git
git push -u origin main
```

### 3. GitHub Pages aktivieren

1. Im Repository → **Settings** → **Pages**
2. Source: **GitHub Actions**
3. Speichern

→ Beim nächsten Push (oder manuell unter Actions → "Run workflow") wird die App gebaut und deployed.

Die App ist dann erreichbar unter:
**`https://DEIN-USERNAME.github.io/schulden-tracker/`**

### 4. Als PWA auf dem Handy installieren

**iPhone (Safari):**
Teilen-Button → „Zum Home-Bildschirm"

**Android (Chrome):**
Drei-Punkte-Menü → „App installieren"

---

## Lokale Entwicklung

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # Produktions-Build
npm run preview    # Build lokal testen
```
