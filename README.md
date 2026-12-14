# local-designer

A local-only Next.js app for drafting wireframes with a local model served by
Ollama. It is for anyone who wants to sketch a design system and pages without
sending anything to a hosted service.

A design is a project made of a design system (colour and font tokens plus a
shared React components file) and pages built from those components. Every
change is saved as a new version, so history is kept.

## Requirements

- [Bun](https://bun.sh) (the lockfile is `bun.lock`; tested with 1.3.14)
- [Ollama](https://ollama.com) running locally with at least one chat model
  installed. The app talks to its Anthropic-compatible `/v1/messages` endpoint.

`package.json` has no `engines` field.

## Install

```sh
git clone https://github.com/jorden-parker/local-designer.git
cd local-designer
bun install
```

## Run

```sh
bun run dev
```

The server binds to `127.0.0.1:4490` only. On start it prints a link with a
single-use sign-in code; open that link to get a session cookie. Without it,
requests are rejected.

For a production build, run `bun run build` then `bun run start` (same host and
port).

## Usage

- Create a design from a short brief. The app drafts the design system, then the
  first page.
- Pick a model from the picker, add pages, and ask for changes in plain language
  to the system or to a page.
- Select one element in the preview and change only that element.
- Open any earlier version, or restore it as a new version.
- Export a handoff zip (tokens, theme, components, pages, brief), or a prompt
  for Claude Code.

Designs are stored as JSON files in `~/.local/share/local-designer/designs`.
Generated code runs in a sandboxed iframe.

## Configuration

All optional. Names only:

- `LOCAL_DESIGNER_LLM_URL` or `OLLAMA_HOST`: Ollama base URL
- `LOCAL_DESIGNER_MODEL`: model to use by default
- `LOCAL_DESIGNER_LLM_TIMEOUT_MS`: model request timeout
- `LOCAL_DESIGNER_DESIGNS`: folder for saved designs
- `LOCAL_DESIGNER_TOKEN_FILE`: path of the access token file
- `LOCAL_DESIGNER_SIGN_IN_FILE`: path of the sign-in code file

## Development

```sh
bun run test         # vitest with coverage
bun run typecheck    # tsc --noEmit
bun run lint         # eslint
bun run build        # builds the preview bundle, then next build
bunx fallow          # dead-code and health check
.claude/verify       # tests, typecheck, lint and fallow in one go
```

`public/preview/main.js` is gitignored; `bun run dev` and `bun run build` create
it, or run `bun run build:preview`. Commits must follow Conventional Commits
(checked by commitlint); the pre-commit hook runs lint-staged, the typecheck and
the tests. Implementation plans are in `plans/`.
