# MeshCore Usenet (v0.1)

MeshCore Usenet is a minimal "Usenet-like" overlay for MeshCore networks.

This v0.1 package provides:
- A shared charter/spec for groups + threading
- A CLI app that generates paste-ready MeshCore posts (single or multipart)
- A parser that can reconstruct posts from pasted message chunks
- Digest generation (for future federation/peering conventions)

This version does **not** connect to radios. It prints text you copy/paste into MeshCore.

## Install (Linux Mint / Debian-based)
```bash
sudo apt update
sudo apt install -y python3 python3-venv python3-pip git
#!/usr/bin/env bash
# bootstrap_meshcore_usenet_repo.sh
#
# Creates a complete "meshcore-usenet" Python package repo layout (v0.1)
# including charter, groups, CLI app, tests, and GitHub Actions CI workflow.
#
# Linux Mint friendly.
#
# Usage:
#   ./bootstrap_meshcore_usenet_repo.sh
#   ./bootstrap_meshcore_usenet_repo.sh --path ~/dev/meshcore-usenet
#   ./bootstrap_meshcore_usenet_repo.sh --path ~/dev/meshcore-usenet --no-git
#   ./bootstrap_meshcore_usenet_repo.sh --path ~/dev/meshcore-usenet --install

set -euo pipefail
IFS=$'\n\t'
umask 022

REPO_PATH="${HOME}/dev/meshcore-usenet"
DO_GIT_INIT="yes"
DO_INSTALL="no"

print_usage() {
  cat <<'USAGE'
Usage:
  bootstrap_meshcore_usenet_repo.sh [--path <repo_path>] [--no-git] [--install]

Options:
  --path <repo_path>   Where to create the repo (default: ~/dev/meshcore-usenet)
  --no-git             Do not run git init
  --install            Install package editable for current user (pip --user -e .)
  -h, --help           Show this help
USAGE
}

require_cmd() {
  local cmd="$1"
  if ! command -v "$cmd" >/dev/null 2>&1; then
    echo "ERROR: Required command not found: $cmd" >&2
    exit 2
  fi
}

# Write a file safely (creates parent dir). Content is read from stdin.
write_file() {
  local path="$1"
  mkdir -p "$(dirname "$path")"
  cat > "$path"
}

while [[ $# -gt 0 ]]; do
  case "$1" in
    --path)
      shift
      REPO_PATH="${1:-}"
      if [[ -z "$REPO_PATH" ]]; then
        echo "ERROR: --path requires a value" >&2
        exit 2
      fi
      shift
      ;;
    --no-git)
      DO_GIT_INIT="no"
      shift
      ;;
    --install)
      DO_INSTALL="yes"
      shift
      ;;
    -h|--help)
      print_usage
      exit 0
      ;;
    *)
      echo "ERROR: Unknown argument: $1" >&2
      print_usage >&2
      exit 2
      ;;
  esac
done

require_cmd mkdir
require_cmd cat
require_cmd python3

if [[ "$DO_GIT_INIT" == "yes" ]]; then
  require_cmd git
fi

echo "Creating repo at: $REPO_PATH"
mkdir -p "$REPO_PATH"

# Create directories
mkdir -p "$REPO_PATH/src/meshcore_usenet"
mkdir -p "$REPO_PATH/tests"
mkdir -p "$REPO_PATH/GROUPS"
mkdir -p "$REPO_PATH/CHARTER"
mkdir -p "$REPO_PATH/.github/workflows"

# -----------------------
# Top-level files
# -----------------------

write_file "$REPO_PATH/README.md" <<'EOF'
# MeshCore Usenet (v0.1)

MeshCore Usenet is a minimal "Usenet-like" overlay for MeshCore networks.

This v0.1 package provides:
- A shared charter/spec for groups + threading
- A CLI app that generates paste-ready MeshCore posts (single or multipart)
- A parser that can reconstruct posts from pasted message chunks
- Digest generation (for future federation/peering conventions)

This version does **not** connect to radios. It prints text you copy/paste into MeshCore.

## Install (Linux Mint / Debian-based)
```bash
sudo apt update
sudo apt install -y python3 python3-venv python3-pip git#!/usr/bin/env bash
# bootstrap_meshcore_usenet_repo.sh
#
# Heredoc-free bootstrap to create the meshcore-usenet repo scaffold.
# Writes all files via embedded Python so you never hit "EOF not found" errors.

set -euo pipefail
IFS=$'\n\t'
umask 022

REPO_PATH="${HOME}/dev/meshcore-usenet"
DO_GIT_INIT="yes"
DO_INSTALL="no"

print_usage() {
  echo "Usage: $0 [--path <repo_path>] [--no-git] [--install]"
}

require_cmd() {
  local cmd="$1"
  if ! command -v "$cmd" >/dev/null 2>&1; then
    echo "ERROR: Required command not found: $cmd" >&2
    exit 2
  fi
}

while [[ $# -gt 0 ]]; do
  case "$1" in
    --path)
      shift
      REPO_PATH="${1:-}"
      [[ -n "$REPO_PATH" ]] || { echo "ERROR: --path requires a value" >&2; exit 2; }
      shift
      ;;
    --no-git)
      DO_GIT_INIT="no"
      shift
      ;;
    --install)
      DO_INSTALL="yes"
      shift
      ;;
    -h|--help)
      print_usage
      exit 0
      ;;
    *)
      echo "ERROR: Unknown argument: $1" >&2
      print_usage >&2
      exit 2
      ;;
  esac
done

require_cmd python3
if [[ "$DO_GIT_INIT" == "yes" ]]; then
  require_cmd git
fi

