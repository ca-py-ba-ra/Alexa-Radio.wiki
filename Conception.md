The music are provided from a webserver (The files resides on a NAS).
The Echo became the link to the webserver with the music from the skill. The Echo plays the music.

	(NAS) <- NFS -> (Internal Webserver) <- HTTP -> (Echo)

Required:

* The music files in mp3, ogg, m4a or flac (only if the internal webserver can convert it on the fly to mp3 - see utils) format
* A "internal" webserver (such as nginx) that have access to the music files on the NAS - is in the same network as the Echo
* A "external" webserver, endpoint for the skill, requires a valid certificate for HTTPS
* A Server on which thw skill runns - should be the same as the external webserver
* A MySQL or MariaDB server - used by the skill to store the playlists

The internal and the external webserver may be the same, but then look that not everyone will have access to the music files!
