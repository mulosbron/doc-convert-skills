# Document Processing Toolkit

Specialized AI-agent workflows, orchestration prompts, and Python tools for OCR, document extraction, Office-file processing, and multi-format conversion. The toolkit includes a device-aware routing CLI, focused specialist guides, and optional processing scripts.

## Repository Layout

```text
document-processing-toolkit/
├── README.md
├── SKILL.md
├── agents/       # Markdown agent prompts only
├── references/   # Flat specialist guides and static reference material
├── scripts/      # Flat executable scripts, tests, templates, and XSD schemas
└── tools/        # User-facing CLI entry point
    └── doc_convert.py
```

All four directories are flat: none contains subdirectories. Filenames are descriptive and unique: reference material uses readable kebab-case names, while scripts and schemas use descriptive snake_case names. OOXML scripts and schemas are shared by Word, PowerPoint, and Excel workflows instead of being duplicated.

## Start Here

Read [`SKILL.md`](SKILL.md) for the intake, routing, privacy, resource-budget, and output-validation workflow. The standard route is:

```bash
python tools/doc_convert.py profile --pretty
python tools/doc_convert.py inspect "path/to/document.pdf"
python tools/doc_convert.py recommend "path/to/document.pdf" \
  --goal markdown --privacy local-only --lang tur+eng --complexity tables
python tools/doc_convert.py convert "path/to/document.pdf" --dry-run
python tools/doc_convert.py convert "path/to/document.pdf" \
  --output "./converted_output" --workers auto
```

The CLI profiles hardware and installed tools, inspects the input, recommends an engine, and can run the supported local conversion adapters. A recommendation is not permission to upload files: use cloud services only when explicitly authorized.

## Specialist Guides

### OCR, Routing, and Conversion

- [Device-aware OCR router](references/device-aware-ocr-routing-guide.md)
- [Indra CPU-first OCR](references/indra-cpu-first-ocr-guide.md)
- [Windows WinRT OCR](references/windows-winrt-ocr-guide.md)
- [Chandra OCR](references/chandra-document-ocr-guide.md)
- [Tizen subtitle translator](references/tizen-subtitle-translation-guide.md)
- [MarkItDown](references/markitdown-document-conversion-guide.md)
- [ConvertX](references/convertx-document-conversion-guide.md)
- [Audio transcriber](references/audio-transcription-guide.md)

### PDF and Structured Extraction

- [PDF conversion router](references/pdf-conversion-routing-guide.md)
- [PDF utilities](references/pdf-processing-tools-guide.md): [forms](references/pdf-form-processing-guide.md), [reference](references/pdf-utilities-reference.md)
- [Document-to-math extraction](references/document-to-math-extraction-guide.md)
- [Obsidian Markdown](references/obsidian-markdown-guide.md): [callouts](references/obsidian-callout-reference.md), [embeds](references/obsidian-embed-reference.md), [properties](references/obsidian-property-reference.md)

### Office Documents, Spreadsheets, and Presentations

- [DOCX processing](references/word-document-processing-guide.md): [DOCX JS](references/docx-javascript-library-guide.md), [OOXML](references/word-ooxml-reference.md)
- [XLSX processing](references/spreadsheet-processing-guide.md)
- [Bilig WorkPaper](references/bilig-workpaper-reference-guide.md)
- [Google Sheets automation](references/google-sheets-automation-guide.md)
- [PPTX processing](references/powerpoint-processing-guide.md): [HTML-to-PPTX](references/html-to-powerpoint-guide.md), [OOXML](references/powerpoint-ooxml-reference.md)
- [Python PPTX generation](references/python-powerpoint-generation-guide.md)
- [Frontend slides](references/frontend-slides-guide.md): [animation](references/presentation-animation-patterns.md), [HTML template](references/presentation-html-template-guide.md), [style presets](references/presentation-style-presets.md), [viewport CSS](references/presentation-viewport-base.css)
- [2slides presentation generation](references/two-slides-presentation-generation-guide.md): [API reference](references/two-slides-api-reference.md), [MCP integration](references/two-slides-mcp-integration-guide.md), [pricing](references/two-slides-pricing-reference.md)
- [LibreOffice](references/libreoffice-suite-guide.md): [base](references/libreoffice-base-guide.md), [Calc](references/libreoffice-calc-guide.md), [Draw](references/libreoffice-draw-guide.md), [Impress](references/libreoffice-impress-guide.md), [Writer](references/libreoffice-writer-guide.md)
- [Office productivity](references/office-productivity-guide.md)

