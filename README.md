# Kosmos

Installers for **Kosmos**, a desktop note app for Ubuntu: notebooks of plain Markdown files, with free-form pages, sections, links, search and live sharing.

This repository holds the releases only; the source is private.

## Install

1. Download the `.deb` file from the [latest release](https://github.com/Chipoki/kosmos-releases/releases/latest) (under "Assets").
2. Open it with your software installer, or, in a terminal in the folder it was downloaded to:

   ```sh
   sudo apt install ./kosmos_*_amd64.deb
   ```

Kosmos then appears among your applications. No account is needed.

## Updates

Kosmos looks for a new version when it starts and offers it once; **File › Updates** installs it at any time. It downloads the new version from this repository, checks it against the SHA-256 published with it, asks for your password (installing software needs it) and restarts.

## Network

Kosmos sends nothing about your notes anywhere. It goes online only to look for updates here and, while you share a page or have joined one, to reach the sharing relays, through which everything travels end-to-end encrypted.
