```bash
socat TCP-LISTEN:80,fork,reuseaddr EXEC:"grep Success /path/to/reporter.log"
```

```systemd
[Unit]
Description=JLU Health Reporter Status Page
After=network.target
Wants=network.target

[Service]
Type=simple
ExecStart=/usr/bin/socat TCP-LISTEN:80,fork,reuseaddr EXEC:"grep Success /path/to/reporter.log"
Restart=always

[Install]
WantedBy=multi-user.target
```