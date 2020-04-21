# Welcome to the Icecreaminventory wiki!

## Über die Hardware

### Raspberry Pi

Das Icecreaminventory läuft auf Raspberry Pi

"Altes" Raspi, Produktivgerät, Raspi 3 B v.2, ausgestattet mit LCD-Touchscreen

"Neues" Raspi, Staging-Gerät, Raspi 3 B+

### Kartenleser

Es gibt zwei USB-Kartenleser vom Typ SCM SCL011

"Alter" Kartenleser (optisch Neutral), angeschlossen am "Alten" Raspi

"Neuer" Kartenleser (Aufdruck "CosmosDirect")

Die Geräte sind technisch nicht identisch (unterschiedliche Firmware). Für den neuen Kartenleser gibt 
es z.Zt. keine Treibersoftware, die einen Betrieb an einem Raspi erlaubt.

Es werden zwei weitere Kartenleser hinzukommen, die PCSClite kompatibel sind und auf Ihre Tauglichkeit am Raspi getestet werden. Sie stehen dann als Reserve zur Verfügung.

Mehr zur Kartenleser-Software gibt es [hier](Kartenleser-Software)

Am "Neuen" Raspi ist versuchsweise an der SPI-Schnittstelle ein RC522-Kartenleser angeschlossen. Mit diesem
Kartenleser können unsere Hausausweise gegenwärtig nicht gelesen werden. Mehr Infos [hier](RC522)

Hinweise zu den Speicherkarten gibt es [hier](Speicherkarten)

## Über die Software

Die Icecreaminventory-Software besteht aus zwei Komponenten:

* [Icecreaminventory-Backend](Icecreaminventory-Backend)
* [Icecreaminventory-Frontend](Icecreaminventory-Frontend)

Für die Installation gibt es folgende Anleitungen:

* [Anleitung Softwareinstallation Raspi](Softwareinstallation-Raspi)
* [Anleitung Softwareinstallation Entwicklungssystem](Softwareinstallation-Develop)

## Qualitätssicherung

Zur Qualitätssicherung gehören folgende Maßnahmen:

* Regelmäßige [Datenbanksicherung](Datenbanksicherung)

* Das zweite ("neue") Raspberry wird betriebsbereit gemacht, um die Verfügbarkeit des Systems zu gewährleisten

* Dazu gehört, das zweite Raspi mit einem funktionierenden Kartenleser auszustatten

* Prozessdokumentation für die Einrichtung von Raspi und Entwicklungsrechnern in dieser Wiki

* Anforderung im Bereich [Issues](https://github.com/HeinrichKnauf/Icecreaminventory-Doku/issues) in diesem Repository dokumentieren
