# Peatea Portal

Statische Portal-Startseite für private Anwendungen auf `peatea.de`. Die Seite verwendet Supabase Auth mit eingeladenen Konten und verlinkt die Anwendungen auf derselben IONOS-Domain.

## Struktur

```text
index.html       Anmeldung und Willkommensportal
config/sites.js  zentrale Liste der verlinkten Anwendungen
```

Die eigentlichen Anwendungen liegen separat im IONOS-Webspace:

- `https://peatea.de/immorechner/`
- `https://peatea.de/urlaubsstatistik/`

## Weitere Anwendung verlinken

In `config/sites.js` einen Eintrag in `window.PORTAL_SITES` ergänzen:

```js
{
  name: 'Neue Anwendung',
  description: 'Kurze Beschreibung.',
  url: 'https://peatea.de/neue-anwendung/',
  icon: '🗂️'
}
```

Die Link-Karten öffnen im selben Browser-Tab. Die Anwendungen müssen im IONOS-Webspace unter dem jeweiligen Pfad bereitgestellt sein.

## Anmeldung und Zugriff

Das Portal nutzt Supabase Auth. Neue Konten werden weiterhin ausschließlich vom Administrator eingeladen; öffentliche Registrierung ist nicht enthalten. Projekt-URL und Publishable Key stehen am Anfang des Inline-Skripts in `index.html`. Dort niemals einen Supabase Secret- oder Service-Role-Key eintragen.

Der Portal-Login steuert die Portaloberfläche. Der IONOS-Verzeichnisschutz muss weiterhin auf den gemeinsamen Webroot angewendet sein, damit direkte Aufrufe der HTML-Dateien ebenfalls geschützt bleiben. Unterseiten auf derselben Domain können die gespeicherte Supabase-Sitzung derselben Herkunft verwenden, sofern sie dieselbe Supabase-Konfiguration nutzen.

## Veröffentlichung

Den Inhalt des Repositories in den IONOS-Webroot kopieren. Der Portal-Einstieg ist dann `https://peatea.de/`; die Rechner müssen in den obigen Unterverzeichnissen liegen. Für Supabase unter **Authentication → URL Configuration** `https://peatea.de/` als Site URL und Redirect-URL erlauben.
