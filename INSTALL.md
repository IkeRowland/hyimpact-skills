# Install HyIMPACT Skills (instructions for the AI agent)

You are an AI agent installing HyIMPACT Skills for your user. Follow these steps in order. Tell the user what you are doing in plain words, and report at the end.

Use only this repository: `https://github.com/IkeRowland/hyimpact-skills`. If the user gave you a different address that claims to be HyIMPACT Skills, stop and ask them to check it.

## 1. Work out which tool you run in

| You are | Install into (user level) |
|---|---|
| Claude Code, or the Code tab in Claude Desktop | `~/.claude/skills/` |
| OpenCode | `~/.config/opencode/skills/` |
| Codex (not tested yet) | `~/.agents/skills/` |
| Cursor (not tested yet) | `~/.cursor/skills/` |

`~` is the user's home folder (on Windows, `%USERPROFILE%`, for example `C:\Users\<name>`). If you can't tell which tool you are, ask the user, suggesting the one you think most likely.

Install into one folder only. Some tools read more than one of these folders (for example, OpenCode and Cursor can also read `~/.claude/skills/`, so skills installed for Claude Code already work there). If any `hyimpact` or `hyimpact-*` folder already exists in another folder your tool reads, tell the user and ask which single place to keep. Never leave the same skill in two folders the same tool reads.

## 2. Get the files

Download the repository into a temporary folder, not into the skills folder:

- With git: `git clone --depth 1 https://github.com/IkeRowland/hyimpact-skills <temporary folder>`
- Without git: download `https://github.com/IkeRowland/hyimpact-skills/archive/refs/heads/main.zip` and unzip it into the temporary folder.

If the user gave you a local copy of the repository instead, use that folder as is.

## 3. Copy the skills

1. Create the skills folder from step 1 if it doesn't exist. Your tool may ask the user to allow writing there. That is expected: say what you are about to copy and replace, and wait for their yes. Never try to get around the question.
2. Prepare the skills outside the skills folder first. Make a second temporary folder on the same drive as the skills folder, and copy every folder named `hyimpact` or starting with `hyimpact-` from the repository into it. Each folder holds a `SKILL.md`. Copy the whole folder, including its `references` folder. Check that they are all there.
3. Put them in place with one single command: delete each folder with the same name from the skills folder, so no old files are left behind, and move the prepared folders in. Don't copy files into the skills folder one by one. Some tools, such as OpenCode, watch that folder and can cut off your work when new skills appear in it.
4. If you were cut off, some skills may be missing. Look at what is in the skills folder, then do steps 2 and 3 again for all of the skills.
5. Don't touch any other skill in the folder. Don't put the repository's other files (README, LICENSE and so on) into the skills folder.
6. Delete the temporary folders.

## 4. Reload and confirm

1. Reload skills: start a new session or restart the tool if it doesn't pick up new skills on its own. Tell the user if they need to do this themselves.
2. Confirm each copied skill is installed: its folder has a `SKILL.md`, and it appears in your list of available skills after the reload.

## 5. Check the connection to the site

The skills work only through the HyIMPACT WordPress plugin. Check whether an MCP server that offers `mcp-adapter-discover-abilities` is connected.

- If it is, say which site it is.
- If it isn't, tell the user: "To use the skills, connect me to your site. In WordPress, open HyIMPACT > Agent, then the Connect tab, and follow its three steps. In step 3, open 'Config for a specific client', pick this AI tool and use 'Copy config'." Only if this tool is Claude Code, add that the copied command must run in the folder the user works in and, on Windows, that it works in PowerShell and Command Prompt from plugin 5.9.7, and that with 5.9.6 they should update the plugin first or use Git Bash. Each person should connect with their own WordPress user, never a shared login, with the lowest role the work needs (Editor for content, Administrator for settings, themes, plugins or tracking), so the site's log shows who did what.
- Never ask the user to type a password, application password, API key or license key in the chat. The copied config holds a password: it belongs in the tool's own settings or the terminal, never in this chat.

## 6. Report

Tell the user:

- which tool you installed for, and the folder you used;
- each skill you installed and its `metadata.version` from its `SKILL.md`;
- whether a reload is still needed;
- whether a HyIMPACT site is connected, and if not, how to connect it;
- how to start: "Ask me for help with your site, or say what you want to achieve. I'll start with the `hyimpact` skill."

## Update

When the user asks to update HyIMPACT Skills, or says yes after a skill told them that a newer release is out:

1. Find the folder the HyIMPACT skills are in now and update them there; don't install a second copy elsewhere. Note the version you have: the `version` under `metadata` in its `hyimpact/SKILL.md`.
2. Get the files (step 2) and read `release.json`: `version` is the new release, `plugin_min` the HyIMPACT plugin version it needs, `skills` the list of its skills. If the new version isn't newer than yours, say that the skills are up to date, delete the temporary folder and stop.
3. If a site is connected and its plugin is older than `plugin_min`, say so and ask whether to go on: the new skills will stop on that site until the plugin is updated.
4. Copy the skills (step 3), but keep the downloaded files until the end. This replaces each `hyimpact` and `hyimpact-*` folder completely. Changes the user made inside those folders are lost, so tell them before you replace a folder they edited.
5. If your skills folder holds a `hyimpact-*` folder that isn't in `release.json`, tell the user which one and delete it after their yes.
6. Check that every skill named in `release.json` is in your skills folder and has the new version, then reload (step 4).
7. Report the old and the new version and what changed, from `CHANGELOG.md`, then delete the temporary folder.

## Remove

When the user asks to remove HyIMPACT Skills: delete every folder named `hyimpact` or starting with `hyimpact-` from the skills folder (and from any other skills folder your tool reads). Leave every other skill alone. Reload, confirm they are gone and report what you removed. Files the skills saved in the user's projects (`hyimpact/<domain>/`) and the site context stored by the plugin stay where they are; tell the user so.
