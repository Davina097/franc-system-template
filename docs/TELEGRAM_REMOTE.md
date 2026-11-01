# Talk to Claude Code from your phone (Telegram, two-way)

Text a Telegram bot and the Claude Code session on your PC (or server) reads it, does the work, and replies in the same chat: scans, sites, videos, edits. Permission prompts arrive as yes/no buttons.

Uses the official channel plugin `telegram@claude-plugins-official` (needs Bun).

## 1. Make a bot (2 min)
1. In Telegram, open **@BotFather** -> `/newbot` -> pick a name and a username ending in `bot`.
2. Copy the token it gives you. Never paste it in a public chat or commit it.
3. Make **one bot per machine** (e.g. `yourname_pc_bot`, `yourname_server_bot`). Two sessions polling one bot fight each other.

## 2. Install + connect (on each machine)
```
claude plugin install telegram@claude-plugins-official
claude --channels plugin:telegram@claude-plugins-official
```
Inside that session:
- `/telegram:configure` -> paste the bot token (stored in `~/.claude/channels/telegram/.env`)
- `/telegram:access` -> allowlist **only your own Telegram user ID**. Anyone not on the list is ignored.

Then open your bot in Telegram and send **hi** once. A bot cannot message you until you have written to it first (otherwise: `400 chat not found`).

## 3. PC: make plain `claude` start with Telegram on (Windows)
Add this to your PowerShell profile (`notepad $PROFILE`). Subcommands and `-p/--version/--help` run untouched:
```powershell
function claude {
    $exe = "$env:USERPROFILE\.local\bin\claude.exe"
    $skip = @('-p', '--print', '-v', '--version', '-h', '--help', '--channels')
    $first = if ($args.Count) { [string]$args[0] } else { '' }
    $isSub = $first -and -not $first.StartsWith('-')
    $hasSkip = @($args | Where-Object { $skip -contains [string]$_ }).Count -gt 0
    if ($isSub -or $hasSkip) { & $exe @args }
    else { & $exe --channels plugin:telegram@claude-plugins-official @args }
}
```
Open a new terminal and run `claude --continue` to keep your current chat with Telegram on. The PC bot works while the PC is on and that window is open.

## 4. Server: 24/7 bot (Linux)
Run it inside tmux in a folder Claude already trusts, and restart it if it dies:
```bash
mkdir -p ~/tgclaude && cd ~/tgclaude
tmux new -d -s tg 'claude --channels plugin:telegram@claude-plugins-official'
```
Keepalive (cron every minute + `@reboot`): if `tmux has-session -t tg` fails, run the line above again. Accept the folder-trust prompt once by attaching (`tmux attach -t tg`).

## 5. Rules that make it work
- Every answer and every **question** goes to Telegram, not only the terminal. A question that only pops up on the PC screen means you wait forever from your phone.
- Long jobs: send a short "on it" first, then the result. Edits to a message don't ping your phone; a new message does.
- Tables: send as `markdownv2` with one ``` code block so columns line up on a phone.
