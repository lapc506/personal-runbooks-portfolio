# xdg-desktop-portal hang → folders do not open and Files ignores dark mode until reboot

Folders seem to stop opening after a while, and the Files (Nautilus) window renders in light theme even though the desktop is set to dark. Restarting Ubuntu fixes both for a while. Neither is a Files bug: the desktop portal service stopped answering, and every app that asks it for the file chooser or the appearance setting waits up to 120 s and gives up.

## Symptom

Observed 2026-12-22 on Ubuntu 24.04 / GNOME Wayland:

1. Opening folders or file dialogs hangs, then fails, until reboot.
2. Files shows a light window while `color-scheme` is `prefer-dark`.
3. Other apps fail at the same time: zenity, GNOME Calendar, Characters, ZapZap.

## Evidence (journalctl -b)

```
xdg-desktop-portal.service: start operation timed out. Terminating.
xdg-desktop-portal.service: Failed with result 'timeout'.
Failed to start xdg-desktop-portal-gtk.service - Portal service (GTK/GNOME implementation).
org.gnome.Nautilus: Cannot get portal org.freedesktop.portal.Inhibit version: Se alcanzó el tiempo de expiración
dbus-daemon: Failed to activate service 'org.freedesktop.portal.Desktop': timed out (service_start_timeout=120000ms)
gnome-calendar: Failed to load portals: ... Timeout was reached.
zenity: Cannot get portal org.freedesktop.portal.Screenshot version: ... TimedOut
```

## Root cause

`xdg-desktop-portal` (with the `-gtk` and `-gnome` backends) stops responding. Apps reach the portal over D-Bus for:
- the file chooser (opening folders/files),
- `org.freedesktop.portal.Settings` (the appearance, i.e. dark mode),
- `Inhibit` (screen lock/suspend inhibition).

When the portal does not answer, the D-Bus activation times out after 120 s and the app falls back (light theme) or fails (file chooser). A reboot resets the portal services, which is why it "fixes itself" until the next hang.

Having both `xdg-desktop-portal-gtk` and `xdg-desktop-portal-gnome` installed can make the hang more likely on GNOME Wayland, because two backends compete for the same interfaces.

## Diagnose

```bash
# 1. Are the portal services healthy?
systemctl --user status xdg-desktop-portal xdg-desktop-portal-gtk xdg-desktop-portal-gnome --no-pager

# 2. What did the journal say?
journalctl -b --no-pager | grep -iE 'portal|gvfs|timed out' | tail -n 30

# 3. Does the portal answer, and what color-scheme does it report?
timeout 15 gdbus call --session --dest org.freedesktop.portal.Desktop \
  --object-path /org/freedesktop/portal/desktop \
  --method org.freedesktop.portal.Settings.Read \
  org.freedesktop.appearance color-scheme
# healthy dark: (<<uint32 1>>,)   healthy light: (<<uint32 0>>,)   hang: times out
```

## Fix (no reboot)

Run as the logged-in user; no root is needed:

```bash
systemctl --user restart xdg-desktop-portal xdg-desktop-portal-gtk xdg-desktop-portal-gnome
nautilus -q   # closes Files so new windows pick up the theme
```

Verify with the `gdbus` call above; it returned `(<<uint32 1>>,)` after the restart on 2026-12-22.

If a command really needs root on this machine, prefer `pkexec <command>` over `sudo`.

## If it recurs

1. Confirm which backend hangs: `journalctl --user -u xdg-desktop-portal-gnome -b` and the same for `-gtk`.
2. On GNOME Wayland the native backend is `-gnome`; if `-gtk` is the one hanging, disable its portal interfaces (or remove the package) so only one backend owns them.
3. Re-check after the next session start; if `xdg-desktop-portal.service` restarts in a loop, capture `journalctl -b` before rebooting.