### File Management and Provenance

- [File organizer](references/file-organization-guide.md)
- [AKF trust metadata](references/agent-knowledge-trust-metadata-guide.md)

## Guide-to-Toolkit Dependencies

Each specialist guide also has a `Local Toolkit Dependencies` section listing its direct local files. The table below summarizes which guides use bundled code; guides marked “None” document external tools, services, or workflows and do not rely on local scripts.

| Guide | Local toolkit dependencies |
|---|---|
| `device-aware-ocr-routing-guide.md` | `tools/doc_convert.py`; `scripts/device_resource_profiler.py`, `scripts/document_input_inspector.py`, `scripts/ocr_route_recommender.py`, `scripts/document_conversion_runner.py`; optional `scripts/windows_ocr_engine.ps1` and `scripts/windows_pdf_ocr.py` |
| `windows-winrt-ocr-guide.md` | `scripts/windows_pdf_ocr.py`, `scripts/windows_ocr_engine.ps1` |
| `two-slides-presentation-generation-guide.md` | `scripts/two_slides_*.py`; `scripts/two_slides_api_requirements.txt` |
| `audio-transcription-guide.md` | `scripts/audio_transcriber.py`, `scripts/audio_transcription_dependency_installer.sh`, `scripts/audio_transcription_basic_example.sh` |
| `word-document-processing-guide.md` | `scripts/word_*.py`, `scripts/word_*_template.xml`, shared `scripts/office_package_*.py`, `scripts/*validation*.py`, and `scripts/ooxml_*.xsd` |
| `powerpoint-processing-guide.md` | `scripts/powerpoint_*.py`, shared `scripts/office_package_*.py`, `scripts/*validation*.py`, and `scripts/ooxml_*.xsd` |
| `pdf-processing-tools-guide.md` | `scripts/pdf_*.py` |
| `spreadsheet-processing-guide.md` | `scripts/spreadsheet_formula_recalculator.py`; shared OOXML validation assets when validating unpacked files |
| `frontend-slides-guide.md` | `scripts/powerpoint_slide_extractor.py` |
| All other specialist guides | None; use the external tools or services described in each guide |

The shared OOXML tools are invoked directly from the repository root. For example:

```bash
python scripts/office_package_unpacker.py input.docx ./unpacked
python scripts/office_package_validator.py ./unpacked --original input.docx
python scripts/office_package_packer.py ./unpacked output.docx
```

## Agents

- [Document profiler](agents/doc-profiler-agent.md): profile the device and input before tool selection.
- [Batch orchestrator](agents/batch-orchestrator-agent.md): split work and set sequential or bounded-parallel execution.
- [OCR conversion worker](agents/ocr-conversion-worker.md): process only its assigned file or page range with the approved route.
- [Fidelity validator](agents/fidelity-validator-agent.md): check completeness and fidelity and request targeted retries.

Agent prompts are Markdown only. Router metadata is preserved as [reference metadata](references/device-aware-ocr-agent-metadata.md).

## Script Naming and Shared Assets

Run scripts from the repository root. All runnable code, tests, templates, and schemas are directly in `scripts/`:

- `device_resource_profiler.py`, `document_input_inspector.py`, `ocr_route_recommender.py`, and `document_conversion_runner.py`: device profiling, inspection, routing, and conversion.
- `windows_ocr_engine.ps1` and `windows_pdf_ocr.py`: native Windows OCR and its PDF/image adapter.
- `pdf_*.py`, `powerpoint_*.py`, and `spreadsheet_formula_recalculator.py`: format-specific utilities.
- `word_*.py` and `word_*_template.xml`: Word editing helpers and XML templates.
- `office_package_*.py`, `*_validation*.py`, and `ooxml_*.xsd`: shared Office packaging, validation, and schemas.
- `two_slides_*.py`, `audio_transcriber.py`, `audio_transcription_*.sh`, and `powerpoint_slide_extractor.py`: presentation, transcription, and slide-extraction tools.
- `test_*.py`: automated test files.

The preferred entry point for profiling, inspection, recommendations, and routed conversion is [`tools/doc_convert.py`](tools/doc_convert.py).

## Verification

```bash
python tools/doc_convert.py --help
python -m unittest scripts.test_ocr_router_device_selection -v
python -m unittest scripts.pdf_bounding_box_tests -v
```

Some scripts require optional platform-specific programs, Python packages, OCR models, API access, or credentials. Check the relevant specialist guide before running them. Keep generated documents, model files, caches, and secrets outside the repository.
