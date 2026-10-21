## Hosting the Town Service

The town service stores and syncs town records, projects, membership, and maintenance reports. Run it separately from your Minecraft server.

### 1. Prepare the files

Install **Node.js 24 or later**, then download the server files. Keep the complete `server` directory, including `src`, `package.json`, and `config.example.json`.

The service uses Node.js built-in modules, so no dependency installation or database setup is required.

### 2. Configure and start

Open a terminal in the `server` directory. Copy `config.example.json` to `config.json`:

Linux:
```sh
cp config.example.json config.json
```

Windows PowerShell:
```powershell
Copy-Item config.example.json config.json
```

The main settings are:

| Setting | Default | Purpose |
| --- | --- | --- |
| `host` | `127.0.0.1` | Address the service listens on |
| `port` | `37841` | HTTP listening port |
| `dataFile` | `./data/yetanothertown.json` | Persistent data location |
| `sessionHours` | `168` | Session lifetime in hours |

Keep the other settings from the example unless you need to adjust capacity or request limits. Relative data paths are resolved from the configuration file’s directory.

Start the service:

```sh
npm start
```

Check `http://127.0.0.1:37841/health`. A successful response contains `"ok": true` and the service version.

### 3. Enable remote access

For players connecting over the internet, place the service behind an **HTTPS reverse proxy** with a valid certificate.

For example, configure your proxy to forward:

```text
https://town.example.com → http://127.0.0.1:37841
```

Forward both `/api` and `/health`, preserving request bodies and the `Authorization` header. Keep port `37841` accessible only locally when the proxy runs on the same machine.

Request limits use the direct connection address. Players behind one reverse proxy share the `requestsPerMinute` limit; adjust it for your group size.

For continuous hosting, configure your operating system’s service manager to run `node src/server.mjs` from the `server` directory and restart it after failures or reboots.

### 4. Connect players

In the mod’s **Client Settings**, enter the service’s base address:

```text
https://town.example.com
```

Use the base address without `/api`. For local testing on the same computer, use `http://127.0.0.1:37841`.

Press **K** to create a town, then share its eight-digit ID with members. The Minecraft game server does not need the mod installed.

### Data and backups

Data is created automatically at the configured `dataFile` location. Run one service process per data file. Stop the service before copying the data file for backup, and preserve it when updating the server files.

The service is intended for trusted communities and identifies players by their supplied Minecraft UUID rather than verified Mojang authentication.