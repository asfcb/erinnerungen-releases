# Erinnerungen – Mac-App

Fertige Versionen der Mac-App „Erinnerungen“ (Apple Silicon + Intel, ab macOS 13).
Dieses Repo enthält nur die App-Dateien und den Update-Feed (`appcast.xml`), keinen Quellcode und keine Daten.

## Installieren

1. **[Erinnerungen-Mac.zip herunterladen](https://raw.githubusercontent.com/asfcb/erinnerungen-releases/main/Erinnerungen-Mac.zip)**
2. ZIP doppelklicken und **Erinnerungen.app** in den Ordner **Programme** ziehen
   (eine ältere Version dort vorher beenden und ersetzen).
3. App öffnen. Beim allerersten Start meldet macOS, dass die App nicht überprüft werden kann:
   **Systemeinstellungen → Datenschutz & Sicherheit → ganz unten „Dennoch öffnen“** klicken.

   Alternativ im Terminal: `xattr -dr com.apple.quarantine /Applications/Erinnerungen.app`

## Updates

Die App prüft automatisch auf neue Versionen und fragt, ob sie das Update installieren soll.
Manuell: **Erinnerungen → Nach Updates suchen …**
