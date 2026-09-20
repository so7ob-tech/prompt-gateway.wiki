# Prompt Gateway

> A local-first Chrome side panel for prompts, chats, workspaces, and AI-assisted workflows.

[![CI](https://github.com/so7ob-tech/prompt-gateway/actions/workflows/ci.yml/badge.svg)](https://github.com/so7ob-tech/prompt-gateway/actions/workflows/ci.yml) [![Releases](https://img.shields.io/github/v/release/so7ob-tech/prompt-gateway?display_name=tag)](https://github.com/so7ob-tech/prompt-gateway/releases)

Prompt Gateway helps you build a reusable prompt library, connect prompts to projects, keep chat context close at hand, and review how your library is used. It works from Chrome's side panel and stores data locally by default.

## Explore the Wiki

- [Development](Development) — local setup, project structure, testing, and contribution workflow.
- [Privacy and permissions](Privacy-and-permissions) — local storage, Google Drive synchronization, and permission explanations.
- [Publishing](Publishing) — versioning, release promotion, Chrome Web Store uploads, and publishing automation.
- [Full product overview](Prompt-Gateway) — features, quick start, and project links.

## Start here

1. Download a release from [GitHub Releases](https://github.com/so7ob-tech/prompt-gateway/releases).
2. Open `chrome://extensions` and enable **Developer mode**.
3. Select **Load unpacked** and choose the extracted `dist/` directory.
4. Open a supported AI chat website and launch the extension from the Chrome side panel.

The current release line is `v0.3.1`. Pull requests targeting `develop` and `main` are validated automatically by GitHub Actions.