# Neovim Keymap Reference

This configuration is based on LazyVim. Most mappings below come from LazyVim; mappings specific to this setup are marked **Custom**.

## Conventions

- `<leader>` = `Space`; `<localleader>` = `\\`.
- `n` = normal mode, `i` = insert, `v` = visual, `x` = visual-select, `t` = terminal.
- `Project root` = detected project root; `buffer directory` = current buffer's directory; `cwd` = Neovim's current working directory.
- LSP and some plugin mappings require the related server, capability, or tool.
- Press `<leader>?` to view mappings for the current buffer, or `<leader>sk` to search mappings.

## Custom mappings

| Keys | Mode | Action |
| --- | --- | --- |
| `<leader>e` | n | Open Yazi at project root |
| `<leader>E` | n | Open Yazi in buffer directory |
| `<leader>t` | n | Toggle floating terminal at project root |
| `<M-t>` | n, t | Focus root floating terminal; hide it if already focused (**Custom**) |
| `<leader>T` | n | Toggle floating terminal in buffer directory |
| `<leader>lg` | n | Open Lazygit at Git root (requires `lazygit`) |
| `<leader>h` | n | Open Htop in a floating terminal (requires `htop`) |
| `<M-o>` | n, t | Focus OpenCode floating terminal; hide it if already focused; resume its last session (**Custom**) |
| `<leader>ze` | n | Encrypt file if needed, then edit with SOPS |
| `<leader>mp` | n, Markdown | Toggle Markview preview for current buffer |
| `<leader>ms` | n, Markdown | Toggle Markview split preview |
| `<leader>mh` | n, Markdown | Toggle Markview hybrid mode |

**SOPS requirements:** Save the file before using this mapping. If the file is not encrypted, the mapping encrypts it on disk before opening the SOPS editor. `sops` and a writable `/dev/shm` are required. The SOPS editor is isolated and does not load the normal mappings.

## OpenCode (`opencode.nvim`)

OpenCode uses its terminal UI, opened in a Snacks floating terminal. The `opencode` CLI and `curl` must be available. Mappings below are custom and use the `<leader>o` prefix. `Select` opens prompt templates and registered commands; it is not a session picker. Snacks input and picker integrations are enabled by LazyVim; OpenCode ask completion uses its LSP with Blink.

| Keys | Mode | Action |
| --- | --- | --- |
| `<M-o>` | n, t | Toggle and focus OpenCode floating terminal; terminal starts with `opencode --continue` (**Custom**) |
| `<leader>oa` | n, x | Ask OpenCode, prefilled with `@this: ` |
| `<leader>os` | n, x | Select a prompt template or registered command |
| `<leader>or` | n, x | Send an operator range or visual selection to the latest project session |
| `<leader>op` | x | Open a new session and prefill its TUI prompt with the rendered `@this` context |
| `<leader>ol` | n | Send current line to OpenCode |

For operator ranges, follow `<leader>or` with a Vim motion, such as `<leader>orip` for the current paragraph. The mapping sends immediately and supports dot-repeat. In visual mode it uses the plugin's `operator("@this")`; the TUI input stays empty because the message was already sent. Use `<leader>op` to start a separate session and insert the rendered `@this` reference into the TUI input without submitting it. The prompt-ready check times out with an error if OpenCode does not show its composer. `:OpenCodeSend` sends the current line or an Ex line range to the latest project session; `:OpenCodeDraft` opens a new session with the current line or Ex line range prefilled. The native `go` mapping remains unchanged.

The plugin targets the most recently updated root session for Neovim's current working directory (`:pwd`), not necessarily the session currently displayed in the TUI. New sessions use OpenCode's configured default agent (`plan` here); existing sessions keep their selected agent. File contexts refer to disk, so save edits before sending. The plugin listens for permission events across the shared OpenCode server, not only the current project; edit previews depend on OpenCode requesting permission.

Press `<M-o>` to focus or hide OpenCode, and `<M-t>` to focus or hide the root shell. Each mapping works from Neovim or terminal mode. When its target is already focused, the mapping hides it; when hidden or unfocused, it shows and focuses it. The shell mapping targets the same root terminal as `<leader>t` (terminal count 1), so both mappings reuse one shell. These mappings let you switch between OpenCode and a running shell command without closing either process. The OpenCode terminal runs `opencode --continue` so a fresh terminal resumes the last session. Keep `Esc` available to the OpenCode TUI. Lualine shows the `opencode.nvim` server status.

