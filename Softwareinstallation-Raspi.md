## Einrichtung der Speicherkarte

Die Einrichtung einer Speicherkarte kann auf zwei Wegen erfolgen:

1. "From Scratch", wobei mit dem Aufspielen des Raspbian auf eine Speicherkarte begonnen wird, diese Speicherkarte im Raspi 
TODO

### LCD-Display und Touscreen auf dem Produktiv-Raspi unterstützen

Folgende Zeilen müssen in der Datei config.txt in der **/boot**-Partition der SD-Karte am Ende eingefügt werden:

`# uncomment if hdmi display is not detected and composite is being output`
`hdmi_force_hotplug=1`
`enable_uart=1`
`dtparam=audio=on`
`max_usb_current=1`
`hdmi_force_hotplug=1`
`config_hdmi_boost=7`
`hdmi_group=2`
`hdmi_mode=1`
`hdmi_mode=87`
`hdmi_drive=1`
`display_rotate=0`
`hdmi_cvt 1024 600 60 6 0 0 0`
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




