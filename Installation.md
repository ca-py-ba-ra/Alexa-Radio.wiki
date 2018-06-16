Diese Anleitung ist noch unvollständig und freut sich über jede Verbesserung!

### Zur Installation des Skills braucht man:
- Einen Server auf dem man etwas Installieren kann (_Ich gehe hier von Linux aus kann aber theoretisch auch Windows sein_)
- Der Server muss vom Internet über HTTPS erreichbar sein (_Ich empfehle den WebServer [Nginx](http://nginx.org/en/download.html)_)
- Eine Datenbank auf [MariaDB](https://downloads.mariadb.org/) oder [MySql](https://www.mysql.com/downloads/) (_Ich empfehle MariaDB_)
- Die Sprache [Go](https://golang.org/dl/) muss auf dem Server installiert sein
- Entweder hat der Server auf dem der Skill läuft zugriff auf die Musikdateien oder man braucht einen 2. Server mit einem WebServer der zugriff hat.
-  Ein [Amazon Developer Konto (Kostenlos)](https://developer.amazon.com/alexa/)

### Installation des Skills:
- Runter laden der Sourcen und ggf. entpacken

`git clone https://github.com/waringer/Alexa-Radio.git`

- Erzeugen der Ausführbaren Dateien mittels build.sh (_Erzeugt ein "bin" Unterverzeichnis wo die Ausführbaren Dateien danach liegen. Der Skill ist die Datei "radio"._)
- Erzeugen und anpassen der Konfiguration (_radio.conf_) im bin Verzeichnis. Eine Beispielkonfiguration ist im radio Verzeichnis mit dem Namen "radio.conf" zu vorhanden. Die Beschreibung der Konfigurationsdatei ist [hier](Konfiguration) zu finden.
- Init Script zum Automatischem Start des Skills beim Reboot schreiben und aktivieren. Beispiele liegen im util Ordner.
    - _FreeBSD_: 
        - Die Datei '_radio_' aus dem '_bin_' Verzeichnis nach '_/usr/local/bin/_' kopieren.
        - Die Datei '_radio.conf_' in das Verzeichnis '_/usr/local/etc/_' kopieren.
        - Die Datei freebsd_init als '_alexa_radio_' nach '_/usr/local/etc/rc.d/_' kopieren und in die Datei '_/etc/rc.conf_' die Zeile '_alexa_radio_enable="YES"_' einfügen.
    - _Linux mit SystemD_:
        - Die Datei '_radio_' aus dem '_bin_' Verzeichnis nach '_/usr/local/bin/_' kopieren.
        - Die Datei '_radio.conf_' in das Verzeichnis '_/etc/_' kopieren.
        - Die Datei '_systemd_init_' als '_alexa-radio.service_' nach '_/etc/systemd/system/_' kopieren. und die folgenden befehle als root ausführen:
            - _systemctl daemon-reload_
            - _systemctl enable alexa-radio.service_
    - Der Service kann dann mittels '_service alexa-radio start_' gestartet werden.

### Vorbereiten der Datenbank:
- Anlegen einer eigenen Datenbank

`CREATE DATABASE DATENBANKNAME;`

- Anlegen eines Datenbanknutzers mit Passwort

`CREATE USER 'BENUTZERNAME'@'%' IDENTIFIED BY 'PASSWORT';`

- Dem neuen Datenbanknutzer Rechte auf die neue Datenbank geben

`GRANT ALL ON DATENBANKNAME.* TO 'BENUTZERNAME'@'%';`

- Anlegen der Datenbankstruktur mittels dem Script sql/create.sql

`mysql -u BENUTZERNAME -p DATENBANKNAME < sql/create.sql`

### Anpassen des Webservers:
- Konfiguration des Webservers so anpassen das der Skill unter HTTPS mit einem gültigem Zertifikat erreichbar ist (_Ein Beispiel für Nginx liegt unter util/nginx_external.conf und util/nginx_internal.conf_)

### Scannen der eigenen lokalen Musiksammlung:
- Konfiguration für den Scanner erstellen
- Scanner laufen lassen zum füllen der Datenbank

### Bei Amazon muss man den Skill über ein Developer Konto anmelden!
- Login auf der Amazon [Konsole](https://developer.amazon.com/alexa/console/ask)
- "_Create Skill_"
    - Skill Name: "_Network Music Player_" - Der Anzeige-Name des Skills bei Amazon
    - Skill created will default to: "_German_" - Die Sprache des Skills
    - Skill Model: "_Custom_" - Das ist ein Custom Skill
    - Invocation Name: "_m c p_" - So wird der Skill von euch angesprochen (Ich hab Ihn M.C.P. genennt)
    - Interaction Model -> JSON Editor: AmazonSkill/Model.json hochladen
    - Interfaces: Audio Player einschalten, alles andere aus
    - Endpoint: HTTPS -> Default Region: "https://your.domain.tld/echo/radio
    - Account Linking: nichts gewählt
    - Permissions: keine gewählt

