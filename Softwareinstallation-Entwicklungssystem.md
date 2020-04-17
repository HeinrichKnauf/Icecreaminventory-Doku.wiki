## Backend

1. Java installieren. Ich habe java-11, ich weiß nicht, ob und wie es mit einer anderen Version läuft.

2. Eclipse (oder Programm deiner Wahl) installieren

3. icecreaminventory-backend-master.tar entpacken und in Eclipse als Projekt hinzufügen.

4. Bauen: Beim Bauen treten Fehler auf, weil bei dir kein Smardcard Reader angeschlossen ist. Hierfür 
kannst du einiges im Code auskommentieren, ich habe dir als Beispiel meine UserService.java 
(src/main/java/de.bund.bva.icecreaminventory.service) angehangen. Hier ist z.B. in addUser() und 
updateUser() einiges auskommentiert. Aber ich meine, es wären noch mehr Fehler aufgetreten, ich hatte 
mich einfach an den auftretenden Fehlermeldungen entlang gehangelt.

5. Starten als Java Application, Main Class ist 
de.bund.bva.icecreaminventory.application.Application.

 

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

 