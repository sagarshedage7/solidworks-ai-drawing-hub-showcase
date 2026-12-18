# SolidWorks AI Drawing Hub: From 3D Part to Checked 2D Drawing in One Click

<!-- add image: ![SolidWorks AI Drawing Hub hero infographic](images/hero-infographic.png) -->
<!-- IMAGE: hero-infographic.png — CHALLENGE / SOLUTION / IMPACT poster for SolidWorks AI Drawing Hub (prompt in infographic-prompts.md). -->

*Every part needs a drawing, and most drawings are built the same way: place the views, add the overall sizes, call out the holes, fill the title block, then check it all. SolidWorks AI Drawing Hub is my personal project to automate that routine. A local AI plans the drawing, and a set of drafting rules checks and corrects every decision before anything reaches the sheet.*

---

## The problem

Creating a 2D production drawing from a finished 3D part is one of the most repetitive jobs in mechanical design. The geometry already exists, yet a designer still has to:

- choose the base view, projections, sections and an isometric view, then pick a sheet size and scale,
- decide which dimensions matter and avoid duplicates and unclosed chains,
- write hole callouts and centre marks,
- copy part properties into the notes and title block,
- check the result for missing or conflicting information.

That is slow and easy to get wrong, and the quality depends on who did the drawing. General-purpose AI won't fix it alone. A language model can propose a sensible view set, but it can also pick an invalid scale or duplicate a dimension, and nobody wants unchecked guesses on a drawing that goes to the shop.

## What the tool does

SolidWorks AI Drawing Hub is a SolidWorks add-in with a task pane. It reads the active part and creates a **new** drawing next to it, with a PDF beside that. The drawing includes:

- base, projected, section, isometric and (for sheet metal) flat-pattern views, laid out on the sheet with an automatically chosen standard scale
- dimensions chosen from the model and the geometry, plus overall sizes
- hole callouts and centre marks
- notes and a filled title block taken from the part's custom properties
- a general tolerance note (ISO 2768-m by default)
- a **QA report** and **job notes** that record every decision, AI call, timing and check result

The source part is **never modified**, and the output uses a suffix so an existing drawing is never overwritten. Any value the AI adds that didn't come from the model is tagged **"AI-proposed – verify"** on the drawing and in the job notes.

<!-- add image: ![Task pane inside SolidWorks](images/screenshot-task-pane.png) -->
<!-- IMAGE: Screenshot needed. The add-in task pane docked in SolidWorks: AI status (online / rules only), model choice, Check part and Create drawing buttons, progress and QA summary. Use a synthetic sample part. -->

## Key features

- **AI + rules hybrid.** A local model (via Ollama) proposes views, picks dimensions and fills empty notes. Deterministic drafting rules fix the base view, projection, scale, sections for hidden bores and sheet layout, and they add missing overall sizes and hole callouts, remove duplicates and close chains.
- **Rules-only mode.** Without AI, or if the AI is offline, the rules plan the whole drawing in a fraction of a second.
- **Readiness check.** Before drafting, the tool checks the part for problems such as a missing material, description or units.
- **QA with self-correction.** Fifteen automated quality checks run on the finished plan, covering duplicates, chain closure, precision, symbols, title-block overflow, dangling dimensions and untagged AI values. Rule fixes are applied first, then AI fixes, for up to three rounds.
- **Preview before build.** You can inspect the plan, then build or discard it.
- **Privacy by design.** Only a compact part summary (sizes, holes, features, properties) goes to the local AI. No geometry file leaves the PC.
- **Machined and sheet-metal parts**, including turned parts with diameter symbols and sections through the axis.
- **Companion tools:** a desktop studio that runs the same pane on a drawing simulator without SolidWorks, a read-only PC check, and a benchmark tool that compares AI with rules-only.

## How it works

The architecture separates the drawing logic from SolidWorks. A CAD-neutral core holds the part summary, plans and settings. A drafting-rules layer holds the pipeline, layout and QA engine. The AI layer and a thin SolidWorks adapter sit on top. The adapter is the only component that talks to SolidWorks, and architecture tests fail the build if any other layer tries to. That makes the whole pipeline testable without CAD and ready to reuse with other CAD systems later.

The pipeline:

1. **Read** the active part into a CAD-neutral summary: bounding box, features, holes and patterns, cylinders, fillets, chamfers, sheet-metal data, properties and model dimensions.
2. **Readiness** checks.
3. **Views:** the AI proposes them, and the rules enforce projection, standard scale, sections and layout.
4. **Dimensions:** candidates come from the geometry and model dimensions. The AI selects them, and the rules complete and clean the set.
5. **Notes and title block** come from the properties, and the AI fills only empty fields.
6. **Build** the drawing in SolidWorks.
7. **QA and self-correction**, up to three rounds.
8. **Save** the drawing, PDF and job notes.

