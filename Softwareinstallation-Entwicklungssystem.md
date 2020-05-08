Alle Softwaresysteme für die Entwicklung stehen sowohl für Linux als auch für Windows zur Verfügung. Dadurch ist die Entwicklung prinzipiell auf beiden Betreibssystemen möglich. Alle Angaben in diesem Text beziehen sich aber auf Linux. Das Hostsystem Raspbian leitet sich von Debian ab. 

## Backend

1. Java installieren. 

    Aktuell wird OpenJDK 11 für Entwicklung und Betrieb verwendet. Die aktuelle Version ist für das modulare JDK 11 eingerichtet, oder neuer. Neu eingerichtete Raspi-Systeme haben als Standard aber auch ein aktuelleres OpenJDK 11 installiert. 

    Ältere Versionen des Icecream-Inventory-Backend-Pakets sind nicht dafür konfiguriert, mit einem modularen JDK wie OpenJDK 11 zu bauen. Hierfür wird als JDK jdk-8u172-linux-x64 benötigt. Die .tar.gz Datei ist auf Anfrage verfügbar. Auf dem Produktiv-Raspi ist ebenfalls nur ein JDK 8 installiert. 


2. Entwicklungssystem installieren

    Das Icecreaminventory-Backend ist ein SPRING-Project. Als Entwicklungssystem kommen in Frage

    * Eclipse mit Spring Plugin
    * Spring Tools Suite 4

3. Backend Software installieren

    Die Software wird in Github bereitgestellt. icecreaminventory-backend-master.tar entpacken, empfohlenes Ziellaufwerk unter Linux:

        ~/icecreaminventory-backend-master

     und in Eclipse bzw. STS als Projekt hinzufügen.

4. Bauen 

    Wenn beim Bauen fehler auftreten im Sinne fehlender javax.smartcardio Pakete, sollte überprüft werden, ob das passende JDK und die passende Projekteinstellung verwendet wird: Für OpenJDK 11 muss JDK jdk-8u172-linux-x64 installiert sein.

5. Starten als Java Application 

    Main Class ist de.bund.bva.icecreaminventory.application.Application.

6. Browserzugriff

    localhost:8090
 
## Frontend

1. Angular CLI installieren (https://angular.io/guide/setup-local) 

2. icecreaminventory-frontend-master.tar entpacken und ins Verzeichnis wechseln

3. Compilieren und starten einfach mit ng serve im Verzeichnis

a. Auch hier treten beim Bauen Fehler auf, was meine ich vor allem an den genutzten Versionen von 
Angular und den verschiedenen Komponenten lag. Ich meine, ich habe ein update auf das gesamte 
Projekt gemacht, aber genau weiß ich es leider nicht mehr, war ein bisschen rumprobieren und wir 
können das gerne telefonisch machen, wenn du an diesem Punkt bist.

4. Wenn es erfolgreich gestartet ist, dann im Browser http://localhost:4200/ aufrufen und du siehst 
die Eiskasse. 

5. Als Editor habe ich Visual Studio code installiert und nutze hier zusätzlich einige Angular plugins. 
Da können wir dann bei Bedarf mal schauen.

 