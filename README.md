# Alexein AI for Antigravity

Gives your Antigravity agents your [Alexein](https://alexein.ai) memory: they search what you have told Alexein before
answering, and save what they learn as you work, so the next session, and your other apps, pick up where this one
left off.

## One memory across your AI tools

Alexein is your own memory, not your agents's. Connect it to the other AI tools you use too (Claude, ChatGPT,
Cursor, GitHub Copilot and more) and they all share it: a preference you mention in one, a decision you make in
another, or a detail about your project is there for your agents the next time it matters, and the other way round.
It also holds what you chose to connect to Alexein, such as Slack, GitHub or email, so answers can come from your
team's conversations and past decisions, not only this chat.

## Install

```
agy plugin install https://github.com/Alexein-AI/antigravity-plugin
```

When Antigravity first connects to Alexein, it opens Alexein's sign-in in your browser. Sign in (or create a free
account at [memory.alexein.ai](https://memory.alexein.ai)), choose what the agent may do (read only, or read and
save), and select **Allow**. No API key is needed.

## What it adds

One MCP server, `memory` (shown as `alexein-ai_memory`), at `https://api.alexein.ai/v1/mcp`. Its tools search your
memory, open what it holds, and save new facts; the full list is at
[docs.alexein.ai/mcp/tools](https://docs.alexein.ai/mcp/tools).

Everything saved can be seen, downloaded and erased in the Alexein app, under **My memory**. To disconnect, remove the
plugin, or disconnect Antigravity in the Alexein app under **AI assistants**.

## Help

[docs.alexein.ai/mcp](https://docs.alexein.ai/mcp) · zainali@alexein.ai · [Privacy](https://alexein.ai/legal/privacy) ·
[Terms](https://alexein.ai/legal/terms)

## Recall and saving sessions

The plugin also adds hooks for the Antigravity CLI (`hooks.json`) and an always-on rule, `rules/AGENTS.md`, with the note on how to use the memory tools, and a skill, `alexein-memory` (`skills/alexein-memory/SKILL.md`), with the whole of it. Until they are signed in they only keep that rule; nothing is read or sent.

They need the plugin signed in to your Alexein account. The first time a session starts without it, your
browser opens Alexein's sign-in, where you choose **Allow**; nothing is copied or pasted. If you leave it, it
opens again at most once a day, three times in all; after **Cancel** it never opens by itself again, and
`node <plugin>/scripts/alexein_hooks.mjs run antigravity sign-in` opens it whenever you like. The key it makes is a
personal key labelled **Antigravity · your computer's name** (**Antigravity · signed in with a code** when it was signed in with
a code, below), listed under **My memory › Personal keys**, and kept in
`~/.alexein/hooks/antigravity/`, readable only by you. Instead, a key of your own can go in `ALEXEIN_API_KEY` (a personal
key from **My memory › Personal keys**, **Read and write**; or `api_key` in `~/.config/alexein/hooks.json`). It is used
only once Alexein says it is a personal key: a project's key (the one your own app uses) would save your sessions
to an app user of that project. With a self-hosted `ALEXEIN_API_URL`, the sign-in opens only once
`ALEXEIN_CONSOLE_URL` names that Alexein's app.

Signed in, or with a key:

- **Profile.** Each session starts with what your memory always holds about you: how you asked to be helped,
  how you write, what you taught an assistant, and what is true now, up to about 2,000 tokens. It waits at most
  2 seconds, and it is free on every plan. `ALEXEIN_SESSION_PROFILE=0` turns it off.
- **Recall.** The first message of each session is looked up in your memory and the best matches are added as
  context before the model is called. A later message that turns to a new topic is looked up too, and a reply that ends by asking you something memory may hold is sent back once, so the agent looks first. Each adds only what bears on what was asked, at most about 600 tokens, waits at most 2.5 seconds, and counts as one retrieval on your plan.
- **Saving sessions.** What you ask and the agent's final replies are saved to your memory, with the names of files
  changed and commands run (never their contents or output), five exchanges at a time. Anything that looks like a
  password, key or token is removed first. `ALEXEIN_CAPTURE=false` keeps recall and saves nothing.

`ALEXEIN_RECALL_EVERY_PROMPT=0` turns off the lookup of later messages and `ALEXEIN_ASK_CATCH=0` the check before asking. With `ALEXEIN_RECALL_BEFORE_EDIT=1`, the first edit of a file also brings what memory holds about it (the search names the file and up to six names from the edit, never the file's contents) before the model's next step. `ALEXEIN_SIGN_IN=0` keeps the sign-in from ever opening a browser. Then, as in CI or over SSH, `run antigravity sign-in` prints an address to open in a browser on any computer, and the page shows a code to give back with the command it prints; the key is labelled **Antigravity · signed in with a code**. A `BROWSER` set in the environment is what opens the browser.

`node <plugin>/scripts/alexein_hooks.mjs run antigravity pause` (or `resume`, `status`) turns this off and on. The
hooks need [Node.js](https://nodejs.org) 20 or later on your `PATH`; they are the same script as the Claude Code
plugin's
([claude-plugins](https://github.com/Alexein-AI/claude-plugins)).
