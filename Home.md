## Wie funktioniert das Ganze?
Die Tabelle in der Datenbank heisst user und hat sechs Spalten. 
1. Hier wird die ID gespeichert, um einen Benutzer eindeutig zu identifizieren.
2. Hier wird der NAME gespeichert, wird verwendet, um einen User anzumelden.
3. Hier wird das PASSWORD verschlüsselt abgespeichert. Dieses wird ebenfalls zum Anmelden verwendet.
4. Hier wird die Anzahl Coins gespeichert. Werden verwendet, um den User zu motivieren wieder zu kommen.
5. Hier wird LASTONLINE gespeichert. Jedes Mal wenn sich der Benutzer anmeldet, wird dieser Wert angepasst.
6. Hier wird die SERIE gespeichert. Wie viele Tage in folge der Benutzer online ist.

Aus Lastonline und der Serie wird überprüft, ob die Serie noch aktuell ist oder neu gestartet werden muss.

Im Produktionsordner conf befindet sich die Datei function.php. Hier werden die Werte des Tageslogin Bonus definiert.
Welche Farben sollen die Elemente haben? Wie Soll die Währung heissen? Was ist die maximale Serie? Und wie stark verändert sich die Belohnung von Tag zu Tag? Diese Fragen kann der Administrator seiner Seite entsprechend anpassen.

Im Ordner Classes sind die Datenabfragen aus der Datenbank gespeichert.
Im Ordner Elements sind die Einzelne Elemente gespeichert, die jeweils über die index.php geladen werden.
Im Order JS sind externe Scripts (JQuery und LeanModal) enthalten.
Im Ordner Scripts ist der Codesnipet für den Countdown in der Tageslogin Bonus Übersicht, sowie den über JASON aufgerufen Script, um den Username ohne neues Seitenladen mit der Datenbank abzugleichen, ob der Name bereits vergeben ist.