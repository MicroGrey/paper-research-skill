# Paper Research Skill

A reusable workflow for systematic paper research. It guides an AI agent through source collection, close reading, evidence verification, citation tracing, implementation review, experiment analysis, and structured reporting.

## What it does

- Reads the paper, supplementary material, project page, and official implementation
- Explains the research problem, motivation, contributions, architecture, objectives, and pipelines
- Extracts experimental settings, benchmarks, ablations, qualitative results, and failure cases
- Traces foundational work, related methods, follow-up papers, and the broader technical trajectory
- Reviews official and unofficial implementations, reproduction reports, issues, and engineering details
- Cross-checks claims across primary sources, scholarly indexes, repositories, and technical discussions
- Produces a source-grounded research report with explicit uncertainty when evidence is incomplete

## When to use it

Use this skill for requests such as:

- Deeply research or closely read a paper
- Produce a detailed paper review or technical report
- Survey a method or research direction
- Trace references, citations, follow-up work, or competing approaches
- Investigate code implementations, reproduction difficulty, datasets, or benchmarks

Do not activate the full workflow for a local question about one formula, figure, paragraph, concept, code snippet, or short summary.

## Research workflow

The skill organizes research around six stages:

1. **Identify primary sources** — paper, supplementary material, official project page, code, datasets, and benchmarks.
2. **Read the method closely** — problem formulation, architecture, module interfaces, objectives, training, and inference.
3. **Audit the evidence** — main results, baselines, ablations, qualitative examples, limitations, and reproducibility.
4. **Trace the research lineage** — foundational work, contemporary alternatives, citations, extensions, and later improvements.
5. **Cross-check secondary sources** — implementations, reproduction reports, issues, blogs, lectures, and community discussions.
6. **Write the report** — distinguish verified facts, reasoned interpretation, cautious inference, and unresolved information.

The complete workflow, evidence hierarchy, search strategy, report template, and quality checklist are defined in [`SKILL.md`](./SKILL.md).

## Installation

Clone the repository into the skills, rules, prompts, or instructions location supported by your agent environment:

```bash
git clone https://github.com/MicroGrey/paper-research-skill.git
```

For environments that support Agent Skills, keep the repository as a skill directory and use `SKILL.md` as the entry point. For prompt-based environments, attach `SKILL.md` or include its body in the agent instructions.

## Usage examples

```text
Deeply research “Attention Is All You Need”. Explain the method and experiments, then trace its foundational work and later influence.
```

```text
Investigate 3D Gaussian Splatting, including the original paper, official code, reproduction challenges, major follow-up methods, and current research trajectory.
```

```text
Prepare a detailed review of this paper. Verify the implementation, data processing, training details, ablations, and limitations against primary sources.
```

## Output

The report template covers:

1. Paper, venue, authors, affiliations, project, code, and data
2. Research problem, motivation, key idea, and contributions
3. Architecture, module inputs and outputs, objectives, training, and inference
4. Main results, ablations, qualitative evidence, and experimental credibility
5. Reproduction details, engineering considerations, assumptions, and limitations
6. Foundational work, related approaches, follow-up methods, and technical trajectory
7. Sources actually used during the research

## Evidence principles

- Prefer the paper and supplementary material over summaries
- Prefer official code and project documentation over third-party descriptions
- Cross-check claims from blogs, social media, issues, and community discussions
- Cite the source for important factual claims
- Mark inferences as inferences and unresolved information as unconfirmed
- Never invent links, results, implementation details, affiliations, or citations

## Repository structure

```text
paper-research-skill/
├── README.md
└── SKILL.md
```

## Customization

Edit `SKILL.md` to adjust the source requirements, report structure, search scope, evidence rules, or quality checklist for a specific field. Keep the YAML frontmatter when the target environment uses it for skill discovery.

## License

No open-source license has been added. All rights are reserved unless a license is provided later.
