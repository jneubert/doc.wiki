
## Vorbereitung

auf den QS-Seiten, so dass die Prod-Instanz unberührt bleibt

- Fusszeilen mit rdf/nt/ttl-Links raus
- "Log in or register ..." auf den Seiten raus
- Suche raus


## einmalige Generierung mit httrack

gibt es Optimierungpotential bei den Parametern?


## alte Seiten (bis Ende 2023)

- Verzeichnisstruktur wie durch httrack erstellt bleibt komplett erhalten
- in /blog/.htaccess (und später ggf. anderen weiterverwendeten Verzeichnissen) werden Redirects für die vorhandenen Dateien auf die sprachspezifische Verzeichnisse erstellt, und die Dateien anschließend gelöscht
- im /.htaccess wird eine generelle Redirect-Regel erstellt, die von {slug} auf {slug}.html redirected (weil Links ohne .html gibt)


## neue Seiten

### für neue Inhalte werden nicht mehr verwendet
* sprachspezifiche Verzeichnisse (de/en)
* drupalspezifische Verzeichnisse (misc/modules/sites)
* das RDFa Markup (bleibt aber in alten Seiten stehen) und die Links auf die RDF-Versionen

### aktive Verzeichnisstruktur

*{neues Verzeichnis}/*

- index.html
- index.md
- en.html -> index.html
- de.html -> index.html
- blog/         # ausschließlich für neue Beiträge
  - {slug}/
    - index.md
    - index.html
- de/
- en/
- project/      # (TODO - falls noch benötigt)
- tag/          # (TODO)
- *bin/*        # Scripte, Aufrufe
- *images/*     # "neue" Images - ggf. symlinks auf bereits irgendwo gespeicherte, die in neuen Seiten verwendet werden
- *styles/*     # es wird versucht, *eine* css-Datei für den eigentlichen Seiteninhalt zu erstellen
- *templates/*  # Pandoc-Templates

Alternativen:
- eigenes html-Verzeichnis, bin/ und templates/ eine Ebene höher
- flache Struktur statt Unterverzeichnis-Struktur unter blog/ (mit {slug}.md und {slug}.html - schwieriger beim Umbenennen


## Workflow

noch nicht getestet

1. Text des reinen Blogbeitrags (ohne Seitenrahmen) wird in Markdown geschrieben und korrigiert
2. per Template (mit dem Seitenrahmen in HTML) wird daraus eine HTML-Seite unter blog/{slug} generiert
3. es gibt eine .md-Version (als Kopie der HTML-Version!) von /index, in die händisch der verlinkte Titel und der Anreiser-Text des neuen Beitrags (in Markdown) eingesetzt werden. Pandoc lässt das HTML-Markup unberührt und konvertiert nur den Markdown-Anteil.
4. make-File zur Neugenerierung aller HTML-Seiten (wenn sich z.B. im Seitenrahmen-Template was geändert hat).

Eine Konvertierung alter Seiten in Markdown wird händisch sehr aufwendig, weil viele Drupal-HTML-Strukturen nicht erkannt werden (z.B. Tabellen), obwohl sie zumindest in Github-flavoured Markdown (Pandoc-Outputformat gfm) erlaubt sind.

