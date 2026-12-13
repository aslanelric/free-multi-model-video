
Generate AI videos at zero cost without asking about pricing or paid credits, run multiple free/open video models or candidates, score outputs automatically, and select the highest-scoring video.
# free-multi-model-video

A Claude skill for generating AI videos at **zero cost** without asking about budgets, paid plans, or API billing, running multiple free/open video models or candidates, scoring outputs automatically, and selecting the highest-scoring video.

## Core Rules
- **Zero Pricing Questions:** Never asks about budgets, prices, paid credits, or commercial plans.
- **Free & Open Models Only:** Targets free/open-source models or endpoints (such as LTX-Video, Wan, and HunyuanVideo) and local rendering fallbacks when needed.
- **Multi-Candidate Generation:** Generates across multiple free spaces/candidates instead of relying on a single attempt, skipping busy or failed endpoints automatically.
- **Automatic Best-Selection:** Evaluates technical and visual quality—such as resolution, frame rate, motion continuity, and absence of black or frozen frames—and selects the winning clip.

## How to Use with Claude
1. Copy or clone `SKILL.md` from this repository (`aslanelric/free-multi-model-video`).
2. Add `SKILL.md` to your Claude skill/instructions setup.
3. Ask Claude to generate a video prompt, and it will follow the zero-cost multi-candidate and scoring workflow automatically.

## License
Released under the **MIT License**. See [LICENSE](LICENSE) for details.

