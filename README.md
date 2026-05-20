# Basic Network Scanner

This is a beginner Python project that scans common network ports on a target IP address.

## Features

- Scans common ports
- Detects open/closed ports
- Uses Python sockets
- Beginner-friendly networking project

## Ports Scanned

| Port | Service |
|------|---------|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |
| 3389 | Remote Desktop |

## How To Run

```bash
python scanner.py
```

## Example

```txt
Enter IP address to scan: 192.168.1.1

Port 22 is CLOSED
Port 80 is OPEN
Port 443 is OPEN
Port 3389 is CLOSED
```

## What I Learned

- Basic Python scripting
- TCP ports
- Socket connections
- Networking fundamentals
