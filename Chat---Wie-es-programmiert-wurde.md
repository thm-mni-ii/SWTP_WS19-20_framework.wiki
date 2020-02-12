Um den Chat zu programmieren, benötigt man einen Server und einen Client.  
Den Server finden Sie hier: [Aufbau des Servers](https://github.com/thm-mni-ii/SWTP_WS19-20_framework/wiki/Aufbau-des-Servers)  

### Client  
Der Client hat die Aufgabe, dass er die Nachrichten vom Server analysiert oder an den Server schickt.  
Um die Daten zu verarbeiten, die vom Server gesendet sind, wurde die Methode `public void HandleData(Byte[] data);` verwendet.

### Nachrichten-Typen sind:
Fall 1: Daten sind nur für Server und sollten hier niemals verwendet werden  
Fall 2: Eine Nachricht empfangen  
Fall 3: Eine Private Nachricht für speziellen Kunden  
Fall 4: Eine Party hosten, um ein neues Party zu erstellen  
Fall 5: Die Liste vom Server aktualisiert  
Fall 6: Zu einer Party beitreten  
Fall 7: Die Party wurde geschlossen.  
Fall 8: Beitritt fehlgeschlagen  
Fall 9: Die Hostliste aktualisieren  
