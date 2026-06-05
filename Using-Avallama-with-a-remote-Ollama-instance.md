# Using Avallama with a remote Ollama instance

Avallama supports both local and remote Ollama instances. If you run Ollama on a more powerful machine, such as a home server or workstation, Avallama can connect to it from another device on your network.

## Configure Ollama

By default, Ollama only listens for local connections. To make it accessible from another machine, set the `OLLAMA_HOST` environment variable to `0.0.0.0`.

On Linux, edit the Ollama systemd service:

```bash
sudo systemctl edit ollama
```

Add the following override:

```ini
[Service]
Environment="OLLAMA_HOST=0.0.0.0"
```

Then reload systemd and restart Ollama:

```bash
sudo systemctl daemon-reexec
sudo systemctl restart ollama
```

## Configure Avallama

In Avallama, open Settings using the cog icon in the bottom-left corner, then set:

1. **Ollama API Host** to the IP address of the machine running Ollama
2. **Ollama API Port** to the port Ollama is listening on

If configured correctly, and **Show informational messages** is enabled, Avallama will show a confirmation message at the top of the app:

```text
Remote connection: SERVER_IP:PORT
```
