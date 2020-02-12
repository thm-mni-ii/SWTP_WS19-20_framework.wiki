Um den Verbindungsserver aufzubauen, wurde [Telepathy](https://mirror-networking.com/docs/Transports/Telepathy.html) verwendet.  
Der Server enthält eine Benutzerliste, mit der der Server den Absender kennt. Der Server Behandelt die Daten, die von den Clients an den Server gesendet werden.  
Um die Typen der Nachrichten unterscheiden zu können, hat jeden Typ eine Nummer.
Jede Nummer repräsentiert eine Anfrage vom Kunde.
Dafür ist die Methode `void HandleMessage(Byte[] data); ` programmiert. Diese Methode empfängt die Daten und verarbeitet sie basierend auf dem Typ der Nachricht.  

### Arten von Anfragen sind:
Fall 1: benutzerinformation nach verbindung  
Fall 2: Text Nachricht an alle  
Fall 3: Private Text Nachricht  
Fall 4: Eine Host-Party-Anfrage  
fall 5: nur für client sollte hier nie verwendet werden  
fall 6: party (Gruppe) anfragen  
Fall 7: Partyanfrage stornieren (wird vom Host gesendet)  
Fall 8: Spieler hat eine Gruppe (Party) verlassen  
Fall 9: spieler ist bereit   