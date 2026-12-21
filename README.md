**English** · [Türkçe](README.tr.md)

# session-cleanup

A skill for AI agents that finds the temporary files and debug code left behind by a session and cleans them up once you approve.

When you code or do research with an agent, throwaway scripts, logs, downloaded PDFs, old drafts and forgotten `console.log` lines pile up. Instead of spelling them out at the end of every session, just say "clean up the session".

## What it does
1. Works out what has to stay: code, reports, data.
2. Looks for temporary files, backups, intermediate data and debug code.
3. Shows what it found as a numbered list, with a reason for each item.
4. Cleans up only what you approve and sums up the result.

Example list:

```
To remove
  1. debug_api.py          2 KB    one-off test script
  2. .scratch/paper.pdf    4 MB    its link is in the references

Code cleanup
  3. src/api.ts:42                 console.log added for debugging

Not sure
  4. notes.md              1 KB    unclear who created it
```

The skill is written in English, but the agent is told to answer in your language.

## Safety rules
These are instructions to the agent, not a technical lock. Read the list before you approve it.

- Nothing is removed until you approve the list.
- Files go to the trash; they are not permanently deleted.
- Files of uncertain origin are listed separately and stay unless you pick them.
- `.env` files, keys, databases and settings are left alone.
- Git commands that could wipe out uncommitted work are not used.

## Installation
**Claude Code** (macOS and Linux):

```bash
git clone https://github.com/ArdaNogay/session-cleanup.git ~/.claude/skills/session-cleanup
```

Start a new session. When the work is done, say "clean up the session" or type `/session-cleanup`.

To update:

```bash
git -C ~/.claude/skills/session-cleanup pull
```

**Codex, OpenCode, Gemini CLI and others:** The skill does not depend on any tool-specific command. See [USAGE.md](USAGE.md) for the steps.

To have the agent suggest a cleanup without being asked, also add the [standing rule](USAGE.md#2-add-the-standing-rule-recommended).

## Files
- [SKILL.md](SKILL.md): the instructions the agent reads
- [USAGE.md](USAGE.md): how to install, use and undo
- [README.tr.md](README.tr.md) and [KULLANIM.md](KULLANIM.md): the same documents in Turkish
