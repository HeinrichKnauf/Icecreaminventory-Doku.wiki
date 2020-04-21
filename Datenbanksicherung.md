## Manuelle Sicherung

Aktuell (21.4.2020) kann die Sicherung nur manuell erfolgen. Gesichert wird die Datei /home/pi/h2ice.mv.db

Zur Sicherung wird das Raspi heruntergefahren, die Speicherkarte entnommen, und Datei /home/pi/h2ice.mv.db auf einen Linuxrechner kopiert = gesichert. Danach das Raspi und die Eiscremesoftware [neu starten](https://github.com/HeinrichKnauf/Icecreaminventory-Doku/wiki/Softwareinstallation-Raspi#icecreamsoftware-auf-dem-raspi-starten)

Bitte bei jeder durchgeführten Sicherung den [Nachweis über manuelle Sicherungen](NachweismanuelleSicherung) führen.

## Konzept für die automatische Sicherung

* Zur Sicherung während der Laufzeit wird eine WLAN-Verbindung zum Raspi hergestellt.
* Das produktive Raspi ist bereits mit einem eingeschalteten WLAN-Adapter ausgestattet. Der Netzwerkname ist sprechend und das Gerät lässt sich so leicht finden.
* Ein weiterer Linux-Rechner wird mit einem WLAN-Empfänger ausgestattet und mit dem Raspi verbunden.
* Bei jedem Start (also in der Regel täglich) fragt dieser Linux-Rechner die aktuelle Datenbank am Raspi ab und legt lokal eine Sicherung ab.
* Vorschlag 1 für diese Datenbankabfrage: Über eine zu implementierende REST-Abfrage am Icecreaminventory-Backend. Diese Abfrage wird JSON oder HTML Daten zurückliefern, also keine Binärkopie der h2ice.mv.db. Für das Restore ist daher eine deckungsgleiche REST-Funktion zu implementieren.
* Vorschlag 2 für diese Datenabfrage: Eine 

