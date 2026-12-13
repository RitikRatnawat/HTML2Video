# Project Plan: HTML2Video

## Overview

Build a Python CLI that renders self-contained HTML (with inline CSS/JS) to transparent video using Playwright for browser automation and FFmpeg for video encoding. The tool captures each frame as a PNG from a headless Chromium instance, then encodes the frame sequence into MOV (ProRes 4444 with alpha) or WebM (VP9 with alpha).

**Package name:** `html2video` (PyPI)
**CLI command:** `html2video`

---

## Architecture Overview

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   CLI       │───▶│  Progress   │────▶│  Renderer   │───▶│  Encoder    │
│  (cli.py)   │     │  Config     │     │ (renderer)  │     │ (encoder)   │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
       │                   │                   │                   │
       ▼                   ▼                   ▼                   ▼
  Parse & validate   Frame timing &      Playwright             FFmpeg
  user input         constant rate       captures PNG           encodes
                                                                frames
```

**Data Flow:**
1. **CLI** → parses args, validates, returns `Config` dataclass
2. **ProgressConfig** → derives frame count, timing from Config (constant frame rate)
3. **Renderer** → launches Chromium, loads HTML, captures `total_frames` PNGs
4. **Encoder** → runs FFmpeg with format-specific args, outputs video file
5. **Pipeline** (`__main__.py`) → orchestrates all steps, manages temp dir, handles errors

---

## Phases

### Phase 0: Scaffold (Day 1)

**Goal:** Working package structure that installs and exposes the CLI entry point.

**Tasks & Rationale:**

| Task | Why |
|------|-----|
| `pyproject.toml` with metadata, deps, entry point | Modern Python packaging standard; defines `html2video` console script pointing to `html2video.__main__:main` |
| `requirements.txt` (prod + dev extras) | Separates runtime deps from dev tooling; enables `pip install -e .[dev]` |
| Folder structure per README | Ensures layout matches documentation; `html2video/`, `examples/`, `tests/` |
| `html2video/__init__.py` with `__version__` | Single source of truth for version; accessible via `import html2video` |
| Verify `pip install -e .` works | Editable install lets you test CLI changes without reinstall |
| Verify `html2video --help` shows usage | Confirms entry point wiring works end-to-end |

**Key Decisions:**
- `pyproject.toml` only (no `setup.py`) — PEP 621 standard
- `src` layout not used — flat `html2video/` at root keeps imports simple
- Entry point: `html2video = "html2video.__main__:main"`

---

### Phase 1: CLI & Args (Day 1-2)

**File:** `html2video/cli.py`

**Purpose:** Parse, validate, and structure all user input into a typed `Config` object.

**Argument Specification:**

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| `input` | Path (positional) | required | Input HTML file; must exist, be a file, have `.html`/`.htm` extension |
| `-o, --output` | Path | required | Output video file; extension determines format (`.mov` or `.webm`) |
| `--format` | choice | inferred | Explicit format override: `mov` or `webm` |
| `--fps` | int | 30 | Frames per second; higher = smoother but more frames to process |
| `--duration` | float | 5.0 | Video length in seconds; total frames = `fps * duration` |
| `--width` | int | 1920 | Viewport width in pixels; any aspect ratio supported |
| `--height` | int | 1080 | Viewport height in pixels |
| `--transparent` | flag | True | Transparent background (default); uses `omit_background=True` in screenshots |
| `--no-transparent` | flag | — | Disables transparency; solid background |
| `--bg-color` | str | — | Background color (hex `#fff` or name `white`); implies `--no-transparent` |
| `--show-progress` | flag | True | Show tqdm progress bar during capture/encode |
| `--no-progress` | flag | — | Hide progress bar |
| `-v, --verbose` | flag | False | Debug-level logging |

**Validation Rules:**
1. Input file must exist, be a file, have `.html`/`.htm` extension
2. Output must have `.mov` or `.webm` extension
3. `--bg-color` validates as hex (`#rgb`, `#rrggbb`) or CSS color name
4. `--bg-color` forces `transparent=False` (mutually exclusive with `--transparent`)
4. `--fps` > 0, `--duration` > 0, `--width` > 0, `--height` > 0

**Mutually Exclusive Group (Background):**
```
--transparent (default)  OR  --no-transparent  OR  --bg-color <color>
```
Only one may be used. Implemented via `argparse.add_mutually_exclusive_group()`.

**Output:** `Config` dataclass (frozen, slots) — immutable, type-safe, IDE-friendly.

