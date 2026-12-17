# Day 1 — Get to Know Your Server

## Goal
Become comfortable connecting to a Linux server and checking its basic system status.

## My lab setup
- Host machine: Ubuntu Desktop
- Virtualization: `virt-manager`
- Server: Ubuntu Server running in a virtual machine
- Access method: SSH from the host's terminal
- SSH pattern: `ssh username@server-ip`

## Key ideas
- **SSH (Secure Shell)** provides an encrypted way to access and administer a remote machine.
- The shell prompt usually ends in `$` for a regular user and `#` for the root user.
- Linux is case-sensitive: filenames, usernames and commands can differ when capitalization differs.
- `exit` logs out of the remote shell.

## Commands to remember

| Command | What it tells me |
|---|---|
| `ssh user@IP_ADDRESS` | Connect to a server over SSH |
| `whoami` | The username of the current session |
| `who` | Users currently logged in |
| `w` | Logged-in users and what they are doing |
| `hostname` | The server's hostname |
| `lsb_release -a` | Distribution and release information, if available |
| `cat /etc/os-release` | Operating-system identification information |
| `uname -a` | Kernel and system information |
| `uptime` | How long the server has been running and load averages |
| `lscpu` | CPU information |
| `lsblk` | Block devices and disks |
| `free -h` | Memory and swap usage in human-readable units |
| `df -h` | Filesystem disk-space usage |
| `du -h DIRECTORY` | Disk usage of a directory and its contents |
| `ip address` | Network interfaces and IP addresses |

## Important distinctions
- `df -h` reports space usage for mounted filesystems.
- `du -h` estimates how much space files and directories consume.
- `free -h` reports memory usage; it is not a disk-space command.
- `ip address` shows network interfaces and addresses, not bandwidth consumption.

## Practical checklist
- [ ] Connect to my Ubuntu Server VM using SSH.
- [ ] Identify the current user with `whoami`.
- [ ] Check the OS and kernel with `cat /etc/os-release` and `uname -a`.
- [ ] Check uptime, memory and disk space with `uptime`, `free -h` and `df -h`.
- [ ] Find the server's IP address with `ip address`.
- [ ] Log out using `exit`.

## Takeaway
A server administrator should be able to connect remotely and quickly understand the server's identity, uptime, resource usage and network interfaces.
