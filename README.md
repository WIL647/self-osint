# Self-OSINT Auditor

A command-line tool for checking what's publicly visible about a username,
name, or email across common platforms. Built for periodic privacy
self-audits — see what accounts are tied to a handle, generate quick search
links, and get a saved Markdown report.

## Features

- Scans ~20 popular platforms (GitHub, Reddit, Instagram, X, Steam, etc.) to
  check if a username has a live profile
- Accepts multiple usernames, names, and emails in a single run
- Auto-detects whether an input is a username or an email (anything with `@`)
- Generates ready-to-click search links for manual follow-up (Google,
  Have I Been Pwned)
- Saves a timestamped Markdown report (`osint_self_report_YYYYMMDD_HHMMSS.md`)
  in the current directory

## Requirements

- Python 3.7 or newer
- The `requests` library

## Installation

### Linux / macOS

```bash
# 1. Clone the repository
git clone <repo-url>
cd <repo-folder>

# 2. Install the dependency
pip3 install requests --break-system-packages
# (drop --break-system-packages if you're using a virtualenv)

# 3. Move the script into your local bin and make it executable
mkdir -p ~/.local/bin
cp self_osint.py ~/.local/bin/self-osint
chmod +x ~/.local/bin/self-osint

# 4. Make sure ~/.local/bin is on your PATH
echo $PATH | tr ':' '\n' | grep local/bin
# If nothing prints, add this line to ~/.bashrc (or ~/.zshrc) and reload:
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

Verify it worked:

```bash
self-osint --help
```

### Windows

**Option A — WSL (recommended)**

Install [WSL](https://learn.microsoft.com/en-us/windows/wsl/install), then
follow the Linux instructions above inside your WSL distro.

**Option B — Native Python**

```powershell
# 1. Clone the repository
git clone <repo-url>
cd <repo-folder>

# 2. Install the dependency
pip install requests

# 3. Run directly
python self_osint.py
```

To get a short `self-osint` command without WSL, create a file called
`self-osint.bat` somewhere on your `PATH` (e.g. `C:\Users\<you>\bin\`)
containing:

```bat
@echo off
python "C:\path\to\self_osint.py" %*
```

Then add that folder to your `PATH` via *System Properties → Environment
Variables*.

## Usage

**Quick mode** — pass any mix of usernames and emails as plain arguments;
the script sorts out which is which:

```bash
self-osint random_handle test@email.com another_user
```

**Explicit flags** — useful for scripting or automation:

```bash
self-osint -u user1,user2 -n "Full Name" -e email1@x.com,email2@y.com
```

| Flag | Description |
|------|-------------|
| `-u`, `--usernames` | Comma-separated usernames to scan across platforms |
| `-n`, `--names`     | Comma-separated full names (used for search link generation) |
| `-e`, `--emails`    | Comma-separated emails (used for search links + breach check reminders) |

**Interactive mode** — run with no arguments and follow the prompts:

```bash
self-osint
```

## Output

Each run prints results to the terminal and writes a Markdown report
(`osint_self_report_YYYYMMDD_HHMMSS.md`) to the current directory containing:

- Which platforms returned a live profile for each username
- Sites that errored or were blocked (worth checking manually)
- Direct search links for each name/username/email
- A follow-up checklist (data broker removal, reverse image search, etc.)

## Notes & Limitations

- Platform checks rely on HTTP status codes and can occasionally
  misreport if a site changes its profile URL structure or blocks
  automated requests.
- Email breach checking links to Have I Been Pwned but doesn't query it
  automatically (the API requires a key). For deeper email enumeration,
  pair this with a tool like `holehe`.
- This tool only checks **publicly accessible** information — it doesn't
  bypass logins, scrape private data, or access anything requiring
  authentication.

## Disclaimer

This tool is intended for auditing your own digital footprint or checking
information you have permission to look up. Be mindful of privacy laws and
platform terms of service in your jurisdiction when using it on data that
isn't your own.

## License

MIT (or update to match your repository's license)
