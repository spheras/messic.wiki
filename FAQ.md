### Compatible Audio Formats
Messic service doesn't mind what format you upload to the server, because at the end, the responsible to play the audio is not the service itself but the messic client, like the navigator. 
So the answer to the question, Is messic able to reproduce 'whatever' format?, is that it depend's on your client (usually when we speak about the client, we are saying the web messic client).

Messic web client is supported by the [jPlayer](http://jplayer.org/) audio framework.  This framework reproduces the music attending to two possible parameters. If there is the possibility to reproduce with flash, then it will reproduce with flash and all the formats that flash is able to reproduce.  Otherwise, the audio is played through the HTML5 audio capabilities of your navigator.  

In the future, it's possible to add conversion capabilities to messice service, in order to give to the client a concrete format for the audio, but for the moment, messic service send to the client the available format (the uplaoded format).

## Known errors
### Linux Error: Unable to start messic with "cannot restore segment prot after reloc: Permission denied" error in console when launching messic
The problem is that [SELinux](http://en.wikipedia.org/wiki/Security-Enhanced_Linux) is installed and enabled in the OS.  A possible workaround is to temporarily disable SELinux by running this in the terminal:

    /usr/sbin/setenforce 0`

To re-enable SELinux, run this:

    /usr/sbin/setenforce 1`

