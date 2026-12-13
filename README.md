<p align="center">
    <img alt="Gotify notification logo" src="gotify-notification-512.png" width="300" height="300">
</p>
<p align="center">
    <img alt="GitHub License" src="https://img.shields.io/github/license/benhaube/gotify-dunst?label=License">
    <img alt="GitHub Tag" src="https://img.shields.io/github/v/tag/benhaube/gotify-dunst?label=Release">
    <img alt="GitHub Tag" src="https://img.shields.io/github/v/tag/gotify/server?label=Gotify">
</p>
<h1 align="center">gotify-dunst</h1>

This is a simple script for receiving [Gotify](https://github.com/gotify/server) messages on a Linux Desktop via [dunst](https://dunst-project.org/). Forked from @ztpnk [`gotify-dunst`](https://github.com/ztpnk/gotify-dunst). I have changed the Python script, `main.py`, to make notifications with a priority > 7 have a "normal" priority in the desktop environment. This allows them to still time out instead of remain on your screen until you dismiss them manually. Also, I have changed the notification icon to match the current Gotify notification icon from the [`gotify/logo`](https://github.com/gotify/logo) repository; in addition to adding a `512x512` icon.

## Features

* receive messages via WebSocket
* display it via dust (notify-send)
* multiple priorities adopted from Gotify
* automatic fetch of your application Images

## Installation

### Debian / Ubuntu

``` bash
sudo apt install git make libnotify-bin python3-websocket
git clone https://github.com/benhaube/gotify-dunst
cd gotify-dunst
sudo make install
```

### Fedora / RHEL

``` bash
sudo dnf install git make libnotify python3-websocket-client
git clone https://github.com/benhaube/gotify-dunst
cd gotify-dunst
sudo make install
```

## Usage

1. Run `systemctl --user enable --now gotify-dunst.service` _(**no sudo**)_
2. Open `~/.config/gotify-dunst/gotify-dunst.conf` in your favorite text editor. Modify the domain to your instance of Gotify and modify the token to a client token you get from the Gotify web app.
3. Run `systemctl --user restart gotify-dunst.service`.
4. (optionally) You can check the status of the service with `systemctl --user status gotify-dunst.service`.
