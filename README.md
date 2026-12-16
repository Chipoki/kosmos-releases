# Kosmos

Installers for **Kosmos**, a desktop note app for Ubuntu and Windows: notebooks of plain Markdown files, with free-form pages, sections, links, search and live sharing.

This repository holds the releases only; the source is private.

## Install

### On Ubuntu

1. Download the `.deb` file from the [latest release](https://github.com/Chipoki/kosmos-releases/releases/latest) (under "Assets").
2. Open it with your software installer, or, in a terminal in the folder it was downloaded to:

   ```sh
   sudo apt install ./kosmos_*_amd64.deb
   ```

Kosmos then appears among your applications. No account is needed.

### On Windows

1. Download `kosmos_<version>_x64-setup.exe` from the [latest release](https://github.com/Chipoki/kosmos-releases/releases/latest) (under "Assets").
2. Run it. It installs Kosmos for you alone, without administrator rights, and adds it to the Start menu and to Settings › Apps, where it uninstalls. No account is needed.

The installer is not code-signed, so Windows SmartScreen may stop its first run with "Windows protected your PC": choose **More info**, then **Run anyway**.

## Updates

Kosmos looks for a new version when it starts and offers it once; **File › Updates** installs it at any time. It downloads the new version from this repository, checks it against the SHA-256 published with it, and restarts. On Ubuntu it asks for your password (installing software needs it); on Windows it asks for nothing.

## Network

On its own, Kosmos goes online only to look for updates here and, while you share a page or have joined one, to reach the sharing relays; what is shared travels through them end-to-end encrypted. Besides that, a picture in a note whose address is a web address is fetched when its page shows it, and a web link opens in your browser on Ctrl+click.
