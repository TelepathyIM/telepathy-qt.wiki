## KDE Telepathy

- Multimedia support is totally failed: the client drops message mime info on received.

See [KDE Telepathy](https://github.com/TelepathyIM/telepathy-qt/wiki/KDE-Telepathy) for details.

#### Fragmentation story s01e01
> KDE decided to rapidly develop stuff and they [did](https://github.com/TelepathyIM/telepathy-qt/wiki/Debugging-tools#what-is-wrong-with-ktp-debugger) [not](https://github.com/KDE/ktp-common-internals/tree/master/KTp/Models) [contribute](https://github.com/KDE/ktp-common-internals/tree/master/otr-proxy) to TelepathyQt.

## Sailfish OS client

The client uses own logging daemon and does not support group chat at all.

See [Sailfish OS](https://github.com/TelepathyIM/telepathy-qt/wiki/Sailfish-OS#sailfish-os-messaging-stack) page for details.

#### Fragmentation story s01e02
> Nokia developed a [spec](https://git.merproject.org/mer-core/commhistory-daemon/blob/master/src/TpExtensions/Connection_Interface_StoredMessages.xml) and an external library [libcommhistory](https://git.merproject.org/mer-core/libcommhistory) for message-logging instead of contribution to the upstream libraries.

> Jolla hardcoded multimedia messages (MMS) and voice call support for telepathy-ring; the client doesn't work well with other CMs.

## Ubuntu Messaging App

Repository: [messaging-app](https://github.com/ubports/messaging-app)

## Brain IM
Repository: [brain-im](https://github.com/TelepathyIM/brain-im)

Status: very initial development