## Navigation and editing

| Keys | Mode | Action |
| --- | --- | --- |
| `j` / `k` | n, x | Move by screen lines (explicit count uses real lines) |
| `<C-h/j/k/l>` | n, t | Move left / down / up / right across Neovim windows and WezTerm panes (**Custom**, requires WezTerm backend) |
| `<C-Up/Down>` | n | Increase / decrease window height |
| `<C-Left/Right>` | n | Decrease / increase window width |
| `<A-j>` / `<A-k>` | n, i, v | Move line or selection down / up |
| `<S-h>` / `<S-l>` | n | Previous / next buffer |
| `[b` / `]b` | n | Previous / next buffer |
| `<leader>bb` | n | Return to previous buffer |
| `<leader>bd` | n | Close current buffer |
| `<leader>bo` | n | Close other buffers |
| `<C-s>` | n, i, x, s | Save file |
| `<C-S-h/j/k/l>` | — | Resize WezTerm pane left / down / up / right; Neovim window layout is not resized |
| `<C-Tab>` / `<C-S-Tab>` | — | Activate next / previous WezTerm tab |
| `<C-x>` / `<C-S-x>` | — | Close current WezTerm pane / tab; confirmation enabled |
| `<C-v>` | n, x | Native Neovim blockwise visual mode; outside Neovim, activates WezTerm copy mode |
| `<Esc>` | n, i, s | Exit current mode and clear search highlight |
| `n` / `N` | n | Next / previous search result, respecting search direction |
| `<` / `>` | x | Decrease / increase indent while keeping selection |
| `gcc` / `gc` | n / x | Comment line / selection (comment.nvim) |
| `gco` / `gcO` | n | Add comment below / above line |
| `s` / `S` | n, x, o | Flash jump / treesitter search |
| `<leader>-` / `<leader>|` | n | Split window horizontally / vertically |
| `<leader>wd` | n | Close window |
| `<leader>wm` | n | Toggle window zoom |
| `<leader><Tab><Tab>` | n | New tab |
| `<leader><Tab>]` / `<leader><Tab>[` | n | Next / previous tab |
| `<leader><Tab>d` | n | Close tab |

## Files and search

| Keys | Mode | Action |
| --- | --- | --- |
| `<leader><Space>` / `<leader>ff` | n | Find files from project root |
| `<leader>fF` | n | Find files from `cwd` |
| `<leader>fg` | n | Find Git-tracked files |
| `<leader>fr` | n | Recent files |
| `<leader>fc` | n | Find Neovim configuration files |
| `<leader>/` / `<leader>sg` | n | Search text in project root |
| `<leader>sG` | n | Search text in `cwd` |
| `<leader>sw` | n, x | Search word under cursor / selection in project root |
| `<leader>,` / `<leader>fb` | n | Choose a buffer |
| `<leader>fp` | n | Choose a project |
| `<leader>fn` | n | Create an empty buffer |
| `<leader>e` / `<leader>E` | n | Open Yazi at project root / buffer directory (**Custom**) |

## Code, LSP, and diagnostics

| Keys | Mode | Action |
| --- | --- | --- |
| `gd` | n | Go to definition |
| `gr` | n | References |
| `gI` | n | Go to implementation |
| `gy` | n | Go to type definition |
| `gD` | n | Go to declaration |
| `K` | n | Show documentation under cursor |
| `<C-k>` | i | Signature help |
| `<leader>ca` | n, x | Code action |
| `<leader>cr` | n | Rename symbol |
| `<leader>cR` | n | Rename file through LSP, if supported |
| `<leader>ss` / `<leader>sS` | n | Search document / workspace symbols |
| `<leader>cf` | n, x | Format file / selection |
| `<leader>cF` | n, x | Format injected languages |
| `<leader>cd` | n | Show diagnostic under cursor |
| `[d` / `]d` | n | Previous / next diagnostic |
| `[e` / `]e` | n | Previous / next error |
| `[w` / `]w` | n | Previous / next warning |
| `<leader>xx` | n | Show diagnostics in Trouble |
| `<leader>xX` | n | Show buffer diagnostics in Trouble |
| `<leader>cs` | n | Show document symbols in Trouble |

