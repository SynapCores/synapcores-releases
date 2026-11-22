# SynapCores Community Edition: releases

**SynapCores is a self-hosted AI database.** SQL tables, vector search, Cypher graph queries, in-database machine learning, agent memory and a built-in MCP server run in one engine on your own machine. The Community Edition is free, with no signup.

This repository hosts the public CE binaries and their SHA-256 checksums. → **[Latest release](https://github.com/SynapCores/synapcores-releases/releases/latest)**

## Install in one line

Linux (x86_64, aarch64) and macOS on Apple Silicon. On Windows, run it inside a WSL2 (Ubuntu) terminal.

```bash
curl -fsSL https://get.synapcores.com | SYNAPCORES_REF=github-releases sh
```

The installer detects your OS and architecture, verifies the checksum, installs the binary, sets up a service (systemd on Linux, a launchd agent on macOS) and downloads the local models. Press Enter at each prompt to accept the defaults. SynapCores prints your admin password the first time it starts; the steps below take you from install to signed in.

### Linux

1. Run the one-liner above. Option 1, the default, sets SynapCores up as a service that starts now and at every boot.
2. Show your admin password and API key:
   ```bash
   sudo journalctl -u synapcores --no-pager | grep -A9 "FIRST-BOOT CREDENTIALS"
   ```
3. Open http://localhost:8080, sign in as `admin` and change the password.

### macOS (Apple Silicon)

1. No Homebrew yet? Install it with the official command from [brew.sh](https://brew.sh), then run the "Next steps" commands it prints:
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```
2. Run the one-liner above. Enter your Mac password when asked, then press Enter at each prompt: the defaults install ffmpeg, tesseract and leptonica with Homebrew, then start SynapCores (now and at every login) and print your admin password.
3. Answered n to "Start SynapCores now?" Start it, now and at every login:
   ```bash
   launchctl bootstrap "gui/$(id -u)" ~/Library/LaunchAgents/com.synapcores.gateway.plist
   ```
4. Show your admin password and API key again (after a manual start, give it a few seconds):
   ```bash
   grep -A9 "FIRST-BOOT CREDENTIALS" ~/.synapcores/logs/gateway.err.log
   ```
5. Open http://localhost:8080, sign in as `admin` and change the password.

### Windows (WSL2)

1. In PowerShell as administrator, run `wsl --install -d Ubuntu`. On a first WSL install, restart Windows, then open Ubuntu from the Start menu and create your Linux user.
2. In the Ubuntu terminal, follow the Linux steps above.
3. Open http://localhost:8080 in your Windows browser. SynapCores runs while Ubuntu is open and starts again each time you open it.

### Or with Docker (Linux and macOS)

```bash
docker run -d --name synapcores \
  -p 8080:8080 \
  -e AIDB_ACCEPT_LICENSE=1 \
  -v synapcores-data:/var/lib/synapcores \
  synapcores/community:latest

docker logs synapcores 2>&1 | grep -A9 "FIRST-BOOT CREDENTIALS"
```

The second command shows your admin password and API key; then open http://localhost:8080, sign in as `admin` and change the password. The same multi-arch image is mirrored at `ghcr.io/synapcores/community:latest`.

### Want to look before you install?

The **[Playground](https://synapcores.com/playground?utm_source=github&utm_medium=readme&utm_campaign=releases)** runs real SQL, Cypher and vector queries against a live SynapCores engine in your browser.

## What to try first

- **[Recipes](https://synapcores.com/recipes?utm_source=github&utm_medium=readme&utm_campaign=releases)**: copy-paste SQL for semantic search, fraud rings, anomaly detection, RAG with citations, agent memory and more.
- **[Build a RAG app in one database](https://synapcores.com/blog/build-a-rag-app-in-one-database?utm_source=github&utm_medium=readme&utm_campaign=releases)**: an end-to-end tutorial.
- **[Docs](https://docs.synapcores.com)**: SQL reference, REST API and setup guides.
- **MCP**: connect Claude, Cursor or any MCP client with [SynapCores/synapcores-mcp](https://github.com/SynapCores/synapcores-mcp).
- **LangChain**: [SynapCores/langchain-synapcores](https://github.com/SynapCores/langchain-synapcores).

## Downloading artifacts by hand

For air-gapped or locked-down hosts, every release lists the CE tarballs for each supported platform, each with a matching `.sha256` file. Check the checksum before you unpack:

```bash
shasum -a 256 -c synapcores-ce-<version>-<platform>.tar.gz.sha256
```

## License and source

The binaries are free to use under the SynapCores Community Edition end-user license (see `LICENSE` inside any release tarball, or [synapcores.com](https://synapcores.com)). SynapCores is proprietary software: the source code lives in a private repository and is not published here.

## Help and bug reports

Open an issue in this repository or email `support@synapcores.com`. Please include:

- the output of `synapcores --version`
- your OS, distro and kernel (or Docker version)
- steps to reproduce

Because the source isn't public, please describe what you saw rather than file paths or line numbers.
