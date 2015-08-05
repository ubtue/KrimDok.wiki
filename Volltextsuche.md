# Volltextsuche

## Übersicht

Beim Datenimport werden URLs, welche auf die Texte verweisen, aus dem MARC-21-Unterfeld `856e` ausgelesen und an den Indexierer Tika übergeben.  Dieser erzeugt den in SOLR gepeicherten Index.  Der Lookup der Texte beim Import geschiet mittels des in `/var/www/cgi-bin/` installierten `full_text_lookup` CGI-Programms.

## Update

Die Datenbank wird unter folgendem Pfad gespeichert:

>    /var/lib/tuelib/full_text.db

## Praktische Kommandos

Anzeige des Dokumententyps der ersten 1000 Einträge in der Volltext-DB mit ID:

>    for i in `seq 1 1000`; do /var/www/cgi-bin/full_text_lookup $i | head -c 40 | awk -F";" '{printf $1}'; echo -e "\t" $i; done/usr