echo "Creating repo at: $REPO_PATH"
mkdir -p "$REPO_PATH"

python3 - "$REPO_PATH" <<'PY'
from __future__ import annotations

import os
import sys
from pathlib import Path

repo = Path(sys.argv[1]).expanduser().resolve()

def w(rel: str, content: str) -> None:
    p = repo / rel
    p.parent.mkdir(parents=True, exist_ok=True)
    p.write_text(content, encoding="utf-8", errors="strict")

# Directories
for d in [
    "src/meshcore_usenet",
    "tests",
    "GROUPS",
    "CHARTER",
    ".github/workflows",
]:
    (repo / d).mkdir(parents=True, exist_ok=True)

w("README.md", """# MeshCore Usenet (v0.1)

MeshCore Usenet is a minimal "Usenet-like" overlay for MeshCore networks.

This v0.1 package provides:
- A shared charter/spec for groups + threading
- A CLI app that generates paste-ready MeshCore posts (single or multipart)
- A parser that can reconstruct posts from pasted message chunks
- Digest generation (for future federation/peering conventions)

This version does **not** connect to radios. It prints text you copy/paste into MeshCore.

## Install (Linux Mint / Debian-based)
```bash
sudo apt update
sudo apt install -y python3 python3-venv python3-pip git

#!/usr/bin/env bash
# bootstrap_meshcore_usenet_skeleton.sh
#
# Creates ONLY the folder structure + placeholder files for meshcore-usenet,
# then initializes a git repo and makes an initial commit.
#
# No heredocs. No content generation. Safe to paste into nano.
#
# Usage:
#   ./bootstrap_meshcore_usenet_skeleton.sh
#   ./bootstrap_meshcore_usenet_skeleton.sh --path ~/dev/meshcore-usenet
#   ./bootstrap_meshcore_usenet_skeleton.sh --path ~/dev/meshcore-usenet --no-git

set -euo pipefail
IFS=$'\n\t'
umask 022

REPO_PATH="${HOME}/dev/meshcore-usenet"
DO_GIT_INIT="yes"

print_usage() {
  echo "Usage: $0 [--path <repo_path>] [--no-git]"
}

require_cmd() {
  local cmd="$1"
  if ! command -v "$cmd" >/dev/null 2>&1; then
    echo "ERROR: Required command not found: $cmd" >&2
    exit 2
  fi
}

while [[ $# -gt 0 ]]; do
  case "$1" in
    --path)
      shift
      REPO_PATH="${1:-}"
      [[ -n "$REPO_PATH" ]] || { echo "ERROR: --path requires a value" >&2; exit 2; }
      shift
      ;;
    --no-git)
      DO_GIT_INIT="no"
      shift
      ;;
    -h|--help)
      print_usage
      exit 0
      ;;
    *)
      echo "ERROR: Unknown argument: $1" >&2
      print_usage >&2
      exit 2
      ;;
  esac
done

require_cmd mkdir
require_cmd touch

if [[ "$DO_GIT_INIT" == "yes" ]]; then
  require_cmd git
fi

echo "Creating repo skeleton at: $REPO_PATH"
mkdir -p "$REPO_PATH"

# Core directories
mkdir -p "$REPO_PATH/src/meshcore_usenet"
mkdir -p "$REPO_PATH/tests"
mkdir -p "$REPO_PATH/GROUPS"
mkdir -p "$REPO_PATH/CHARTER"
mkdir -p "$REPO_PATH/docs"
mkdir -p "$REPO_PATH/tools"
mkdir -p "$REPO_PATH/.github/workflows"

# Placeholder files (empty, so you can fill them gradually)
touch "$REPO_PATH/README.md"
touch "$REPO_PATH/LICENSE"
touch "$REPO_PATH/.gitignore"
touch "$REPO_PATH/pyproject.toml"

touch "$REPO_PATH/CHARTER/MESHCORE-USENET-CHARTER.md"
touch "$REPO_PATH/GROUPS/groups.yml"

touch "$REPO_PATH/src/meshcore_usenet/__init__.py"
touch "$REPO_PATH/src/meshcore_usenet/cli.py"
touch "$REPO_PATH/src/meshcore_usenet/charter.py"
touch "$REPO_PATH/src/meshcore_usenet/ids.py"
touch "$REPO_PATH/src/meshcore_usenet/groups.py"
touch "$REPO_PATH/src/meshcore_usenet/post.py"
touch "$REPO_PATH/src/meshcore_usenet/render.py"
touch "$REPO_PATH/src/meshcore_usenet/parse.py"
touch "$REPO_PATH/src/meshcore_usenet/digest.py"

touch "$REPO_PATH/tests/test_smoke.py"

touch "$REPO_PATH/.github/workflows/ci.yml"

# Optional: basic README stub so you don't forget what this is
if [[ ! -s "$REPO_PATH/README.md" ]]; then
  printf "%s\n" "# meshcore-usenet" "" "Repo scaffold created by bootstrap script." > "$REPO_PATH/README.md"
fi

# Git init + first commit
if [[ "$DO_GIT_INIT" == "yes" ]]; then
  echo "Initializing git repo..."
  git -C "$REPO_PATH" init >/dev/null

  # Optional: make default branch main (works even if already set)
  git -C "$REPO_PATH" branch -M main >/dev/null 2>&1 || true

  git -C "$REPO_PATH" add .
  git -C "$REPO_PATH" commit -m "Initial repo scaffold" >/dev/null 2>&1 || true

  echo "Git repo ready."
  echo "Next (GitHub):"
  echo "  cd \"$REPO_PATH\""
  echo "  git remote add origin <your_repo_url>"
  echo "  git push -u origin main"
fi

echo "Done."
