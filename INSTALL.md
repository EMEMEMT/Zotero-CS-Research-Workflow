# Installation

See [README.md](README.md#installation) for the full install, configuration, migration, troubleshooting, and quick-start instructions.

Shortest Windows setup:

```powershell
git clone https://github.com/cheneternity/Zotero-Analytical-Workflow-Skills.git
cd Zotero-Analytical-Workflow-Skills
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python tools/init_vault.py --vault-root "E:\ResearchVault"
```

Edit the generated `config.toml`, then run `python tools/check_environment.py`. The bundled helpers use only Python 3.11+ standard-library modules.

The initializer copies the CV Analytical Note template and all ten Knowledge templates (including model architecture, dataset/benchmark, technical evolution, and research problem) only when missing. Existing Vault content is not migrated; the CV fields are optional for old pages.
