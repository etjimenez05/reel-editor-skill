# Reel Editor: a Claude skill that edits like you

Send Claude your raw clips and get back a finished vertical Reel/TikTok: bad takes and dead air cut, clean captions, data cards, subtle sound effects. No bouncing captions, no emojis, no AI-slop look.

## Download

**[⬇ Download reel-editor.zip](https://github.com/etjimenez05/reel-editor-skill/raw/main/reel-editor.zip)**

## Install in Claude (web, desktop or mobile app)

1. Open **Customize → Skills** (on the web: claude.ai/customize).
2. Click **+**, then **Create skill → Upload a skill**.
3. Upload `reel-editor.zip`.
4. Make sure **Code execution and file creation** is turned on.

Then upload your clips in a chat and say "edit this into a reel."

## Install in Claude Code

Copy the `reel-editor` folder into `~/.claude/skills/`.

## The 4 free tools it uses

| Tool | Job |
|---|---|
| Whisper | Transcribes every word with timestamps |
| FFmpeg | Cuts, color-fixes, captions, mixes and renders |
| HyperFrames | Motion graphics, when something needs to move |
| yt-dlp | Grabs a reference reel to study a creator's style |

Claude installs whatever is missing.

## Make it yours

Open `reel-editor/SKILL.md` and edit the **House style** section: your font, your caption rules, your sound effects. Re-zip the folder and upload it again.

---

Made by [@et_jimenez](https://instagram.com/et_jimenez). Style rules adapted from [@hugomxnning](https://instagram.com/hugomxnning)'s guide.
