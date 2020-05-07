## Icecreamsoftware auf dem Raspi starten

Dieses Verfahren gilt für beide Raspis.


Nach dem Neustart des Raspi:

1. Konsole öffnen:

    `sudo -i`

    `pcscd -f -d`

    Dadurch wird der Prozess gestartet, der den Speicherkartenleser überwacht. Die Optionen -d -f sind optional; durch -f wird der Prozess im Vordergrund gestartet, durch -d werden zusätzliche Debuginformationen ausgegeben.

2. Konsole öffnen

    `sudo -i`

    `./run.sh`


    Dadruch wird die "produktive" Version des Icecreaminventory für das jeweilige Gerät/die jeweilige Installation auf der Speicherkarte gestartet. Falls eine "staging" oder "unstable" Version auf der jeweiligen Speicherkarte vorhanden ist, kann diese mit  anstelle von run.sh gestartet werden mitmit:

    `./run2.sh`

3. Broswer öffnen

    `localhost:8090`

    Alternativ kann der Browser auch über die Konsole mit `chromium-browser` gestartet werden.

    Nach dem Start des Backend-Servers (run.sh) dauert es einige Zeit, bis dass auch der Webserver läuft. Also nicht die Geduld verlieren, wenn im Browser zunächst nichts kommt.

4. Kiosk Mode - F11

    Mit F11 den Chromium in den Vollbildmodus versetzenn.




