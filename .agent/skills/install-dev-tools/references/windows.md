# Windows Installation

## 1. Antigravity

1. Download installer from [antigravity.google/download](https://antigravity.google/download) — choose **x64** or **ARM64**.
2. Run the `.exe`. If Windows Defender SmartScreen blocks it, click **More info → Run anyway**.
3. Default install path: `C:\Program Files\Google\Antigravity`.
4. Launch from Start Menu, sign in with Google account.

## 2. uv

### Option A: PowerShell installer (recommended)
```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### Option B: WinGet
```powershell
winget install --id=astral-sh.uv -e
```

### Option C: Scoop
```powershell
scoop install main/uv
```

### Verify
```powershell
uv --version
```

### Upgrade
```powershell
uv self update
```

## 3. Google ADK

Requires Python 3.9+ (3.12 recommended).

```powershell
# Install Python via uv if needed
uv python install 3.12

# Create and activate venv
uv venv .venv

# CMD:
.venv\Scripts\activate.bat
# PowerShell:
.venv\Scripts\Activate.ps1

# Install ADK
uv pip install google-adk

# (Optional) Verify
pip show google-adk
```

### With DevTools (JS/TypeScript)

Install Node.js via [nvm-windows](https://github.com/coreybutler/nvm-windows) if needed:
```powershell
# Download & run nvm-setup.exe from https://github.com/coreybutler/nvm-windows/releases
nvm install lts
nvm use lts
```

```powershell
npm install @google/adk @google/adk-devtools
```
