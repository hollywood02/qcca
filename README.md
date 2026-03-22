# QCCA PDF Scraper

Scrapes PDF decisions from the **Cour d'appel du Qu&eacute;bec (QCCA)** on CanLII.

Coverage: **1986 to present** (~40 years of Court of Appeal decisions).

---

## Architecture

1. **Collector** (`collector.py`) — browses CanLII monthly listing pages using nodriver (undetected Chrome), clicks "Show More" to load all cases, stores URLs in SQLite.
2. **Downloader** (`downloader.py` / `downloader_fast.py`) — uses Patchright (stealth Chromium) with ProtonVPN IP rotation to fetch PDFs. Rotates IP every 18 downloads to stay under DataDome's detection threshold.
3. **Captcha solver** (`captcha_solver.py` + `gemini_ocr.py`) — auto-solves text CAPTCHAs via Gemini Vision (2.5 Flash).
4. **Dashboard** (`dashboard.py`) — Flask web UI on port 5053 with live stats, year/month grid, controls, and activity log.

### URL patterns

- Monthly listing: `https://www.canlii.org/qc/qcca/nav/date/{year}_{month}`
- Case PDF: `https://www.canlii.org/qc/qcca/doc/2022/2022qcca617/2022qcca617.pdf`

---

## Prerequisites (install BEFORE cloning)

### 1. Python 3.11+

```bash
# macOS
brew install python@3.12

# Ubuntu/Debian
sudo apt install python3.12 python3.12-venv
```

### 2. OpenVPN

The scraper manages VPN tunnels directly via OpenVPN. **This is required** — the scraper refuses to run without VPN to protect your real IP.

```bash
# macOS (Apple Silicon)
brew install openvpn
# Binary will be at /opt/homebrew/sbin/openvpn

# macOS (Intel)
brew install openvpn
# Binary will be at /usr/local/sbin/openvpn
# NOTE: Update OPENVPN_BIN in vpn.py if your path differs

# Ubuntu/Debian
sudo apt install openvpn
# Binary will be at /usr/sbin/openvpn
# NOTE: Update OPENVPN_BIN in vpn.py to "/usr/sbin/openvpn"
```

### 3. Sudo timeout (IMPORTANT)

OpenVPN requires `sudo`. The scraper has a keepalive thread that refreshes sudo every 60s, but you need to **enter your password once** before starting the scraper. If your sudo timeout is too short, extend it:

```bash
# Check current sudo timeout
sudo -v

# To extend sudo timeout to 30 minutes (recommended):
sudo visudo
# Find the line: Defaults    env_reset
# Add below it:   Defaults    timestamp_timeout=30

# OR for no timeout during scraping session:
# Defaults    timestamp_timeout=-1
```

**Before each scraping session**, run `sudo -v` to prime the sudo timestamp. The scraper's keepalive thread will maintain it from there.

### 4. ProtonVPN (or any OpenVPN-compatible VPN)

You need a ProtonVPN account (paid plan recommended for more servers).

**Download OpenVPN configs:**

1. Go to ProtonVPN > Downloads > OpenVPN configuration files
2. Select **UDP** configs (faster than TCP)
3. Download multiple server configs (10-20 recommended for rotation)
4. Place all `.ovpn` files in `../configs/` (one directory above this repo)

**Create credentials file:**

```bash
# Create the configs directory (one level above the repo)
mkdir -p ../configs

# Create credentials file with your OpenVPN/IKEv2 username and password
# (NOT your Proton account password — find these in ProtonVPN > Account > OpenVPN/IKEv2 username)
cat > ../configs/proton-creds.txt << 'EOF'
your_openvpn_username
your_openvpn_password
EOF

chmod 600 ../configs/proton-creds.txt
```

**Expected directory structure:**

```
Scraping/
  configs/
    proton-creds.txt          # OpenVPN username + password (2 lines)
    server-ca-01.protonvpn.udp.ovpn
    server-us-02.protonvpn.udp.ovpn
    server-nl-03.protonvpn.udp.ovpn
    ... (more .ovpn files)
  cases_pdf/
    ca/                        # PDFs saved here automatically
      2022/
        04/
          Title, 2022 QCCA 617.pdf
  qcca/                        # THIS REPO
    scraper.py
    ...
```

### 5. Gemini API key (for auto captcha solving)

```bash
# Get a free API key from https://aistudio.google.com/apikey
echo "GOOGLE_API_KEY=your_key_here" > .env
```

Without this, captcha auto-solve is disabled. You'll need to solve CAPTCHAs manually in the browser window when they appear.

---

## Setup

```bash
# Clone the repo
git clone https://github.com/hollywood02/qcca.git
cd qcca

# Create virtual environment
python3 -m venv .venv_qcca

# Install Python dependencies
.venv_qcca/bin/pip install patchright nodriver python-dotenv Pillow flask

# Install Chromium for Patchright (stealth browser)
.venv_qcca/bin/python -m patchright install chromium

# Create .env with Gemini API key
echo "GOOGLE_API_KEY=your_key_here" > .env

# Verify OpenVPN is installed
/opt/homebrew/sbin/openvpn --version   # macOS Apple Silicon
# or: /usr/sbin/openvpn --version      # Linux

# Prime sudo (enter password once)
sudo -v

# Verify VPN configs exist
ls ../configs/*.ovpn
cat ../configs/proton-creds.txt
```

### Quick dependency summary

