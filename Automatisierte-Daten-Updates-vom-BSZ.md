# Übersicht

Komplett neue Datenabzüge als auch Differenzabzüge und Löschlisten werden vom BSZ auf deren FTP-Server periodisch bereitgestellt.  Cron-Skripte verarbeiten diese dann und spielen sie automatisch in KrimDok ein.

# Komplettabzüge

Komplettabzüge (und auch die Differenzabzüge und Löschlisten) werden mittels des Skripts `fetch_marc_updates.py`, welches in `/usr/local/bin` installiert ist und mir `cron` nächtlich um 3 Uhr früh ausgeführt wird.

# Differenzabzüge und Löschlisten
