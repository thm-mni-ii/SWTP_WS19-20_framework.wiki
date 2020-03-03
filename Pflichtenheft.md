# Idee des Projektes
In diesem Projekt, geht es darum, dass wir eine funktionierbare* Plattform für ein Multiplayer Network-Spiel zu entwickeln, die die andere Gruppe (Game) als Basis für ihr Spiel verwenden kann.

*Funktionierbare Plattform heißt, dass die Plattform alle Systemanforderungen erfüllt und einwandfrei funktioniert.

Es wird ein Lobby-System für das Game entwickelt, das folgende Funktionalitäten beinhaltet:
* Registrieren und Login-System
* Chat System (global und privat)
* Server-Client Networking System: Alles rund um Networking wird mithilfe von [Mirror](https://github.com/thm-mni-ii/SWTP_WS19-20_framework/wiki/Verwendung-von-Mirror) realisiert, um die Network-Komponente zwischen dem Server und den Clients verwalten zu können.


# Produktfunktionen

## 1. Registrieren und Login:

Wenn der Player noch nicht registriert ist, muss er sich erstmal registrieren. 
Der Spieler klickt auf „Register“ Button. Dann wird ein neues Fenster mit vier Eingabefeldern geöffnet. Hier gibt der Spieler seine Daten ein: Benutzername, E-Mail-Adresse und Passwort. 
Das Passwort muss zwei Mal geschrieben werden, um zu prüfen, dass die Password-Felder übereinstimmen. Außerdem sollen sich in dem gleichen Fenster zwei Buttons befinden: Ein Button für die Registrierungsanfrage (mit der Bezeichnung „Register") und ein Button (mit der Bezeichnung „Back“) zum Zurückkehren zum Login-Fenster.
Nach dem korrekten Ausfüllen der Felder klickt der Spieler auf "Register", danach wird man automatisch zum Login-Fenster weitergeleitet. Es wird "Registration Successful" angezeigt.

### Nun gibt es folgende fehlerhafte Szenarios für Registrieren/Login:

1. Password und Confirm stimmt nicht überein -> "Password doesn't macht" im Rot wird oben gezeigt.
1. Email ist schon regestriert -> "Email Adress is already registerd"
1. Email ist schon regestriert aber noch nicht bestätigt -> "Please confirm your Email first"
1. Benuztername ist schon vergeben -> "Username is taken"
1. beim Login ein falscher Benutzername oder Passwort -> "invalid Username or Password"
1. Login beim noch nicht laufendem Server -> "Networkserver Offline"


## 2. Lobby und Chat:

Nun kann sich der Spieler im Spiel einloggen , danach kommt er in die Lobby, wo sich folgende Elemente befinden:
1.	Der Spieler als 3D Symbol (ein
1. Campus 3D (von der THM Gießen)
2.	Beleuchtende Sterne neben den Gebäuden: Der ist quasi ein Treffpunkt für den Spieler, die zusammen spielen möchten. Um ein Spiel zu starten, muss mindestens 3 Spieler geben, die sich für ein Modul interessieren. 
3.	der Name des Players steht auf seinem 3D Symbol.
4.	Log-out Button oben rechts
1. Unten Rechts befindet sich das Score vom Spieler

Im Chat-Fenster können die Spieler vor dem Spiel zusammen chatten, wenn sie in einen Raum das Spiel starten, wird ein neues leeres Chat-Fenster erstellt.
Oben bei "logout" kann der Spieler das Lobby verlassen und zurück zum Login/Registrieren kehren.

## 3.  Funktionierende Partybildung:
Jeder Spieler soll ein separates Spiel starten können, und in ein (schon von einem anderen Spieler) erstelltes Spiel beitreten dürfen.
Wenn ein Spieler ein Spiel startet , soll ein neuen Raum mit einem eindeutigen Raum-Id
erstellt werden. 
Für jeden Raum soll ein separates Chat existieren , in der nur die Spieler in dem gleichen Raum chatten können. Nur derjenige, der das Spiel erstellt hat, darf das Spiel starten.
Der Zugang zu einem erstellten Spiel erfolgt über die Raum-Name.

Solange das Spiel startet, dürfen keine Spieler mehr das Spiel beitreten, bis das Spiel zu Ende ist.

## 4. Modular Erweiterbar:
Das Spiel-System soll besondere Flexibilität für individuelle Funktionsanforderungen erlauben. Das heißt , zukünftige Funktionalitäten sollen hinzugefügt werden können , ohne dass die anderen Funktionen beeinflusst werden.