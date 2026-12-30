# nano-queue-kit

Port probing helpers for batch jobs.

## Why

Existing alternatives are fine, but they are heavy for small scripts. This is a lighter option.

## Features

- Tiny footprint (under 200 lines)
- Case-insensitive matching option
- Cross platform: macOS, Linux and Windows
- Configurable via environment variables or flags

## Getting started

```bash
pip install soft-sync-js
```

## Usage

```python
from soft_sync_js import run

run('input.txt')
```

## Roadmap

- Speed up the hot path a little
- Improve error messages for common mistakes
- Publish prebuilt binaries

## License

MIT
