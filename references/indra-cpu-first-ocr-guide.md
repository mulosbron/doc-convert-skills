---
name: indra-ocr
description: Fast, CPU-first OCR and document-parsing pipeline (`indra-ocr` v1.2.0, `datalab-to/indra`) powered by ONNX Runtime (no PyTorch or GPU required). Converts PDFs and images into layout-aware Markdown, plain text, or structured JSON with line/block bounding boxes, reading order, inline LaTeX math, tables, 80+ languages, and rotated/tilted scan handling. Use when running high-throughput CPU OCR via CLI (`indra-ocr`, `indra-ocr-viewer`) or Python (`indra_ocr.load`, `convert_many`).
version: "1.2.0"
license: Apache-2.0
metadata:
  homepage: "https://www.datalab.to/blog/indra-ocr"
  repository: "https://github.com/datalab-to/indra"
  models: "https://huggingface.co/datalab-to/indra-ocr"
---

# Indra OCR (`datalab-to/indra`)

Use this skill when you need **fast, local, CPU-first OCR and document parsing** (no GPU, no PyTorch) that converts PDFs and images into layout-aware **Markdown**, **plain text**, or **structured JSON** with full block/line bounding boxes, reading order, tables, inline LaTeX math, and 80+ languages.

- **Speed & Footprint**: ONNX Runtime only (~114 MB total weights including math), ~212–357 ms/page on 4 CPU cores, scaling to ~25–49 pages/s on 32-core x86 CPUs (10–11x faster than PaddleOCR PP-OCR text models, 15–17x faster than Tesseract 5, and ~100–190x faster than PP-StructureV3).
- **Digital + Scanned Hybrid (`--mode auto`)**: Automatically reads clean digital PDF text layers (any script) and OCRs only scanned pages or embedded text-in-images.
- **Orientation & Layout**: Handles sideways, upside-down, and tilted scans (up to 45°), light text on dark backgrounds, and outputs labeled layout blocks + line bounding boxes in reading order.

## Installation

Requires **Python 3.10+** (tested on Linux `x86_64`/`aarch64` and macOS Apple Silicon; installs `onnxruntime`, `opencv`, and `pypdfium2` — no PyTorch).

```bash
# Stable release via PyPI
pip install indra-ocr

# Optional: include Tesseract comparison support in the local web viewer
pip install "indra-ocr[tesseract]"

# Latest code from GitHub
pip install git+https://github.com/datalab-to/indra.git
```

Model weights (~114 MB with math enabled) download automatically from Hugging Face (`datalab-to/indra-ocr`) on first run and are cached locally.
To point at a pre-downloaded/offline model directory, set `INDRA_OCR_MODEL_DIR=/path/to/models` or pass `--model-dir`.

## CLI Usage

Supported inputs: `.pdf`, `.png`, `.jpg`/`.jpeg`, `.tiff` (multi-frame), `.bmp`, `.webp`.

```bash
# Convert a PDF to Markdown (stdout)
indra-ocr paper.pdf

# Batch convert multiple PDFs across all CPU cores (writes one .md per file)
indra-ocr *.pdf --out results/

# Extract structured JSON (lines, bounding boxes, layout blocks, confidences, timings)
indra-ocr scan.png --format json

# Extract plain text (one line per detected line)
indra-ocr paper.pdf --format text

# Force OCR on every page (ignore PDF text layer) and print per-page timings to stderr
indra-ocr paper.pdf --mode ocr --timings

# Keep page headers and footers in Markdown output
indra-ocr paper.pdf --keep-furniture

# Limit CPU worker processes (1 single-threaded process per core)
indra-ocr *.pdf --out results/ --cores 8

# Skip math recognition & math model downloads for maximum speed
indra-ocr paper.pdf --no-math

# Launch the local interactive web viewer (http://localhost:8765)
indra-ocr-viewer --port 8765
```

### CLI Options
- `--out DIR` — Write one output file per input (`.md`, `.txt`, or `.jsonl`)
- `--format [md|text|json]` — Output format (default: `md`)
- `--mode [auto|ocr|text]` — `auto` reads valid text layers and OCRs elsewhere (default); `ocr` ignores text layers; `text` forces text layer
- `--no-image-ocr` — On text-layer pages, skip OCR of text inside embedded images
- `--cores N` — Number of worker processes (default: all usable cores)
- `--dpi INT` — PDF render DPI (default: `200`)
- `--max-pages N` — Read at most `N` pages per file
- `--password TEXT` — Password for encrypted PDFs
- `--keep-furniture` — Keep `Page-Header` and `Page-Footer` blocks in Markdown
- `--math` / `--no-math` — Write math as inline LaTeX (`$...$`); **enabled by default in v1.2.0**
- `--math-spans` — Also detect inline math inside native PDF text-layer lines (off by default)
- `--math-rescore` — Enable slower beam-search fallback for math recognition (off by default)
- `--words` — Include word-level text and bounding boxes in JSON output
- `--timings` — Print per-page source and latency breakdown to stderr
- `--model-dir DIR` — Local directory containing model weights (bypasses Hugging Face download)

## Python API

### Single File & In-Memory Image (`indra_ocr.load`)

