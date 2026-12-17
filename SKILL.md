---
name: document-processing-toolkit
description: "Use for OCR, document extraction, Office-file processing, or multi-format conversion. Profiles the device, selects a privacy- and resource-aware workflow, dispatches specialist guides and agents, and validates output fidelity."
metadata:
  category: document-processing
  triggers:
    - OCR routing
    - document conversion
    - PDF extraction
    - Office document processing
    - batch file conversion
---

# Document Processing Toolkit

Use this toolkit to route OCR, document extraction, Office processing, transcription, and file conversion. Preserve source files, choose tools based on format and fidelity requirements, respect privacy and resource limits, and verify outputs before reporting success.

## Repository Layout

The root contains only `README.md`, this `SKILL.md`, and four flat directories:

- `agents/`: Markdown orchestration prompts only.
- `references/`: flat specialist guides and static reference files with descriptive kebab-case filenames.
- `scripts/`: flat executable scripts, tests, templates, and XSD schemas with descriptive snake_case filenames.
- `tools/`: user-facing CLI at `tools/doc_convert.py`.

No subdirectories are used inside these four directories. Shared OOXML scripts and schemas are stored once and reused for DOCX, PPTX, and XLSX workflows. See the [README dependency map](README.md#guide-to-toolkit-dependencies) for each specialist guide's local files.

## 1. Intake

Determine the information that can change the route:

1. **Input:** file or folder, formats, approximate count/size, and whether text is selectable or scanned.
2. **Goal:** Markdown, searchable PDF, DOCX, spreadsheet, presentation, transcript, image, or structured data.
3. **Fidelity:** layout, tables, equations, handwriting, annotations, notes, metadata, page order, or exact text.
4. **Language:** source/target languages and required OCR language packs.
5. **Privacy:** local-only processing or explicit authorization for a cloud/API route.
6. **Environment:** OS, CPU/RAM/GPU/VRAM, installed OCR tools, and available local or remote endpoints.
7. **Batch constraints:** deadline, output location, and parallel-worker limits.

Ask only for missing information that materially changes the route. Never infer permission to upload private files to a remote service.

## 2. Route and Execute

For OCR or a mixed batch, profile the device and inspect the input before choosing an engine or worker count:

```bash
python tools/doc_convert.py profile --pretty
python tools/doc_convert.py inspect "<path>"
python tools/doc_convert.py recommend "<path>" \
  --goal markdown --privacy local-only --quality balanced \
  --lang tur+eng --complexity tables
```

Treat the recommendation as a proposal. `local-only` excludes cloud OCR and remote processing. Prefer native text, PDF, or OOXML extraction over OCR whenever it meets the fidelity requirement.

Load only the relevant reference:

- OCR routing: [device-aware OCR router](references/device-aware-ocr-routing-guide.md)
- CPU-first OCR: [Indra OCR](references/indra-cpu-first-ocr-guide.md)
- Native Windows OCR: [Windows WinRT OCR](references/windows-winrt-ocr-guide.md)
- Scanned-document OCR: [Chandra OCR](references/chandra-document-ocr-guide.md)
- PDF structure and forms: [PDF router](references/pdf-conversion-routing-guide.md) or [PDF utilities](references/pdf-processing-tools-guide.md)
- Word, Excel, PowerPoint, or Sheets: use the matching Office guide indexed in [README.md](README.md#specialist-guides).
- Transcription or media conversion: [audio transcriber](references/audio-transcription-guide.md) or [ConvertX](references/convertx-document-conversion-guide.md).

For multi-file work, use the agent handoff sequence:

`agents/doc-profiler-agent.md` -> `agents/batch-orchestrator-agent.md` -> `agents/ocr-conversion-worker.md` -> `agents/fidelity-validator-agent.md`.

Preview the selected route before writing files:

```bash
python tools/doc_convert.py convert "<path>" --dry-run
```

After reviewing engine, privacy mode, and worker budget, execute the conversion:

```bash
python tools/doc_convert.py convert "<path>" --engine auto \
  --output "./converted_output" --workers auto
```

Use sequential execution when accelerator memory is scarce or models contend for one device. Keep source files untouched and write generated artifacts only to the requested output directory.

## 3. Validate and Report

Check that outputs exist, are non-empty, decode as UTF-8 where applicable, and preserve required content. Inspect tables, equations, page order, headings, metadata, and language-specific characters. For uncertain output, assign the exact artifact and issue to `agents/fidelity-validator-agent.md` and request a narrow retry or fallback.

Report the selected route and rationale, engine and worker count, output paths, validation performed, fallback details, fidelity gaps, and any assumptions that still need review. Do not claim success until the generated output has been checked.

## Agent Responsibilities

| Agent | Responsibility |
|---|---|
| `agents/doc-profiler-agent.md` | Profile hardware and installed tools; inspect inputs; return route and worker budget. |
| `agents/batch-orchestrator-agent.md` | Split batches and choose sequential or bounded-parallel execution. |
| `agents/ocr-conversion-worker.md` | Convert only its assigned file or page range using the approved engine and limits. |
| `agents/fidelity-validator-agent.md` | Check completeness, layout, text fidelity, and encoding; request a targeted fallback when needed. |

The profiler runs once before workers start. Workers must not raise concurrency or switch to an unapproved cloud engine.

## Guardrails

- Never exceed the profiler's worker budget or `max_parallel_gpu_workers`.
- On low- or mid-VRAM devices, avoid large local VLM batches; use page chunks, CPU-first OCR, native OS OCR, or an explicitly authorized remote endpoint.
- Ask before sending private documents to cloud OCR, translation, transcription, or conversion services.
- Do not overwrite source files. Keep credentials, caches, model downloads, and generated output outside the repository.
- Check source, version, and license before adding a new tool or asset.

## Verification

When Python and the required packages are available, run:

```bash
python tools/doc_convert.py --help
python -m unittest scripts.test_ocr_router_device_selection -v
python -m unittest scripts.pdf_bounding_box_tests -v
```
