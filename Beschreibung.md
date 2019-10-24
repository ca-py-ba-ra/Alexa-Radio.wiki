# Beschreibung

## Funktion

Der Alexa Voice Service kontaktiert einen Externen Webserver, auf dem der Skill ausgeführt wird.

Wenn ein Titel abgespielt werden soll, liefert der Skill einen Link auf den externen Webserver (z.B. <https://extern.alexaendpoint.sample/music/sample.mp3>). Der externe Webserver sendet einen Redirect auf den internen Webserver (z.B. <http://intern.webserver.sample:88/sample.mp3>) und der Echo spielt die Musik vom internen Webserver ab.

Der Umweg über den externen Webserver ist leider nötig da Amazon keine Rückgaben akzeptiert die auf nicht öffentliche Resourcen zeigen. Amazon prüft scheinbar die IP Adresse des Webservers auf dem die Musik liegt und blockt aktiv alles was in einem Privatem IP Netz liegt. Der Echo selber prüft aber nicht und folgt einfach dem Redirect.

## Bestandteile

Das Projekt besteht aktuell aus 2 Teilen:

* [radio.go](radio) - dem eigentlichen Skill

* [scanner.go](scanner) - Tool zum katalogisieren der Musikdateien in der Datenbank
