# Setting Up Dendrobium

## Quick Links

- [Setting Up on Windows](#setting-up-on-windows)
- [Setting Up on Linux](#setting-up-on-linux)
- [Setting Up OWASP ZAP (for `-f` Full Scans)](#setting-up-owasp-zap-for--f-full-scans)
- [Saving Your ZAP API Key Securely](#saving-your-zap-api-key-securely)
- [Quick Verification](#quick-verification)

---

## Setting Up on Windows

### Prerequisites
- **Windows 10 / 11**
- **Python 3.13+** (only required if running from source; not needed for `dendrobium.exe`)
- **OWASP ZAP Desktop** (only required for Full Active Scans with `-f`; Baseline Scans `-b` work standalone)

### Option A: Standalone Executable
1. Download or build `dist\dendrobium.exe`.
2. Verify in PowerShell:

```powershell
.\dist\dendrobium.exe -V
```

### Option B: Run From Source
```powershell
git clone https://github.com/newto-cyber/Dendrobium.git
cd Dendrobium
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e .
dendrobium -V
```

---

## Setting Up on Linux

### Prerequisites
- **Python 3.13+**
- **OWASP ZAP** (Desktop or Docker, only required for `-f` Full Scans)

### Install From Source
```bash
git clone https://github.com/newto-cyber/Dendrobium.git
cd Dendrobium
python3 -m venv .venv
source .venv/bin/activate
pip install -e .
dendrobium -V
```

> Note: On Linux, saved ZAP credentials are stored at `~/.dendrobium/credentials.json` with `0600` file permissions, and local ZAP auto-discovery checks `~/.ZAP/config.xml`.

---

## Setting Up OWASP ZAP (for `-f` Full Scans)

Dendrobium's Full Scan (`-f`) connects to a running OWASP ZAP instance over its HTTP REST API.

### Windows / Desktop Setup
1. Download and install **OWASP ZAP** from [zaproxy.org](https://www.zaproxy.org/download/).
2. Launch **OWASP ZAP**. On the session prompt, choose **"No, I do not want to persist this session at this moment in time"** and click **Start**.
3. **Find your API Key:**
   - Open **Tools** -> **Options...** (`Ctrl + Alt + O` on Windows).
   - Select **API** in the left sidebar.
   - Copy the **API Key** value (keep **Enabled** checked and **Disable the API Key** unchecked).
4. **Check or change the proxy port:**
   - In **Tools** -> **Options...**, expand **Network** and select **Local Servers/Proxies**.
   - Note the main proxy **Port** (default `8080`, or e.g. `8081` if `8080` is in use) and ensure **Address** is `localhost` or `127.0.0.1`.
   - Click **OK**.
5. Keep OWASP ZAP running while executing `dendrobium -f`. When `--zap-url` is omitted, Dendrobium probes ports `8080`, `8081`, and `8090` automatically and reads local `config.xml` (`%APPDATA%\OWASP ZAP\config.xml` or `%USERPROFILE%\OWASP ZAP\config.xml` on Windows; `~/.ZAP/config.xml` on Linux).

### Headless / Docker Setup (Linux or Windows)
```bash
docker run -d -u zap -p 8080:8080 ghcr.io/zaproxy/zaproxy:stable zap.sh -daemon -host 0.0.0.0 -port 8080 -config api.disablekey=true -config api.addrs.addr.name=.* -config api.addrs.addr.regex=true
```

---

## Saving Your ZAP API Key Securely

Store your ZAP API key once so you do not need to pass `--zap-api-key` on every scan (encrypted with Windows DPAPI at `%LOCALAPPDATA%\Dendrobium\credentials.json` on Windows, or `0600` at `~/.dendrobium/credentials.json` on Linux):

```powershell
# Windows
.\dist\dendrobium.exe --save-zap-key
```

```bash
# Linux
dendrobium --save-zap-key
```

To also save a custom ZAP port/URL:

```bash
dendrobium --save-zap-key --zap-url http://127.0.0.1:8081
```

To remove the saved key:

```bash
dendrobium --clear-zap-key
```

---

## Quick Verification

```bash
# Passive Baseline Scan (no ZAP required)
dendrobium -bcv http://localhost:3000

# Full Active Scan (with OWASP ZAP running)
dendrobium -fcv http://localhost:3000

# Export report to Markdown or JSON
dendrobium -fcv http://localhost:3000 -o report.md
```