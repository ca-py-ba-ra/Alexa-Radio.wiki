# Konzeption

Die Musik liegt auf einem NAS und wird über einen Webserver bereitgestellt.
Dem Echo wird über den Skill der Link zur der Musik auf dem Webserver geliefert, dieser Spielt die Musik ab.

[![](https://raw.githubusercontent.com/waringer/Alexa-Radio/master/doc/alexa-radio.png)](https://sketchboard.me/FAXxq2ykfTUC#/)

Benötigt wird:

* Musikdateien in mp3, flac (nur wenn der interne Webserver das OnTheFly in mp3 umwandeln kann - siehe utils), ogg oder m4a Format
* Ein "interner" Webserver (z.B. nginx) der auf die Musikdateien zugreifen kann - ist im selben Netz wie der Echo
* Ein "externer" Webserver der den Skill offiziell Hostet und von Amazon angesprochen wird (muss eins gültiges Zertifikat für HTTPS haben!)
* Ein Server auf dem der Skill läuft - kann z.B. auch der Server mit dem externen Webserver sein
* Ein MySQL oder MariaDB Server - der Skill verwaltet darin die Playlisten

Der externe und der interne Webserver können auch identisch sein, man sollte dann nur dafür sorgen das die Musikdateien nicht für jeden im Netz abrufbar sind.
