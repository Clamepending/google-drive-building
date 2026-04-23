# Google Drive Building

Repo-first BuildingHub package for Google Drive.

Search Docs, Sheets, Slides, and shared project files when the host agent supports it.

This package mirrors the reviewed BuildingHub manifest for `google-drive`. Installing the building contributes setup guidance, Agent Town placement metadata, and agent-facing capability notes only. It does not grant credentials, run service actions, or install executable code from this repository.

## What It Connects

- Available to host agents with the Google Drive connector enabled. Vibe Research does not inject Drive tools into local terminal agents.
- Tool surface: `MCP`
- Tool surface: `CLI`
- Tool surface: `Google Drive MCP`
- Endpoint: `Google Drive MCP`
- Capability: `MCP`
- Capability: `CLI`
- Capability: `Google Drive MCP`

## Setup Expectations

1. Connect the MCP: Authorize Drive in the host agent that will use this building.
2. Name the source: Tell agents which folders, docs, or sheets are relevant.
3. Local agents: Configure Google Drive in the local CLI/provider separately if a terminal agent needs direct access.

## Safety Notes

- Keep secrets, tokens, private keys, account IDs, local-only data, transcripts, screenshots, and private user content out of this package repository and the BuildingHub catalog.
- Treat this repository as declarative metadata. Executable helpers belong in separately reviewed integrations.
- No secret setup variables are declared in this manifest.

## Source Files

- `buildinghub/building.json` is the source manifest submitted to BuildingHub.
- `assets/thumbnail.svg` is the catalog thumbnail.
- `docs/review-notes.md` records the review checklist for this version.


