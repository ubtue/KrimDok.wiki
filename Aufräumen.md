Beim Herunterladen und Aufbereiten der Daten vom BSZ erstehen diverse Dateien mit Namen die Zeichenfolgen der Art `JJMMTT` (Jahr + Monat + Tag) enthalten.  Damit diese nicht ins Endlose wachsen wird ein Cron-Skript namens `purge_old_data.py` regelmäßig ausgeführt:

    0 6 * * * cd "$BSZ_DATEN" && purge_old_data.py "$EMAIL" "$BSZ_DATEN" > /tmp/purge_old_data.log 2>&1

Die Konfigurationsdatei befindet sich in `/usr/local/vufind2/ub_tools/bsz_daten` und lautet `purge_old_data.conf`.