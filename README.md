# Mein 2027 – Web-App

Eigenständige App für iPhone, iPad und Mac. Kostenlos, ohne Ablaufdatum, offline nutzbar.
Die Daten werden über eine Datei in deiner Dropbox (oder OneDrive) zwischen deinen Geräten abgeglichen.

## Einmalige Einrichtung

### 1. Dropbox-App anlegen (2 Minuten)
1. https://www.dropbox.com/developers/apps öffnen und mit deinem Dropbox-Konto anmelden.
2. **Create app** → **Scoped access** → **App folder** → Name z. B. `mein-2027-noah` → **Create app**.
3. Tab **Permissions**: `files.content.read` und `files.content.write` anhaken → **Submit**.
4. Tab **Settings** → **OAuth 2 / Redirect URIs**: die Adresse der App eintragen
   (z. B. `https://nroesener.github.io/mein-2027/`) → **Add**.
5. Den **App key** kopieren und in `config.js` bei `clientId` eintragen.

### 2. Auf die Geräte holen
- **iPhone/iPad:** Adresse in Safari öffnen → Teilen → **Zum Home-Bildschirm**.
- **Mac:** Adresse in Safari öffnen → Ablage → **Zum Dock hinzufügen**.

### 3. Verbinden
In der App: Mehr → **Sync** → **Bei Dropbox anmelden**. Einmal pro Gerät.

### Daten aus dem Claude-Artifact übernehmen
Im Artifact: Mehr → Aussehen → **Daten exportieren**. In der App: Mehr → Sync → einfügen → **Importieren**.

## Updates
Neue Version der Dateien hochladen und in `sw.js` die Versionsnummer erhöhen.
Die App holt sich die neue Version beim nächsten Start automatisch.

## OneDrive statt Dropbox
In `config.js` `provider: "onedrive"` setzen und als `clientId` die Client-ID einer
App-Registrierung im Microsoft Entra Admin Center eintragen (Plattform „Single-Page-Anwendung“,
Redirect-URI wie oben, Berechtigung `Files.ReadWrite.AppFolder`). Mit privatem Microsoft-Konto
braucht man dafür ein eigenes Entra-Verzeichnis.