---

### Phase 2: Progress Config (Day 2)

**File:** `html2video/progress.py`

**Purpose:** Derive all frame-level timing from high-level config. Separates timing logic from CLI and renderer.

**`ProgressConfig` Dataclass Fields:**
| Field | Source | Description |
|-------|--------|-------------|
| `fps` | Config | Frames per second |
| `duration` | Config | Total video duration in seconds |
| `width` | Config | Viewport width |
| `height` | Config | Viewport height |
| `transparent` | Config | Whether background is transparent |
| `bg_color` | Config | Background color if not transparent |
| `show_progress` | Config | Whether to show progress bar |

**Computed Properties:**
| Property | Formula | Purpose |
|----------|---------|---------|
| `total_frames` | `int(fps * duration)` | Total frames to capture; integer truncation |
| `frame_interval_ms` | `1000.0 / fps` | Milliseconds between frames at constant rate |

**Core Method: `frame_time(frame_idx)`**
Returns the timestamp (seconds) for a given frame index at **constant frame rate**.

**Algorithm:**
```
progress = frame_idx / (total_frames - 1)   # 0 for first, 1 for last
return progress * duration
```

**Helper: `frame_times()`** → returns list of all timestamps for iteration (evenly spaced).

**Testing Targets:**
- `total_frames` = `fps * duration` (truncated)
- `frame_time(0)` = 0.0, `frame_time(last)` = duration
- `frame_interval_ms` = 1000/fps
- `frame_times()` produces evenly spaced values

---

### Phase 3: HTML Renderer (Day 3-4)

**File:** `html2video/renderer.py`

**Purpose:** Drive headless Chromium via Playwright to load HTML and capture PNG frames.

**Class: `HTMLRenderer(ProgressConfig)`**

**Method: `async render(html_path: Path, output_dir: Path) -> List[Path]`**

**Browser Launch Configuration:**
```python
browser = await playwright.chromium.launch(
    headless=True,
    args=[
        "--disable-gpu",
        "--no-sandbox",
        "--disable-dev-shm-usage",
        "--disable-background-timer-throttling",
        "--disable-backgrounding-occluded-windows",
        "--disable-renderer-backgrounding",
    ],
)
```

**Context Configuration:**
```python
context = await browser.new_context(
    viewport={"width": width, "height": height},
    device_scale_factor=1,
    is_mobile=False,
    has_touch=False,
    color_scheme="light",
    reduced_motion="no-preference",
)
```

**Page Load Sequence:**
1. `page.goto(file://... , wait_until="networkidle")` — wait for all resources
2. `await page.evaluate("document.fonts.ready")` — wait for web fonts
3. Optional: wait for `document.body.dataset.ready === "true"` — custom ready signal

**Frame Capture Loop:**
```
for each frame_idx, timestamp in enumerate(frame_times):
    await page.screenshot(
        path=output_dir / f"frame_{frame_idx:04d}.png",
        type="png",
        omit_background=transparent,
    )
```

**Key Design Decisions:**
- **`omit_background=True`** — only works with `--transparent` flag; captures alpha channel
- **Frame naming: `frame_%04d.png`** — matches FFmpeg pattern `frame_%04d.png`
- **Device scale factor = 1** — ensures 1 CSS pixel = 1 output pixel
- **`reduced_motion="no-preference"`** — prevents browser from disabling animations
- **Background timer throttling disabled** — ensures `requestAnimationFrame` / CSS animations run at full speed in headless

**Error Handling:**
- Browser launch failure → raise with clear message
- Page load timeout → configurable, default 30s
- Screenshot failure → fail fast
- Always close browser/context in `finally` block

**Output:** Sorted list of `Path` objects (frame_0000.png, frame_0001.png, ...)

---

### Phase 4: Video Encoder (Day 4-5)

**File:** `html2video/encoder.py`

**Purpose:** Run FFmpeg to encode PNG sequence into MOV or WebM with alpha channel.

**Class: `VideoEncoder(ProgressConfig)`**

**FFmpeg Discovery:**
```python
ffmpeg_path = shutil.which("ffmpeg")
if not ffmpeg_path:
    raise RuntimeError("ffmpeg not found in PATH. Install ffmpeg.")
```

**Method: `encode(frames: List[Path], output: Path) -> Path`**

**Input Pattern:** `{frame_dir}/frame_%04d.png` (glob pattern for FFmpeg image2 demuxer)

