<p align="center">
    <img alt="Gotify notification logo" src="gotify-notification-512.png" width="300" height="300">
</p>
<p align="center">
    <a href="https://github.com/benhaube/gotify-dunst/blob/master/LICENSE">
        <img src="https://img.shields.io/github/license/benhaube/gotify-dunst?label=License&link=https%3A%2F%2Fgithub.com%2Fbenhaube%2Fgotify-dunst%2Fblob%2Fmaster%2FLICENSE">
    </a>
    &nbsp;
    <a href="https://github.com/benhaube/gotify-dunst/releases/latest">
        <img src="https://img.shields.io/github/v/tag/benhaube/gotify-dunst?label=Release&link=https%3A%2F%2Fgithub.com%2Fbenhaube%2Fgotify-dunst">
    </a>
    &nbsp;
    <a href="https://github.com/gotify/server/">
        <img src="https://img.shields.io/github/v/tag/gotify/server?label=Gotify&link=https%3A%2F%2Fgithub.com%2Fgotify%2Fserver">
    </a>
</p>
<h1 align="center">gotify-dunst</h1>

This is a simple script for receiving [Gotify](https://github.com/gotify/server) messages on a Linux Desktop via [dunst](https://dunst-project.org/). Forked from the [`gotify-dunst`](https://github.com/ztpnk/gotify-dunst) repo by, @ztpnk. I have changed the Python script, `main.py`, to make notifications with a priority &GreaterEqual; 7 have a "normal" priority in the desktop environment. This allows them to still time out instead of remain on your screen until you dismiss them manually. Also, I have changed the notification icon to match the current Gotify notification icon from the [`gotify/logo`](https://github.com/gotify/logo) repository; in addition to adding a `512x512` icon.

## Features

- Authenticate with the Gotify server using a client token.
- Receive messages from a Gotify server via WebSocket.
- Display the messages as notifications in the desktop environment via Dust. _(notify-send)_
- Adopt the message's priority from the Gotify server.
- Automatically fetch the application icons to show next to the notification on the desktop environment.

## Installation

### Debian / Ubuntu

1. Install dependencies with the APT package manager: 
   
    ``` bash
    sudo apt update && sudo apt install git make libnotify-bin python3-websocket
    ```

2. Clone the GitHub code repository:
   
    ``` bash
    git clone https://github.com/benhaube/gotify-dunst
    cd gotify-dunst/
    ```

3. Build and install `gotify-dunst`:

    ``` bash
    sudo make install
    ```

### Fedora / RHEL

1. Install dependencies with the DNF package manager: 
   
    ``` bash
    sudo dnf install git make libnotify python3-websocket-client
    ```

2. Clone the GitHub code repository:
   
    ``` bash
    git clone https://github.com/benhaube/gotify-dunst
    cd gotify-dunst/
    ```

3. Build and install `gotify-dunst`:

    ``` bash
    sudo make install
    ```

## Usage


1. Open `gotify-dunst.conf` in your favorite text editor, modify the domain to your instance of Gotify and, add the client token you obtained from the Gotify web app.
   
    Config File Path:

    ``` text
    ~/.config/gotify-dunst/gotify-dunst.conf
    ```

    Example:

    ``` conf
    [server]
    ssl=true
    domain=push.example.com
    token=C2Un.92TZBzsukg
    ```

2. Activate and enable the Systemd service so it starts automatically:
   
    ``` bash
    systemctl --user enable --now gotify-dunst.service  # Do not use `sudo`
    ```

3. Check the status of the service to make sure it started with no errors:

    ``` bash
    systemctl --user status gotify-dunst.service
    ```

4. View the log for the `gotify-dunst` service:

    ``` bash
    journalctl --user-unit gotify-dunst.service
    ```
