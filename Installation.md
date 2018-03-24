Hier aktuell nur eine Kurzfassung:

Zur Installation des Skills braucht man:
- Einen Server auf dem man etwas Installieren kann (_Ich gehe hier von Linux aus kann aber theoretisch auch Windows sein_)
- Der Server muss vom Internet über HTTPS erreichbar sein (_Ich empfehle den WebServer [Nginx](http://nginx.org/en/download.html))
- Eine Datenbank auf [MariaDB](https://downloads.mariadb.org/) oder [MySql](https://www.mysql.com/downloads/) (_Ich empfehle MariaDB_)
- Die Sprache [Go](https://golang.org/dl/) muss auf dem Server installiert sein
- Entweder hat der Server auf dem der Skill läuft zugriff auf die Musikdateien oder man braucht einen 2. Server mit einem WebServer der zugriff hat.

Installation des Skills:
- Runterladen der Sourcen und ggf. entpacken
- Erzeugen der Ausführbaren Datein mittels build.sh (_Erzeugt ein "bin" Unterverzeichniss wo die Ausführbaren Dateien danach liegen. Der Skill ist die Datei "radio"_)
- Erzeugen und anpassen der Configdatei
- Init Script zum Automatischem start des Skills beim reboot schreiben und aktivieren (_im util Ordner liegt ein Beispiel für FreeBSD [freebsd_init], Beispiele für andere Distibutionen kommen später_)

Vorbereiten der Datanbank:
- Anlegen einer eigenen Datenbank
- Anlegen eines Datanbanknutzers mit Passwort
- Dem neuen Datanbanknutzer Rechte auf die neue Datanbank geben
- Anlegen der Datanbankstruktur mittels dem Script sql/create.sql

Anpassen des Webservers:
- Configuration des Webservers so anpassen das der Skill unter HTTPS mit einem gültigem Zertifikat erreichbar ist (_Ein Beispiel für Nginx liegt unter util/nginx_external.conf und util/nginx_internal.conf_)

Scannen der eigenen lokalen Musiksammlung:
- Configdatei für den Scanner erstellen
- Scanner laufen lassen zum füllen der Datenbank