| Name | Mnemonic | Description |
|------|----------|-------------|
| `é{char}` | `<M-i>` | Inserts `{char}` at cursor (`i{char}<CR>`) |
| `á{char}` | `<M-a>` | Inserts `{char}` after cursor (`a{char}<CR>`) |
| `{count}ä{motion}` | `<M-d>` | Duplicate `{motion}` `{count}` times. |
| `{count}Ä` | `<M-D>` | Duplicate current line `{motion}` times. Synonym of `ä_` |
| `À` | `<M-@>` | Cycle through arguments as V code (or numbers) |
| `{count}ñ` | `<M-q>` | Playback the text between two `ñ` characters `{count}` times (or until a breaking error).
| `ò` | `<M-r>` | Playback the text between two `ò` character recursively until a breaking error.
| `Ò{char}` | `<M-R>` | Replace every character on current line with `{char}`. Synonym of `Vr`.