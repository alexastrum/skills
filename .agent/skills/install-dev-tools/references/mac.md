# macOS Installation

## Prerequisites

- [Homebrew](https://brew.sh) installed. If not:
  ```bash
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
  ```

## 1. Antigravity

```bash
brew install antigravity
```

Launch from Applications or run `antigravity` / `agy` in terminal. Sign in with Google account on first launch.

**Alternative**: Download `.dmg` from [antigravity.google/download](https://antigravity.google/download) (Apple Silicon or Intel).

### Upgrade
```bash
brew upgrade antigravity
```

## 2. uv

```bash
brew install uv
```

**Alternative** (standalone installer):
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Verify
```bash
uv --version
```

### Upgrade
```bash
brew upgrade uv
# or: uv self update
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
brew install nvm
nvm install --lts
nvm use --lts
```

```bash
npm install @google/adk @google/adk-devtools
```
