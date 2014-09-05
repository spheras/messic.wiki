## Known errors
### Linux Error: Unable to start messic with "cannot restore segment prot after reloc: Permission denied" error in console when launching messic
The problem is that [SELinux](http://en.wikipedia.org/wiki/Security-Enhanced_Linux) is installed and enabled in the OS.  A possible workaround is to temporarily disable SELinux by running this in the terminal:

    /usr/sbin/setenforce 0
    Restart messic

To re-enable SELinux, run this:
/usr/sbin/setenforce 1

