# Day 2 — Basic Navigation

## Goal
Learn how the Linux directory tree works, how to move around it, and how to create, inspect, move and delete files and directories.

## Key ideas
- Linux uses one directory tree that begins at `/`, called the filesystem root.
- A **path** identifies the location of a file or directory.
- An absolute path starts at `/`, for example `/var/log`.
- A relative path is interpreted from the current working directory.
- `~` represents the current user's home directory.
- A name beginning with `.` is hidden by convention. Hidden does not mean encrypted or secure.

## Navigation commands

| Command | What it does |
|---|---|
| `pwd` | Print the current working directory |
| `ls` | List visible files and directories |
| `ls -l` | List in long format |
| `ls -a` | Include hidden entries |
| `ls -ltra` | Long format, include hidden entries, sort by time and reverse the order |
| `cd DIRECTORY` | Change to a directory |
| `cd ..` | Move to the parent directory |
| `cd ~` or `cd` | Return to the current user's home directory |
| `cd -` | Return to the previous working directory |

## File and directory commands

| Command | What it does |
|---|---|
| `mkdir test` | Create a directory named `test` |
| `touch notes.txt` | Create an empty file, or update its timestamp if it exists |
| `cp SOURCE DESTINATION` | Copy a file |
| `mv SOURCE DESTINATION` | Move or rename a file or directory |
| `rm FILE` | Remove a file |
| `rmdir DIRECTORY` | Remove an empty directory |
| `rm -r DIRECTORY` | Remove a directory and its contents recursively |

**Caution:** `rm` can permanently delete data. Check the path before pressing Enter, especially when using `rm -r` or elevated privileges.

## Getting help
Linux documentation is part of the learning process. Check a command's manual before guessing its options.

```bash
man ls
man cp
man mv
man mkdir
man hier
```

Other useful help commands:

```bash
help cd
type cd
apropos "working directory"
```

- `man` displays manual pages.
- `help` explains shell built-in commands.
- `type` tells whether a command is a shell built-in, alias or executable.
- `apropos` searches manual-page descriptions by keyword.

On a minimal Ubuntu Server installation, manual pages may not be installed. They can be added with:

```bash
sudo apt install man-db manpages manpages-dev
```

## Example practice session

```bash
pwd
cd /var
pwd
cd log
pwd
cd ..
pwd
cd ~
mkdir linux-practice
cd linux-practice
touch first-note.txt
ls -la
mv first-note.txt renamed-note.txt
ls -l
cd ..
rm -r linux-practice
```

Run the example carefully and understand each path before executing it.

## Takeaway
Navigation becomes much easier when I understand the difference between the filesystem root `/`, my home directory `~`, absolute paths and relative paths.
