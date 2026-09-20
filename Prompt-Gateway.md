# Prompt Gateway

> A local-first Chrome side panel for prompts, chats, workspaces, and AI-assisted workflows.

[![CI](https://github.com/so7ob-tech/prompt-gateway/actions/workflows/ci.yml/badge.svg)](https://github.com/so7ob-tech/prompt-gateway/actions/workflows/ci.yml) [![Latest release](https://img.shields.io/github/v/release/so7ob-tech/prompt-gateway?display_name=tag)](https://github.com/so7ob-tech/prompt-gateway/releases)

## What is Prompt Gateway?

Prompt Gateway gives you a focused workspace for managing reusable prompts while you browse. It keeps your prompt library, project context, chat registry, usage history, and backup tools together in Chrome's side panel.

The extension is **local-first**: your data remains in the browser by default, with optional Google Drive App Data synchronization when you explicitly enable it.

## Why use it?

AI workflows become difficult to maintain when prompts are scattered across notes, documents, and chat history. Prompt Gateway turns those fragments into a searchable library and connects them to the projects where they are used.

## Core capabilities

### Prompt library

Create, edit, tag, favorite, search, and version reusable prompts. Prompt versions preserve the evolution of an instruction without duplicating the prompt itself.

### Workspaces

Organize prompts and chats by client, project, or workflow. A prompt can belong to multiple workspaces, so your data stays reusable and consistent.

### Chat context

Register relevant chats with their page URL, title, provider, and local notes. Prompt Gateway supports ChatGPT, Claude, and a Generic Mode for other websites.

### Composer actions

Insert a selected prompt into a supported composer, or use Insert & Send when the current website supports the action. The extension fails safely when it cannot identify a compatible composer.

### Activity and usage

Review usage and interaction history in the current workspace. This makes it easier to understand which prompts are valuable and where they are used.

### Backup and synchronization

Export and import versioned JSON backups. Google Drive synchronization is optional and stores one private application-data file in Drive's `appDataFolder`; it does not access ordinary Drive files or folders.

### Focused interface

Use the Arabic RTL interface, light and dark themes, and a compact side-panel workflow that stays close to the current page.

## Quick start

1. Download the latest package from [Releases](https://github.com/so7ob-tech/prompt-gateway/releases).
2. Open `chrome://extensions` and enable **Developer mode**.
3. Choose **Load unpacked** and select the extracted `dist/` directory.
4. Open a supported AI chat website and launch Prompt Gateway from the Chrome side panel.
5. Create a prompt or workspace, then try inserting it into the current composer.

For local development, see [Development](https://github.com/so7ob-tech/prompt-gateway/wiki/Development).

## Data and privacy

Prompt Gateway stores prompts, chats, workspaces, settings, usage records, and interaction history in browser storage by default. It has no application backend, advertising, or analytics layer. Google Drive is an optional user-initiated synchronization feature.

Read the [Privacy and permissions guide](https://github.com/so7ob-tech/prompt-gateway/wiki/Privacy-and-permissions) before enabling cloud synchronization.

## Project links

- [Source repository](https://github.com/so7ob-tech/prompt-gateway)
- [Issues](https://github.com/so7ob-tech/prompt-gateway/issues)
- [Pull requests](https://github.com/so7ob-tech/prompt-gateway/pulls)
- [Releases](https://github.com/so7ob-tech/prompt-gateway/releases)
- [Chrome Web Store publishing guide](https://github.com/so7ob-tech/prompt-gateway/wiki/Publishing)

## Current release

The workspace feature is available in the `v0.3.1` release line. Continuous integration runs the build and test suite on pull requests targeting `develop` and `main`.

## Contributing

Please open an issue before substantial changes, keep changes focused, run `npm test` and `npm run build`, and submit a pull request to `develop`.

Prompt Gateway is an independent project and is not affiliated with OpenAI, Anthropic, Google, ChatGPT, or Claude.