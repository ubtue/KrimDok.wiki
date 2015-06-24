# Volltextsuche

## Update

Die Datenbank wird unter folgendem Pfad gespeichert:

>    /var/lib/tuelib/full_text.db

## Praktische Kommandos

Dokumententyp der ersten 1000 Einträge in der Volltext-DB mit ID:

>    for i in `seq 1 1000`; do /var/www/cgi-bin/full_text_lookup $i | head -c 40 | awk -F";" '{printf $1}'; echo -e "\t" $i; done/usr