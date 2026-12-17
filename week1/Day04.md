# Day 4 — Installing Software and Exploring the Filesystem

## Goal
Install software from Ubuntu repositories and become familiar with important Linux directories and configuration files.

## APT package management

APT is Ubuntu's package-management tool. It searches configured repositories, installs packages and handles dependencies.

| Command | Purpose |
|---|---|
| `sudo apt update` | Refresh package information from configured repositories |
| `apt search KEYWORD` | Search for packages |
| `apt show PACKAGE` | Display package information |
| `sudo apt install PACKAGE` | Install a package |
| `sudo apt remove PACKAGE` | Remove an installed package |
| `sudo apt upgrade` | Upgrade installed packages |

Example from the lesson:

```bash
apt search "midnight commander"
sudo apt install mc
mc
```

`mc` is the package name for **Midnight Commander**, a text-based file manager that runs inside the terminal.

Remember:
- `apt update` refreshes the package index; it does not itself upgrade installed software.
- `apt install` may install dependencies in addition to the requested package.
- Installing system-wide software normally requires `sudo`.

## Midnight Commander (MC)

Start it with:

```bash
mc
```

MC provides two file panels and keyboard-driven file operations. It is useful for browsing directories and viewing files on a server.

Common function-key actions shown at the bottom of MC:

| Key | Action |
|---|---|
| F1 | Help |
| F3 | View a file |
| F4 | Edit a file |
| F5 | Copy |
| F6 | Move or rename |
| F7 | Create a directory |
| F8 | Delete |
| F9 | Open the menu |
| F10 | Quit |

**My terminal note:** In my Ubuntu desktop terminal, pressing F10 opened the terminal application's menu instead of quitting MC. The terminal was intercepting the key. I can use the on-screen `10 Quit` action with the mouse, or try `Esc` followed by `0` if the terminal passes that sequence to MC.

## Important Linux directories

| Directory | Common purpose |
|---|---|
| `/` | Top of the Linux filesystem hierarchy |
| `/home` | Home directories for regular users |
| `/root` | Home directory of the root user |
| `/etc` | System-wide configuration files |
| `/var` | Variable data such as logs, caches and spool files |
| `/var/log` | System and application log files |
| `/sbin` | System administration utilities (on modern systems, may be linked into `/usr`) |
| `/usr` | Many user-space applications, libraries and shared data |

To learn more about the directory hierarchy:

```bash
man hier
```

## Configuration and log files to inspect

The lesson introduces these files:

- `/etc/passwd` — account information such as usernames, user IDs, group IDs, home directories and login shells. It is not normally where password hashes are stored.
- `/etc/ssh/sshd_config` — configuration for the OpenSSH server daemon.
- `/var/log/auth.log` — authentication-related log messages on systems configured to use this file.

Use MC's F3 view function or standard terminal tools to inspect files. Avoid editing system configuration files unless you understand the change and have a way to recover.

Examples:

```bash
less /etc/passwd
less /etc/ssh/sshd_config
sudo less /var/log/auth.log
```

Some Ubuntu installations use systemd's journal and may not have `/var/log/auth.log` enabled or present.

## Takeaway
APT provides a managed way to install software, while MC offers a convenient terminal-based way to explore the filesystem. Knowing where configuration files and logs live is a core Linux administration skill.
