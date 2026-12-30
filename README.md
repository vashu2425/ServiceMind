# SupportLM

## Layout

| Path | Contents |
| --- | --- |
| `configs/` | Configuration files |
| `data/` | `raw/`, `processed/` (both git-ignored), `evaluation/` |
| `notebooks/` | Fundamentals, dataset analysis, baseline, fine-tuning, evaluation |
| `src/` | Data, models, training, evaluation, registry, inference, monitoring |
| `api/` | Serving API |
| `frontend/` | User interface |
| `tests/` | Tests |
| `deployment/` | Deployment files |
| `docs/` | Documentation |

## Setup

```bash
python -m venv .venv
source .venv/Scripts/activate  # Windows Git Bash; Linux/macOS: .venv/bin/activate
pip install -r requirements.txt
```
