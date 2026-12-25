# Adaption Labs Plugin for Antigravity

Unofficial [Google Antigravity](https://antigravity.google) port of the official [adaptionlabs/adaption-claude-plugin](https://github.com/adaptionlabs/adaption-claude-plugin) by [Adaption Labs](https://adaptionlabs.ai).

This repository does not implement or host an MCP server — it repackages Adaption Labs' upstream skills and points Antigravity to their official remote MCP endpoint (`https://api.prod.adaptionlabs.ai/api/v1/mcp`).

## What's Ported

- **MCP Configuration (`mcp_config.json`)** — connects Antigravity to Adaption Labs' official remote MCP endpoint (`https://api.prod.adaptionlabs.ai/api/v1/mcp`) with a native `ADAPTION_API_KEY` prompt.
- **3 Upstream Agent Skills** (copied from `adaption-claude-plugin`):
  | Skill | Description |
  |-------|-------------|
  | `adaption-dataset` | Import, adapt, augment, translate, localize, and combine datasets |
  | `adaption-invent` | Generate synthetic post-training datasets from natural language descriptions |
  | `adaption-training` | Browse base models, get hyperparameter recommendations, and launch/monitor AutoScientist fine-tuning runs |

## Installation

### Quick Install (Recommended)

Install directly with the [Antigravity CLI](https://antigravity.google/docs/plugins/):

```bash
agy plugin install https://github.com/egraich/adaption-antigravity-plugin
```

### Manual Install

**macOS / Linux:**
```bash
git clone https://github.com/egraich/adaption-antigravity-plugin.git ~/.gemini/config/plugins/adaption-labs
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/egraich/adaption-antigravity-plugin.git "$env:USERPROFILE\.gemini\config\plugins\adaption-labs"
```

### Authentication (API Key)

1. Generate an API key at [adaptionlabs.ai/app/settings?tab=api_keys](https://adaptionlabs.ai/app/settings?tab=api_keys) (starts with `pt_live_`).
2. When you enable the plugin in Antigravity (via **Customizations → Plugins** or `/plugin`), Antigravity automatically prompts you for `ADAPTION_API_KEY` in a native setup dialog — no manual JSON editing required.

> **Security note:** Your API key is stored locally by Antigravity and is never written back into the plugin's repository files.

### Verify the Plugin

Validate the plugin structure using the Antigravity CLI:

```bash
agy plugin validate ~/.gemini/config/plugins/adaption-labs --strict
agy plugin list
```

Then ask Antigravity in chat:
- `"List my Adaption datasets"`
- `"List available base models for AutoScientist training"`

## Optional: Python SDK

If you also want to call Adaption APIs from Python scripts:

```bash
pip install adaption
```

Set your API key in the environment (`ADAPTION_API_KEY`) and test:

```python
from adaption import Adaption

client = Adaption()  # reads ADAPTION_API_KEY from environment
print(list(client.datasets.list()))
```

See [adaptionlabs/adaption-python](https://github.com/adaptionlabs/adaption-python) for full SDK documentation.

## MCP Tools Reference

### Dataset Tools (11)
| Tool | Description |
|------|-------------|
| `list_datasets` | List datasets visible to your organization |
| `get_dataset` | Get details of one dataset |
| `get_dataset_status` | Poll processing status and progress |
| `get_dataset_evaluation` | Get quality evaluation results |
| `get_dataset_export_links` | Get export download URLs |
| `import_dataset` | Import from HuggingFace, Kaggle, or Google Sheets |
| `run_dataset_adaptation` | Estimate or launch adaptation |
| `augment_dataset` | Add synthetic domain/general rows |
| `translate_dataset` | Translate rows to target languages |
| `localize_dataset` | Localize for country/language pairs |
| `combine_datasets` | Combine compatible datasets |

### Training Tools (5)
| Tool | Description |
|------|-------------|
| `list_training_models` | List available base models |
| `list_autoscientist_runs` | List training runs |
| `get_autoscientist_run` | Get run details and progress |
| `recommend_autoscientist_hyperparameters` | Get recommended config |
| `create_autoscientist_run` | Launch training (spends credits) |

### Invent Tools (2)
| Tool | Description |
|------|-------------|
| `list_invent_domains` | List valid domain/subdomain codes |
| `generate_dataset` | Estimate or launch dataset generation |

## Directory Structure

```text
adaption-antigravity-plugin/
├── plugin.json
├── mcp_config.json
├── README.md
├── LICENSE
├── .gitignore
├── assets/
│   └── logo.svg
└── skills/
    ├── adaption-dataset/
    │   └── SKILL.md
    ├── adaption-invent/
    │   └── SKILL.md
    └── adaption-training/
        └── SKILL.md
```

## Credits

- Original skills, logo, and MCP integration by [Adaption Labs](https://adaptionlabs.ai) ([adaption-claude-plugin](https://github.com/adaptionlabs/adaption-claude-plugin))

## License

[MIT](LICENSE)

---

Ported by [egraich](https://egraich.dev) <3
