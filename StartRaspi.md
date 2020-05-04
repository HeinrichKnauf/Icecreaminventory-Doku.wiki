## Icecreamsoftware auf dem Raspi starten

Dieses Verfahren gilt für beide Raspis.

Das Frontend läuft in einem Tomcat-Server, der über das Jar-Paket gestartet wird. Alle Dateien des
Frontent befinden sich in /root/static. Der Tomcat-Server greift darauf zu.
Das gilt für beide Geräte

Nach dem Neustart des Raspi:

1. Konsole öffnen:

    `sudo -i`

    `pcscd -f -d`

2. Konsole öffnen

    `sudo -i`

    `./run.sh`


    Dadruch wird die "produktive" Version des Icecreaminventory für das jeweilige Gerät/die jeweilige Installation auf der Speicherkarte gestartet. Falls eine "staging" oder "unstable" Version auf der jeweiligen Speicherkarte vorhanden ist, kann diese mit  anstelle von run.sh gestartet werden mitmit:

    `./run2.sh`

3. Broswer öffnen

    `localhost:8090`

    Alternativ kann der Browser auch über die Konsole mit `chromium-browser` gestartet werden.

Nach dem Start des Backend-Servers (run.sh) dauert es einige Zeit, bis dass auch der Webserver läuft. Also nicht die Gedult verlieren, wenn im Browser zunächst nichts kommt.



