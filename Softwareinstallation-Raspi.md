# Einrichtung der Speicherkarte

Einrichtung einer neuen SD-Karte für das Icecream-Inventory

## Bevorzugte Methode: Kopieren eines vorgefertigten Image auf eine leere SD Karte

Der Vorteil hierbei ist, dass diese Methode sich durchführen lässt, ohne dass das Raspi dazu einen Internetzugang benötigt. Außerdem ist sie am schnellsten. Das Raspi benötigt keinen Inernenzugang. Es erhält in einem Schritt eine funktionierende und vollständige Installation.

Durch die Installation werden alle bestehenden Daten auf der SD-Karte überschrieben!

1. Formatieren einer SD-Karte von mind. 8 GB, mit FAT32, über die gesamte Größe
2. Mit lsblk das Laufwerk lokalisieren (in diesem Beispiel: /dev/sdd)
3. Sicherstellen, dass die Karte nicht gemountet ist (ggf. mit umount, Kontrolle mit lsblk, Moutnpoint muss leer sein)
4. Kopieren der Imagedatei (Beispiel: 8GBSDRaspiIcecream-20200504.img) auf die Karte (Beispiel /dev/sdd) mit dd:

    sudo dd if=/home/meinname/meinraspitopf/8GBSDRaspiIcecream-20200504.img of=/dev/sdd bs=4M

 ** Obacht! Das überschreibt das gesamte Laufwerk /dev/sdd ohne weitere Warung oder Abfrage **

5. Mit lsblk 

### Hinweise zur Erzeugung von Image-Dateien:

Benennungskonvention: 8GBRaspiIcecream-20200504.img

* 8GB: Das Image passt auf eine SD-Karte mit 8 GB oder mehr Speicherkapazität.
* Icecream: Das Image enthält die Komplette Icecreaminventory-Software (nicht nur Raspbian)
* Das Datum des Softwarestands, Format YYYYMMDD


Benennungskonvention für Image-Dateien:

## Einrichtung einer neuen Speicherkarte mit einem frischen Raspbian System

Bei diesem Vorgehen wird eine leere, mit FAT32 formatierte Speicherkarte mit einem Raspbian Systemimage bespielt. Weitere Komponenten werden im Verlauf dazukopiert. Das Verfahren lässt sich mit und ohne Internetzugriff des Raspi durchführen. Wo sich dadurch Abweichungen ergeben, sind diese beschrieben.

Wenn **kein** Internetzugriff auf dem Raspi bestehen, ist folgendes wichtig:

* Man muss auf das Aktualisieren des Raspbian-Systems beim erstmaligen Start verzichten
* Man muss eine Speicherkarte mit min. 16 GB verwenden, um Platz für das "Raspbian Buster with desktop and recommended software" zu haben. Dieses enthält das vorinstallierte JDK, das benötigt wird, aber ohne Netz nicht nachinstalliert werden kann.
* Die Dateien für libccid und pcscd (z.B. libccid_1.4.30-1_armhf.deb und pcscd_1.8.24-1_armhf.deb) müssen vor deren Installation auf dem Raspi aus einem Archiv nach /var/cache/apt/archives kopiert werden. Auf dem Raspi werden diese dann von apt-get install pcscd gefunden und installiert.
* Wie kommt man an diese Pakete: Über eiin Raspi mit Netzzugriff! Herunterladen mit sudo apt-get -d install pcscd. Für libccid und pcscd landet je eine Datei in /etc/apt/archives, die gesichert und archiviert werden kann.


Voraussetzung: Leere Speicherkarte mit mind. 16 GB (Sonderfall: 8 GB), gesamte Speicherkarte eingerichtet als FAT32.

Alle evtl. vorhandenen Dateienn auf der Karte werden im Zuge der Installation gelöscht.

Vorbemerkung: Benötigt das Raspi-Netzwerk-Zugriff?


### 1. Herunterladen des Raspbian Image als ZIP-Datei hier:

https://www.raspberrypi.org/downloads/raspbian

Für Speicherkarten mit mind. 16 GB das Raspbian Buster with desktop and recommended software

Für Speicherkarten mit 8 GB das Raspbian Buster with desktop (OHNE "recommended software"). Dieses Image (und damit 8 GB Karten) nur verwenden, wenn das Raspi Netzwerkzugriff hat, denn hier muss manuell das JDK nebst abhängiger Pakete nachinstalliert werden - geht nur mit Netzwerkzugriff.

