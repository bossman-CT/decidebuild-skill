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
| `create_image_upload_link` | Makes a link that uploads one screenshot. The link works one time, for 10 minutes. |
| `get_image` | Opens an image, for example a picture that the client added to an answer. |

## Set up

1. Sign up at [decidebuild.com](https://decidebuild.com) and confirm your email address.
2. Choose one way to connect: the plugin (A) or a manual setup (B). Do not use both, or you get two `decidebuild` servers.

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

2. Run `/mcp`, open the `decidebuild` server and sign in. Your browser opens decidebuild.com.
3. Check the workspace name on the page, then select **Allow**.
4. Check the install. Run `/mcp` again and look for the `decidebuild` server as connected.

You need no API key. To stop the access, open **Settings → API keys** on decidebuild.com and remove the app.

### B. Manual setup

1. Run this command in a terminal:

   ```
   claude mcp add --transport http --scope user decidebuild https://decidebuild.com/mcp
   ```

2. Copy the `decidebuild` folder from this repository to one of these places:
   - For all your projects: `~/.claude/skills/decidebuild/` (on Windows: `%USERPROFILE%\.claude\skills\decidebuild\`)
   - For one project: `<project>/.claude/skills/decidebuild/`
3. Start Claude Code, run `/mcp`, open `decidebuild` and sign in. Select **Allow** on the page that opens.
4. Check the install. Ask "What skills do you have?". The answer lists `decidebuild`.

### Where a browser sign-in is not possible

On a server or in a CI job, use an API key. Create a key under **Settings → API keys** on decidebuild.com. The page shows a `claude mcp add` command with your key in it. Use that command in step 1 of the manual setup, and do not sign in.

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

- **To decidebuild.com, through the MCP server:** the questions, changes and demo links that your agent writes, the project name, and your client's name and email address. Claude Code sends the access token from your sign-in with each call.
- **To decidebuild.com, with `curl`:** the screenshots that your agent attaches to a question or a change. Each upload uses its own link, which works one time. The skill reads no key and no environment variable.
- **To your client, by email from DecideBuild:** a link to the questions or the changes. Nothing goes to the client before you approve it on decidebuild.com.
- **On your computer:** `.decidebuild/rounds.json` in your project, with the round ids and the client's email address.

The skill has no hooks and no scripts, and it contacts no other server. The [Privacy page](https://decidebuild.com/Privacy) says what DecideBuild keeps and how to delete it.

## If something does not work

- **`/mcp` shows that `decidebuild` needs authentication:** open the server in `/mcp` and sign in again.
- **You updated from version 1.1 or older:** sign in one time, as in step 2. The plugin does not use your old API key now. If no other tool uses the key, revoke it under **Settings → API keys**.
- **You see two `decidebuild` servers:** you used both setups. Run `claude mcp remove decidebuild` to keep the plugin only.
- **A screenshot upload fails with 404:** the link expired or was used. Ask Claude Code to try again: it gets a new link.
- **The client got no email:** approve the round on decidebuild.com first, then ask the client to look in the spam folder.

## Other agents

The MCP server should work with any agent that connects to a remote MCP server with an `Authorization: Bearer <key>` header. Only Claude Code is tested so far. This skill is for Claude Code only.

## Feedback

DecideBuild is in a free beta. Open an issue in this repository with a bug, a question or an idea.

## License

The skill in this repository is under the MIT License. See `LICENSE`. The DecideBuild service is not open source.
