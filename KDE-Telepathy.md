## Content
1. [Messaging stack](#KDE-Telepathy-Messaging-stack)
   * [Dependencies](#Dependencies)
   * [Base components](#Base-components)
   * [Extra components](#Extra-components)
1. [Links](#Links)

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

### Extra components
* ktp-call-ui
* ktp-contact-runner
* ktp-desktop-applets
* ktp-send-file is file manager plugin to send files to contacts

## Links

* [Bugzilla](https://bugs.kde.org/buglist.cgi?bug_status=UNCONFIRMED&bug_status=CONFIRMED&bug_status=ASSIGNED&bug_status=REOPENED&f0=OP&f1=OP&f2=product&f8=CP&f9=CP&j1=OR&list_id=1592978&o2=substring&order=changeddate%20DESC%2Cbug_status%2Cpriority%2Cassigned_to%2Cbug_id&query_format=advanced&v2=telepathy)