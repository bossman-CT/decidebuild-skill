# DecideBuild skill for Claude Code

Your coding agent often hits a question that only your client can answer: a business rule, a price, a wording, a layout. [DecideBuild](https://decidebuild.com) sends that question to your client's phone. The client taps an answer, and your agent continues. You review each round before the client sees it, and you keep a record of every decision.

This repository holds the Claude Code skill. The skill tells Claude Code when to ask the client, how to write a good round of questions, and how to pick up the answers later. DecideBuild itself is a hosted service at [decidebuild.com](https://decidebuild.com), free during the beta.

## What your agent can do

The DecideBuild MCP server gives your agent these tools:

| Tool | What it does |
|---|---|
| `ask_client` | Sends business questions, with choices and a suggested answer, for your review and then to the client. |
| `get_answers` | Reads the client's answers. |
| `propose_changes` | Sends finished changes, with before and after screenshots, for client sign-off. |
| `get_changes` | Reads the sign-off, or the client's requests for more changes. |
| `post_demo` | Shares a demo link with the client. |
| `list_rounds` | Lists the open and answered rounds. |

## Set up

1. Sign up at [decidebuild.com](https://decidebuild.com) and confirm your email address.
2. Open **Settings → API keys** and create a key.
3. Choose one way to connect: the plugin (A) or a manual setup (B). Do not use both, or you get two `decidebuild` servers.

### A. The Claude Code plugin (recommended)

The plugin installs the skill and connects the MCP server in one step.

1. Put your key in the environment variable `DECIDEBUILD_API_KEY`, then start a new terminal. On Windows (PowerShell), run `setx DECIDEBUILD_API_KEY "<your key>"`. On macOS or Linux, add `export DECIDEBUILD_API_KEY="<your key>"` to your shell profile.
2. In Claude Code, run:

   ```
   /plugin install decidebuild --marketplace bossman-CT/decidebuild-skill
   ```

   On older Claude Code versions, run these two commands instead:

   ```
   /plugin marketplace add bossman-CT/decidebuild-skill
   /plugin install decidebuild@decidebuild
   ```

3. Check the install. Run `/mcp` and look for the `decidebuild` server as connected. If it does not connect, check that `DECIDEBUILD_API_KEY` is set in the terminal that starts Claude Code.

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

The skill keeps round ids in `.decidebuild/rounds.json` in your project. The file holds the client's email address, so add `.decidebuild/` to your `.gitignore`.

## Other agents

The MCP server should work with any agent that connects to a remote MCP server with an `Authorization: Bearer <key>` header. Only Claude Code is tested so far. This skill is for Claude Code only.

## Feedback

DecideBuild is in a free beta. Open an issue in this repository with a bug, a question or an idea.

## License

The skill in this repository is under the MIT License. See `LICENSE`. The DecideBuild service is not open source.
