# CLI Cheatsheet

Quick-reference command template for study and lab work.

## Navigation

| Command | Description | Example |
| :--- | :--- | :--- |
| `pwd` | Print current working directory | `pwd` |
| `ls` / `dir` | List directory contents | `ls -la` |
| `cd` | Change directory | `cd ~/cybersecurity-roadmap` |

## File Operations

| Command | Description | Example |
| :--- | :--- | :--- |
| `mkdir` | Create a new directory | `mkdir -p labs/week-01` |
| `cp` | Copy files or directories | `cp source.txt backup.txt` |
| `mv` | Move or rename files | `mv draft.md final.md` |
| `rm` | Remove files or directories | `rm temp.log` |

## Networking Commands
## Networking Commands

| Command | Description | Example |
| :--- | :--- | :--- |
| `ipconfig` | Show local IPv4/IPv6 addresses, subnet mask, and default gateway | `ipconfig` |
| `ping` | Test ICMP reachability and round-trip latency to a host | `ping -n 4 8.8.8.8` |
| `nslookup` | Query DNS servers to resolve domain names to IP addresses | `nslookup google.com` |
| `tracert` | Trace the router hops packets take to reach a destination (`-d` skips DNS lookup, `-h` limits hops) | `tracert -d -h 10 8.8.8.8` |
## Permissions

| Command | Description | Example |
| :--- | :--- | :--- |
| `chmod` | Change file mode bits / permissions | `chmod 600 private_key` |
| `chown` | Change file owner and group | `chown user:group file.txt` |
| `icacls` | View or modify Windows ACLs | `icacls file.txt` |
| `whoami` | Print current user identity | `whoami` |