**MOV Output (ProRes 4444 with Alpha):**
```bash
ffmpeg -y \
  -framerate 30 \
  -i frames/frame_%04d.png \
  -c:v prores_ks \
  -profile:v 4444 \
  -pix_fmt yuva444p10le \
  -colorspace bt709 \
  -color_primaries bt709 \
  -color_trc bt709 \
  output.mov
```

| Flag | Purpose |
|------|---------|
| `-framerate` | Input frame rate (not output; avoids duplicate/drop frames) |
| `-c:v prores_ks` | ProRes encoder (Kostya Shishkov implementation) |
| `-profile:v 4444` | ProRes 4444 = 4:4:4:4 (RGB + alpha) |
| `-pix_fmt yuva444p10le` | 10-bit planar YUV with alpha, little-endian |
| `-colorspace/primaries/trc bt709` | Standard HD color metadata for correct playback |

**WebM Output (VP9 with Alpha):**
```bash
ffmpeg -y \
  -framerate 30 \
  -i frames/frame_%04d.png \
  -c:v libvpx-vp9 \
  -pix_fmt yuva420p \
  -auto-alt-ref 0 \
  -b:v 0 \
  -crf 30 \
  -row-mt 1 \
  output.webm
```

| Flag | Purpose |
|------|---------|
| `-c:v libvpx-vp9` | VP9 encoder |
| `-pix_fmt yuva420p` | YUV 4:2:0 with alpha (VP9 alpha requires 4:2:0) |
| `-auto-alt-ref 0` | Disable alt-ref frames (required for alpha) |
| `-b:v 0 -crf 30` | Constant quality mode (0 = lossless-ish, crf 30 = high quality) |
| `-row-mt 1` | Row-based multi-threading for speed |

**Progress Tracking:**
- Parse FFmpeg stderr for `frame=`, `fps=`, `speed=` lines
- Update tqdm bar or log periodically

**Error Handling:**
- `subprocess.run(check=True)` → raises `CalledProcessError` on non-zero exit
- Capture stderr, include in exception message
- Verify output file exists and has non-zero size after encode
- Cleanup temp frame dir on success (caller responsibility)

**Why These Codecs?**
- **ProRes 4444** — industry standard for intermediate/archival with alpha; widely supported in editors (Premiere, DaVinci, Final Cut)
- **VP9** — web-standard, browser-playable, supports alpha via `yuva420p`; smaller files than ProRes

---

### Phase 5: Main Pipeline (Day 5)

**File:** `html2video/__main__.py`

**Purpose:** Orchestrate the full conversion: CLI → Config → ProgressConfig → Renderer → Encoder.

**Flow:**
```python
async def run(config: Config) -> int:
    setup_logging(config.verbose)
    
    progress_config = ProgressConfig(...)  # from config
    
    renderer = HTMLRenderer(progress_config)
    encoder = VideoEncoder(progress_config)
    
    with tempfile.TemporaryDirectory(prefix="html2video_") as tmpdir:
        frame_dir = Path(tmpdir)
        
        try:
            frames = await renderer.render(config.input, frame_dir)
        except Exception as e:
            logger.error("Render failed: %s", e)
            return 2  # Render error
        
        if not frames:
            logger.error("No frames captured")
            return 2
        
        try:
            encoder.encode(frames, config.output)
        except Exception as e:
            logger.error("Encode failed: %s", e)
            return 3  # Encode error
    
    return 0  # Success
```

**Key Responsibilities:**
- **Temp directory management** — `TemporaryDirectory` auto-cleans on exit (success or failure)
- **Error translation** — exceptions → exit codes with clear messages
- **Logging** — structured, timestamped, level-controlled
- **Exit codes:**
  - `0` = success
  - `1` = input/validation error (from CLI)
  - `2` = render error (Playwright/screenshot)
  - `3` = encode error (FFmpeg)

**Sync Entry Point:**
```python
def main(argv: list[str] | None = None) -> int:
    config = parse_args(argv)
    return asyncio.run(run(config))
```

---

### Phase 6: Tests (Day 6)

**Directory:** `tests/`

**Test Organization:**
```
tests/
├── test_cli.py           # Argument parsing, validation, Config construction
├── test_progress.py      # Frame count, timing (constant rate)
├── test_renderer.py      # Mock Playwright; verify launch args, screenshot calls
├── test_encoder.py       # Mock subprocess; verify FFmpeg args per format
├── test_pipeline.py      # Integration: temp dir, error codes, cleanup
├── fixtures/
│   └── sample.html       # Minimal animated HTML for e2e test
└── integration/
    └── test_e2e.py       # Full pipeline (marked @pytest.mark.slow)
```

