Erstellt einen Client (Socket), der sich auf den lokalen Server verbindet
* Scanner scn, Inetadress ip & Socket s (mit ip & Port von ss) initialisieren
1. Input- & Outputstream von Socket s empfangen
2. Endlosschleife erzeugen
3. Inputstream (Nachricht von ss) printen
4. Eingabe mit scn scannen und mit Outputstream an ss senden
5. Falls Eingabe = "Exit", s mit close() schließen und Endlosschleife verlassen
6. Ansonsten Inputstream lesen und printen
7. Zurück zu 3. und auf Eingabe warten
