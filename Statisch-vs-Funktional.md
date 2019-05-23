Der Unterschied zwischen dem statischen und funktionalen Code besteht beim Erstellen der Threads in der Serverklasse.

Statisch:
* Für jeden Client wird in einem eigenen Thread eine Instanz der Klasse ClientHandler erzeugt.
![](https://github.com/petrye/Projekt-Modere-Programmierkonzepte-/blob/master/Snippet/Thread.JPG)

Funktional:
* Für jeden Client wird ein eigener Thread erstellt, dem die run()-Methode der Klasse ClientHandler übergeben wird.
* Dadurch wird die Klasse ClientHandler nicht mehr benötigt.

(hier Bild einfügen, "wie" die Funktion funktional übergeben wird, siehe nächste Zeile)

```new Thread(() -> { run()-Methode }).start();```

run()-Methode evtl. mit ... abkürzen oder Verweis auf ClientHandler irgendwie machen...