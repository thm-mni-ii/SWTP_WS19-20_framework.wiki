Login-Klasse hat die folgende Aufgaben:
1. (Anmelden) Überprüft, ob die Zugangsdaten korrekt sind und stellt eine Verbindung zwischen Client und Server her.
1. (Registrieren) Registrieren eine neue Daten in der Datenbank.
1. (Abmelden) Die Verbindung zwischen Client und Server unterbrechen.
1. Andere Funktionen wie: Passwort zurücksetzen.

### Login requests/responses:  
Es gibt mehrere Fälle, die in dieser Klasse behandelt werden.  
Fall 1: Anmeldung erfolgreich  
Fall 10: oder Fall 11: Ungültiger Benutzername oder Passwort  
Fall 12: Registrierung erfolgreich  
Fall 13: Die Fehlerregistrierung wurde abgebrochen  
Fall 14: E-Mail ist bereits registriert  
Fall 15: Bitte bestätigen Sie Ihre E-Mail  
Fall 16: E-Mail zum Zurücksetzen des Passworts erfolgreich gesendet  
Fall 17: Fehler Sendeanforderung wurde abgebrochen  
Fall 18: Rücksetz-E-Mail konnte nicht gesendet werden  
Fall 19: Benutzer nicht in Datenbank gefunden (alles in Ordnung) -> vollständiges Register (im Register Fenster)  
Fall 20: Benutzername ist schon vergeben  
Fall 21: Benutzername wurde gefunden -> Überprüfung: ob E-Mail verifiziert ist (im Login Fenster)  

### Einen neuen Benutzer hinzufügen:  
Damit der Benutzer registriert werden kann, wird geprüft, ob der Benutzer registriert ist oder nicht.  
` public void checkIfUserRegister();`  
Die eingegebenen Informationen werden dann geprüft und aufbereitet, damit sie später in die Datenbank geschrieben werden können. 
`public void registerNewUser();`  
Schließlich wird der neue Benutzer in die Datenbank geschrieben.  
`private void writeNewUser(string userId, string name, string email);`  

### Das Einloggen:
Um der Benutzer anzumelden, wird überprüft, ob der Benutzer bereits existiert. `public void checkUserExist();`  
Anschließend wird der Anmeldevorgang abgeschlossen, indem die persönlichen Daten überprüft werden.  
`public void completeLogin(string resEmail);`  

### Zurücksetzen des Passworts:  
`public void resetPassword();` sendet eine Wiederherstellungs-E-Mail, um das Passwort zurückzusetzen.  

Weitere Informationen finden Sie hier: [Firebase in Unity](https://firebase.google.com/docs/database/unity/start)