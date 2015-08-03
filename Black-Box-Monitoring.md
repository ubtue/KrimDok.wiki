Um zu sehen ob, VuFind zuverlässig läuft, gibt es ein Black-Box-Monitoring-Skript.  Dies ist in `/usr/local/bin/` installiert und wird mittels des Cron-Eintrags

    0 */4 * * * cd "$BSZ_DATEN" && "$BIN/black_box_monitor.py" "$EMAIL" > /tmp/black_box_monitor.log 2>&1

alle 4 Stunden ausgeführt.  Die zugehörige Konfigurationsdatei `black_box_monitor.conf` liegt in `$VUFIND_HOME/ub_tools/bsz_daten`. Für jeden Test gibt es eine Sektion die `TestN` heißt (`N` ist die Nummer des Tests).  Die Tests funktionieren so, dass ein Link, der dem `url`-Eintrag entnommen wird, an VuFind geschickt wird.  Danach wird geprüft ob der Server eine Zeichenkette zurückschickt, welche dem in dem `expected`-Eintrag gefundenen regulären Eintrag entspricht.

Der Link beschreibt eine Suchanfrage. Diesen bekommt man, wenn man per Hand eine Suche auf KrimDok ausführt und die URL aus dem Browser kopiert.