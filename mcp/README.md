# Connect an agent to featureloom over MCP

This page is for teams that use featureloom, and you need an account there. An agent reaches featureloom over MCP at one address. The transport is Streamable HTTP.

```
https://mcp.featureloom.com/mcp
```

The featureloom site is the source for every step. If this page and the site ever differ, the site is right.

## The quick way, from the app

In the featureloom app, open Integrations and press Connect console on the Your consoles card. Choose where you work with your assistant. The app then shows what that client needs, for example a button or a connect command. The tutorials show each case with screens.

- [Connect Claude Code with one command](https://featureloom.com/en/tutorials/connect-claude-code-with-one-command/)
- [Connect Codex with one command](https://featureloom.com/en/tutorials/connect-codex-with-one-command/)
- [Connect Claude in the app with one button](https://featureloom.com/en/tutorials/connect-the-claude-app-with-one-button/)
- [Connect Grok Build with one button](https://featureloom.com/en/tutorials/connect-grok-build-with-one-button/)
- [Connect Grok Build in the terminal by signing in through the browser](https://featureloom.com/en/tutorials/connect-grok-build-in-the-terminal-by-signing-in-through-the-browser/)
- [Connect Codex in the ChatGPT app](https://featureloom.com/en/tutorials/connect-codex-in-the-chatgpt-app/)

## Sign-in in the browser, no secret in the command

The [MCP page of the site](https://featureloom.com/en/integrations/mcp/) shows these commands. They carry no secret, and you sign in in your browser. Take the one for your client.

For Claude Code.

```
# Claude Code, then /mcp inside it
claude mcp add --scope user --transport http featureloom \
  https://mcp.featureloom.com/mcp
```

For Codex.

```
# Codex
codex mcp add featureloom \
  --url https://mcp.featureloom.com/mcp
```

For Grok Build in the terminal.

```
# Grok Build in the terminal, then /mcps inside it
grok mcp add --transport http featureloom \
  https://mcp.featureloom.com/mcp
```

This command alone opens no browser. Sign in to your Grok Build account first. Then go to your project's folder, run `grok` and open the list of MCP servers with `/mcps`. Select the featureloom row and press the i key. The sign-in opens in your browser, and there you press Connect. The steps with screens are in [Connect Grok Build in the terminal by signing in through the browser](https://featureloom.com/en/tutorials/connect-grok-build-in-the-terminal-by-signing-in-through-the-browser/).

## In an SSH session

In an SSH session no browser opens. There you use what the featureloom app shows for a terminal with no browser.

- For Claude Code, the connect command from the app needs no browser. See [Connect Claude Code with one command](https://featureloom.com/en/tutorials/connect-claude-code-with-one-command/).
- For Codex, it is the connect command with the secret. See [Connect Codex with a secret on a server with no browser](https://featureloom.com/en/tutorials/connect-codex-with-a-secret-on-a-server-with-no-browser/).
- For Grok Build in the terminal, it is the entry with the secret. See [Connect Grok Build with a secret on a computer with no browser](https://featureloom.com/en/tutorials/connect-grok-build-with-a-secret/).

## Another MCP client

Another MCP client can connect if it runs on your machine and supports OAuth sign-in. Add the server at the address above in it and sign in in your browser.

## Keep the secret out of your repository

A connect command or an entry with a secret works like the console's password.

- Don't paste it into a chat or a repository.
- Don't add an entry with a secret to the mcp.json file in a project folder. That file goes into the repository with the project, and your secret with it.
- If a secret ended up somewhere it should not be, press Reconnect in that console's row in the featureloom app. See [Your consoles: several at once, Reconnect and Disconnect](https://featureloom.com/en/tutorials/your-consoles-several-at-once-reconnect-and-disconnect/).
