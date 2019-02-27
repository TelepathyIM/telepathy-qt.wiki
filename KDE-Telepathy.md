## KDE Telepathy Messaging stack

### Dependencies
* [libaccounts-glib](https://git.merproject.org/mer-core/libaccounts-glib)
* [libaccounts-qt](https://git.merproject.org/mer-core/libaccounts-qt5) (libaccounts-glib wrapper)
* [libsignon](https://git.merproject.org/mer-core/libsignon)

### Must have components
* ktp-accounts-kcm
* ktp-kded-module provides basic workspace integration
* ktp-common-internals
* ktp-auth-handler

### Base components
* ktp-contact-list
* ktp-text-ui provides text chat window
* ktp-log-viewer (in ktp-text-ui repo)
* ktp-filetransfer-handler
* ktp-approver notifies about new channels

### Extras
* ktp-call-ui
* ktp-contact-runner
* ktp-desktop-applets
* ktp-send-file is file manager plugin to send files to contacts