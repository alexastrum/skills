# Ubuntu / Debian Installation

## 1. Antigravity

```bash
sudo apt update
sudo apt install anti-gravity
```

Launch from applications menu or run `antigravity` / `agy` in terminal. Sign in with Google account on first launch.

### Upgrade
```bash
sudo apt update && sudo apt upgrade anti-gravity
```

## 2. uv

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

If `curl` is not available:
```bash
wget -qO- https://astral.sh/uv/install.sh | sh
```

### Verify
```bash
uv --version
```

### Upgrade
```bash
uv self update
```

## 3. Google ADK

Requires Python 3.9+ (3.12 recommended).

```bash
# Install Python via uv if needed
uv python install 3.12

# Create and activate venv
uv venv .venv
source .venv/bin/activate

# Install ADK
uv pip install google-adk

# (Optional) Verify
pip show google-adk
```

### With DevTools (JS/TypeScript)

Install Node.js via nvm if needed:
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
source ~/.bashrc
nvm install --lts
nvm use --lts
```

```bash
npm install @google/adk @google/adk-devtools
```
