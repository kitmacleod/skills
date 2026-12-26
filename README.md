# Skills

Skills for Claude. Each one is a folder with a `SKILL.md` file of instructions, which Claude follows when a task matches.

| Skill | What it does | Download |
|---|---|---|
| [github-pages-site](github-pages-site/SKILL.md) | Sets up, checks or standardises GitHub Pages sites (Quarto or plain HTML), so that they are all maintained the same way | [ZIP](https://github.com/kitmacleod/skills/raw/main/downloads/github-pages-site.zip) |

## Install a skill in Claude

1. Download the skill's ZIP from the table. Don't unzip it.
2. Open [claude.ai/plugins](https://claude.ai/plugins), or click **Plugins** in the sidebar.
3. Click **Add**, then **Upload plugin**, and choose the ZIP.

If your sidebar shows **Customize** instead, go to **Customize**, then **Skills**. Click **+**, then **Create skill**, then **Upload a skill**.

Skills need **Code execution and file creation** (or **Create and edit files**) to be on, under **Settings**, **Capabilities**. Anthropic's [help page](https://support.claude.com/en/articles/12512180-use-skills-in-claude) has the current steps.

**In Claude Code:** copy the skill's folder into `~/.claude/skills/`.

## Add or change a skill

1. Put the skill in its own folder, named the same as the `name` at the top of its `SKILL.md`.
2. Rebuild its ZIP from the top folder of this repository. The ZIP must contain the folder, not just the files inside it:

   ```bash
   rm -f downloads/SKILL-NAME.zip && zip -r downloads/SKILL-NAME.zip SKILL-NAME
   ```

3. Add a new skill to the table above.
4. Upload the new ZIP to Claude. Changing this repository doesn't update a skill that is already installed.

## Licence

[MIT](LICENSE). You can use, change and share these skills if you keep the licence notice.
