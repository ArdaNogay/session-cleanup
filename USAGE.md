**English** · [Türkçe](KULLANIM.md)

# How to use session-cleanup

This skill lists the temporary files and debug code created during an agent session and moves the files you approve to the trash.

## 1. Install (once)
For Claude Code, the quickest way is the one-line command in the [README](README.md#installation). To install by hand, put `SKILL.md` in a folder named `session-cleanup` and copy that folder to your tool's skills directory.

- **Claude Code, all projects:** `~/.claude/skills/session-cleanup/SKILL.md`
- **Claude Code, one project:** `<project>/.claude/skills/session-cleanup/SKILL.md`
- **Codex, OpenCode, Gemini CLI, Antigravity:** Check the tool's current documentation for the location of its skills folder. If it does not support skills, paste everything in `SKILL.md` except the `---` block at the top into the tool's instruction file.
- **Web chats (claude.ai, ChatGPT, Gemini):** If the agent cannot access the files on your computer, it can only list candidates. You do the deleting.

## 2. Add the standing rule (recommended)
To avoid having to remember the cleanup every time, add this text to your instruction file:

```
## Temporary files
- Write temporary, trial, downloaded and intermediate files to the .scratch/ folder.
- Put final outputs in their proper place in the project.
- When finished work has left temporary files behind, briefly suggest cleanup candidates with the session-cleanup skill, without being asked. Never delete anything without my approval.
```

- **Claude Code:** `CLAUDE.md` (`~/.claude/CLAUDE.md` for all projects)
- **Codex and OpenCode:** `AGENTS.md`
- **Gemini CLI:** `GEMINI.md`

In projects that use git, add these to `.gitignore`:

```
.scratch/
.session-trash/
```

The agent may occasionally skip this rule. If it does, just say "clean up the session".

## 3. Use
Say "clean up the session", "remove the temp files" or "wrap up the session". In Claude Code you can also type `/session-cleanup`.

The agent shows a numbered list with up to five groups:

1. **To remove:** Leftovers that were definitely created in this session.
2. **Code cleanup:** Debug lines, commented-out code and similar.
3. **Processes and git items:** Servers still running, stashes, worktrees, experimental branches.
4. **Not sure:** Items whose owner or purpose is unclear.
5. **From earlier sessions:** Folders left in `.scratch/` by earlier work, with their date and task.

Example replies:
- "apply": Handles group 1 and the code cleanup.
- "2, 5 and 7": Handles only those numbers.
- "code only": Leaves the files alone.
- "cancel": Does nothing.

Items in groups 3, 4 and 5 stay as they are unless you give their numbers.

## 4. Undo
Files go to the system trash or, if there is no trash command, to the project's `.session-trash/` folder. You can restore them from there. The agent never empties the trash; disk space is freed when you empty it.

## 5. Tips
- Run the cleanup right before you commit.
- Ask for it in the session that did the work. A new session knows only what the `SESSION.md` record in each `.scratch/` task folder says; files without a record end up in "Not sure".
- If a folder should always stay, say so in your instruction file: "Do not touch the `data/raw/` folder."
