<p align="center">
    <img alt="Gotify notification logo" src="gotify-notification-512.png" width="300" height="300">
</p>
<p align="center">
    <img alt="GitHub License" src="https://img.shields.io/github/license/benhaube/gotify-dunst?logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjREM3MTM4IiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIgY2xhc3M9Imx1Y2lkZSBsdWNpZGUtc2NhbGUgcHJldmlldy1pY29uIj48cGF0aCBkPSJNMTIgM3YxOCIvPjxwYXRoIGQ9Im0xOSA4IDMgOGE1IDUgMCAwIDEtNiAwelY3Ii8%2BPHBhdGggZD0iTTMgN2gxYTE3IDE3IDAgMCAwIDgtMiAxNyAxNyAwIDAgMCA4IDJoMSIvPjxwYXRoIGQ9Im01IDggMyA4YTUgNSAwIDAgMS02IDB6VjciLz48cGF0aCBkPSJNNyAyMWgxMCIvPjwvc3ZnPgo%3D&label=License&color=DC7138">
    <img alt="GitHub Tag" src="https://img.shields.io/github/v/tag/benhaube/gotify-dunst?label=Release">
    <img alt="GitHub Tag" src="https://img.shields.io/github/v/tag/gotify/server?label=Gotify">
</p>
<h1 align="center">gotify-dunst</h1>

This is a simple script for receiving [Gotify](https://github.com/gotify/server) messages on a Linux Desktop via [dunst](https://dunst-project.org/). Forked from @ztpnk's [`gotify-dunst`](https://github.com/ztpnk/gotify-dunst). I have changed the Python script, `main.py`, to make notifications with a priority > 7 have a "normal" priority in the desktop environment. This allows them to still time out instead of remain on your screen until you dismiss them manually. Also, I have changed the notification icon to match the current Gotify notification icon from the [`gotify/logo`](https://github.com/gotify/logo) repository; in addition to adding a `512x512` icon.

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
