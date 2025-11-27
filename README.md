# Prompt Flywheel

A TypeScript/Deno framework for AI-powered narrative content generation and iterative improvement. Uses Claude AI to generate, evaluate, and automatically enhance domain-specific storytelling content through a "flywheel" pattern.

## Features

- **Multi-domain storytelling**: Supports 16 narrative frameworks including Hero's Journey, Three-Act Structure, Save the Cat, and more
- **Automated evaluation**: Scores generated content against domain-specific criteria
- **Iterative improvement**: Automatically enhances content to meet quality targets
- **Production analysis**: Extracts production metrics (character counts, technical requirements, budget impacts)
- **GraphQL export**: Parses stories into structured JSON format

## Requirements

- [Deno](https://deno.land/) runtime
- `ANTHROPIC_API_KEY` environment variable set with your Claude API key

## Quick Start

### 1. Configure your story concept

Edit `create.json` with your domain and concept:

```json
{
  "domain": "hero",
  "concept": "Your story premise here...",
  "additionalSections": ["advanced", "creative"]
}
```

### 2. Generate content

```bash
deno task create
```

This creates output in `output/{id}-{domain}/created.md`.

### 3. Evaluate and improve (optional)

```bash
# Evaluate generated content
deno run --allow-read --allow-write --allow-env src/evaluate.ts <domain> <output-dir> [advanced]

# Iteratively improve content
deno run --allow-read --allow-write --allow-env src/improve.ts <domain> <output-dir> <isAdvanced> [targetScore] [maxIterations] [mode]
```

## Available Domains

| Domain | Description |
|--------|-------------|
| `three-act` | Traditional three-act structure |
| `hero` | Hero's Journey (monomyth) |
| `save-the-cat` | Save the Cat beat sheet |
| `story-spine` | Pixar's story spine technique |
| `harmon-circle` | Dan Harmon's story circle |
| `sequence-approach` | Eight-sequence structure |
| `aristotle-drama` | Aristotle's dramatic structure |
| `sitcom-framework` | Sitcom episode structure |
| `nutshell-technique` | Nutshell technique |
| `raaw-framework` | RAAW framework |
| `procedural-framework` | Procedural story structure |
| `core-story` | Core story concepts |
| `learndev` | Learning/development narratives |
| `yoga` | Yoga-themed narratives |
| `story-analyzer` | Story analysis prompts |
| `analysis` | General analysis |

## Commands

### Content Generation

```bash
# Using deno task
deno task create

# Direct execution
deno run --allow-read --allow-write --allow-env src/create.ts
```

### Evaluation

```bash
deno run --allow-read --allow-write --allow-env src/evaluate.ts <domain> <output-dir> [advanced]

# Example
deno run --allow-read --allow-write --allow-env src/eval.ts three-act d846043c-three-act advanced
```

### Improvement Loop

```bash
deno run --allow-read --allow-write --allow-env src/improve.ts <domain> <output-dir> <isAdvanced> [targetScore] [maxIterations] [mode]

# Example: improve to 95% score with max 5 iterations
deno run --allow-read --allow-write --allow-env src/improve.ts three-act d846043c-three-act true 95 5 all
```

Arguments:
- `domain`: Narrative domain to use
- `output-dir`: Output directory ID (e.g., `d846043c-three-act`)
- `isAdvanced`: `true` or `false` - include advanced prompt sections
- `targetScore`: Target evaluation score percentage (default: 90)
- `maxIterations`: Maximum improvement iterations (default: 3)
- `mode`: Improvement mode

### Story Parser (GraphQL Export)

```bash
deno run --allow-read --allow-write src/story_to_graphql.ts -d <output-dir>

# Example
deno run --allow-read --allow-write src/story_to_graphql.ts -d ed4a0e5d-hero-analyst
```

### Production Analysis

Extract production metrics from generated content:

```bash
deno run --allow-read --allow-write --allow-env src/production_analysis.ts <output-dir>

# Example
deno run --allow-read --allow-write --allow-env src/production_analysis.ts 8d05bf5a-harmon-circle
```

## Project Structure

```
prompt-flywheel/
├── src/
│   ├── create.ts           # Content generation
│   ├── evaluate.ts         # Content evaluation
│   ├── improve.ts          # Iterative improvement
│   ├── story_to_graphql.ts # Story parsing to JSON
│   ├── production_analysis.ts # Production metrics
│   ├── services/           # Claude API & domain services
│   ├── evaluator/          # Evaluation logic
│   └── utils/              # File & parser utilities
├── prompts/                # Domain prompt templates
│   └── {domain}/
│       ├── base.txt        # Core instructions
│       ├── requirements.txt # Evaluation criteria
│       ├── structure.txt   # Structural requirements
│       ├── creative.txt    # Creative directives
│       └── advanced.txt    # Advanced guidelines (optional)
├── output/                 # Generated content (gitignored)
├── create.json             # Input configuration
└── deno.json               # Deno tasks & config
```

## How It Works

1. **Prompt Assembly**: Domain-specific prompt templates are combined based on configuration
2. **Content Generation**: Claude API generates content based on the assembled prompt
3. **Evaluation**: Content is scored against criteria extracted from prompt sections
4. **Enhancement Loop**: Based on evaluation scores, content is iteratively improved using targeted or comprehensive strategies
5. **Output**: Final content, evaluation reports, and optional exports are saved

## Adding New Domains

Create a new directory under `prompts/` with the following files:

- `base.txt` (required): Core instructions and system prompt
- `requirements.txt`: Evaluation criteria as numbered lists
- `structure.txt`: Structural requirements
- `creative.txt`: Creative directives and imperatives
- `advanced.txt` (optional): Advanced guidelines

The domain will be automatically discovered and available for use.
