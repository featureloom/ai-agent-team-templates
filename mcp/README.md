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
- [Connect the Cursor editor with one button](https://featureloom.com/en/tutorials/connect-the-cursor-editor-with-one-button/)
- [Connect Cursor CLI by signing in through the browser](https://featureloom.com/en/tutorials/connect-cursor-cli-by-signing-in-through-the-browser/)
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

For Cursor CLI the entry comes first. Open the file mcp.json in the .cursor folder of your home folder. If it isn't there, create it with this entry. It holds no secret, only the server's name and address.

```
{
  "mcpServers": {
    "featureloom": {
      "url": "https://mcp.featureloom.com/mcp"
    }
  }
}
```

If the file already lists other servers, add featureloom next to them, inside mcpServers. Then go to your project's folder, not your home folder itself, and run the sign-in command. Cursor CLI keeps a sign-in per folder.

```
# Cursor CLI, with the entry in ~/.cursor/mcp.json
agent mcp login featureloom
```

## In an SSH session

In an SSH session no browser opens. There you use what the featureloom app shows for a terminal with no browser.

- For Claude Code, the connect command from the app needs no browser. See [Connect Claude Code with one command](https://featureloom.com/en/tutorials/connect-claude-code-with-one-command/).
- For Codex, it is the connect command with the secret. See [Connect Codex with a secret on a server with no browser](https://featureloom.com/en/tutorials/connect-codex-with-a-secret-on-a-server-with-no-browser/).
- For Cursor, it is the entry with the secret. See [Connect Cursor with a secret on a computer with no browser](https://featureloom.com/en/tutorials/connect-cursor-with-a-secret/).

## Another MCP client

Another MCP client can connect if it runs on your machine and supports OAuth sign-in. Add the server at the address above in it and sign in in your browser.

## Keep the secret out of your repository

A connect command with a secret works like the console's password.

- Don't paste it into a chat or a repository.
- Don't add an entry with a secret to the mcp.json file in a project folder. That file goes into the repository with the project, and your secret with it.
- If a secret ended up somewhere it should not be, press Reconnect in that console's row in the featureloom app. See [Your consoles: several at once, Reconnect and Disconnect](https://featureloom.com/en/tutorials/your-consoles-several-at-once-reconnect-and-disconnect/).
