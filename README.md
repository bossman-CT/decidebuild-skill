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
2. Add the plugin to Claude Code. The [Getting started](https://decidebuild.com/GettingStarted) page shows each step.
3. Open the list of MCP servers in Claude Code, select `decidebuild` and sign in. Your browser opens decidebuild.com.
4. Check the workspace name on the page, then select **Allow**.

To stop the access, sign in to decidebuild.com, find **Connected apps** and remove Claude Code.

The [Getting started](https://decidebuild.com/GettingStarted) page also has a manual setup, and the steps for other coding agents.

## Use it

- Give Claude Code a feature request. When a decision belongs to the client, it calls `ask_client` and tells you that a round waits for your review.
- Review the round on decidebuild.com and approve it. The client gets an email with a link. The client needs no account.
- Later, say "check answers", or start a new session. Claude Code calls `get_answers` and continues.

Three requests to try:

- "Add a cancellation option to the booking page. Ask the client what they want before you build it."
- "Check answers from the client and continue the work."
- "List the changes you made today and send them to the client for sign-off."

The skill keeps round ids in `.decidebuild/rounds.json` in your project. The file holds the client's email address, so keep the `.decidebuild` folder out of your commits.

## What it sends

- **To decidebuild.com, through the MCP server:** the questions, changes and demo links that your agent writes, the project name, and your client's name and email address. Claude Code identifies you with your sign-in on each call.
- **To decidebuild.com, as a file upload:** the screenshots that your agent attaches to a question or a change. Each upload uses its own link, which works one time. The skill reads no key or password on your computer.
- **To your client, by email from DecideBuild:** a link to the questions or the changes. Nothing goes to the client before you approve it on decidebuild.com.
- **On your computer:** `.decidebuild/rounds.json` in your project, with the round ids and the client's email address.

The skill is text only, and it contacts no other server. The [Privacy page](https://decidebuild.com/Privacy) says what DecideBuild keeps and how to delete it.

## If something does not work

- **`decidebuild` needs a sign-in:** open the list of MCP servers in Claude Code, select `decidebuild` and sign in again.
- **You see two `decidebuild` servers:** you used the plugin and the manual setup. The [Getting started](https://decidebuild.com/GettingStarted) page shows how to remove one.
- **A screenshot upload fails with 404:** the link expired or was used. Ask Claude Code to try again: it gets a new link.
- **The client got no email:** approve the round on decidebuild.com first, then ask the client to look in the spam folder.

## Feedback

DecideBuild is in a free beta. Open an issue in this repository with a bug, a question or an idea.

## License

The skill in this repository is under the MIT License. See `LICENSE`. The DecideBuild service is not open source.
