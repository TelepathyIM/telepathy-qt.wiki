## How to get debug output?

### KDE Telepathy
KDE Telepathy has ```ktp-debugger``` application to get debug output from a running CM. Sadly it does not monitor the bus for new names, so you have to restart it to get the info about a recently started up service.

### dbus-monitor

```dbus-monitor --pcap > mylog```

### Bustle

Bustle can open a log previously saved in pcap format.

## See also

[Debug tools development] (https://github.com/TelepathyIM/telepathy-qt/wiki/Roadmap#1-debugging-tools)