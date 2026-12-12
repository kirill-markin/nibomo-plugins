# Publishing Nibomo plugins

Publishing workflows, credential-handling release tools and operator instructions live in the main app repository, [flashcards-open-source-app](https://github.com/kirill-markin/flashcards-open-source-app/blob/main/docs/plugin-publishing.md), to keep them outside the plugin source scanned by Anthropic.

## Claude directory source

- Keep the existing Claude directory listing pointed at the repository root on `main`. The portal scans every tracked file there.
- Keep contributor instructions in this document. The directory restricts `CLAUDE.md`, `CLAUDE.local.md`, `AGENTS.md`, and `.claude/rules/` in source from unverified organizations.
- Use only Markdown, UTF-8 text, JSON, YAML, PNG, JPEG, GIF, and WebP. Keep text UTF-8 without shebangs or NUL bytes. Keep programs and package-manager configuration out of the scanned tree, including packaging tools and Executor code, which belong in `kirill-markin/flashcards-open-source-app`.
- Keep the shared checkout action and pin validator in `kirill-markin/flashcards-open-source-app`. Call the core action from this repository’s CI at a full commit SHA and run the validator without credential access.
- Use configuration keys the Claude directory supports and keep `.mcp.json` on the hosted HTTPS endpoint `https://mcp.nibomo.com/mcp`. Omit extra dependency fields from Claude configuration and preserve listing metadata the portal marks no-action.
- In the portal’s Versions / Review record, confirm the exact updated `main` commit clears `LOCAL_CODE_FILE_TYPE`, `LOCAL_CODE_UNKNOWN_KEY`, and the credential-forwarding hold. `claude plugin validate .` covers only part of the directory checks.

## Publishing procedures

- <a id="shared-source-and-package-formats"></a>[Shared source and package formats](https://github.com/kirill-markin/flashcards-open-source-app/blob/main/docs/plugin-publishing.md#shared-source-and-package-formats)
- <a id="release-source-and-durable-packages"></a>[Release source and durable packages](https://github.com/kirill-markin/flashcards-open-source-app/blob/main/docs/plugin-publishing.md#release-source-and-durable-packages)
- <a id="mcp-registry"></a>[MCP Registry](https://github.com/kirill-markin/flashcards-open-source-app/blob/main/docs/plugin-publishing.md#mcp-registry)
- <a id="anthropic"></a>[Anthropic](https://github.com/kirill-markin/flashcards-open-source-app/blob/main/docs/plugin-publishing.md#anthropic)
- <a id="openai"></a>[OpenAI](https://github.com/kirill-markin/flashcards-open-source-app/blob/main/docs/plugin-publishing.md#openai)
- <a id="executor"></a>[Executor](https://github.com/kirill-markin/flashcards-open-source-app/blob/main/docs/plugin-publishing.md#executor)
- <a id="google"></a>[Google](https://github.com/kirill-markin/flashcards-open-source-app/blob/main/docs/plugin-publishing.md#google)
- <a id="public-listings"></a>[Public listings](https://github.com/kirill-markin/flashcards-open-source-app/blob/main/docs/plugin-publishing.md#public-listings)
- <a id="real-workflow-verification"></a>[Real workflow verification](https://github.com/kirill-markin/flashcards-open-source-app/blob/main/docs/plugin-publishing.md#real-workflow-verification)

Consumer installation and account connection instructions remain in the [plugin README](../README.md#get-started) and [Executor README](https://github.com/kirill-markin/flashcards-open-source-app/blob/main/apps/executor/README.md#install-and-connect).
