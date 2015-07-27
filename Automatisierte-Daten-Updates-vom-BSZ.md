Komplett neue Datenabzüge als auch Differenzabzüge und Löschlisten werden vom BSZ auf deren FTP-Server periodisch bereitgestellt.  Cron-Skripte verarbeiten diese dann und spielen sie automatisch in KrimDok ein.  Die vom BSZ-Server herunterkopierten Daten als auch die Konfigurationsdateien der Skripte befinden sich in `/usr/local/vufind2/bsz_daten`. Die Skripte selbst und die Bibliotheksmodule `util.py` und `process_util.py` sind in `/usr/local/bin`.

## Allgemeines zum Crontab

Die Annahme ist, dass im Crontab die folgenden Environment-Variablen gesetzt sind:

     PATH=/usr/local/bin:/bin:/usr/bin
     SHELL=/bin/bash
     BSZ_DATEN=/usr/local/vufind2/ub_tools/bsz_daten

## Komplettabzüge

Komplettabzüge (und auch die Differenzabzüge und Löschlisten) werden mittels des Skripts `fetch_marc_updates.py`, welches in `/usr/local/bin` installiert ist und mit `cron` nächtlich um 3 Uhr früh ausgeführt.  Der Crontab-Eintrag ist wie folgt:

      0 3 * * * cd "$BSZ_DATEN" && /usr/local/bin/fetch_marc_updates.py krimdok-team@ub.uni-tuebingen.de > /tmp/fetch_marc_updates.log 2>&1

Das Bearbeiten der heruntergeladenen Daten und Einspielen in SOLR erfolgt mit dem `initiate_marc_pipeline.py`-Skript welches täglich um 5 Uhr morgens ausgeführt wird.  Der zugehörige Crontab-Eintrag ist:

     0 5 * * * cd "$BSZ_DATEN" && /usr/local/bin/initiate_marc_pipeline.py krimdok-team@ub.uni-tuebingen.de /usr/local/bin/krimdok_marc_pipeline.sh > /tmp/initiate_marc_pipeline.log 2>&1

## Differenzabzüge und Löschlisten

Differenzabzüge und Löschlisten werden auch mittels des `fetch_marc_updates.py` vom BSZ FTP-Server heruntergezogen.  Das Skript `handle_partial_updates.py` bringt alte Komplettabzüge mit Hilfe der Differenzabzüge und der Löschlisten auf den neuesten Stand so dass ein späterer Aufruf von ` initiate_marc_pipeline.py` damit arbeiten kann.  Der Crontab-Eintrag um `handle_partial_updates.py` täglich um 4 Uhr morgens ausführen zu lassen lautet:

    0 4 * * * cd "$BSZ_DATEN" && /usr/local/bin/handle_partial_updates.py krimdok-team@ub.uni-tuebingen.de > /tmp/handle_partial_updates.log 2>&1

## Einrichten von erweiterten Fehlermeldungen per E-Mail 

Da, wenn Probleme bei den Cron-Jobs auftreten etc., zum Teil nur Emails an
Root versendet werden sollte mit Postfix eine E-Mail-Benachrichtigung eingerichtet werden:

    yum install postfix
    echo "root:           krimdok-team@ub.uni-tuebingen.de" >> /etc/aliases
    newaliases
    systemctl restart postfix.service

Zum Testen der korrekten Konfiguration kann folgendes Kommando genutzt werden:

    echo "From root on $(hostname)." | mail -s "test message" root