```mermaid
flowchart TD
    A[Active SolidWorks part] --> B[Read: CAD-neutral part summary]
    B --> C[Readiness checks]
    C --> D{AI available?}
    D -->|yes| E[Local LLM proposes views, dimensions, notes]
    D -->|no| F[Rules plan everything]
    E --> G[Drafting rules check and correct the plan]
    F --> G
    G --> H[Optional preview: build or discard]
    H --> I[Build drawing via SolidWorks adapter]
    I --> J{15 QA checks}
    J -->|issues, up to 3 rounds| K[Rule fixes, then AI fixes]
    K --> J
    J -->|pass| L[New drawing + PDF + job notes]
```

## Tech stack

- **CAD:** SolidWorks 2024 API (late-bound COM add-in)
- **Language/runtime:** C#, .NET Framework 4.8 and .NET Standard 2.0
- **UI:** WPF task pane
- **AI:** Ollama with locally installed models (a larger planner model and a smaller fast model, both user-selectable), with streaming, JSON-schema-constrained output, retries and context sizing
- **Testing:** xUnit, plus architecture tests that enforce layer boundaries
- **Packaging:** Inno Setup per-user installer with no admin rights, Obfuscar, SHA-256 checksum

## Workflow walkthrough

1. Install the add-in for your own Windows account. A built-in PC check reports SolidWorks, registration, the AI runtime, models and memory as OK, WARN or FAIL.
2. Optionally install Ollama and pull a planner model and a fast model. The pane lists your installed models and shows **AI online** or **Rules only**.
3. Open a part and click **Check part** to see readiness findings.
4. Click **Create drawing**. A progress bar runs through planning, building and QA. Turn on preview if you want to approve the plan first.
5. Open the new drawing and PDF next to the part. AI-added values carry a clear tag, and the job notes explain every decision.

<!-- add image: ![Generated drawing example](images/screenshot-generated-drawing.png) -->
<!-- IMAGE: Screenshot needed. A generated drawing (PDF) of a synthetic flange plate or stepped shaft: views, dimensions, hole callouts, notes, title block, and the "AI-proposed – verify" note if AI was on. -->

<!-- add image: ![QA report and job notes](images/screenshot-qa-report.png) -->
<!-- IMAGE: Screenshot needed. The QA result list in the pane or the job notes file, showing checks passed and the decisions made. -->

## Results

The rules, the AI planning and the pipeline are covered by **95 unit tests** on a drawing simulator. A benchmark compared both modes on five synthetic sample parts (flange plate, stepped shaft, sheet-metal bracket, housing block, bush):

| Mode | QA pass | First-round QA pass | Avg. time per part | Valid AI JSON | Rule fixes to AI plan |
|---|---|---|---|---|---|
| Rules only | 100% | 100% | ~0.1 s | – | – |
| AI + rules | 100% | 100% | ~98.8 s | 100% | 3.4 per part on average |

Both modes produced drawings that passed QA. The AI usually chose a richer view set (more sections and projections) and a more compact sheet. The rules still corrected an average of 3.4 decisions per part, such as a wrong scale, duplicate or missing dimensions, or a view that isn't allowed. That is exactly why the rules layer exists.

<!-- add image: ![Architecture infographic](images/architecture-infographic.png) -->
<!-- IMAGE: architecture-infographic.png — workflow from part to checked drawing, AI + rules loop (prompt in infographic-prompts.md). -->

## Limitations and roadmap

- **Early prototype (v0.1).** The pipeline has been tested on a drawing simulator, and running it in live SolidWorks across a wide range of real parts is the next milestone. The simulator checks layouts, dimensions and QA, but not real geometry placement.
- **Single parts only.** No assemblies yet. Machined and sheet-metal parts are supported.
- **AI mode is slow** compared with rules-only (about 1.5 minutes per part on the test machine), and large models need 16 GB+ RAM. Rules-only mode takes seconds.
- Defaults are ISO and first-angle. ASME and third-angle can be configured, and custom templates are supported through settings.
- No PDM integration yet.

Planned next: validation on real SolidWorks parts, assemblies, broader template and standards support, and reuse of the CAD-neutral core for other CAD platforms.

---

Source code is private. Interested in a demo or collaboration? Reach out via my portfolio: https://sagarshedage7.github.io
