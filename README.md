# agent-cad-skill

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![Platforms](https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20Windows-lightgrey.svg)](#requirements)

**Turn any coding agent into a parametric CAD designer.**  
Ask for a part in any language — *"design a wall-mountable case for a Raspberry Pi 5"* — and your agent clarifies requirements, looks up real part dimensions, writes a parametric Python model (`model.py`), exports STEP/STL/DXF, renders previews, and verifies the geometry automatically.

Works with **Claude Code**, **Cursor**, **Zed**, **Codex**, **GitHub Copilot**, **Antigravity**, **Aider**, and other coding agents.

---

## Installation

Pick **Global** (once on your machine) or **Local** (inside the current project folder).  
The Python CAD environment (~500 MB) is set up automatically on first use.

### Global (all projects)

Best for **Claude Code**, **Codex**, and **Antigravity**. Installs into `~/.agent-cad-skill`.

**macOS / Linux**
```bash
curl -fsSL https://raw.githubusercontent.com/acikyol/agent-cad-skill/main/install.sh | bash
```

**Windows (PowerShell)**
```powershell
irm https://raw.githubusercontent.com/acikyol/agent-cad-skill/main/install.ps1 | iex
```

### Local (current project)

Works with **every agent** (including **Cursor**, **Zed**, and **GitHub Copilot**). Open a terminal in your project folder and run:

**macOS / Linux**
```bash
curl -fsSL https://raw.githubusercontent.com/acikyol/agent-cad-skill/main/install.sh | bash -s -- --project --vendor
```

**Windows (PowerShell)**
```powershell
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/acikyol/agent-cad-skill/main/install.ps1))) --project --vendor
```

Copies the skill into `.agents/skills/agent-cad-skill` and adds `.venv/` and `output/` to `.gitignore`, so teammates get it automatically on clone. *(Already installed globally and prefer linking instead of copying? Drop `--vendor`.)*

### Supported agents

| Agent | Global | Local (project) |
|---|---|---|
| **Claude Code** | `~/.claude/skills/agent-cad-skill` | `.claude/skills/agent-cad-skill` |
| **Codex** | `~/.codex/AGENTS.md` | `AGENTS.md` |
| **Antigravity** (`agy` & App) | `~/.gemini/config/skills/agent-cad-skill` | `.agents/skills/agent-cad-skill` |
| **Cursor** | *Use Local, or paste printed rules* | `.cursor/rules/agent-cad-skill.mdc` |
| **Zed** | *Use Local, or paste printed rules* | `.rules` |
| **GitHub Copilot** | *Use Local, or paste printed rules* | `.github/copilot-instructions.md` |
| **Aider, Jules, …** | *Use Local* | `AGENTS.md` |

*On Windows, `~` is `%USERPROFILE%` (`$HOME` in PowerShell); if symlinks are disabled, the installer copies the skill instead.*

<a id="manual-install"></a>
<details>
<summary><strong>Manual install, update, uninstall &amp; extra options</strong></summary>

#### Manual install (without piping to a shell)

```bash
# macOS / Linux
git clone https://github.com/acikyol/agent-cad-skill.git ~/.agent-cad-skill
python3 ~/.agent-cad-skill/install.py --global            # or run inside a project: --project --vendor
```

```powershell
# Windows (PowerShell)
git clone https://github.com/acikyol/agent-cad-skill.git $HOME\.agent-cad-skill
python $HOME\.agent-cad-skill\install.py --global         # or run inside a project: --project --vendor
```

#### Update & uninstall

```bash
# Update global install
git -C ~/.agent-cad-skill pull

# Update local (vendored) install — run inside your project folder
python3 ~/.agent-cad-skill/install.py --project --vendor

# Uninstall from current project
python3 ~/.agent-cad-skill/install.py --project --uninstall

# Uninstall globally (and delete ~/.agent-cad-skill)
python3 ~/.agent-cad-skill/install.py --global --uninstall --purge
```

*(On Windows PowerShell, replace `python3 ~/.agent-cad-skill/` with `python $HOME\.agent-cad-skill\`.)*

#### Installer flags

| Flag / Env | Effect |
|---|---|
| `--agents claude,cursor,…` | Install only for selected agents (default: `all`) |
| `--project [DIR]` | Target current directory by default, or pass a specific `DIR` |
| `--vendor` | Copy skill files into the project instead of linking to global |
| `--with-env` | Create the CAD `.venv` immediately instead of on first use |
| `--check` | Run self-tests (requires the CAD `.venv`) |
| `--uninstall` / `--purge` | Remove agent configs (`--purge` also deletes `~/.agent-cad-skill`) |
| `AGENT_CAD_SKILL_HOME` / `_REPO` | Override install directory or git clone URL |

Re-running the installer is safe: managed blocks are updated in place without touching your own rules.

</details>

---

## Usage

Open your coding agent — **anywhere** with a Global install, or **inside your project** with a Local install — and invoke the skill with `/agent-cad-skill` (or just ask in plain language):

- `/agent-cad-skill Design a wall-mountable case for a Raspberry Pi 5`
- `/agent-cad-skill I measured this bracket with calipers, model it`
- `/agent-cad-skill Make this part printable without supports`
- `/agent-cad-skill This plate will be laser cut, give me a DXF`

The agent automatically follows a 5-step workflow:

1. **Clarify** — asks option-based questions, writes `requirements.md`, and waits for approval.
2. **Research** — takes off-the-shelf part dimensions from official drawings or STEP files, never from memory.
3. **Model** — writes one parametric `model.py` rebuilt cleanly from scratch on every edit.
4. **Build & verify** — exports STEP, print-oriented STL, and DXF; checks solid validity, watertight meshes, bed fit, overhangs/bridges, collisions, clearances, and your requirements.
5. **Report** — renders preview images, writes `output/report.md`, and optionally exports FreeCAD `.FCStd`.

<details>
<summary><strong>Manual CLI build &amp; <code>model.py</code> format</strong></summary>

Run `build.py` directly from your project directory:

```bash
# Local (--vendor) install — macOS / Linux
.agents/skills/agent-cad-skill/.venv/bin/python .agents/skills/agent-cad-skill/scripts/build.py model.py

# Global install — macOS / Linux
~/.agent-cad-skill/.agents/skills/agent-cad-skill/.venv/bin/python ~/.agent-cad-skill/.agents/skills/agent-cad-skill/scripts/build.py model.py
```

```powershell
# Local (--vendor) install — Windows (PowerShell)
.\.agents\skills\agent-cad-skill\.venv\Scripts\python.exe .\.agents\skills\agent-cad-skill\scripts\build.py model.py

# Global install — Windows (PowerShell)
& "$HOME\.agent-cad-skill\.agents\skills\agent-cad-skill\.venv\Scripts\python.exe" "$HOME\.agent-cad-skill\.agents\skills\agent-cad-skill\scripts\build.py" model.py
```

- **Flags:** `--out DIR` (default `output/`), `--no-render`, `--render-timeout SEC` (default `60`)
- **Outputs:** `step/`, `stl/`, `dxf/`, `render/`, `report.md`, `report.json`, `manifest.json`
- **Exit codes:** `0` numeric checks passed · `1` numeric failure or unverified collision · `2` load error

Start a model from [`model_template.py`](.agents/skills/agent-cad-skill/assets/model_template.py):

```python
P = dict(w=40.0, t=4.0, hole_d=4.4, bed=(235, 235))  # all dimensions in mm

def parts(P):       # manufactured parts, process, and print orientation
    return [dict(name="Bracket", shape=bracket(P), process="fdm", print_rot=[("Y", -90)])]

def references(P):  # optional: off-the-shelf STEP/shapes for collision checks
    return []

def checks(P, S):   # requirements as automated assertions
    return [("R2", P["t"] >= 3.0, f"thickness {P['t']} >= 3.0")]

CLEARANCES = []     # [("Lid", "Box", 0.3)] — minimum gaps in mm
```

</details>

---

## Requirements

- `git` and **Python 3.10+** (3.12 recommended)
- ~500 MB disk space for the shared CAD environment
- Optional: [uv](https://docs.astral.sh/uv/) (faster setup, auto-manages Python 3.12), [FreeCAD](https://www.freecad.org/) (`.FCStd` export)

| OS / Distro | Install prerequisites |
|---|---|
| **macOS** (Homebrew) | `brew install git python@3.12` |
| **Windows** (winget) | `winget install Git.Git Python.Python.3.12` |
| **Ubuntu / Debian** (`apt`) | `sudo apt-get install -y git python3 python3-venv libgl1 libegl1` |
| **Fedora / RHEL** (`dnf`) | `sudo dnf install -y git python3 mesa-libGL mesa-libEGL` |
| **Arch / Manjaro / CachyOS** (`pacman`) | `sudo pacman -S --needed git python mesa` |
| **openSUSE** (`zypper`) | `sudo zypper install -y git python3 libGL1 libEGL1` |

*On Linux, the OpenGL/EGL packages (`libgl1`/`libegl1`/`mesa`) enable preview renders on headless or minimal systems; without them, builds still work and preview images are skipped.*

## Verification & security

Reports distinguish **PASS**, **FAIL**, and **NOT_VERIFIED**. Automated checks verify numeric geometry, not visual intent or real-world strength — see [docs/verification.md](docs/verification.md).

> [!WARNING]
> `model.py` runs as normal Python. Only build models you trust — see [SECURITY.md](SECURITY.md).

## Contributing & license

Contributions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), and [CHANGELOG.md](CHANGELOG.md).  
Licensed under [MIT](LICENSE).
