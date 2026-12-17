# Day 5 — More or Less

## Goal
Get comfortable reading text files, navigating command history, using shell autocomplete, understanding hidden configuration files and editing text with Nano.

## Reading files with `more` and `less`

Both commands display text one screen at a time.

```bash
more /etc/passwd
less /etc/passwd
```

`less` is generally more flexible because it allows movement both forward and backward through a file.

Useful `less` keys:

| Key | Action |
|---|---|
| `Space` or `Page Down` | Move forward one screen |
| `b` or `Page Up` | Move backward one screen |
| `g` | Go to the beginning |
| `G` | Go to the end |
| `/text` | Search forward for `text` |
| `?text` | Search backward for `text` |
| `n` | Move to the next search match |
| `N` | Move to the previous search match |
| `q` | Quit |

## Shell history

Bash keeps a history of commands entered in the shell.

```bash
history
```

Search interactively through previous commands with:

```text
Ctrl + r
```

Type part of a previous command to search. Press `Ctrl + r` again to find an earlier match. Press Enter to run the displayed command, or use the arrow keys to edit it first.

The history file for Bash is commonly:

```bash
~/.bash_history
```

History may not include commands from the current session until the shell writes them to the file.

## Tab completion

Press `Tab` while typing a command, filename or directory path.

Examples:

```bash
cd /var/lo<Tab>
```

If the partial name uniquely identifies a path, Bash can complete it. If several matches exist, pressing Tab again may display the available options.

Tab completion:
- Saves typing.
- Helps avoid spelling mistakes.
- Makes navigating long paths easier.

## Hidden files (dotfiles)

In Linux, filenames beginning with `.` are hidden by convention. They are often used for per-user configuration.

```bash
ls -l
ls -la
ls -ltra
```

Examples in a user's home directory:

- `~/.bashrc` — Bash configuration commands and settings for interactive non-login shells.
- `~/.bash_history` — saved Bash command history.
- `~/.profile` — user environment setup commonly read by login shells.

Inspect them safely with:

```bash
less ~/.bashrc
less ~/.bash_history
less ~/.profile
```

Hidden does not mean private or protected; normal permissions still control access.

## Editing with Nano

Create or edit a text file:

```bash
nano ~/linux-notes.txt
```

Useful Nano shortcuts (shown at the bottom of the editor):

| Shortcut | Action |
|---|---|
| `Ctrl + O` | Write/save the file |
| `Enter` | Confirm the filename when saving |
| `Ctrl + X` | Exit Nano |
| `Ctrl + W` | Search within the file |
| `Ctrl + K` | Cut the current line |
| `Ctrl + U` | Paste the cut text |

For the lesson task, create a file in the home directory and write a short summary of what I learned during the first five days.

## Customizing the prompt
The shell prompt is commonly controlled by the `PS1` variable in Bash. Prompt settings can be defined in `~/.bashrc`. Changes to shell configuration should be made carefully; keep a copy of the original line before experimenting.

To inspect the current prompt definition:

```bash
echo "$PS1"
```

## Takeaway
`less`, history search and tab completion make command-line work faster. Dotfiles hold useful per-user settings, and Nano is a straightforward terminal editor for quick text changes.
