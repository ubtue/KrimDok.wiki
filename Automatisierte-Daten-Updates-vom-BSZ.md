# Übersicht

Komplett neue Datenabzüge als auch Differenzabzüge und Löschlisten werden vom BSZ auf deren FTP-Server periodisch bereitgestellt.  Cron-Skripte verarbeiten diese dann und spielen sie automatisch in KrimDok ein.  Die vom BSZ-Server herunterkopiereten Daten als auch die Konfigurationsdateien der Skripte befinden sich in `/usr/local/vufind2/bsz_daten`.

# Komplettabzüge

Komplettabzüge (und auch die Differenzabzüge und Löschlisten) werden mittels des Skripts `fetch_marc_updates.py`, welches in `/usr/local/bin` installiert ist und mir `cron` nächtlich um 3 Uhr früh ausgeführt wird.  Der Crontab-Eintrag ist wie folgt:

      `0 3 * * * cd /usr/local/vufind2/bsz_daten && /usr/local/bin/fetch_marc_updates.py > /tmp/fetch_marc_updates.log 2>&1`

# Differenzabzüge und Löschlisten
