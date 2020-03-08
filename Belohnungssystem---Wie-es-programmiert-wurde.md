Das Belohnungssystem besteht aus mehreren Funktionen, die die Aufgaben haben, Informationen wie der Score des Spielers aus der Datenbank abzurufen und in der Liste der besten Spieler anzuzeigen.  

### Auf die Datenbank zugreifen:  
Durch die Methode `public void updateUsersScores();` werden die Informationen aus der Datenbank abgerufen und in `public Dictionary<string, int> usersScores;` gespeichert.  

Der Score des Spielers kann durch die Methoden `int takeScoreOfPlayer();` / `void putNewScore(int newScore);` abgelesen und aktulisiert werden.

### Aktualisieren der Top-Playerliste:  
Durch die Methode `public void updateTable();` wird die Tabelle der besten Spieler aktualisiert. In der Methode wird eine andere Methode aufgerufen, die ermöglicht eine Zeile in der Tabelle auszufüllen.  
Die Methode sieht so aus: `private void CreateHighscoreEntryTransform(string playername, Transform container, List<Transform> transformList);`  

