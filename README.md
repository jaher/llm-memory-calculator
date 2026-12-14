# LLM Memory Calculator

Estimate LLM weight + KV-cache memory by model, context length, batch size,
and independent weight/KV precision — with architecture diagrams, two-model
comparison, GPU-budget fit checks (incl. DGX Spark), and a
"find models for my GPU" ranking.

Live: https://jaher.github.io/llm-memory-calculator/

## Data

Only open-weight models released within the last 6 months, synced daily
from [jaher/llm-architecture-gallery](https://github.com/jaher/llm-architecture-gallery)
(a fork of Sebastian Raschka's
[LLM Architecture Gallery](https://sebastianraschka.com/llm-architecture-gallery/);
upstream data wins once the original repo adds a model, supplements come
from the live gallery fact sheets). Architecture diagrams are generated
in the gallery's graphics style from each model's real internals
(Hugging Face `config.json` where available).

Also available as a Muse Space ("LLM Memory Calculator"), kept in sync
with this repo daily.

## Layout

- `index.html` — the whole calculator (data embedded)
- `assets/arch/*.svg` — generated architecture diagrams
- `models.json` — the current 6-month model dataset
