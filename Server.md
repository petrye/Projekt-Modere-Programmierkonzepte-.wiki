Erstellt einen lokalen Server (Server Socket), der Verbindungsanfragen von Clients akzeptiert
* Server Socket ss mit Port (int) initialisieren
1. Endlosschleife erzeugen
2. In try/catch Block Verbindungsanfragen von Clients akzeptieren und Input- & Outputstreams vom Client Socket empfangen
3. Jedem Client einen neuen Thread (ClientHandler) zuweisen und starten (Funktional: ClientHandler/run-Methode wird direkt dem Thread übergeben)
4. Zurück zu 2. und auf neue Verbindungsanfrage warten
