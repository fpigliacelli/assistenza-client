# Client RustDesk personalizzato

Compila RustDesk 1.5.5 per Windows (x64), macOS (Intel e Apple Silicon) e Linux (x64)
con server e chiave gia inseriti.

1. Settings > Secrets and variables > Actions: crea i secret
   - `RENDEZVOUS_SERVER`: IP o dominio del server, senza `http://`
   - `RS_PUB_KEY`: contenuto di `id_ed25519.pub` (chiave pubblica)
2. Actions > "Compila client personalizzato" > Run workflow (di default solo Windows)
3. I file sono in Releases, sotto il tag `client`; per Windows il file e `Assistenza.exe`

Modifiche rispetto all'originale: server e chiave predefiniti, controllo degli
aggiornamenti ufficiali disattivato. Lo script e in `.github/workflows/flutter-build.yml`.

Codice originale: https://github.com/rustdesk/rustdesk (licenza AGPL-3.0).
