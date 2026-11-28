# Use Chess Puzzles with your assistant

Practice chess tactics one move at a time with rated Lichess puzzles, graduated hints and a daily challenge.

## ChatGPT and Codex

[Download the ChatGPT and Codex package](https://raw.githubusercontent.com/OpZero-sh/chess-puzzles-plugin/downloads/chess-puzzles.zip). It includes the product skills, remote connection and product icon.

For a publisher or developer setup, open the OpenAI developer dashboard, choose **Upload plugin**, upload the one-connection ZIP and connect the declared MCP endpoint. People with an existing directory listing can install it directly in ChatGPT. Chess Puzzles is OAuth-protected: select OAuth and complete the OpZero browser sign-in, where you can also create a free account. The builder is not in this repository. To rebuild the archives, clone [OpZero-sh/plugins](https://github.com/OpZero-sh/plugins) beside this checkout and run `python3 ../plugins/tools/build_openai.py dist` from this checkout.

[OpenAI package guide](https://developers.openai.com/plugins/build/plugins) · [Upload and connection setup](https://developers.openai.com/plugins/deploy/submission)

## Claude

In Claude Code run `/plugin marketplace add OpZero-sh/plugins`, then `/plugin install chess-puzzles@opzero`. In Claude chat or Cowork, add the OpZero marketplace if available to your account and connect the services in the installed plugin’s **Connectors** tab. Connecting opens the OpZero sign in; a free OpZero account is required.

## Grok Build

From a checkout of this repository, run `grok plugin validate .` and `grok plugin install .`. View installed capabilities with `grok plugin details chess-puzzles`. Grok Build reads the Claude-compatible plugin, its skills and MCP configuration. [Grok Build plugins](https://docs.x.ai/build/features/skills-plugins-marketplaces)

## Grok API

Preview a request locally with Python 3. The example script is not in this repository. Clone [OpZero-sh/plugins](https://github.com/OpZero-sh/plugins) beside this checkout and run the command below from this checkout. Add `XAI_API_KEY` in your environment and omit `--dry-run` to send it. Use `--model` to select a model enabled for your account. The example requests a focused set of product tools; its tool list is in [grok-servers.json](integrations/grok-servers.json).

The service requires a signed-in OpZero user. Obtain a current end-user OAuth access token for it in your application's sign-in flow and supply the unprefixed token in `CHESS_PUZZLES_ACCESS_TOKEN`. Your application manages consent, refresh and storage. The example attaches the token only to this MCP server.

```sh
python3 ../plugins/tools/grok_example.py --dry-run 'Give me a mate-in-two around 1500. Wait for my move before giving me a hint.'
```

[Remote MCP tools in the xAI API](https://docs.x.ai/developers/tools/remote-mcp)

## Muse Code

From the repository root, validate and install the native plugin. Approve its MCP connection, then start a new Muse session.

```sh
muse plugins validate .
muse plugins install .
muse plugins approve chess-puzzles
```

The connection needs a signed-in OpZero account. Merge the entries from [the settings fragment](integrations/muse-settings.json) into your existing `$XDG_CONFIG_HOME/muse/settings.json` (normally `~/.config/muse/settings.json`). Preserve the rest of your settings and use `schema_version: 1`. Start a fresh process and complete the browser sign-in.

```sh
muse mcp login chess-puzzles
```

[How Muse handles OAuth](https://meta-models.github.io/muse-code-sdk/next/guides/extend/mcp-servers/)

[Muse Code plugins](https://meta-models.github.io/muse-code-sdk/next/guides/plugins/reference/manifest/)
