# Linux WiFi & Network Tools

Bash scripts that stabilize the WiFi of a laptop with an Intel card (`iwlwifi`, tested by the author on an AX200) under NetworkManager.

## Prerequisites

- Linux with NetworkManager (`nmcli`) and systemd
- An Intel WiFi card (`iwlwifi`/`iwlmvm` modules); the interface name `wlan0` is written in two scripts
- sudo access
- Arch Linux or a derivative (`mkinitcpio`) for the two Ethernet scripts

## Scripts

```bash
chmod +x *.sh
```

| Script | What it does |
|--------|--------------|
| `wifi-optimize.sh` | Turns off WiFi power saving, restarts the firmware on errors, adds reconnection settings, then reloads the WiFi modules. Asks first. |
| `wifi-fix-roaming.sh` | Shows the available networks, then locks the active WiFi connection on the 2.4 GHz or 5 GHz band. |
| `wifi-disable-roaming.sh` | Writes NetworkManager settings meant to reduce band switching. Asks first. |
| `wifi-reset.sh` | Undoes the three scripts above and reloads the WiFi modules. |
| `fix-ethernet-pcie.sh` | Blacklists the `alx` driver when a faulty Ethernet card causes PCIe errors. **Ethernet stops working.** Asks first. |
| `restore-ethernet.sh` | Undoes `fix-ethernet-pcie.sh`. |
| `wifi.sh` | Old manual helper: installs `/tmp/iwlwifi.conf` and `/tmp/wifi-reconnect.conf`, which you must write first. Prefer `wifi-optimize.sh`. |

The WiFi connection drops for a few seconds when the modules or NetworkManager restart: do not run these scripts through a remote session.

## Files Written

- `/etc/modprobe.d/iwlwifi.conf`, `/etc/modprobe.d/blacklist-alx.conf`
- `/etc/NetworkManager/conf.d/`: `wifi-reconnect.conf`, `wifi-roaming.conf`, `wifi-stable.conf`, `no-roaming.conf`

## Useful Commands

```bash
nmcli device wifi list                 # networks, bands and signal
nmcli device show wlan0                # current connection
journalctl -u NetworkManager -b        # NetworkManager log
sudo dmesg | grep iwlwifi              # driver messages
```

## License

MIT License - See LICENSE file for details.
