<p align="center"><img src=".github/banner.gif" width="840" alt="linode-ip-watcher"></p>
<p align="center">
  <a href="https://ko-fi.com/C0C313F6NI"><img src="https://raw.githubusercontent.com/SevensRequiem/SevensRequiem/main/button-kofi.gif" width="416" alt="ko-fi"></a>
  <a href="https://requiem.moe"><img src="https://raw.githubusercontent.com/SevensRequiem/SevensRequiem/main/button-site.gif" width="416" alt="requiem.moe"></a>
</p>
<p align="center">
  <img src="https://img.shields.io/github/license/SevensRequiem/linode-ip-watcher?style=flat-square&labelColor=0b0d17&color=b48cff" alt="license">
  <img src="https://img.shields.io/github/last-commit/SevensRequiem/linode-ip-watcher?style=flat-square&labelColor=0b0d17&color=8cd8f0" alt="last commit">
</p>

# linode-ip-watcher

Points a Linode firewall's inbound rules at your current public IPv4 address, at start and every 15 minutes.

- changes rules whose label starts with the one you give
- replaces their source addresses with your address as a `/32`
- also sets the firewall's default inbound and outbound policies to `ACCEPT`, which opens every port no rule drops

## How to

Needs Go 1.24.2+. Put `LINODE_TOKEN`, `FIREWALL` (the numeric ID) and `LABEL` in `.env`.

```sh
git clone https://github.com/SevensRequiem/linode-ip-watcher && cd linode-ip-watcher
go run .
```

## Stack

Go, linodego, godotenv.

## Ops

- **config:** `.env` in the directory you run it from
- **network:** asks `ifconfig.me` for your address over plain HTTP
- **logs:** stdout
- **upgrade:** pull and run it again

## Issues

[Open one](https://github.com/SevensRequiem/linode-ip-watcher/issues/new/choose) for a `bug`, an `enhancement`, a `performance` problem or a `question`.
