# Install HyIMPACT Skills (instructions for the AI agent)

You are an AI agent installing HyIMPACT Skills for your user. Follow these steps in order. Tell the user what you are doing in plain words, and report at the end.

Use only this repository: `https://github.com/IkeRowland/hyimpact-skills`. If the user gave you a different address that claims to be HyIMPACT Skills, stop and ask them to check it.

## 1. Work out which tool you run in

| You are | Install into (user level) |
|---|---|
| Claude Code, or the Code tab in Claude Desktop | `~/.claude/skills/` |
| Codex | `~/.agents/skills/` |
| Cursor | `~/.cursor/skills/` |

`~` is the user's home folder (on Windows, `%USERPROFILE%`, for example `C:\Users\<name>`). If you can't tell which tool you are, ask the user, suggesting the one you think most likely.

Install into one folder only. Some tools read more than one of these folders (for example, Cursor can also read `~/.claude/skills/`). If any `hyimpact` or `hyimpact-*` folder already exists in another folder your tool reads, tell the user and ask which single place to keep. Never leave the same skill in two folders the same tool reads.

## 2. Get the files

Download the repository into a temporary folder, not into the skills folder:

- With git: `git clone --depth 1 https://github.com/IkeRowland/hyimpact-skills <temporary folder>`
- Without git: download `https://github.com/IkeRowland/hyimpact-skills/archive/refs/heads/main.zip` and unzip it into the temporary folder.

If the user gave you a local copy of the repository instead, use that folder as is.

## 3. Copy the skills

1. Create the skills folder from step 1 if it doesn't exist.
2. Copy every folder named `hyimpact` or starting with `hyimpact-` from the repository into the skills folder. Each folder holds a `SKILL.md`. Copy the whole folder, including its `references` folder.
3. If a folder with the same name is already there, replace it completely (delete the old folder, then copy the new one), so no old files are left behind.
4. Don't touch any other skill in the folder. Don't copy the repository's other files (README, LICENSE and so on) into the skills folder.
5. Delete the temporary folder.

## 4. Reload and confirm

1. Reload skills: start a new session or restart the tool if it doesn't pick up new skills on its own. Tell the user if they need to do this themselves.
2. Confirm each copied skill is installed: its folder has a `SKILL.md`, and it appears in your list of available skills after the reload.

## 5. Check the connection to the site

The skills work only through the HyIMPACT WordPress plugin. Check whether an MCP server that offers `mcp-adapter-discover-abilities` is connected.

- If it is, say which site it is.
- If it isn't, tell the user: "To use the skills, connect me to your site. In WordPress, open HyIMPACT > Connect, pick this AI tool and follow the steps." Each person should connect with their own WordPress user, never a shared login, with the lowest role the work needs (Editor for content, Administrator for settings, themes, plugins or tracking), so the site's log shows who did what.
- Never ask the user to type a password, application password, API key or license key in the chat. The Connect page sets the connection up in the tool's own settings.

## 6. Report

Tell the user:

- which tool you installed for, and the folder you used;
- each skill you installed and its `metadata.version` from its `SKILL.md`;
- whether a reload is still needed;
- whether a HyIMPACT site is connected, and if not, how to connect it;
- how to start: "Ask me for help with your site, or say what you want to achieve. I'll start with the `hyimpact` skill."

## Update

When the user asks to update HyIMPACT Skills, or the plugin says a newer release exists: repeat steps 1 to 4. Step 3 replaces each `hyimpact` and `hyimpact-*` folder with the new release's copy. Also delete any `hyimpact-*` folder in the skills folder that the new release no longer has, after telling the user which. Report the old and new versions.

## Remove

When the user asks to remove HyIMPACT Skills: delete every folder named `hyimpact` or starting with `hyimpact-` from the skills folder (and from any other skills folder your tool reads). Leave every other skill alone. Reload, confirm they are gone and report what you removed. Files the skills saved in the user's projects (`hyimpact/<domain>/`) and the site context stored by the plugin stay where they are; tell the user so.