**Testing Strategy:**
| Module | Approach |
|--------|----------|
| `cli.py` | Direct function calls with various argv; assert Config fields, validate error messages |
| `progress.py` | Pure unit tests; assert math properties (monotonic, boundaries, constant spacing) |
| `renderer.py` | Mock `async_playwright()`; verify browser launch args, context settings, screenshot params |
| `encoder.py` | Mock `subprocess.run`; verify command list matches expected per format |
| `pipeline` | Real temp dir, real renderer/encoder with mocked internals; test error paths |

**Fixtures:**
- `sample.html` — minimal HTML with CSS animation (e.g., bouncing ball, spinning box)
- Inline CSS/JS only (no external resources)

**Coverage Target:** >80% line coverage; 100% for `progress.py` (pure logic)

---

### Phase 7: Polish & Docs (Day 7)

**Examples:**
| File | Purpose |
|------|---------|
| `examples/basic.html` | Simple CSS animation (spinning square, color transition) |
| `examples/progress.html` | Progress bar demo |

**Documentation:**
- Update `README.md` with actual CLI usage, all flags, examples
- Add `CHANGELOG.md` (Keep a Changelog format)
- Verify `html2video` works from any directory (editable install)

**CI (GitHub Actions):**
```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest]
        python: ["3.10", "3.11", "3.12", "3.13"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
      - run: pip install -e .[dev]
      - run: playwright install chromium
      - run: ruff check .
      - run: black --check .
      - run: mypy html2video
      - run: pytest -v
```

---

## Dependencies

### Production (`requirements.txt`)
| Package | Version | Purpose |
|---------|---------|---------|
| `playwright` | ≥1.40 | Browser automation; Chromium headless |
| `tqdm` | ≥4.66 | Progress bars |

### Development (`requirements-dev.txt` / `[dev]` extra)
| Package | Version | Purpose |
|---------|---------|---------|
| `pytest` | ≥8.0 | Test framework |
| `pytest-asyncio` | ≥0.23 | Async test support |
| `pytest-mock` | ≥3.12 | Mocking utilities |
| `ruff` | ≥0.5 | Linting + formatting |
| `black` | ≥24.0 | Code formatting |
| `mypy` | ≥1.10 | Static type checking |
| `pre-commit` | ≥3.6 | Git hooks |

### System Requirements
| Tool | Install | Verify |
|------|---------|--------|
| FFmpeg | `apt install ffmpeg` / `brew install ffmpeg` / winget | `ffmpeg -version` |
| Playwright Chromium | `playwright install chromium` | `playwright --version` |

---

## File Specifications

| File | Est. Lines | Key Exports | Responsibility |
|------|------------|-------------|----------------|
| `cli.py` | ~130 | `parse_args()`, `Config` | Arg parsing, validation |
| `progress.py` | ~70 | `ProgressConfig` | Frame timing (constant rate) |
| `renderer.py` | ~160 | `HTMLRenderer` | Playwright frame capture |
| `encoder.py` | ~130 | `VideoEncoder` | FFmpeg encoding |
| `utils.py` | ~50 | `setup_logging()`, `find_ffmpeg()`, `ensure_dir()` | Shared utilities |
| `__main__.py` | ~50 | `main()`, `run()` | Pipeline orchestration |
| `__init__.py` | ~5 | `__version__` | Package metadata |

---

## Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Playwright API changes | High | Pin version in `pyproject.toml`; test on update; abstract behind `HTMLRenderer` |
| FFmpeg not in PATH | High | `shutil.which()` at startup; clear error with install hints |
| Transparent background fails | Medium | Test both MOV/WebM; document `--no-transparent` + `--bg-color` fallback |
| Large frame count → disk full | Medium | Phase 8: stream frames to FFmpeg stdin pipe |
| Font rendering inconsistent | Low | Document inline font requirement (`@font-face` with base64 or Google Fonts CSS) |
| CSS animations don't run in headless | Medium | Disable timer throttling, reduced motion |
| FFmpeg encode fails silently | Medium | Capture stderr; verify output file size > 0 |
| CI flakiness (Playwright) | Medium | Retry logic; `--disable-dev-shm-usage`; fixed viewport |

---

