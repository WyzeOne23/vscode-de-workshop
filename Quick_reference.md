# VS Code quick reference

Mac: use `Cmd` where Windows uses `Ctrl`.

## Keys worth knowing
| Keys | What it does |
|---|---|
| `Ctrl+Shift+P` | Command Palette: every command, searchable |
| `` Ctrl+` `` | Open or close the terminal |
| `Ctrl+Shift+X` | Extensions view |
| `Ctrl+Shift+G` | Source Control view |
| `F5` | Start debugging, or continue to the next breakpoint |
| `F10` / `F11` / `Shift+F11` | Step over / step into / step out |
| `Shift+F5` | Stop debugging |
| `Ctrl+I` | Copilot inline chat |
| `Tab` | Accept an inline suggestion |

## Commands to search in the Command Palette
- `Python: Select Interpreter`
- `Git: Clone`
- `Git: Merge...` and `Git: Abort Merge`
- `Terminal: Select Default Profile`

## Terminal
- `code --list-extensions`: list your extensions
- `code --install-extension <id>`: install one
- `git check-ignore -v .env`: confirm `.env` is ignored

## Debugger
- Click the margin to set a breakpoint. Right-click the red dot for a conditional one, such as `name == "Eleanor Hunt"`.
- Use **Variables** to see values, **Watch** to follow an expression, **Call Stack** to see who called what.

## Before you accept anything Copilot writes
1. Read every line. If you can't explain it, don't keep it.
2. Run it, and test the edges: empty, `None`, duplicates, first and last day.
3. Give it context: open the right files, write a precise docstring, name the schema (`main`).
4. Work in small steps.
5. Nothing secret in a prompt: no passwords, `.env` contents or client data.

Copilot Free today: 5 chat prompts at most. Inline suggestions don't count.
