# Cheatsheets

[Browse](#browse) · [Utilities](#utilities) · [Utility Commands][utility-commands] ·
[Install Scripts][install-script] · [AGENTS.md][agents-md]

Personal knowledge base of CLI cheatsheets, operational guides, design system specs, starter stacks, and standalone scripts for quick lookup and direct reuse. Everything is plain Markdown or self-contained code, with no build step or project-wide package install.

## Browse

| Directory                  | Contents                                                                                                                                         |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`commands/`](commands/)   | CLI reference sheets for `ffmpeg`, ImageMagick, Linux, `cwebp`, web dev, and local utility scripts.                                              |
| [`guides/`](guides/)       | Step-by-step guides for Coolify, Linux, Windows/SSH, VeraCrypt, CSS gradients, and 3D mesh cleanup.                                              |
| [`utilities/`](utilities/) | Standalone Bash, Python, and browser JavaScript helpers with per-script dependencies.                                                            |
| [`designs/`](designs/)     | Design specs (`DESIGN.md` with YAML tokens): [Aether][design-aether], [Technical Precision][design-precision], [Terminal Dark][design-terminal]. |
| [`stacks/`](stacks/)       | Starter stack checklists for [Hono][stack-hono], [Next.js][stack-nextjs], and [SvelteKit][stack-sveltekit].                                      |

## Utilities

Scripts in [`utilities/`](utilities/) are self-contained and document their external tools or Python packages in their header comments (such as `ffmpeg`, `cwebp`, ImageMagick `magick`, `docker`, `sirikali`, or `uv`). Run a script directly from the repository to check its usage:

```bash
./utilities/bash/video-size --help
bash utilities/bash/coolify-recovery --help
python3 utilities/python/cmyk-screen.py --help
```

| Directory                                        | Scripts                                                                                                                             |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| [`utilities/bash/`](utilities/bash/)             | `calculate-races`, `coolify-recovery`, `dev-cleanup`, `lockbox`, `video-size`, `webp-resize` (Bash).                                |
| [`utilities/python/`](utilities/python/)         | `cmyk-screen.py`, `hexagonal-position-calculator.py`, `restrict.py`, `skull-teeth-replace.py` (`uv run --script`), `stl-destep.py`. |
| [`utilities/javascript/`](utilities/javascript/) | `utils.js` — dependency-free DOM/UI helper functions for browser code.                                                              |

- See [Utility Commands][utility-commands] for common invocations; specialized scripts also have companion guides in [`guides/`](guides/).
- Follow [Install a Script as a Terminal Command][install-script] to install a script into `/usr/local/bin`.

[utility-commands]: commands/utilities.md
[install-script]: guides/install-script-as-command.md
[agents-md]: AGENTS.md
[design-aether]: designs/aether/DESIGN.md
[design-precision]: designs/technical-precision/DESIGN.md
[design-terminal]: designs/terminal-dark/DESIGN.md
[stack-hono]: stacks/hono.md
[stack-nextjs]: stacks/nextjs.md
[stack-sveltekit]: stacks/sveltekit.md
