# Welcome to Dendrobium WIKI!

# Dendrobium

## Project Overview

Dendrobium is an automated web security and compliance CLI scanner (`v0.1.0`) built in Python with zero third-party runtime dependencies. It separates technical vulnerability scanning from regulatory compliance evaluation using a three-layer pipeline:

1. **Testing Engine (OWASP WSTG + OWASP ZAP)**
   - **Baseline Scan (`-b`):** Runs 15 passive native checks mapped to OWASP WSTG v4.2 (`WSTG-INFO`, `WSTG-CONF`, `WSTG-CRYP`, `WSTG-CLNT`, `WSTG-SESS`) covering HTTP security headers, TLS protocol/cipher/certificate checks, and cookie flags.
   - **Full Scan (`-f`):** Executes the baseline checks and drives an OWASP ZAP daemon (Spider, Passive Scan, Active Scan) via its REST API, normalizing active alerts alongside passive results.

2. **Normalized Findings (MITRE CWE)**
   - Every native check and OWASP ZAP alert is normalized to a unified JSON schema (`schema_version: 1.0`) tagged with OWASP WSTG v4.2 and MITRE CWE v5.0 IDs (`technical_cwe_db.json`).
   - All scan runs are persisted as self-contained JSON artifacts in `scans/` so historical scans can be re-evaluated without re-scanning targets.

3. **On-Demand Compliance Mapper (`-c`)**
   - Evaluates current (`-bc`, `-fc`) or saved (`-c <scan_id>`, `-c --latest`) scan artifacts against static framework mappings (`mappings.json`):
     - **OWASP ASVS 4.0.3** (Level 1 / Level 2)
     - **PCI-DSS 4.0.1**
     - **ISO/IEC 27001:2022**
   - Distinguishes between passed, failed, and untested controls, and supports JSON and Markdown report exports (`-o`).

## Current Status

### Completed
- **Core CLI & Pipeline:** Combinable flags (`-b`, `-f`, `-c`, `-v`, `-o`, `-V`, `--framework`, `--latest`, `--history`, `--config`), startup banner, progress bars with leading percentages, and colorized terminal summaries.
- **Offline Reference Databases:** Compiled from upstream OWASP WSTG v4.2, OWASP ASVS 4.0.3, MITRE CWE v5.0, and OWASP ZAP alert metadata via `scripts/build_databases.py` (SHA-256 locked in `scripts/.cache/sources.lock.json`).
- **Layered Configuration & ZAP Integration:**
  - Precedence: packaged defaults < `dendrobium.json` < local OWASP ZAP `config.xml` auto-discovery (`%APPDATA%\OWASP ZAP\config.xml` and `%USERPROFILE%\OWASP ZAP\config.xml` on Windows) < saved credentials < `DENDROBIUM_*` env vars < CLI flags.
  - Smart local ZAP port fallback (`8080`, `8081`, `8090`) when `--zap-url` is not explicitly pinned.
  - Secure local ZAP API key storage (`--save-zap-key`, `--clear-zap-key`, and interactive auth recovery on `-f`) using native Windows DPAPI encryption (`%LOCALAPPDATA%\Dendrobium\credentials.json`) or `0600` file permissions on POSIX.
- **Packaging & Verification:**
  - Standalone Windows executable built at `dist/dendrobium.exe` via PyInstaller.
  - Live end-to-end baseline and full active scans verified against OWASP Juice Shop (`http://localhost:3000`) with local OWASP ZAP v2.17.0 (saved artifacts committed in `scans/`).
  - Test & quality gates passing: `ruff check`, `ruff format --check`, and `56/56` unit tests in `tests/`.

### Pending / Next
- Commit and push recent `README.md` formatting updates and local `main` commits (`f6074da`..`1ba9ef3`) to `origin/main`.