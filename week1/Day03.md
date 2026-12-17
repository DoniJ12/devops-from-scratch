# Day 3 — Power Trip!

## Goal
Understand Linux administrative privileges, use `sudo` safely, and perform basic server-administration tasks.

## Key ideas

### User privilege levels
- **root:** the superuser, with broad administrative control over the system.
- **sudo-enabled user (sudoer):** a normal account allowed to run approved commands with elevated privileges.
- **regular user:** can normally manage their own files and perform actions permitted to their account.

The recommended everyday approach is to log in with a normal account and use `sudo` only when an administrative task requires it. Avoid staying logged in as root unnecessarily.

### What does `sudo` do?
`sudo` runs a command with elevated privileges, subject to the system's sudo policy.

```bash
sudo COMMAND
```

For example:

```bash
cat /etc/shadow
sudo cat /etc/shadow
```

The first command should normally be denied to an ordinary user. The second runs with elevated privileges. `/etc/shadow` contains password-hash information and must be protected.

### Useful commands

| Command | Purpose |
|---|---|
| `whoami` | Show the current username |
| `passwd` | Change the current user's password |
| `sudo COMMAND` | Run one command with elevated privileges |
| `sudo -i` | Start a root login shell |
| `exit` | Leave the root shell and return to the previous user |
| `sudo reboot` | Reboot the server |
| `uptime` | Check how long the system has been running |
| `last` | Show successful login history |
| `last USERNAME` | Filter login history for a user |
| `sudo lastb` | Show failed login records, if the command is available |
| `sudo journalctl -e /usr/bin/sudo` | Inspect recent journal entries associated with sudo |

Use `sudo -i` only when a sequence of administrative commands requires a root shell. Remember to `exit` when finished.

## Change the hostname

The hostname is the system's network identity/name.

```bash
hostname
sudo hostnamectl set-hostname my-server
```

A new shell session or a fresh login may be needed before the new hostname appears in the prompt.

## Check and change the timezone

```bash
timedatectl
timedatectl list-timezones
sudo timedatectl set-timezone Africa/Addis_Ababa
timedatectl
```

Timezone settings affect how local time is displayed and can affect timestamps in logs and the execution time of scheduled tasks.

## Important lab observation: `lastb`

On my Ubuntu Server VM:
- `/var/log/btmp` existed.
- `ls -l /var/log/btmp` showed a size of `0` bytes at the time I checked.
- `which lastb` returned no path.
- `sudo lastb` returned `sudo: lastb: command not found`.

This means the `lastb` executable was not available through my current command search path. The empty `btmp` file also contained no failed-login records at that moment. These are separate observations: an empty log file does not explain why the executable is missing.

For SSH authentication troubleshooting, inspect the system journal:

```bash
sudo journalctl -u ssh
sudo journalctl -u ssh | grep -i failed
```

On systems that maintain `/var/log/auth.log`, it can also be inspected:

```bash
sudo grep -i failed /var/log/auth.log
```

The exact service name and log configuration can vary between systems.

## Safety reminders
- Read a command before running it with `sudo`.
- Be especially careful with commands that delete files, change permissions, edit system configuration or reboot the server.
- Use a regular sudo-enabled account for normal administration rather than working as root all the time.

## Takeaway
`sudo` is a controlled way to perform administrative tasks without using the root account for everyday work. Elevated privileges are powerful, so commands and paths should be checked before execution.
