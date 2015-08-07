# Die MARC-21 Pipeline

## Einführung

Die MARC-Datensätze (übergeordnete und Titeldaten) die wir vom BSZ bekommen
werden nicht direkt in VuFind importiert sondern zuerst mit verschiedenen
C++-Filtern aufbereitet. (Die Pipeline wird in KrimDok mittels eines von `cron` gestarteten Python-Skriptes mit dem Namen `initiate_marc_pipeline.py` ausgeführt.)

## 1. Filtern von übergeordneten Daten

Da ein Abzug der übergeordneten Daten des BSZs mehr Datensätze erhält als
von uns gewünscht ist müssen wir diese mit unserem Tool "marc_filter" filtern.

Gewünscht ist Lokalsätze nur bei den folgenden 3 Bibliothekssigeln
zu behalten:

  * Kriminologisches Institut:
    * ILN 2, ELN TUUBRE
    * Bibliothekssigel 21/110 oder 21-110
    * ISIL DE-21-110

  * Juristisches Seminar:
    * ILN 2, ELN TUUBRC
    * Bibliothekssigel  21/24 oder 21-24
    * ISIL DE-21-24

  * UB:
    * ILN 1, ELN TUUB
    * Bibliothekssigel 21
    * ISIL DE-21

Dazu sollte `krimdok_filter` wie folgt aufgerufen werden:\

>   krimdoc_filter --bibliotheks-sigel-filtern ÜbergeordneteTitelundLokaldaten.mrc \
    ÜbergeordneteTitelundLokaldaten-filtered.mrc

Die erwünschte gefilterte Ausgabe ist dann in `ÜbergeordneteTitelundLokaldaten-filtered.mrc` zu finden.


## 2. Normalisieren von 856u-Feldern

In 856u-Felder kommen zum Teil URNs vor.  Wir wollen diese durch URLs
ersetzten indem wir "urn:" durch "https://nbn-resolving.org/" ersetzen.  Bei allen
anderen Links die nicht mit "http:" oder "https:" anfangen versuchen wir unser Glück
indem wir "http://" vor dem Link einfügen.  Desweiteren gibt es Datensätze in denen
sowohl URNs als auch die HTTP-Links dieser URNs, versehen mit einem Resolver-Präfix,
vorkommen.  Diese nutzlosen Duplikate sollten auch entfernt werden.  Das Kommando
hierzu lautet:

>   krimdoc_filter --normalise-urls xxx.mrc xxx-normalised.mrc

Dieses Filtern muss sowohl für die übergeordneten Daten als auch für die Titeldaten
erfolgen.  Die Ausgabedateien werden dann per unserer Konvention
`ÜbergeordneteTitelundLokaldaten-filtered-and-normalised.mrc` und
`TitelUndLokaldaten-normalised.mrc` genannt.


## 3. Bidirektionales Verknüpfen von über- und untergeordneten Werken

Hierbei geht es z.B. um das Verknüpfen einer Serie mit den einzelnen Bänden oder einer
Zeitschrift mit den einzelnen Artikeln etc.  Die Verknüpfung der Untergeordneten Werke
mit den übergeordneten ist hierbei schon vorhanden aber die Verknüpfung der übergeordneten
Werke mit den Untergeordneten nicht.

>   create_child_refs.sh

Dieses Skript erzeugt 3 Ausgabedateien:

  1. child_refs
  2. child_titles
  3. parent_refs

`child_refs` enthält eine durch Doppelpunkte getrennet Liste.  Der erste Listeneintag ist
eine ID eines Übergeordneten Werks.  Die Restlichen sind die IDs der zugehörigen, untergeordneten
Werke.  `child_titles` enthält eine Liste der Titel der Untergeordneten Werke.  Das Format
von `child_titles` ist wie folgt: Child-ID gefolgt von einem Doppelpunkt, gefolget von 245a,
dem MARC-Feld aus dem der Titel kommt, gefolgt von einem Doppelpunkt, gefolgt von dem Titel.
`parent_refs` enthält ID-Paare.  Der erste Partner ist eine ID eines untergeordneten Werks und
der zweite Partner die ID des zugehörigen übergeordneten Werks.

Die IDs der untergeordneten Werke werden den übergeordneten Werken mittles des `add_child_refs`
Tools hinzugefügt.  Der Aufruf lautet:

>   add_child_refs ÜbergeordneteTitelUndLokaldaten-filtered-and-normalised.mrc \
    ÜbergeordneteTitelUndLokaldaten-filtered-and-normalised-with-child-refs.mrc child_refs child_titles


## 4. Hinzufügen von fehlenden ISSNs im Feld 773x von Artikeldatensätzen 

In untergeordneten Werken fehlem oftmals die ISSNs der übergeordneten Werke, diese können miitels
des `add_issn_to_articles` Tools hinzugefügt werden, und zwar mittels des Kommandos

>   add_issn_to_articles TitelUndLokaldaten-normalised.mrc \
    ÜbergeordneteTitelUndLokaldaten-filtered-and-normalised-with-child-refs.mrc \
    TitelUndLokaldaten-normalised-with-issns.mrc


## 5. Aufbereitung von Volltext-Links

Beim Import von MARC-21-Datensätzen in SOLR wird auch eine Volltextindexierung vorgenommen.  Um
diese zu ermöglichen müssen die Texte im Vorraus schon heruntergeladen werden.  Dies geschieht mit
dem `create_full_text_db` Tool welches auch die MARC-Datensätze anpasst.  Die Volltext-Links
werden dabei aus dem Feld 856u extrahiert, ja nach URL-Muster werden dann die, meist PDFs,
heruntergeladen, und, falls nötig, mit Hilfe des Helferskripts `pdf_images_to_text.sh` und Tesseract
Texte extrahiert.  Die extrahierten Texte werden in einer Kyotocabinet-Key/Value-Datenbank gespeichert.
Diese wird dann wieder beim Datenimport in SOLR ausgelesen und zwar mittels des `full_text_lookup`
Tools.

>   create_full_text_db TitelUndLokaldaten-normalised-with-issns.mrc \
    TitelUndLokaldaten-normalised-with-issns-and-full-text-links.mrc \
    full_text.db

Die `full_text.db` Datei muss dann vor dem nächsten Datenimport ins VuFind ins Verzeichnis `/var/lib/tuelib/` kopiert werden.


## One Script to Rule Them All

Weil es zu aufwendig ist, diese Phasen alle einzeln anzuwerfen gibt es
das `krimdok_marc_pipeline.sh` Skript.  Dieses erwartet als Eingabe zwei
Dateien mit Namen die den Mustern `ÜbergeordneteTitelUndLokaldaten-DDMMYY.mrc`
und `TitelUndLokaldaten-DDMMYY.mrc` entsprechen.  Der Aufruf erfolgt mittels

>   krimdok_marc_pipeline.sh TitelUndLokaldaten-DDMMYY.mrc ÜbergeordneteTitelUndLokaldaten-DDMMYY.mrc

Wenn das Skript erfolgreich durchläuft, erzeugt es die zwei Dateien
`TitelUndLokaldaten-normalised-with-issns-and-full-text-links-DDMMYY.mrc` und
`ÜbergeordneteTitelUndLokaldaten-filtered-and-normalised-with-child-refs-DDMMYY.mrc`<br />
Das Skript wird normlerweise durch `initiate_marc_pipeline.py` als Cronjob ausgeführt.