Am "Neuen" Raspi ist versuchsweise an der SPI-Schnittstelle ein RC522-Kartenleser angeschlossen. Mit diesem
Kartenleser können unsere Hausausweise gegenwärtig nicht gelesen werden. Wenn man sich für den Einsatz dieser Kartenleser entscheiden sollte, wäre folgendes nötig:

* Der Einsatz separater RFID-Karten
* Umprogrammierung der Schnittstelle des Backend zum Kartenleser

Insgesamt haben wir zwei Kartenleser RC522. Ein PC hat keine SPI-Schnittstelle, sodass sich die Kartenleser dort nicht nutzen lassen.

Beispiele für die RC522-Kartenleser auf der Raspi-SDCard

`cd ~/Projekte/rc522mon`

`[clear &&] make && sudo ./rc522mon -l 3 -d -v`

`cd ~Projects/rest ./run_card_service.sh`

