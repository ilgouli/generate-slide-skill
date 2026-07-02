# generate-slide-skill

A Claude Code skill for generating YAML-based presentations with [slide-ai](http://slide.liamzheng.cn).

Describe your topic in natural language → Claude generates structured YAML slides → upload to slide-ai → share the link.

## Install

```bash
npx skills add https://github.com/ilgouli/generate-slide-skill
```

## Usage

```
/generate-slide <topic description>
```

Examples:
```
/generate-slide Product roadmap for Q3, 6 slides
/generate-slide 技术架构介绍，包含背景、架构、算法三部分
```

## How it works

1. Claude reads `references/config.md` to understand the YAML schema
2. Picks the right components (`arch`, `cycle`, `linear`, `kpi`, etc.) for your content
3. Generates one `.yml` file per slide + `_meta.yml`
4. Saves to `decks/<deck-id>/`
5. Uploads via `client.py` and returns a share link

## Upload client

```bash
python client.py <deck-id>
```

Environment variables:
- `SLIDE_AI_URL` — backend API (default `http://localhost:8100`)
- `SLIDE_AI_PUBLIC_URL` — public share domain (default `http://slide.liamzheng.cn`)

## Available components

| Component | Best for |
|---|---|
| `linear` | Steps, flows |
| `cycle` | Loops, iterations |
| `arch` | System architecture |
| `matrix` | 2×2 comparisons |
| `funnel` | Conversion funnels |
| `pyramid` | Hierarchies |
| `kpi` | Key metrics |
| `bullets` | Text lists |

See `references/config.md` for full schema and `examples/` for sample YAML.

## License

MIT
