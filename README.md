# MemeMerge

**Multi-model meme synthesis. Seven AI model families. Nine source memes. One new character: Aremihca.**

![MemeMerge — composition overview showing nine source memes combined into Aremihca](images/Aremihca_display.png)

**MemeMerge** is an independent multi-model AI workflow for generating new meme characters by combining concepts, visual traits, and design proposals from multiple AI model families.

The project orchestrates a multi-stage generation pipeline through [OpenRouter](https://openrouter.ai/), bringing together seven text models from different AI model families, multiple image-generation models, and an AI director responsible for evaluating proposals and assembling the final character specification.

The first documented generation produced **Aremihca**, a composite meme character generated on **December 15, 2026**, using nine existing meme characters as source material.

**Aremihca** is the resulting character. **MemeMerge** is the underlying generation workflow.

> **Project status:** An independent, user-orchestrated experiment. Participating models are associated with OpenAI, Google, Meta, xAI, Anthropic, Microsoft, and NVIDIA. These companies did not officially collaborate on or endorse MemeMerge or Aremihca.

---

## What is MemeMerge?

MemeMerge is a multi-model character synthesis pipeline designed to explore how different AI systems interpret, remix, and combine existing internet meme characters into new visual identities.

Rather than relying on a single model to generate a character, MemeMerge distributes the creative process across multiple AI systems.

The workflow consists of:

- **Multi-model orchestration:** Seven text-model families independently contribute character concepts and design proposals.
- **Concept generation:** Models propose recognizable traits, visual combinations, character identities, and naming suggestions.
- **Image synthesis:** Available image-generation models produce visual interpretations of the proposed concepts.
- **AI-directed selection:** A director evaluates the submitted proposals and determines the final character specification.
- **Evidence preservation:** Generation records, provenance information, hashes, and verification scripts document the execution.

The result is a multi-model AI framework for experimenting with collaborative character design and meme synthesis.

## Aremihca — First Generated Character

**Aremihca** is the first documented character produced by MemeMerge.

The character combines visual elements from nine recognizable internet meme characters:

| Source character | Contributed identity |
| --- | --- |
| Doge | Doge-inspired head |
| Pepe the Frog | Heavy-lidded eyes |
| Trollface | Exaggerated grin |
| Gigachad | Defined jawline |
| Harambe | Physical build |
| Tralalero Tralala | Blue sneakers |
| Tung Tung Tung Sahur | Wooden bat |
| Wojak | Meme-character design influence |
| NPC Wojak | Meme-character design influence |

The final design was assembled by an AI director using the original nine meme images as visual references.

The banner above is an illustrative composition diagram, not an original workflow output or cryptographic proof.

---

## Generation overview

| Property | Recorded value |
| --- | --- |
| Project | MemeMerge |
| Generated character | Aremihca |
| Generation date | December 15, 2026 |
| Run ID | `20261015-115328-0f0104` |
| Text-model contributions | 7 successful council responses |
| Source characters | 9 memes |
| Completed model sketches | 4 (OpenAI, Google, Microsoft, xAI) |
| Director | `anthropic/claude-fable-5.1` |
| Final image model | `openai/gpt-image-2.5-sunburst` |
| Run mode | `mock: false` (as recorded in logs) |
| Public verification | `python tools/verify_public.py` |

## How MemeMerge works

### 1. Source selection

The workflow uses nine existing meme characters:

- Doge
- Pepe the Frog
- Trollface
- Wojak
- Gigachad
- Harambe
- Tralalero Tralala
- Tung Tung Tung Sahur
- NPC Wojak

These characters provide the initial visual and conceptual reference set.

### 2. Multi-model AI council

Seven text models independently generate character proposals.

Each model contributes:

- Character design concepts.
- Recognizable visual traits.
- New character names.
- Image-generation prompts.
- Proposed combinations of source-character attributes.

### 3. Concept sketch generation

Four image models successfully produced concept sketches.

Meta's image endpoint was unavailable during the recorded run. Anthropic and NVIDIA participated through text-based concepts only.

### 4. AI director selection

An AI director evaluates anonymized council submissions and selects the final character concept.

The director selects the name **Aremihca**, originally proposed by the Anthropic council model, and assembles the final character specification.

### 5. Final image generation

`openai/gpt-image-2.5-sunburst` generates the final Aremihca image using the director's prompt and the nine original meme images as references.

The completed council sketches were not used as image-reference inputs for the final render.

---

## Models used

MemeMerge uses a multi-provider architecture, allowing different AI model families to contribute independently to the generation process.

| Model family | Council text model |
| --- | --- |
| OpenAI | `openai/gpt-6.1-sol-pro` |
| Google | `google/gemini-4-argon` |
| Meta | `meta/muse-wonder` |
| xAI | `x-ai/grok-4.7` |
| Anthropic | `anthropic/claude-opus-5.5` |
| Microsoft | `microsoft/phi-4` |
| NVIDIA | `nvidia/nemotron-3-ultra-550b-a55b` |

**Director:** `anthropic/claude-fable-5.1`

**Final image generation:** `openai/gpt-image-2.5-sunburst`

The recorded design proposals, name suggestions, director decision, and final image request are available in [`evidence/trail/`](evidence/trail/).

---

## Evidence verification

MemeMerge includes a public verification utility for validating the published generation records and provenance information.

Clone or download the repository and execute the following command from its root directory:

```bash
python tools/verify_public.py

### Key evidence files

| File | Purpose |
| --- | --- |
| [`evidence/run_summary.json`](evidence/run_summary.json) | Overview of the run, models, source memes and result |
| [`evidence/trail/`](evidence/trail/) | 15 privacy-redacted workflow steps |
| [`evidence/redacted_provenance.json`](evidence/redacted_provenance.json) | Recalculated hashes and chain for the public export |
| [`evidence/original_provenance.json`](evidence/original_provenance.json) | Unmodified original provenance ledger |
| [`evidence/original_untouched/`](evidence/original_untouched/) | Six original step records retained byte-for-byte |
| [`evidence/image_integrity.json`](evidence/image_integrity.json) | Image hash comparison and limitations |
| [`PRIVACY_AUDIT.md`](PRIVACY_AUDIT.md) | Description of the privacy redactions |

An authorized OpenRouter account holder may optionally compare recorded generation IDs with provider-side metadata:

```bash
# Configure OPENROUTER_API_KEY locally. Never commit it.
python tools/verify_openrouter_optional.py
```

### What the evidence does—and does not—prove

- The published files document seven text-model design responses, director selection, and a final image-generation request. The recorded run states `mock: false`.
- The public trail is **privacy-redacted**. Its checksums verify the published export; most redacted step files cannot be checked byte-for-byte against the original private raw files. Six unmodified steps are published separately.
- The display image at [`images/Aremihca.png`](images/Aremihca.png) **does not match the original final render's recorded SHA-256**. The original final image bytes are not included. The header diagram is a later illustration.
- Local hash verification shows that records are internally consistent. It **cannot independently authenticate** OpenRouter's server-side execution without provider records.

## Repository structure

```text
Aremihca/
├── README.md
├── 2346f880-c026-477c-ac9c-35cfdc1fbd5e.png   # README illustration
├── PRIVACY_AUDIT.md
├── SHA256SUMS.txt
├── evidence/                                     # run records and integrity files
├── images/                                       # public display image
├── source/                                       # privacy-scrubbed project source
└── tools/                                        # verification scripts
```

---

*Aremihca is an independent experiment in multi-model character design, not an official project of the AI companies referenced above.*

---

## Support MemeMerge

If you enjoy MemeMerge and want to support its continued development, research, and experimentation, donations are greatly appreciated.

**Support the project:**

`8xKEMTap6YrQwdqGSNVVKx3aUutaEMWmyvbPL2HQ8FGN`

All contributions help support the development of MemeMerge and future AI-generated character experiments.

Thank you for supporting independent AI experimentation.
