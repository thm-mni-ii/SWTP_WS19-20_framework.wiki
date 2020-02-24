Um den Verbindungsserver aufzubauen, wurde [Telepathy](https://mirror-networking.com/docs/Transports/Telepathy.html) verwendet.  
Der Server enthält eine Benutzerliste, mit der der Server den Absender kennt. Der Server bearbeitet die Daten, die von den Clients an den Server gesendet werden.  
Um die Typen der Nachrichten (Privat oder Public) unterscheiden zu können, hat jeder Typ eine Nummer.
Jede Nummer repräsentiert eine Anfrage vom Kunde.
Dafür ist die Methode `void HandleMessage(Byte[] data); ` programmiert. Diese Methode empfängt die Daten und verarbeitet sie basierend auf dem Typ der Nachricht.  

### Arten von Anfragen sind:
Fall 1: benutzerinformation nach verbindung  
Fall 2: Textnachricht an alle  
Fall 3: Private Textnachricht  
Fall 4: Eine Host-Party-Anfrage  
Fall 5: nur für client sollte hier nicht verwendet werden  
Fall 6: Party (Gruppe) anfragen  
Fall 7: Partyanfrage stornieren (wird vom Host gesendet)  
Fall 8: Spieler hat eine Gruppe (Party) verlassen  
Fall 9: Spieler ist bereit