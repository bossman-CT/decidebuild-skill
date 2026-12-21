# DecideBuild skill for Claude Code

Your coding agent often hits a question that only your client can answer: a business rule, a price, a wording, a layout. [DecideBuild](https://decidebuild.com) sends that question to your client's phone. The client taps an answer, and your agent continues. You review each round before the client sees it, and you keep a record of every decision.

This repository holds the Claude Code skill. The skill tells Claude Code when to ask the client, how to write a good round of questions, and how to pick up the answers later. DecideBuild itself is a hosted service at [decidebuild.com](https://decidebuild.com), free during the beta.

## What your agent can do

The DecideBuild MCP server gives your agent these tools:

| Tool | What it does |
|---|---|
| `ask_client` | Sends business questions, with choices and a suggested answer, for your review and then to the client. |
| `get_answers` | Reads the client's answers. |
| `propose_changes` | Sends finished changes, with a demo link and before and after screenshots, for your review and then for client sign-off. |
| `get_changes` | Reads the sign-off, or the client's requests for more changes. |
| `list_rounds` | Lists the open and answered rounds. |

## Set up

1. Sign up at [decidebuild.com](https://decidebuild.com) and confirm your email address.
2. Open **Settings → API keys** and create a key.
3. Choose one way to connect: the plugin (A) or a manual setup (B). Do not use both, or you get two `decidebuild` servers.

### A. The Claude Code plugin (recommended)

The plugin installs the skill and connects the MCP server in one step.

1. In Claude Code, run:

   ```
   /plugin install decidebuild --marketplace bossman-CT/decidebuild-skill
   ```

   On older Claude Code versions, run these two commands instead:

   ```
   /plugin marketplace add bossman-CT/decidebuild-skill
   /plugin install decidebuild@decidebuild
   ```

2. Paste your API key when Claude Code asks for it. Claude Code keeps it in its credential store, not in a settings file.
3. Check the install. Run `/mcp` and look for the `decidebuild` server as connected.
4. Optional, for screenshots: also set the environment variable `DECIDEBUILD_API_KEY` to the same key. See "What it sends".

### B. Manual setup

1. On the API keys page, copy the `claude mcp add` command. Your key is already in it. Run it in a terminal.
2. Copy the `decidebuild` folder from this repository to one of these places:
   - For all your projects: `~/.claude/skills/decidebuild/` (on Windows: `%USERPROFILE%\.claude\skills\decidebuild\`)
   - For one project: `<project>/.claude/skills/decidebuild/`
3. Check the install. Start Claude Code, run `/mcp` and look for `decidebuild` as connected. Then ask "What skills do you have?". The answer lists `decidebuild`.
4. For screenshots, also set the environment variable `DECIDEBUILD_API_KEY` to the same key. The agent uploads images outside MCP, because a large image cannot go through the model as text.

## Use it

- Give Claude Code a feature request. When a decision belongs to the client, it calls `ask_client` and tells you that a round waits for your review.
- Review the round on decidebuild.com and approve it. The client gets an email with a link. The client needs no account.
- Later, say "check answers", or start a new session. Claude Code calls `get_answers` and continues.

Three requests to try:

- "Add a cancellation option to the booking page. Ask the client what they want before you build it."
- "Check answers from the client and continue the work."
- "List the changes you made today and send them to the client for sign-off."

The skill keeps round ids in `.decidebuild/rounds.json` in your project. The file holds the client's email address, so add `.decidebuild/` to your `.gitignore`.

## What it sends

- **To decidebuild.com, through the MCP server:** the questions, changes and demo links that your agent writes, the project name, and your client's name and email address. Claude Code sends your API key with each call.
- **To decidebuild.com, with `curl`:** the screenshots that your agent attaches to a question or a change. The same way, it downloads the images that your client adds. Only these commands read `DECIDEBUILD_API_KEY`. Without that variable, everything except images works.
- **To your client, by email from DecideBuild:** a link to the questions or the changes. Nothing goes to the client before you approve it on decidebuild.com.
- **On your computer:** `.decidebuild/rounds.json` in your project, with the round ids and the client's email address.

The skill has no hooks and no scripts, and it contacts no other server. The [Privacy page](https://decidebuild.com/Privacy) says what DecideBuild keeps and how to delete it.

## If something does not work

- **`/mcp` shows `decidebuild` as failed, with 401:** the API key is wrong or revoked. Create a new key under **Settings → API keys**, then run `/plugin`, open `decidebuild` and enter the new key.
- **You see two `decidebuild` servers:** you used both setups. Run `claude mcp remove decidebuild` to keep the plugin only.
- **A screenshot upload fails with 401:** set `DECIDEBUILD_API_KEY` and restart Claude Code.
- **The client got no email:** approve the round on decidebuild.com first, then ask the client to look in the spam folder.

## Other agents

The MCP server should work with any agent that connects to a remote MCP server with an `Authorization: Bearer <key>` header. Only Claude Code is tested so far. This skill is for Claude Code only.

## Feedback

DecideBuild is in a free beta. Open an issue in this repository with a bug, a question or an idea.

## License

The skill in this repository is under the MIT License. See `LICENSE`. The DecideBuild service is not open source.