### 2. Kopieren des Raspbian Image auf die Speicherkarte

    unzip -p ~/Downloads/2020-02-13-raspbian-buster-full.zip | sudo dd of=/dev/sdd

Der Name der ZIP-Datei kann variieren!

### 3. Konfigurieren der Speicherkarte für den Touchscreen am Raspi

Um eine Speicherkarte auf dem Produktiv-Raspi betreiben zu können, ist wegen des Touchscreens eine Anpassung an einer Konfigurationsdatei auf der SD-Karte erforderlich: [Konfiguration für den Touchscreen am Raspi](KonfigurationTouchscreen)

Auf der Speicherkarte (ggf. nach umount/mount) sieht man nach dem Aufspielen des Images zwei Partitionen: boot und rootfs.

Falls man sie nicht sieht:
* Raspi an einen Monitor anschließen (der Touchscreen wird jetzt nicht angesprochen!)
* Karte Einlegen. Einige Minuten warten, bis das Raspi die Partitionen auf der SD Karte eingerichtet hat.
* Wenn das Raspi regulär hochfährt (Bildschirmausgabe OK?) können jetzt bereits die Schritte zur Konfiguration gem. ->Punkt 4 und ->Punkt 5 vorgenommen werden)
* Raspbian regulär herunterfahren, Karte wieder entnehmen.

Um die Unterstützung für das Touchscreen-Display auf dem Produktiv-Raspi zu erhalten: In der boot-Partition die Datei config.txt mit Administratorrechten editieren. Dabei werden folgende Einstellungen eingefügt:

    hdmi_force_hotplug=1
    enable_uart=1
    dtparam=audio=on
    max_usb_current=1
    hdmi_force_hotplug=1
    config_hdmi_boost=7
    hdmi_group=2
    hdmi_mode=1
    hdmi_mode=87
    hdmi_drive=1
    display_rotate=0
    hdmi_cvt 1024 600 60 6 0 0 0


### 4. Starten des Raspi mit der neuen Speicherkarte. Vornehmen der gewünschten Einstellungen. Falls ein Netzwerkzugriff besteht, die Raspbian Software aktualisieren.

Wenn das Raspi das Dateisystem nicht automatisch so konfiguriert, dass das Dateisystem den gesamten Speicherplatz der Karte nutzt (insbesondere die zweite, ext4-Partition), dann in der Raspbi-Shell mit Root-Rechten 

    raspi-config --exand-rootfs 

ausführen. raspi-config kann auch ohne Parameter gestartet werden und läuft dann interaktiv ab.

### 5. Zusätzliche Software auf dem Raspi einrichten

Nur wenn das kleine Systempaket Raspbian Buster with desktop (OHNE "recommended software") installiert wird, muss das JDK manuell installiert werden - das benötigt Netzzugriff:

    sudo apt update

    sudo apt install default-jdk

PCSCD muss auf jeden Fall installiert werden:

Mit Netzzugriff:

    sudo apt install pcscd

Ohne Netzzugriff müssen VORHER die archivierten Dateien für libccid und pcscd (z.B. libccid_1.4.30-1_armhf.deb und pcscd_1.8.24-1_armhf.deb) nach /var/cache/apt/archives kopiert werden. Diese werden dann von

    apt-get install pcscd

gefunden und installiert.



### 6. Kopieren der Icecreminventory-Software

/home/pi: h2.ice.mv.db, h2ice.mv.de, @Isyfact, Desktop
/root: Icecreaminventory*.jar, run*.sh, static, LCD-Show, h2server, properties



## Nicht empfohlene Methode: Klonen einer Speicherkarte direkt auf dem Raspi

Das funktioniert zwar, deckt aber die Anforderung nicht ab: 

Anschließen eines externen Kartenlesers an einen freien USB-Anschluss, Einlegen einer FAT32-formatierten SD-Karte. Identifizieren des Quelllaufwerks (typisch mmcblk01) und des Ziellaufwerks (typisch sda). Verwendung des "SD Card Copier" Programms über das Raspberry Menü. Es können auch Karten unterschiedlicher Größe verwendet werden. Auf eine 8BG-SD-Karte kann aber nur von einer 8GB-Karte kopiert werden. Alle evtl. vorhandenen Dateienn auf der Karte werden im Zuge der Installation gelöscht.


