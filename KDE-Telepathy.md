## KDE Telepathy Messaging stack

### Dependencies
* libaccounts-glib
* libaccounts-qt (libaccounts-glib wrapper)
* libsignon
* kaccounts-integration ("Administer web accounts for the sites and services across the Plasma desktop")

### Must have components
* ktp-common-internals
* ktp-kded-module provides basic workspace integration
* ktp-accounts-kcm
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