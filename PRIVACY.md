# Datenschutzerklärung – Mailflow

Stand: 4. Dezember 2026

Mailflow ist ein E-Mail-Programm, das auf deinem Computer läuft. Es ist ein privates Freizeitprojekt von
Daniel Bürge, Rafz, Schweiz, und wird nicht kommerziell angeboten.

## Kurz gesagt

Mailflow hat **keinen eigenen Server**. Deine E-Mails, Kontakte und Einstellungen werden ausschliesslich auf
deinem Computer verarbeitet und gespeichert. Der Entwickler erhält keine deiner Daten.

## Zugriff auf dein Google-Konto

Wenn du ein Gmail-Konto anmeldest, greift Mailflow über die offiziellen Google-Schnittstellen direkt von
deinem Computer aus auf dein Konto zu:

- **Gmail** (`gmail.modify`): E-Mails lesen, senden, als gelesen markieren, archivieren, löschen, Labels und
  Entwürfe verwalten – so wie du es in Mailflow auslöst.
- **Gmail-Einstellungen** (`gmail.settings.basic`): Filter anlegen und entfernen, z.B. wenn du einen
  Absender blockierst oder einen Filter erstellst.
- **Google-Kontakte** (`contacts`, `contacts.other.readonly`): Fotos und Adressen für Absenderbilder und
  Adressvorschläge; Kontakte anlegen, wenn du „Zu Kontakten hinzufügen“ wählst.

Diese Daten werden nur auf deinem Computer zwischengespeichert (für die Anzeige und den Offline-Zugriff) und
nicht an Dritte weitergegeben. Die Anmeldedaten (Zugriffs-Tokens, Passwörter) liegen im Schlüsselbund von
macOS bzw. im Windows Credential Manager.

Die Nutzung von Daten aus Google-Schnittstellen hält sich an die
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
einschliesslich der Anforderungen zur eingeschränkten Nutzung („Limited Use“).

## Verbindungen zu anderen Diensten

- **Dein E-Mail-Anbieter** (Google bzw. dein IMAP/SMTP-Server) – zum Abrufen und Senden deiner Mails.
- **Absenderbilder:** Für Firmenlogos ruft Mailflow öffentliche Symbole von der Webseite der Absender-Domain ab
  (z.B. `example.com/favicon.ico` oder BIMI-Einträge). Dabei wird nur die Domain verwendet, keine Mail-Inhalte.
- **KI-Schreibhilfe (optional):** Nur wenn du selbst einen Anthropic-API-Schlüssel hinterlegst und die Funktion
  nutzt, wird der jeweils gewählte Text an Anthropic (Claude) gesendet.
- **Updates:** Mailflow fragt bei GitHub nach, ob eine neue Version vorliegt.
- **Optionale Mac-Integrationen:** Apple Erinnerungen und Bear erhalten nur die Inhalte, die du ausdrücklich
  dorthin schickst.

## Löschen

Entfernst du ein Konto in Mailflow, werden die lokal gespeicherten Daten dieses Kontos gelöscht und die
Anmeldung widerrufen. Den Zugriff kannst du jederzeit auch in deinem Google-Konto unter
[Drittanbieter-Apps](https://myaccount.google.com/connections) entziehen.

## Kontakt

Fragen über [GitHub-Issues](https://github.com/buerge/mailflow-releases/issues) in diesem Repository.
