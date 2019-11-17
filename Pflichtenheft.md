# Idee vom Projekt
In diesem Projekt, geht es darum, dass wir ein funktionierbares* Plattform für ein Multiplayer Network Spiel zu entwickeln, um die andere Gruppe (Game) das Plattform als Basis für ihr Spiel verwenden zu können.

Funktionierbares Plattform versteht man, dass das Plattform alle Systemanforderung erfüllt und einwandfrei funktioniert.

Es wird ein Lobby System für das Game entwickelt, welches folgenden Funktionalitäten beinhaltet:
* Registrieren und Login System
* Chat System (Gruppen-und-einzel Chat System)
* Server-Client Networking System: Alles rund um Networking wird mithilfe von [Mirror](https://github.com/thm-mni-ii/SWTP_WS19-20_framework/wiki/Verwendung-von-Mirror) verwendet, um die Network-Komponente zwischen dem Server und den Clients verwalten zu können.


# Produktfunktionen

## 1. Registrieren und Login:

Wenn der Player noch nicht registriert ist, muss er sich erstmal registrieren. Auf „Register“ Button klicken Dann wird ein neues Fenster geöffnet, in dem vier Eingabefelder existieren, wo der Spieler seine Daten, nämlich sein Benutzername, E-Mail-Adresse, und Passwort eingeben soll. 
Das Passwort muss zwei Mal geschrieben werden, um zu prüfen, dass die Password-Felder übereinstimmen. Außerdem sollen sich in dem gleichen Fenster zwei Buttons befinden, ein Button für die Registrierungsanfrage (mit der Bezeichnung „Register") und ein Button (mit der Bezeichnung „Back“) zum Zurückkehren zum Login-Fenster.
Nach dem korrekten Ausfüllen der Feldern klickt der Spieler auf "Register", danach wird es automatisch zum Login //gewandelt// mit "Registration Successful" gezeigt.

### Nun gibt es folgende fehlerhafte Szenarios für Registrieren/Login:

1. Password und Confirm stimmt nicht überein -> "Password doesn't macht" im Rot wird oben gezeigt.
1. Email ist schon regestriert -> "Player is already registerd"
1. Email ist schon regestriert aber noch nicht bestätigt -> "Please confirm your Email first"
1. Benuztername ist schon vergeben -> "Please choose a new Username"
1. beim Login ein falscher Benutzername oder Passwort -> "invalid Username or Password"
1. beim noch nicht laufendem Server -> "Networkserver Offline"


## 2. Lobby und Chat:

Nun kann sich der Spieler im Spiel einloggen , danach kommt er in die Lobby, wo sich folgende Elemente befinden:
1.	Ein Globales Chat-Fenster links
2.	Eine Server-Liste rechts
3.	der Name des Players unten rechts
4.	Log-out Button unten rechts

Im Chat-Fenster können die Spieler vor dem Spiel zusammen chatten, wenn sie in einen Raum das Spiel starten, wird ein neues leeres Chat-Fenster erstellt.
Rechts wird es eine Liste mit den verfügbaren Servern gezeigt. Unten kann der Spieler das Lobby verlassen und zurück zum Login/Registrieren kehren.

## 3.  Funktionierende Partybildung:
Jeder Spieler soll ein separates Spiel starten können, und in ein (schon von einem anderen Spieler) erstelltes Spiel beitreten dürfen.
Wenn ein Spieler ein Spiel startet , soll ein neuen Raum mit einem eindeutigen Raum-Id
erstellt werden. 
Für jeden Raum soll ein separates Chat existieren , in der nur die Spieler in dem gleichen Raum chatten können. Nur derjenige, der das Spiel erstellt hat, darf das Spiel starten.
Der Zugang zu einem erstellten Spiel erfolgt über die Raum-Name

## 4. Modular Erweiterbar:
Das Spiel-System soll besondere Flexibilität für individuelle Funktionsanforderungen erlauben. Das heißt , zukünftige Funktionalitäten sollen hinzugefügt werden können , ohne dass die anderen Funktionen beeinflusst werden.