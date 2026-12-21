# AGENTS.md: RAKONTU

RAKONTU is a small Python command-line tool that turns a video into a storyboard:
it downloads the video, samples a frame every few seconds, and asks a vision model
to describe each moment. The name comes from Esperanto *rakonti*, to tell a story.

- Code: `src/warmwind_storyboard/` (the working title was warmwind-storyboard).
- Set up and run: `uv sync`, then `uv run rakontu -u "URL"`. `ffmpeg` must be on PATH.
- Tests: `tests/`.

## Qimono (TM) rules

This repository follows [FUNDAMENTO](https://github.com/qimono-repos/fundamento),
the policies of Qimono (TM). Read its `AGENTS.md` first.
If the human says "TS" or "troubleshooting", follow policy P10 at once.
Project knowledge: [wiki/index.md](wiki/index.md).
