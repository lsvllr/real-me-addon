# Real/Me

Server für die iOS-App Real/Me: Konten, Gruppe und später Fotos, Feed und der tägliche Moment.

## Einrichtung

1. Add-on starten und das **Protokoll** öffnen. Beim ersten Start steht dort ein Einladungscode:
   `no accounts yet: register the first account (group owner) with this invite code`.
2. In der App mit diesem Code registrieren. Dieses Konto wird Gruppenleitung und kann weitere Einladungen erzeugen.
3. Im Cloudflared-Add-on einen Public Hostname anlegen: `real.vollrath.app` → `http://<Hostname>:8000`.
   Den Hostnamen zeigt die Info-Seite dieses Add-ons.

Das Add-on hat keinen Port nach außen. Es ist nur im HA-Netz und über den Tunnel erreichbar.

## Optionen

| Option | Bedeutung |
|---|---|
| `app_url` | Öffentliche URL ohne `/` am Ende |
| `secret_key` | Schlüssel für die Access-Tokens. Leer lassen: dann entsteht `jwt.key` im Datenordner |
| `group_name` | Name der Gruppe, die beim ersten Start entsteht |
| `timezone` | Zeitzone der Gruppe (IANA-Name, z. B. `Europe/Berlin`) |
| `log_level` | `debug`, `info`, `warn` oder `error` |

## Daten

- Datenbank (`realme.db`) und `jwt.key`: `/addon_configs/<id>_real_me`, per Samba unter `addon_configs` erreichbar und in den HA-Backups enthalten.
- Bilder: `/media/real_me`. **Nicht** in den HA-Backups, bitte separat sichern.
- Während einer HA-Sicherung stoppt das Add-on kurz, damit die SQLite-Datei konsistent bleibt.
