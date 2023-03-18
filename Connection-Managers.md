# Supported protocols

## Telegram
Repository: [telepathy-morse](https://github.com/TelepathyIM/telepathy-morse)

Status: In development

Backend: [TelegramQt](https://github.com/Kaffeine/telegram-qt)

Backend status: Active development (lack basic features)

Supported features:
- Two-step authorization

Hard issues:
- [Delayed D-Bus answer](https://github.com/TelepathyIM/telepathy-qt/issues/5), [Dialogs](https://github.com/TelepathyIM/telepathy-qt/wiki/Specification-TODO-list#dialogs) support

## XMPP
Repository: [telepathy-nonsense](https://github.com/TelepathyIM/telepathy-nonsense)

Status: stagnation

Backend: [QXmpp](https://github.com/qxmpp-project/qxmpp)

Backend status: Slow development

Supported features:
- Avatars
- Group chat
- File Transfer
- ?Carbon messages?

## Matrix
Repository: [telepathy-tank](https://github.com/TelepathyIM/telepathy-tank)

Status: uprising

Backend: [QMatrixClient](https://github.com/QMatrixClient/libqmatrixclient)

Backend status: Active development (lack some features)

Supported features:
- Trivial text messaging

Hard issues:
- Improved [Room](https://github.com/TelepathyIM/telepathy-qt/wiki/Specification-TODO-list#rooms) support

## GSM
Repository: [telepathy-ofono](https://github.com/ubports/telepathy-ofono)

Status: stagnation

Backend: a fork of [ofono-qt](https://launchpad.net/ofono-qt) (repo: [Kaffeine](https://github.com/Kaffeine/libofono-qt))

Backend status: effectively dead

Hard issues:
- Research the option to rebase the CM on [libqofono](https://github.com/sailfishos/libqofono)
- Everything is hard

#### Fragmentation story s01e03

> Jolla started to develop libqofono (despite the exists ofono-qt) but maintains glib-based telepathy-ring. Canonical uses libqofono (from MER) for UI, but developed a brand-new telepathy-ofono, based on the old ofono-qt with a plan to port it to libqofono at some time. 

This is how we ended up with two (glib and Qt) telepathy connection managers and two qt bindings for Ofono.

## SIP
Repository: [telepathy-resiprocate](https://github.com/resiprocate/resiprocate/tree/master/apps/telepathy)

Status: stagnation

Backend: resiprocate (same repo).

Backend status: in active development

Developed during GSoC 2016. 
