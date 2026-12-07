# Undim on unlock

A workaround for [KDE bug 513809](https://bugs.kde.org/show_bug.cgi?id=513809). After the screen wakes, PowerDevil sometimes leaves KWin's output dimming at 30%. `kscreen-doctor -o` then shows "dimming to 30%" while brightness is still 100%. The bug is confirmed and still open on Plasma 6.8. A fix went into 6.6.5 but didn't cover every case, and the later fix attempts were reverted or never merged. Fixed upstream in KDE Plasma 6.8.4 (scheduled for release on Dec 1, 2026). [Commit fb6c6f6f](https://invent.kde.org/plasma/powerdevil/-/commit/fb6c6f6f930f1cfa7f3ca90c037cac790eecc9d8).

The stuck dim can appear after any wake of the screen, with or without a lock in between, and nothing is announced on D-Bus when the screen wakes. So this watcher reacts to two things: you becoming active after at least 15 seconds idle (through the Wayland ext-idle-notify protocol, with a small built-in client), and the screen locker's "unlocked" signal. After either, it checks the output's dimming at 2, 6, 20 and 45 seconds. If dimming is below 100%, it sets it back and logs a line to the journal. The checks stop as soon as you go idle again, so a normal idle dim is never undone.

It needs only `python3`, `kscreen-doctor` and, for the unlock signal, `dbus-monitor`.

## Fix it right now

    kscreen-doctor output.DP-1.dimming.100

Don't rely on restarting `plasma-powerdevil`. In the bug reports, a restart sometimes applied the 30% dim again instead of clearing it.

## Install

    unzip undim-on-unlock.zip && cd undim-on-unlock
    ./install.sh          # or ./install.sh <output> if yours isn't DP-1

This puts the script in `~/.local/bin/` and the unit in `~/.config/systemd/user/`, then enables and starts the service.

## Check it worked

    systemctl --user status undim-on-unlock
    journalctl --user -t undim-on-unlock

There is one line at start-up and one for each stuck dim it fixed. To log every idle/active change and every check as well, run `systemctl --user edit undim-on-unlock`, add `[Service]` and `Environment=UNDIM_DEBUG=1`, then restart the service.

## Remove it once KDE fixes the bug

    ./uninstall.sh

## Without the script

Turn off "Dim screen" in System Settings → Power Management. The screen still turns off when idle, which is what matters most for burn-in.

## Settings

Environment variables, set the same way as `UNDIM_DEBUG` above:

| Variable | Default | Meaning |
|---|---|---|
| `UNDIM_IDLE_SEC` | 15 | Idle time that arms a check. Keep it well below your "Dim screen" timeout. |
| `UNDIM_CHECKS` | `2 6 20 45` | Seconds after activity or unlock at which dimming is checked. Keep the last one below your "Dim screen" timeout. |
| `UNDIM_DEBUG` | off | `1` logs every idle/active change and every check. |

## Changes

- **2026-12-06:** rewritten in Python. Triggers on activity after idle as well as on unlock, because the screen can blank and wake without locking (lock after 30 minutes, screen off after 5), and that wake sends no unlock signal. Checks four times over 45 seconds, not once at 3 seconds. Logs failures of `kscreen-doctor`. `install.sh` restarts a running service, so it also upgrades.
- **2026-11-01:** first version (bash, unlock signal only).
