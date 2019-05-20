# (nur bei statischer Version notwendig)
* Subklasse von Thread, Objekt wird bei jeder Clientanfrage an den Server erzeugt
* run()-Methode soll Nutzer fragen, Antwort auslesen und diese zurückgeben
Da jeder Client einen eigenen In- & Outputstream erhalten soll, müssen die drei Attribute 
(Inputstream dis, Outputstream dos & Socket s) initialisiert und dem Konstruktor übergeben werden.

run()-Methode:
1. Endlosschleife erzeugen
2. im try/catch Block findet die Verarbeitung der Nachrichten statt
3. Anfrage über den Outputstream an den Client, Vorschläge zur Eingabe (Date, Exit)
4. Eingabe vom Client über Inputstream lesen
5. Antwort an den Client über Outputstream
6. Zurück zu 3. und auf Eingabe warten
