# HTML2Video

CLI tool that renders an HTML file (with embedded CSS/JS) to transparent MOV or WebM video using Playwright + FFmpeg.

## Workflow

```
HTML file → Playwright (Chromium) → PNG frames → FFmpeg → output.mov / output.webm
```

## Quick Start

```bash
# Install dependencies
pip install -r requirements.txt
playwright install --with-deps chromium

# Run conversion
html2video input.html -o output.mov
```

## Installation

### Prerequisites

- Python 3.10+
- FFmpeg (in PATH)
- Playwright Chromium (auto-installed via `playwright install chromium`)

### Windows (FFmpeg)

```powershell
# Via winget
winget install Gyan.FFmpeg

# Or Chocolatey
choco install ffmpeg
```

### macOS (FFmpeg)

```bash
brew install ffmpeg
```

### Linux (FFmpeg)

```bash
# Debian/Ubuntu
sudo apt install ffmpeg

# Arch
sudo pacman -S ffmpeg
```

### Python Dependencies

```bash
pip install -r requirements.txt
playwright install chromium
```

## Folder Structure

```
html2video/
├── html2video/
│   ├── __init__.py
│   ├── cli.py              # CLI entry point
│   ├── renderer.py         # Playwright frame capture
│   ├── encoder.py          # FFmpeg encoding
│   ├── progress.py         # Progress bar / animation settings
│   └── utils.py            # Helpers
├── tests/
│   ├── test_cli.py
│   ├── test_progress.py
│   ├── test_renderer.py
│   ├── test_encoder.py
│   ├── test_pipeline.py
│   └── fixtures/
│       └── sample.html
├── examples/
│   ├── basic.html
│   └── progress.html
├── requirements.txt
├── pyproject.toml
├── README.md
└── LICENSE
```

## Usage

```bash
# Basic conversion to MOV (transparent background)
html2video input.html -o output.mov

# Convert to WebM
html2video input.html -o output.webm

# Custom frame rate and duration
html2video input.html -o output.mov --fps 30 --duration 5

# Custom viewport size
html2video input.html -o output.mov --width 1920 --height 1080

# Transparent background (default)
html2video input.html -o output.mov --transparent

# Opaque background (white)
html2video input.html -o output.mov --no-transparent --bg-color white

# Show/hide progress bar
html2video input.html -o output.mov --show-progress
html2video input.html -o output.mov --no-progress

# Verbose output
html2video input.html -o output.mov -v
```

### CLI Options

| Option | Description | Default |
|--------|-------------|---------|
| `input.html` | Input HTML file (required) | - |
| `-o, --output` | Output file path (required) | - |
| `--fps` | Frames per second | 30 |
| `--duration` | Video duration in seconds | 5 |
| `--width` | Viewport width | 1920 |
| `--height` | Viewport height | 1080 |
| `--transparent` | Transparent background | true |
| `--no-transparent` | Opaque background | false |
| `--bg-color` | Background color (when opaque) | white |
| `--show-progress` | Show progress bar | true |
| `--no-progress` | Hide progress bar | false |
| `-v, --verbose` | Verbose logging | false |

## HTML Requirements

Your HTML file must be self-contained (CSS/JS embedded or inlined):

```html
<!DOCTYPE html>
<html>
<head>
  <style>
    /* Your CSS here */
    @keyframes pulse { 0% { opacity: 1; } 50% { opacity: 0.5; } 100% { opacity: 1; } }
    .box { animation: pulse 2s infinite; }
  </style>
</head>
<body>
  <div class="box">Content</div>
  <script>
    // Your JS here - animations, canvas, etc.
  </script>
</body>
</html>
```

**Tips for best results:**
- Use CSS animations / `requestAnimationFrame` for smooth motion
- Set explicit dimensions on animated elements
- Avoid external resource loads (fonts, images) — inline as data URIs
- For transparent output, don't set a background on `body` or `html`

## Progress Bar & Animation Settings

The `progress.py` module controls frame capture timing:

```python
from html2video.progress import ProgressConfig

config = ProgressConfig(
    fps=30,
    duration=5.0,
    show_progress_bar=True
)
```

## Development Setup

```bash
# Clone and enter
git clone <repo>
cd html2video

# Create venv
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Install dev dependencies
pip install -e ".[dev]"

# Run tests
pytest

# Lint
ruff check .
black --check .

# Type check
mypy html2video
```

### Dev Dependencies (`requirements-dev.txt` or `[dev]` extra)

- `pytest` — testing
- `pytest-asyncio` — async tests
- `ruff` — linting
- `black` — formatting
- `mypy` — type checking
- `pre-commit` — git hooks

## Architecture

```
cli.py
  └── parse args
       └── renderer.py
            └── launch Chromium (Playwright)
                 └── load HTML
                 └── wait for fonts/animations
                 └── capture PNG frames (transparent)
                      └── encoder.py
                           └── FFmpeg: PNG sequence → MOV/WebM
                                └── output file
```

### Key Classes

- `HTMLRenderer` — Playwright page control, frame capture
- `VideoEncoder` — FFmpeg command building, process execution
- `ProgressConfig` — Timing, frame count calculation

## Output Formats

| Format | Codec | Alpha Support | Use Case |
|--------|-------|---------------|----------|
| `.mov` | ProRes 4444 | ✅ | Video editing (Premiere, DaVinci, After Effects) |
| `.webm` | VP9 | ✅ | Web, browsers, transparent web video |

## Troubleshooting

**FFmpeg not found**
```
Error: ffmpeg not found in PATH
```
→ Install FFmpeg and ensure it's in system PATH.

**Playwright browser missing**
```
Error: Executable doesn't exist
```
→ Run `playwright install chromium`

**Transparent background not working**
- Ensure HTML has no `background-color` on `body`/`html`
- Use `--transparent` flag (default)
- Output must be `.mov` (ProRes 4444) or `.webm` (VP9)

**Fonts not rendering**
- Inline fonts as base64 data URIs in CSS
- Or preload in HTML: `<link rel="preload" href="font.woff2" as="font" crossorigin>`

**Animation not captured**
- Increase `--duration`
- Ensure animations run on load (not on hover/click)
- Add `await page.wait_for_timeout(500)` before capture in renderer

## License

MIT