## Git

| Keys | Mode | Action |
| --- | --- | --- |
| `<leader>gs` | n | Git status |
| `<leader>gd` | n | Diff changes |
| `<leader>gD` | n | Diff against remote branch |
| `<leader>gl` / `<leader>gL` | n | Git history |
| `<leader>gb` | n | Line blame |
| `<leader>gf` | n | File history |
| `<leader>gB` | n, x | Open file or selection in Git browser |
| `<leader>lg` | n | Open Lazygit (**Custom**, requires `lazygit`) |
| `<leader>ghs` / `<leader>ghr` | n, x | Stage / reset hunk |
| `<leader>ghS` / `<leader>ghR` | n | Stage / reset file |
| `<leader>ghp` | n | Preview changed hunk |
| `<leader>ghb` | n | Detailed line blame |

## CSV view

| Keys | Mode | Action |
| --- | --- | --- |
| `<leader>uv` | n | Toggle CSV/TSV table view for the current buffer |
| `<Tab>` / `<S-Tab>` | n, v | Move to the next / previous field while enabled |
| `<Enter>` / `<S-Enter>` | n, v | Move down / up in the same column while enabled |
| `if` / `af` | o, x | Select inside / around a field while enabled (`cif` changes its contents) |

## UI, options, and sessions

| Keys | Mode | Action |
| --- | --- | --- |
| `<leader>us` | n | Toggle spell checking |
| `<leader>uw` | n | Toggle line wrapping |
| `<leader>uL` | n | Toggle relative line numbers |
| `<leader>ud` | n | Toggle diagnostics |
| `<leader>ul` | n | Toggle line numbers |
| `<leader>uf` | n | Toggle global auto-formatting |
| `<leader>uh` | n | Toggle LSP inlay hints, if available |
| `<leader>un` | n | Dismiss notifications |
| `<leader>n` | n | Notification history |
| `<leader>qs` | n | Restore session |
| `<leader>qS` | n | Choose session |
| `<leader>ql` | n | Restore last session |
| `<leader>qd` | n | Don't save current session |
| `<leader>qq` | n | Quit Neovim |
| `<leader>l` | n | Open Lazy plugin manager |
| `<leader>?` | n | Show mappings for current buffer |
| `<leader>sk` | n | Search mappings |

## Enabled language extras

| Keys | Mode | Action |
| --- | --- | --- |
| `<leader>cv` | n, Python | Choose Python virtual environment |
| `<leader>dPt` / `<leader>dPc` | n, Python | Debug test method / class |
| `<leader>D` | n, SQL | Toggle DBUI |

Enabled extras also include Docker, Helm, Nix, Go, and YAML. Their actions depend on file type, installed tools, and available language servers. Generic test and debugger mappings are not included because those extras are disabled.

## Python (`uv.nvim`)

Requires `uv`. The plugin uses its default settings and the `<leader>v` prefix to avoid LazyVim's existing `<leader>x` diagnostics mappings. Snacks provides the command and environment pickers.

| Keys | Mode | Action |
| --- | --- | --- |
| `<leader>v` | n, v | Open uv commands picker |
| `<leader>vr` | n | Run current Python file |
| `<leader>vs` | v | Run selected Python code |
| `<leader>vf` | n | Choose and run a Python function |
| `<leader>ve` | n | Manage Python environment |
| `<leader>vi` | n | Initialize uv project |
| `<leader>va` / `<leader>vd` | n | Add / remove package |
| `<leader>vc` / `<leader>vC` | n | Sync packages / sync all extras, groups, and packages |

## Disabled or replaced mappings

- `<leader>e` and `<leader>E` open Yazi instead of the Snacks explorer.
- `<leader>ft` and `<leader>fT` are disabled; use `<leader>t` and `<leader>T`.
- `<leader>gg` and `<leader>gG` are disabled when `lazygit` is installed; use `<leader>lg`.
- `<C-/>` and `<C-_>` are disabled globally. Some Snacks terminals retain their own shortcut to hide the terminal.
