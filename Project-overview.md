# Telepathy Project Roadmap and Overview

1. [Debugging tools](#1-debugging-tools)
2. [Specification](#2-specification)
3. [Telepathy Qt API](#3-telepathy-qt-api)
4. [Clients](#4-clients)
5. [Connection managers](#5-connection-managers)

## 1. Debugging tools

### 1.1 libTpDebuggerQt

libTpDebuggerQt is a library to implement a Telepathy debug messages monitor based on [spec](https://telepathy.freedesktop.org/spec/Debug.html). The lib can base on [KTp Debugger](https://github.com/KDE/ktp-common-internals/tree/master/tools/debugger)

#### What is wrong with KTp Debugger?
* It does not detect services "on the fly"
* It shows only connected CMs
* It hardcodes mission control
* It shows the same service as many times, as the service registered on the bus
* It doesn't have QML UI
* It mixes logic and widget
* It looks like a part of KTp, but actually it does not depend on KTp

#### Subtasks
1. Extract logic from the (widget-based) UI
1. Reimplement service detection, so the debugger would be able to monitor all processes with exposed Debug interface
1. Implement a widget-based GUI for desktop
1. Reimplement KTp Debugger on top of the new classes
1. Add a message model for QML
1. Implement a QQC2-based UI for mobile devices
1. Implement a Silica-based UI for Sailfish OS

#### Frontends
* Pure Qt
* KTP Debugger (ported to this lib)
* QML-based debugger for Plasma Mobile
* QML-based debugger for Sailfish OS

### 1.2 C++/Qt-based replacement for Bustle

#### What is Bustle

https://blogs.gnome.org/wjjt/2008/11/13/bustle-a-d-bus-activity-charting-tool/

https://willthompson.co.uk/bustle/0.4.0-video.webm

#### QDBusMonitor (the replacement project)

Repository: [qdbusmonitor](https://github.com/minlexx/qdbusmonitor)

Status: initial development

## 2. Specification

### 2.1 Dialogs

Issue: https://github.com/TelepathyIM/telepathy-spec/issues/6

Difficulty: 6/10

### 2.2 Rooms 

Code: https://github.com/TelepathyIM/telepathy-qt/tree/wip_room

Difficulty: 6/10

The task is to implement an interface complementary for Contacts but we also should keep in mind Dialogs and try to minimize the code

Related: [Dialogs](#21-dialogs)

### 2.3 Service-side history
Issue: https://github.com/TelepathyIM/telepathy-spec/issues/1

Difficulty: 8/10

### 2.4 Multimedia messages
Issue: https://github.com/TelepathyIM/telepathy-spec/issues/7

Difficulty: 6/10

### 2.5 Notifications API
Issue: https://github.com/TelepathyIM/telepathy-spec/issues/4

Related: [Dialogs](#21-dialogs)

### 2.6 Forwarded messages
Issue: https://github.com/TelepathyIM/telepathy-spec/issues/16

Difficulty: 2/10

### 2.7 Message reply
Issue: https://github.com/TelepathyIM/telepathy-spec/issues/20

Difficulty: 2/10

### 2.8 Peer picture API
Issue: https://github.com/TelepathyIM/telepathy-spec/issues/18

Difficulty: 4/10

### 2.9 Channel FileList API
Issue: https://github.com/TelepathyIM/telepathy-spec/issues/19

Difficulty: 4/10


### 2.10 One time password API
Issue: https://github.com/TelepathyIM/telepathy-qt/issues/6

Difficulty: 4/10

Relevant for [Telegram](https://telegram.org/blog/sessions-and-2-step-verification)

### 2.11 Active Sessions control API

Difficulty: 4/10

Relevant for [Telegram](https://telegram.org/blog/sessions-and-2-step-verification) and [Matrix](https://matrix.org/speculator/spec/HEAD/client_server/unstable.html#device-management)

### 2.12 Message draft API
Issue: https://github.com/TelepathyIM/telepathy-spec/issues/15

Difficulty: Arbitrary, as there is a number of sub-features:
- Plain-text draft
- All message parts draft (+attachment)
- Client-side storage
- Server-side storage with synchronization

See also: [Connection_Interface_StoredMessages](https://git.merproject.org/mer-core/commhistory-daemon/blob/master/src/TpExtensions/Connection_Interface_StoredMessages.xml)
 
## 3. Telepathy Qt API
### 3.1 Service-side
#### Delayed DBus answer
Issue: [Delayed DBus answer](https://github.com/TelepathyIM/telepathy-qt/issues/5)

### 3.2 Client-side

Develop a declarative API

## 4. Clients

### 4.1 Brain IM
Repository: [brain-im](https://github.com/TelepathyIM/brain-im)

Status: very initial development

### 4.2 KDE Telepathy

- Multimedia support is totally failed: the client drops message mime info on received.

#### Fragmentation story s01e01
> KDE decided to rapidly develop stuff and they [did](#11-libtpdebuggerqt) [not](https://github.com/KDE/ktp-common-internals/tree/master/KTp/Models) [contribute](https://github.com/KDE/ktp-common-internals/tree/master/otr-proxy) to TelepathyQt.

### 4.3 Sailfish OS client

The client uses own logging daemon and does not support group chat at all.

See [Sailfish OS](https://github.com/TelepathyIM/telepathy-qt/wiki/Sailfish-OS#sailfish-os-messaging-stack) page for details.

#### Fragmentation story s01e02
> Nokia developed a [spec](https://git.merproject.org/mer-core/commhistory-daemon/blob/master/src/TpExtensions/Connection_Interface_StoredMessages.xml) and an external library [libcommhistory](https://git.merproject.org/mer-core/libcommhistory) for message-logging instead of contribution to the upstream libraries.

> Jolla hardcoded multimedia messages (MMS) and voice call support for telepathy-ring; the client doesn't work well with other CMs.

### 4.4 Ubuntu Messaging App

Repository: [messaging-app](https://github.com/ubports/messaging-app)

## 5. Connection managers

### 5.1 Telegram
Repository: [telepathy-morse](https://github.com/TelepathyIM/telepathy-morse)

Status: limited by Telepathy.

Backend: [TelegramQt](https://github.com/Kaffeine/telegram-qt)

Backend status: buggy, based on old protocol (layer 45); the ['next'](https://github.com/Kaffeine/telegram-qt/tree/next) branch is under heavy development (layer 72 with MTProto v2, but so far implemented only authorization with or without {proxy, password, DC migration}).

Supported features:
- Avatars
- Group chats and channels
- Two-step authorization
- Broadcasts

Hard issues:
- Telepathy/[Dialogs](#21-dialogs) support
- TelepathyQt/[Delayed D-Bus answer](#delayed-dbus-answer) support

### 5.2 XMPP
Repository: [telepathy-nonsense](https://github.com/TelepathyIM/telepathy-nonsense)

Status: stagnation

Backend: [QXmpp](https://github.com/qxmpp-project/qxmpp)

Backend status: Slow development

Supported features:
- Avatars
- Group chat
- File Transfer
- ?Carbon messages?

### 5.3 Matrix
Repository: [telepathy-tank](https://github.com/TelepathyIM/telepathy-tank)

Status: uprising

Backend: [QMatrixClient](https://github.com/QMatrixClient/libqmatrixclient)

Backend status: Active development (lack some features)

Supported features:
- Trivial text messaging

Hard issues:
- TelepathyQt/Improved [Room](#22-rooms) support

### 5.4 GSM
Repository: [telepathy-ofono](https://github.com/ubports/telepathy-ofono)

Status: stagnation

Backend: a fork of [ofono-qt](https://launchpad.net/ofono-qt).

Backend status: effectively dead

Hard issues:
- Research the option to rebase the CM on [libqofono](https://git.merproject.org/mer-core/libqofono)
- Everything is hard

#### Fragmentation story s01e03

> Jolla started to develop libqofono (despite the exists ofono-qt) but maintains glib-based telepathy-ring. Canonical uses libqofono (from MER) for UI, but developed a brand-new telepathy-ofono, based on the old ofono-qt with a plan to port it to libqofono at some time. 

This is how we ended up with two (glib and Qt) telepathy connection managers and two qt bindings for Ofono.

### 5.5 SIP
Repository: [telepathy-resiprocate](https://github.com/resiprocate/resiprocate/tree/master/apps/telepathy)

Status: stagnation

Backend: resiprocate (same repo).

Backend status: in active development

Developed during GSoC 2016. 
