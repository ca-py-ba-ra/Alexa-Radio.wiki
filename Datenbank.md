Die Datenbank für den Skill besteht aktuell aus 
* 5 Tabellen
* 2 Views 
* 4 Funktionen
* 2 StoredProcedures

_Die Doku geht nicht auf alle Felder oder Funktionen ein, sondern soll einen Überblick darüber geben was der Skill in der DB macht._

Der Skill identifiziert jeden Echo anhand seiner Amazon-DeviceID. 
Für diese wird in der Tabelle "_DeVice_" ein Eintrag erstellt. 
In der Tabelle kann ein Aliasname für jedes Gerät vergeben werden, was für den Skill selber aktuell aber keine Bedeutung hat und nur dazu dient das wir uns beim Arbeiten in der DB nicht immer die DeviceID merken müssen.
In der Tabelle wird auch gespeichert welchen Track ein Gerät zuletzt abgespielt hat, ob Shuffle aktiviert ist und ob die Endloswiedergabe (Loop) aktiv ist.

In den Tabellen "_ArtisT_", "_AlbuM_" und "_TracK_" werden die gefundenen Infos die der Scanner ermittelt hat gespeichert. 
Die View "_vTrackinfo_" zeigt diese Infos zusammengefasst an.

In der Tabelle "_ActualPlaying_" wird für jede DeviceID gespeichert was abgespielt werden soll.
Die View "_vActualPlaylists_" zeigt das ganze etwas zusammengefasst an.

Hier das Datenbankdiagramm:

    ArtisT --> AlbuM --> TracK --> ActualPlaying  
                                       ^  
    DeVice ----------------------------|  



​ 