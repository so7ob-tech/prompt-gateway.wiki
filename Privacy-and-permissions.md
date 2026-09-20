# Privacy and permissions

Prompt Gateway is designed as a local-first extension. The browser remains the default place where application data is stored and processed.

## Data stored locally

The extension stores prompts, prompt versions, chats, workspaces, workspace relationships, settings, usage records, and interaction history in IndexedDB. Local data remains available without a Prompt Gateway account or remote backend.

## Google Drive synchronization

Google Drive synchronization is optional and starts only after the user explicitly chooses to connect an account. The extension uses the `https://www.googleapis.com/auth/drive.appdata` scope and stores one versioned synchronization file in Google's private `appDataFolder`. It does not read or modify ordinary Drive files and folders.

Disconnecting Google Drive stops synchronization and clears the cached authentication token. Local data remains in the browser until the user removes it.

## Permissions

| Permission | Why it is needed |
| --- | --- |
| `sidePanel` | Displays the Prompt Gateway interface in Chrome's side panel. |
| `storage` | Persists settings and browser preferences. |
| `activeTab` | Supports user-requested actions on the active page. |
| `scripting` | Supports prompt insertion into compatible composers. |
| `contextMenus` | Provides optional prompt actions in the browser context menu. |
| `tabs` | Reads the current page URL and title for chat context. |
| `identity` | Handles optional Google authentication for Drive synchronization. |
| `<all_urls>` | Supports current-page context and composer actions across supported websites. |

The extension does not include advertising, analytics, remote code, or a separate application backend. It does not sell user data or use it for advertising, credit, lending, or insurance decisions.

## Provider access

The provider adapters inspect only the current page structures needed for supported composer actions. If a compatible composer cannot be identified, the extension fails safely instead of modifying arbitrary page content.

For the complete public policy, see the repository's privacy documentation when available.

## Security guidance

Do not share exported backup files if they contain confidential prompts or interaction notes. Never place Google OAuth refresh tokens, client secrets, or GitHub Actions secrets in the repository.

## Related documentation

- [Home](https://github.com/so7ob-tech/prompt-gateway/wiki/Prompt-Gateway)
- [Development](https://github.com/so7ob-tech/prompt-gateway/wiki/Development)