| Dependency | Install command | Purpose |
|---|---|---|
| Python 3.11+ | `brew install python@3.12` | Runtime |
| patchright | `pip install patchright` | Stealth Chromium browser for downloads |
| nodriver | `pip install nodriver` | Undetected Chrome for URL collection |
| python-dotenv | `pip install python-dotenv` | Load .env file |
| Pillow | `pip install Pillow` | Image processing for captcha solver |
| flask | `pip install flask` | Web dashboard |
| OpenVPN | `brew install openvpn` | VPN tunnel management |
| Chromium | `python -m patchright install chromium` | Browser binary |

---

## Usage

```bash
# ── Full pipeline (collect URLs + download PDFs) ──
.venv_qcca/bin/python scraper.py run --fast

# ── Step by step ──

# Phase 1: Collect case URLs (opens a browser, solve slider if prompted)
.venv_qcca/bin/python scraper.py collect

# Phase 2: Download PDFs (fast mode with VPN rotation + captcha solving)
.venv_qcca/bin/python scraper.py download --fast

# ── Monitoring ──

# Check progress
.venv_qcca/bin/python scraper.py status

# Web dashboard (port 5053) — live stats, controls, activity log
.venv_qcca/bin/python scraper.py dashboard

# ── Maintenance ──

# Retry failed downloads
.venv_qcca/bin/python scraper.py retry

# Collect specific year range only
.venv_qcca/bin/python scraper.py collect --start-year 2020 --end-year 2024

# Download without fast mode (slower, more manual)
.venv_qcca/bin/python scraper.py download
```

---

## How it works (detailed)

### Phase 1: URL Collection

- Opens an undetected Chrome browser via `nodriver`
- Navigates to each monthly listing page (1986/01 through current month)
- Scrolls to trigger lazy loading, clicks "Show More" until all cases are loaded
- Extracts case URLs and stores them in SQLite (`qcca.db`)
- Marks each month as collected to allow resuming

### Phase 2: PDF Download

- Opens a stealth Chromium browser via `patchright`
- Uses in-browser `fetch()` to download PDFs (inherits the browser's DataDome cookie session)
- Validates each PDF starts with `%PDF-` magic bytes
- Rotates VPN IP every 18 downloads to stay under DataDome's ~20-request-per-IP detection threshold
- Fresh browser context on each new IP (clears cookies)
- Auto-solves text CAPTCHAs via Gemini Vision when detected
- Records bare-metal IP at startup and refuses to scrape if VPN drops

### Anti-detection measures

- **DataDome bypass**: CanLII uses DataDome bot protection. The scraper uses browser-based `fetch()` to inherit the session cookie, not direct HTTP requests.
- **IP rotation**: Every 18 PDFs, a new VPN server is selected and the browser gets a fresh context.
- **Real IP protection**: The scraper records your real IP before connecting VPN and refuses to download if VPN drops. Emergency cleanup handlers disconnect VPN on crash/Ctrl+C.
- **Sudo keepalive**: Background thread refreshes `sudo -v` every 60s so OpenVPN never loses permission mid-session.

---

## Output

PDFs are saved to:

```
../cases_pdf/ca/{YEAR}/{MM}/Title, YYYY QCCA XXXX.pdf
```

Example:

```
../cases_pdf/ca/2022/04/Doe c. Smith, 2022 QCCA 617.pdf
```

Database: `qcca.db` (SQLite, WAL mode) — tracks all case URLs, download status, retry counts, and events.

---

## Troubleshooting

### "No VPN configs found"

Make sure `.ovpn` files are in `../configs/` (one directory above the repo root).

### "VPN not active — still on real IP"

- Check that ProtonVPN desktop app is NOT running (the scraper kills it automatically, but verify)
- **ProtonVPN WireGuard system extension**: Even after quitting the ProtonVPN app, its WireGuard system extension (`ch.protonvpn.mac.WireGuard-Extension`) can keep running as root and hold the default route on a `utun` interface. This prevents OpenVPN from redirecting traffic. The scraper now kills this extension automatically, but if you see `unable to redirect IPv4 default gateway` in OpenVPN logs, run: `sudo killall -9 ch.protonvpn.mac.WireGuard-Extension`
- Verify your `.ovpn` configs are valid: `sudo /opt/homebrew/sbin/openvpn --config ../configs/some-server.ovpn --auth-user-pass ../configs/proton-creds.txt`
- Check `proton-creds.txt` has your **OpenVPN/IKEv2 username** (not your Proton account email)

### "sudo: a password is required"

Run `sudo -v` before starting the scraper. Consider extending sudo timeout via `sudo visudo`.

### OpenVPN binary not found

Update `OPENVPN_BIN` in `vpn.py` to match your system:
- macOS Apple Silicon: `/opt/homebrew/sbin/openvpn`
- macOS Intel: `/usr/local/sbin/openvpn`
- Linux: `/usr/sbin/openvpn`

### Captcha not being solved

- Verify `.env` has a valid `GOOGLE_API_KEY`
- Check `solver_debug.log` for Gemini API errors
- If rate-limited (429), the solver auto-waits and retries

### Browser slider on initial load

The first time you load CanLII, DataDome shows an interactive slider challenge. **You must solve this manually** in the browser window that opens. The scraper pauses to let you do this.

---

## For Claude Code automation

If you want Claude Code to set this up and start scraping automatically:

```
1. Clone: git clone https://github.com/hollywood02/qcca.git && cd qcca
2. Read this README completely
3. Create venv and install deps (see Setup section)
4. Ensure ../configs/ has .ovpn files and proton-creds.txt
5. Ensure .env has GOOGLE_API_KEY
6. Run: sudo -v && .venv_qcca/bin/python scraper.py run --fast
7. Solve the DataDome slider in the browser when it appears
8. Monitor with: .venv_qcca/bin/python scraper.py status
```
