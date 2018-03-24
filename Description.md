To play a track the skill provide a link to the external webserver (such as <https://extern.alexaendpoint.sample/music/sample.mp3>). The external webserver then sends a redirect to the internal webserver (such as <http://intern.webserver.sample:88/sample.mp3>) and the Echo plays the music from the internal webserver.

The indirection over the external webserver is required because Amazon rejects links to private resources. It looks like Amazon checks if the IP of the webserver is in a private network and activly blocks such resonses. The Echo itself don't make any checks and follow the redirects.

The project actual have 2 parts:
* radio.go - the skill itself
* scanner.go - tool to catalog the music files into the database
