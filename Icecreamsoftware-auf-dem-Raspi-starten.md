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


    Auf den 8- und 16-GB Sandisk Speicherkarten steht ggf. ein aktualisiertes Frontend mit neuem Eisauswahldielog zur     Verfügung. Dieses wird anstelle von run.sh gestartet mit:

    `./run2.sh`

3. Broswer öffnen

    `localhost:8090`

    Alternativ kann der Browser auch über die Konsole mit `chromium-browser` gestartet werden.

Nach dem Start des Backend-Servers (run.sh) dauert es einige Zeit, bis dass auch der Webserver läuft. Also nicht die Gedult verlieren, wenn im Browser zunächst nichts kommt.




