<div align="center">

<img src="icons/icon.png" width="96" alt="">

# Posta for PC

Personal email on your own server, in a native app for Windows and Linux.

[![Latest release](https://img.shields.io/github/v/release/vinciraia99/posta-windows?label=release&color=0a64f0)](https://github.com/vinciraia99/posta-windows/releases/latest)
[![Build](https://img.shields.io/github/actions/workflow/status/vinciraia99/posta-windows/app.yml?branch=main&label=build)](https://github.com/vinciraia99/posta-windows/actions/workflows/app.yml)
![Windows 10, 11](https://img.shields.io/badge/Windows-10%20%C2%B7%2011-0078d4)
![Linux](https://img.shields.io/badge/Linux-AppImage%20%7C%20deb%20%7C%20rpm%20%7C%20Arch-fcc624)
![Rust](https://img.shields.io/badge/Rust-Slint-orange)
[![AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-lightgrey)](LICENSE)

**English** · [Italiano](#posta-per-pc)

<img src="docs/light.png" width="820" alt="All mailboxes with an open newsletter">

<img src="docs/dark.png" width="405" alt="The dark look"> <img src="docs/calendar.png" width="405" alt="The calendar">

<sub>The mail in the pictures is invented.</sub>

</div>

> [!IMPORTANT]
> **Development continues at [andrea1999-wq/posta-windows](https://github.com/andrea1999-wq/posta-windows).** I work on Posta there now: new versions, fixes and issues are in that repository. This one stays as it is, at version 1.23.1, and gets no more updates.

> [!NOTE]
> **Derived from [andrea1999-wq/posta-windows](https://github.com/andrea1999-wq/posta-windows)**, by [andrea1999-wq](https://github.com/andrea1999-wq), and rewritten from scratch. This version is not endorsed by the original author. The two can be installed side by side.

## Install

You need a Posta server: the app does nothing without one. [**posta-webui**](https://github.com/vinciraia99/posta-webui) is the one it is made for.

**[Download the latest version](https://github.com/vinciraia99/posta-windows/releases/latest)**

- **Windows 10 or 11 (64-bit)**: run `PostaPC-…-setup.exe`. It installs for you only, without administrator rights. Windows may say the app is not recognised, because it isn't signed with a paid certificate: "More info", "Run anyway".
- **Linux (64-bit)**, one of these:
  - Debian 12, Ubuntu 22.04 or later: `sudo apt install ./PostaPC-…-amd64.deb`
  - Fedora: `sudo dnf install ./PostaPC-…-x86_64.rpm`; openSUSE: `sudo zypper install --allow-unsigned-rpm ./PostaPC-…-x86_64.rpm`
  - Arch: `sudo pacman -U PostaPC-…-x86_64.pkg.tar.zst`
  - any other: make `PostaPC-…-x86_64.AppImage` executable and open it.

  For the updates of the packages the system asks for your password; the AppImage updates by itself.

Then type the address of your server. The app looks for new versions by itself, and installs only what is signed with this project's key.

| The family | |
|---|---|
| [posta-webui](https://github.com/vinciraia99/posta-webui) | the server, with the web page |
| [posta-android](https://github.com/vinciraia99/posta-android) | the Android app |
| **posta-windows** | this app |

## What it does

- All mailboxes together, conversations, folders, categories, search with filters and history.
- Writing with formatting, signatures, attachments, drafts, scheduled send and undo. Files too big for an email go to your Google Drive or OneDrive.
- Attachments: PDFs open as soon as they are downloaded (Office files, programs and archives if you want), all of them at once in a folder named after the message, the folder of your choice, and on Windows the right button. Electronic invoices are read in the app.
- The unified inbox is split into people, notifications, newsletters and already read, and every mailbox has its own colour.
- Made to measure: size of the interface and of the text, two or three columns, preview lines, order of the menu, light and dark themes, and if you like the Windows accent colour.
- Tracking pixels are blocked, and an icon next to the sender says so.
- Calendar, subscriptions, read receipts, all of Posta's settings.
- It stays next to the clock and notifies you of new mail; the menu of the icon turns notifications off and on. Notifications can be the system's or Posta's own, coloured like the mailbox, with Mark as read, Reply and Delete. On Windows it can ask for Windows Hello.
- Without the server you can still read and search the mail of the last days, if you turn it on: days and space are up to you.
- Italian certified mail (PEC) shows the message inside the envelope; a mailbox can be exported to a file and imported from one.
- Private: messages cannot run scripts or reach the network; what is kept on disk is encrypted.

## How the code is laid out

A folder for each component, with a README that says what every file does. No code file is over 500 lines: `tests/folders.py` checks it.

| Folder | What is inside |
|---|---|
| [`window/`](src/window/README.md) | The program’s window, and what is around it. |
| [`appearance/`](src/appearance/README.md) | Colours, movements, and the pages of cards. |
| [`core/`](src/core/README.md) | Talking to the server, and what stays on the computer. |
| [`mailboxes/`](src/mailboxes/README.md) | The connected mailboxes. |
| [`list/`](src/list/README.md) | The rules on the mail, without windows, and the lists of the menu. |
| [`reading/`](src/reading/README.md) | An open message. |
| [`writing/`](src/writing/README.md) | From the empty message to the one that has left. |
| [`calendar/`](src/calendar/README.md) | The calendar and the ones connected. |
| [`notices/`](src/notices/README.md) | Saying that mail has arrived. |
| [`settings/`](src/settings/README.md) | The same sections as the web page and the Android app, plus “This computer”. |
| [`signatures/`](src/signatures/README.md) | Signatures with pictures and icons, and which one goes where. |
| [`offline/`](src/offline/README.md) | The copy of the last days, for when the server can’t be reached. |
| [`transfer/`](src/transfer/README.md) | The mail of a mailbox to a file, and back. |
| [`updates/`](src/updates/README.md) | New versions, from the GitHub releases. |

## Build it

With Rust, on Windows or on Linux with `libwebkit2gtk-4.1-dev`, `libxdo-dev` and `libfontconfig-dev`:

```sh
cargo test
cargo build --release
```

`python3 tests/fake_server.py` starts a pretend server with invented mail on `http://localhost:8099`.

## License and credits

[AGPL-3.0](LICENSE), like the original.

- [Posta](https://github.com/andrea1999-wq/posta-api) and [its app for Windows and Linux](https://github.com/andrea1999-wq/posta-windows), by andrea1999-wq
- [Ratatoskr](https://github.com/magnuspihl/Ratatoskr), by Magnus Pihl, from which Posta derives

---

# Posta per PC

[English](#posta-for-pc) · **Italiano**

Email personale sul tuo server, in un'app nativa per Windows e Linux.

> [!IMPORTANT]
> **Lo sviluppo continua su [andrea1999-wq/posta-windows](https://github.com/andrea1999-wq/posta-windows).** Ora lavoro a Posta lì: versioni nuove, correzioni e segnalazioni stanno in quella repo. Questa resta com'è, alla versione 1.23.1, e non riceve più aggiornamenti.

> [!NOTE]
> **Derivata da [andrea1999-wq/posta-windows](https://github.com/andrea1999-wq/posta-windows)**, di [andrea1999-wq](https://github.com/andrea1999-wq), e riscritta da zero. Questa versione non è approvata dall'autore originale. Le due si possono installare insieme.

## Installare

Serve un server Posta: senza, l'app non fa niente. Quello per cui è fatta è [**posta-webui**](https://github.com/vinciraia99/posta-webui).

**[Scarica l'ultima versione](https://github.com/vinciraia99/posta-windows/releases/latest)**

- **Windows 10 o 11 (64 bit)**: apri `PostaPC-…-setup.exe`. Si installa solo per te, senza permessi da amministratore. Windows può dire che l'app non è riconosciuta, perché non è firmata con un certificato a pagamento: «Ulteriori informazioni», «Esegui comunque».
- **Linux (64 bit)**, uno di questi:
  - Debian 12, Ubuntu 22.04 o successivi: `sudo apt install ./PostaPC-…-amd64.deb`
  - Fedora: `sudo dnf install ./PostaPC-…-x86_64.rpm`; openSUSE: `sudo zypper install --allow-unsigned-rpm ./PostaPC-…-x86_64.rpm`
  - Arch: `sudo pacman -U PostaPC-…-x86_64.pkg.tar.zst`
  - tutti gli altri: rendi eseguibile `PostaPC-…-x86_64.AppImage` e aprilo.

  Per aggiornare i pacchetti il sistema chiede la password; l'AppImage si aggiorna da sola.

Poi scrivi l'indirizzo del tuo server. L'app cerca da sola le versioni nuove, e installa solo ciò che è firmato con la chiave di questo progetto.

| La famiglia | |
|---|---|
| [posta-webui](https://github.com/vinciraia99/posta-webui) | il server, con la pagina web |
| [posta-android](https://github.com/vinciraia99/posta-android) | l'app Android |
| **posta-windows** | questa app |

## Che cosa fa

- Tutte le caselle insieme, conversazioni, cartelle, categorie, ricerca con filtri e cronologia.
- Scrittura con formattazione, firme, allegati, bozze, invio programmato e annullabile. I file troppo grandi per una mail vanno sul tuo Google Drive o OneDrive.
- Allegati: i PDF si aprono appena scaricati (se vuoi anche i file di Office, i programmi e gli archivi), tutti insieme in una cartella con l'oggetto della mail, nella cartella che scegli tu, e su Windows il tasto destro. Le fatture elettroniche si leggono nell'app.
- La posta di tutte le caselle è divisa in persone, notifiche, newsletter e già letti, e ogni casella ha il suo colore.
- Su misura: dimensione dell'interfaccia e del testo, due o tre colonne, righe di anteprima, ordine del menu, temi chiari e scuri e, se vuoi, il colore di Windows.
- I pixel di tracciamento sono bloccati, e un'icona accanto al mittente lo dice.
- Calendario, iscrizioni, pixel di lettura, tutte le impostazioni di Posta.
- Resta accanto all'orologio e avvisa della posta nuova; dal menu dell'icona gli avvisi si spengono e si riaccendono. Le notifiche possono essere quelle del sistema o quelle di Posta, del colore della casella, con Segna come letto, Rispondi ed Elimina. Su Windows può chiedere Windows Hello.
- Anche senza server si leggono e si cercano le mail degli ultimi giorni, se lo accendi: giorni e spazio li scegli tu.
- Delle PEC si vede il messaggio dentro la busta; una casella si esporta in un file e da un file si importa.
- Privata: i messaggi non possono eseguire script né usare la rete; quello che resta su disco è cifrato.

## Com’è ordinato il codice

Una cartella per ogni componente, con un README che dice che cosa fa ogni file. Nessun file di codice supera le 500 righe: lo controlla `tests/folders.py`.

| Cartella | Che cosa c’è dentro |
|---|---|
| [`window/`](src/window/README.md) | La finestra del programma, e ciò che le sta attorno. |
| [`appearance/`](src/appearance/README.md) | Colori, movimenti e pagine a schede. |
| [`core/`](src/core/README.md) | Il dialogo con il server, e ciò che resta sul computer. |
| [`mailboxes/`](src/mailboxes/README.md) | Le caselle collegate. |
| [`list/`](src/list/README.md) | Le regole sulla posta, senza finestre, e gli elenchi del menu. |
| [`reading/`](src/reading/README.md) | Un messaggio aperto. |
| [`writing/`](src/writing/README.md) | Dal messaggio vuoto a quello partito. |
| [`calendar/`](src/calendar/README.md) | Il calendario e quelli collegati. |
| [`notices/`](src/notices/README.md) | Dire che è arrivata posta. |
| [`settings/`](src/settings/README.md) | Le stesse sezioni della pagina web e dell’app Android, più “Questo computer”. |
| [`signatures/`](src/signatures/README.md) | Le firme con foto e icone, e quale va dove. |
| [`offline/`](src/offline/README.md) | La copia degli ultimi giorni, per quando il server non si raggiunge. |
| [`transfer/`](src/transfer/README.md) | La posta di una casella in un file, e viceversa. |
| [`updates/`](src/updates/README.md) | Le versioni nuove, dalle release di GitHub. |

## Compilare

Con Rust, su Windows o su Linux con `libwebkit2gtk-4.1-dev`, `libxdo-dev` e `libfontconfig-dev`:

```sh
cargo test
cargo build --release
```

`python3 tests/fake_server.py` avvia un server finto con posta inventata su `http://localhost:8099`.

## Licenza e riconoscimenti

[AGPL-3.0](LICENSE), come l'originale.

- [Posta](https://github.com/andrea1999-wq/posta-api) e [la sua app per Windows e Linux](https://github.com/andrea1999-wq/posta-windows), di andrea1999-wq
- [Ratatoskr](https://github.com/magnuspihl/Ratatoskr), di Magnus Pihl, da cui Posta deriva
