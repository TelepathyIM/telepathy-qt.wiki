## Recommended Connection Managers (optimized for SFOS)

## Extra stuff

### Account settings

* [telegram](https://github.com/Kaffeine/sailfish-settings-accounts-extensions-telegram)
* [matrix](https://github.com/a-andreyev/sailfish-settings-accounts-extensions-matrix)

## Sailfish OS Messaging stack

### Open source part
* [nemo-qml-plugin-contacts](https://git.merproject.org/mer-core/nemo-qml-plugin-contacts/)
* [libcontacts](https://git.merproject.org/mer-core/libcontacts) provides a contact cache and various helper functions (`Seaside` classes). Should be merged to nemo-qml-plugin-contacts.
* [libcommhistory](https://git.merproject.org/mer-core/libcommhistory)
* [commhistory-daemon](https://git.merproject.org/mer-core/commhistory-daemon)
* [contactsd](https://git.merproject.org/mer-core/contactsd) is a daemon used to fetch contacts information from various sources and add them to tracker.
* [libaccounts-glib](https://git.merproject.org/mer-core/libaccounts-glib)
* [libaccounts-qt](https://git.merproject.org/mer-core/libaccounts-qt5) (libaccounts-glib wrapper)
* [libsignon](https://git.merproject.org/mer-core/libsignon)
* [qtpim](https://git.merproject.org/mer-core/qtpim)
* [qtcontacts-sqlite](https://git.merproject.org/mer-core/qtcontacts-sqlite)

### Closed source part
* sailfish-components-accounts-qt5
* sailfish-components-contacts-qt5
* jolla-settings-accounts
* jolla-settings-system (Presence page)
* jolla-messages
* jolla-contacts
* jolla-signon-ui
