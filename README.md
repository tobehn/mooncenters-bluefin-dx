# mooncenters-bluefin-dx

Personal Bluefin-DX Custom-Image für **MONDZENTRUM** — eine Headless-Always-On-Box (AM4, Ryzen 5700G) im Tailnet, die ohne Tastatur, Maus und Monitor durchläuft.

**Base:** [`ghcr.io/ublue-os/bluefin-dx:stable`](https://github.com/ublue-os/bluefin)
**Registry:** `ghcr.io/tobehn/mooncenters-bluefin-dx:latest` — jeder Build bekommt zusätzlich die festen Tags `latest.JJJJMMTT` und `JJJJMMTT` (siehe [Rollback](#how-to-rebase)).
**Builds:** GitHub Actions daily (23:50 UTC) + on push

## Included customizations

Alles Folgende steht in [`build_files/build.sh`](build_files/build.sh); die Kommentare dort erklären das Warum im Detail.

| Feature | Purpose |
|---|---|
| **Headless / Always-On** | Kein Suspend: GDM-Greeter schläft nicht ein (dconf), `sleep.target`, `suspend.target`, `hibernate.target` und `hybrid-sleep.target` sind maskiert. Am Display-Ausgang muss ein HDMI/DP-Dummy-Plug stecken, sonst rendert GDM ohne EDID schwarz. |
| **RustDesk nativ** (`rustdesk.service`) | Einziger GUI-Fernzugriff, unattended als Root-Dienst. Nur so überlebt die Bildschirmfreigabe Reboots ohne Bestätigungsdialog (das Flatpak kann das nicht). Version gepinnt und per SHA256 geprüft, weil die Release-RPMs nicht repo-signiert sind; ein Versionssprung ist ein Commit in `build.sh`. Identität, Passwort und Portal-Grant bleiben auf der Maschine, nicht im Image. |
| **System-Remote-Login (3389) maskiert** | `gnome-remote-desktop.service` ist maskiert. Sonst hält es eine zweite gdm-greeter-Session bereit, in der RustDesk bei jedem Connect neu nach der Freigabe fragt. Kosten: kein RDP-Zugang mehr; Terminal-Notfall ist Tailscale SSH. |
| **Nächtlicher Reboot** (`nightly-reboot.timer`) | Wendet das per Autoupdate bereitgestellte Image an. Standard: jede Nacht 23:59. Steuerung über `reboot-schedule` (siehe [unten](#reboot-schedule)). |
| **Hardware-Watchdog** | systemd pingt den Watchdog (`RuntimeWatchdogSec=60s`); bei einem Hard-Freeze setzt die Hardware die Box zurück. Hängt ein Reboot selbst, erzwingt ihn der Watchdog nach 10 Minuten. |
| **Auto-Reboot bei Panic** | `kernel.panic=10`, `kernel.panic_on_oops=1`: nach einer Kernel-Panic startet die Box neu, statt tot zu hängen. |
| **Idle-Freeze-Workaround + Diagnose** | Kernel-Argumente `processor.max_cstate=1 idle=nomwait nmi_watchdog=panic` gegen den AM4-Ryzen-Idle-Freeze; `kernel.softlockup_panic=1`, damit ein Lockup per `efi_pstore` gesichert wird. Nach einem Freeze: `ls /sys/fs/pstore/`. |
| **vfio-pci im Initramfs** | Lädt `vfio-pci` vor nouveau, für statisches GPU-Passthrough der GTX 1650. Wirkt nur, wenn auf dem Host einmalig `rpm-ostree initramfs --enable` gesetzt wurde. |
| **uupd-indicator** | GNOME-Shell-Extension von [tobehn/uupd-indicator](https://github.com/tobehn/uupd-indicator), systemweit aktiviert: Tray-Anzeige, solange `uupd.service` Updates anwendet. |
| **Claude Desktop** (`claude-desktop-unofficial`) | Offizielle Anthropic-Linux-App (Chat, Cowork, Code), als RPM umgepackt von [aaddrick/claude-desktop-debian](https://github.com/aaddrick/claude-desktop-debian). Nicht byte-identisch mit Anthropics Paket: `app.asar` ist gepatcht, dazu kommt ein eigener Launcher, der unter Wayland standardmäßig ohne Chromium-Sandbox startet (abschaltbar mit `CLAUDE_FORCE_SANDBOX=1`). Updates kommen mit jedem Image-Build. Diagnose: `claude-desktop-unofficial --doctor`. |
| **rpiboot** (from source) | Raspberry Pi USB Boot Tool. |
| **spacenavd** | 3D-Maus-Support (SpaceMouse). |
| **Utilities** | tmux; `openssl-devel` und `libffi-devel` für native Builds auf dem Host; `podman.socket` aktiviert. |

## reboot-schedule

```bash
reboot-schedule status        # Zustand, Intervall, Uhrzeit, nächster Reboot
reboot-schedule on            # Zeitplan aktivieren
reboot-schedule off           # Zeitplan deaktivieren
reboot-schedule daily         # jede Nacht rebooten
reboot-schedule every <N>     # alle N Tage rebooten
reboot-schedule at <HH:MM>    # Uhrzeit ändern (Default 23:59)
```

Das Intervall liegt in `/etc/reboot-schedule.conf`, die Uhrzeit in einem Drop-in für den Timer. Verpasste Nächte werden nicht nachgeholt.

## How to rebase

Auf einem bestehenden Bluefin-System:

```bash
sudo bootc switch ghcr.io/tobehn/mooncenters-bluefin-dx:latest
systemctl reboot
```

Updates holt `uupd` automatisch; der nächtliche Reboot wendet sie an. Von Hand:

```bash
sudo bootc upgrade
systemctl reboot
```

Rollback bei Problemen:

```bash
rpm-ostree rollback
systemctl reboot
```

Das hält nur bis zum nächsten automatischen Update. Ist `:latest` selbst kaputt, auf einen festen Stand wechseln (Datums-Tags bewegen sich nicht mehr):

```bash
sudo bootc switch ghcr.io/tobehn/mooncenters-bluefin-dx:latest.JJJJMMTT
systemctl reboot
```

Zurück auf den laufenden Stand: `sudo bootc switch ghcr.io/tobehn/mooncenters-bluefin-dx:latest`. Solange ein Datums-Tag gesetzt ist, kommen keine System-Updates.

## Image signing (cosign)

Das Image wird per cosign signiert (`cosign.pub` im Repo-Root, `SIGNING_SECRET` als GitHub-Secret). Verifikation:

```bash
cosign verify --key cosign.pub ghcr.io/tobehn/mooncenters-bluefin-dx:latest
```

## Lokal bauen

```bash
just build
```

Weitere Ziele (`build-qcow2`, `run-vm-qcow2`, `lint`, `format`, …) zeigt `just --list`. ISO- und Disk-Images baut der Workflow [`build-disk.yml`](.github/workflows/build-disk.yml) mit den Vorlagen in [`disk_config/`](disk_config/).

## Related

- [moonflyers-bluefin-dx](https://github.com/tobehn/moonflyers-bluefin-dx) — Schwester-Image für den Laptop
- [ublue-os/bluefin](https://github.com/ublue-os/bluefin) — Base-Image

## Credits

Based on the [`ublue-os/image-template`](https://github.com/ublue-os/image-template) — huge thanks to the Universal Blue community for the bootc/OSTree infrastructure.
