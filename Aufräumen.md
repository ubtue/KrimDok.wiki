Beim Herunterladen und Aufbereiten der Daten vom BSZ erstehen diverse Dateien mit Namen die Zeichenfolgen der Art `JJMMTT` (Jahr + Monat + Tag) enthalten.  Damit diese nicht ins Endlose wachsen wird ein Cron-Skript namens `purge_old_data.py` regelmäßig ausgeführt:

    0 6 * * * purge_old_data.py "$EMAIL" "$BSZ_DATEN"
