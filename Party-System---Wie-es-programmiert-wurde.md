Das Partysystem verfolgt alle Spiele, Hosts und Parteimitglieder.
Gruppen werden im Partysystem gebildet, um ein Spiel zu starten.

Die Aufgaben des Partysystems sind:

1. Party Erstellung / Löschen nach einer Anfrage (request).
2. Ein Mitglied zu einer Party hinzufügen / entfernen.
3. Überprüft, ob alle Parteimitglieder bereit sind.
4. Startgame Signal geben.

Die Klasse Party enthalt die Hostname, Aktuelle spieler Anzahl im Party und GameType.


### Party Erstellung / löschen

Ein party wird mit dem Konstruktor Erstellt
`public party(string hostname, string ptype)` 

Das Neues Party Objekt wird in der party Map im server gespeichert
`partyList.Add(new Party( ... , ...))`

Das Löschen einer Party durch Verwenden von `partyList.Remove(String Hostname);` 

### Mitglieder Hinzufügen / Entfernen

Entfernen durch der Klassen Methode `public void removPlayer(int con)`.

Hinzufügen durch der Klassen Methode  `public void addPlayer(int con, PartyPlayer player)`.

### Überprüfen ob alle Spieler bereit sind und Game Starten

Durch der Methode `public bool allPlayersReady()` wird Übergeprüft , ob alle Spieler im Spiel beiert sind, wenn ja, wird das Spiel gestartet feur alle Party Mitglieder.






