# visualization-innovation

<!-- techdou-show:begin -->

[简体中文](README.md)

![Visualization Innovation project illustration](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

Redesign a research chart or propose a new view, interaction, or linked-view mechanism. Explain how readers will interpret each design, what analytical benefit it adds, and how to test that benefit.

Compare each candidate with the source figure or a conventional baseline and record what it keeps, changes, gains, and costs. Distinguish stored queries, simulations, and actual recomputation. Keep novelty claims bounded and check literature leads against primary sources before citing them.

## When it triggers

- Redesign a reference chart (decompose → inherited/changed/gained/cost ledger)
- Invent a new view or chart family (visual grammar + decoding rules + baseline comparison)
- Generate mechanism-distinct alternatives (Familiar+ / Recombined / Speculative divergence)
- Design interaction and linked views (testable cross-view link contracts)
- Organize panel layouts (complementary evidence roles and dependency maps)
- Assess publication novelty (prior-art search ledger + bounded claim)

Load [SKILL.md](SKILL.md) and give the agent a concrete research visualization task.

## Layout

```
SKILL.md                  # Entry: routing table + workflow + guardrails
references/               # Task-scoped methodology docs (anti-patterns, rubrics, prior-art search)
assets/                   # Candidate card / design brief / coordination-contract templates
scripts/                  # See below
agents/openai.yaml        # Agent-platform metadata
```

## Scripts

The scripts use Python 3. The structural validator, `validate_skill.py`, also requires PyYAML.

```bash
python scripts/scaffold_innovation_brief.py --help   # Copy the design-brief template
python scripts/score_candidates.py --help            # Diagnostic candidate triage (gates, no auto-ranking)
python scripts/validate_skill.py <skill_dir>         # Structural skill validation
python scripts/package_skill.py --help               # Export packaging
```

## Install

```bash
git clone https://github.com/techdou-cli/visualization-innovation.git ~/.agents/skills/visualization-innovation
```

Or unzip a release into `~/.agents/skills/`. Restart your agent session to activate.

## Companion skill

Pairs with [research-visual-analytics](https://github.com/techdou-cli/research-visual-analytics): this skill owns innovative design, the companion owns correctness and evidence review. Both share the coordination-contract template and also work standalone.

## Documentation and templates

- [Workflow and design constraints](SKILL.md)
- [Prior art and novelty](references/prior-art-and-novelty.md)
- [Candidate evaluation](references/candidate-evaluation-rubric.md)
- [Design brief template](assets/innovation-brief-template.md)
- [Candidate card template](assets/candidate-card-template.md)
- [Visual story template](assets/story-board-template.md)
- [Coordination contract template](assets/coordination-contract-template.json)

## License

[MIT](LICENSE.txt).