## Phase 8 (Future): Streaming Frames to FFmpeg

**Problem:** Temp directory stores all PNG frames → disk I/O bottleneck, limits video length.

**Solution:** Pipe frames directly from Playwright to FFmpeg stdin.

**Architecture:**
```python
# Encoder starts FFmpeg with stdin pipe
proc = subprocess.Popen(
    ffmpeg_cmd + ["-i", "pipe:0", ...],
    stdin=subprocess.PIPE,
    stdout=subprocess.PIPE,
    stderr=subprocess.PIPE,
)

# Renderer yields frame bytes instead of saving
async for frame_bytes in renderer.stream_frames(html_path):
    proc.stdin.write(frame_bytes)

proc.stdin.close()
await proc.wait()
```

**Requirements:**
- `page.screenshot()` returns bytes (`type="png", omit_background=...` → bytes)
- `subprocess.Popen` with `stdin=PIPE`
- Async frame generation + sync stdin write (thread or asyncio.to_thread)
- Proper cleanup on error (terminate FFmpeg process)

**Benefits:**
- No temp disk usage
- Unlimited video length (memory only holds 1 frame at a time)
- Lower latency (encode starts immediately)

---

## Phase 9 (Future): Lottie Integration
**Goal:** Native support for Lottie animations without manual HTML embedding.
**Use Case:** Figma → Lottie JSON → HTML2Video → transparent MOV/WebM (single command).

### Feature: `--lottie` flag
```bash
html2video animation.json -o out.mov --lottie --fps 30 --duration 5
```

### Implementation
- **Input:** Accept `.json` (Lottie/Bodymovin) as input instead of `.html`
- **Auto-wrapper:** Generate minimal HTML at runtime:
  ```html
  <script src="lottie.min.js"></script>
  <div id="lottie"></div>
  <script>
    lottie.loadAnimation({
      container: document.getElementById('lottie'),
      renderer: 'svg',
      loop: false,
      autoplay: true,
      animationData: {{EMBEDDED_JSON}}
    });
  </script>
  ```
- **Renderer:** Use existing `HTMLRenderer` — no new capture logic needed
- **Dependencies:** Bundle `lottie-web` locally (no CDN dependency in headless)

### Extended Features
| Feature | CLI Flag | Description |
|---------|----------|-------------|
| Loop control | `--lottie-loop` / `--no-lottie-loop` | Override Lottie's `loop` property |
| Speed | `--lottie-speed 1.5` | Playback rate multiplier |
| Segments | `--lottie-segments 0,60` | Render only frames 0-60 |
| Renderer | `--lottie-renderer svg\|canvas` | Choose `svg` (crisp) or `canvas` (perf) |

### Risks
| Risk | Mitigation |
|------|------------|
| Lottie features unsupported (expressions, masks) | Document supported subset; validate JSON upfront |
| Large JSON → memory | Stream JSON parse if needed; typical Lottie < 500KB |
| Font rendering in Lottie | Require fonts embedded in JSON or inline in wrapper |

---

## Milestones

| Milestone | Target | Criteria |
|-----------|--------|----------|
| M1: Scaffold | Day 1 | `pip install -e .` works; `html2video --help` shows usage |
| M2: CLI + Progress | Day 2 | All args parse; Config validates; ProgressConfig computes frames/timing |
| M3: Renderer | Day 4 | Captures PNG frames from sample.html; transparency works |
| M4: Encoder | Day 5 | Produces valid `.mov` and `.webm` playable in VLC/browser |
| M5: Pipeline | Day 5 | End-to-end: `html2video examples/basic.html -o out.mov` works |
| M6: Tests | Day 6 | `pytest` passes; coverage >80%; all error paths tested |
| M7: Release | Day 7 | Examples render; README accurate; CI green on Ubuntu + Windows |
| M8: Lottie Support | Post-M7 | `html2video anim.json -o out.mov --lottie` produces transparent video |

---

## Definition of Done

- [ ] All 7 phases complete
- [ ] `html2video examples/basic.html -o out.mov` → playable transparent MOV
- [ ] `html2video examples/basic.html -o out.webm` → playable transparent WebM
- [ ] All tests pass (`pytest -v`)
- [ ] Lint clean (`ruff check .`)
- [ ] Format clean (`black --check .`)
- [ ] Typecheck clean (`mypy html2video`)
- [ ] README matches actual CLI (all flags documented with examples)
- [ ] GitHub Actions CI passes on Ubuntu + Windows