```python
import cv2
import indra_ocr

# Initialize converter (threads per page; mode="auto" | "ocr" | "text")
conv = indra_ocr.load(threads=4, math=True)  # pass math=False to skip math weights

# Convert a PDF or image file
for page_idx, page in conv.convert("paper.pdf", max_pages=None, password=None):
    print(f"Page {page_idx}: source={page.source}, total_ms={page.timings['total_ms']}")
    print(page.markdown)  # Headings, lists, tables as HTML, inline LaTeX math

    # Detected lines in reading order: Line(box=(x0, y0, x1, y1), text, conf)
    for ln in page.lines[:5]:
        print(ln.box, round(ln.conf, 2), ln.text)

    # Layout blocks in reading order: {"label", "bbox", "text"}
    for blk in page.blocks[:5]:
        print(blk["label"], blk["bbox"])

# Run OCR directly on an in-memory grayscale uint8 NumPy array
gray = cv2.cvtColor(cv2.imread("photo.jpg"), cv2.COLOR_BGR2GRAY)
page_mem = conv.ocr(gray)
print(page_mem.text)
```

### Multi-Core Batch Processing (`indra_ocr.convert_many`)

`convert_many` spawns one single-threaded worker process per core (one page per task) and yields results in input order. Always wrap it in `if __name__ == "__main__":` (required on Windows and macOS).

```python
import indra_ocr

if __name__ == "__main__":
    for path, result in indra_ocr.convert_many(["a.pdf", "b.pdf"], cores=8):
        if isinstance(result, indra_ocr.InputError):
            print(f"Skipped unreadable/locked file: {path}")
            continue
        for i, page in result:
            print(path, i, page.source, len(page.markdown))
```

### `Page` Output Schema & Layout Labels

Every `Page` object exposes:
- `markdown`: Layout-aware Markdown (headings `##`, paragraphs, lists, HTML tables; omits headers/footers unless `furniture=True` / `--keep-furniture`)
- `text`: Plain text, one line per detected line in reading order
- `lines`: `[Line(box, text, conf)]` with pixel coordinates `(x0, y0, x1, y1)`
- `blocks`: `[{"label", "bbox", "text"}]` in reading order
- `source`: `"text"`, `"ocr"`, `"hybrid"`, or `"error"`
- `rotation`, `skew`, `vertical`: Applied orientation correction and vertical CJK flag
- `timings`: Per-stage latency dictionary including `total_ms`
- `note`: Explanation of why the page took its processing path

Block labels: `Text`, `Section-Header`, `Page-Header`, `Page-Footer`, `List-Group`, `Table`, `Caption`, `Footnote`, `Table-Of-Contents`, `Form`.

## Languages & Benchmarks

- **80+ OCR Languages** via 4 specialized ONNX recognizers (`rec.onnx` Latin/Cyrillic/Greek/Latin handwriting, `rec_cjk.onnx` Chinese/Japanese/Korean including vertical columns, `rec_rtl.onnx` Arabic/Persian/Urdu/Pashto/Kurdish/Hebrew, `rec_world.onnx` Indic/Thai/Lao/Khmer/Myanmar/Sinhala/Georgian/Armenian/Ethiopic).
- **OmniParseBench v1.2.0** (2,937 pages, 16,288 tests):
  - `1.2.0` (math enabled, default): **78.9** overall (Text **68.0**, Tables **75.9**, Layout **92.7**)
  - `1.2.0 --no-math`: **71.6** overall (Text **45.7**, Tables **76.0**, Layout **93.0**)
  - Historical 1.1.0 comparison (4 vCPUs, median ms/page): Indra auto **212 ms** (`--math` **357 ms**) vs PaddleOCR PP-OCRv6 small **2,685 ms** (text 35.8) vs Tesseract 5 **5,496 ms** (text 19.3) vs PaddleOCR PP-StructureV3 **40,958 ms** (overall 58.4).

## Limitations & When to Escalate to `chandra-ocr`

Indra OCR is optimized for **CPU speed on clean print**. Escalate to `chandra-ocr` (or `surya-marker` / `docling`) when dealing with:
- **Complex tables** with heavy merged/spanning cells, multi-line wrapped cells, or borderless nested headers.
- **Heavy handwriting** (especially cursive or faint pencil).
- **Degraded / faded / low-resolution scans**.
- **Diacritic-heavy Latin languages** (such as Turkish, Czech, Slovak, Lithuanian, Icelandic, Kurmanji): Indra may occasionally substitute a nearby diacritic on scanned pages (English, French, German, and Spanish are unaffected). For Turkish scanned prose on Windows, compare with `windows-winrt-ocr` or validate diacritics carefully.
- **Searchable PDF output**: Indra outputs Markdown, plain text, or JSON — not an embedded-text PDF. Use `ocrmypdf-tesseract` when `--goal searchable-pdf` is required.

## Licensing & Guardrails

- **Dual License**: Package code is **Apache 2.0**; model weights on Hugging Face use a **Modified OpenRAIL-M** license (free for research, personal use, and startups under $5M funding/revenue; cannot be used to build a service competing with Datalab's commercial API).
- **Bounded CPU Parallelism**: By default `indra-ocr` uses all available CPU cores; pass `--cores N` (respecting `device-aware-ocr-router`'s `max_parallel_cpu_workers`) when running inside shared workspaces or parallel agent pipelines.

## Local Toolkit Dependencies

This guide has no dependency on bundled scripts or tools; use the external tools or services described above.
