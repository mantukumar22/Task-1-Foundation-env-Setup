# Linux Command Cheat Sheet

## Navigation
- `pwd` — print working directory
- `ls -la` — list all files with details
- `cd <dir>` — change directory

## Permissions
- `chmod 755 file` — set rwx permissions
- `chown user:group file` — change ownership

## Package Management
- `apt update && apt upgrade`
- `apt install <package>`
- `dpkg -l` — list installed packages

## Networking
- `ifconfig` / `ip a` — interface info
- `ping <host>`
- `netstat -tulnp` — listening ports
- `traceroute <host>`