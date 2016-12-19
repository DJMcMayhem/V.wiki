| Name | Mnemonic | Description |
|------|----------|-------------|
| `{count}é{char}` | `<M-i>` | Insert `{char}` before cursor `{count}` times. Synonym of `{count}i{char}<esc>` |
| `{count}á{char}` | `<M-a>` | Insert `{char}` after cursor `{count}` times. Synonym of `{count}a{char}<esc>` |
| `{count}ä{motion}` | `<M-d>` | Create `{count}` copies of `{motion}`. Synonym of `d{motion}{count}P` |
| `ä{motion}` | `<M-d>` | Duplicate `{motion}`. Synonym of `y{motion}{count}P` |
| `Ä` | `<M-D>` | Duplicate line. With or without a count. Synonym of `ä_` |
| `À` | `<M-@>` | Cycle through arguments as V code (or numbers) |
| `{count}ñ` | `<M-q>` | Playback the text between two `ñ` characters `{count}` times (or until a breaking error).
| `ò` | `<M-r>` | Playback the text between two `ò` character recursively until a breaking error.
| `Ò{char}` | `<M-R>` | Replace every character on current line with `{char}`. Synonym of `Vr`.
| `Î{commands}<cr>` | `<M-N>` | Execute `{commands}` on every single line. Synonym of `:%norm <commands>` |
| `î{commands}<cr>` | `<M-N>` | Execute `{commands}` on current line. Synonym of `:norm <commands>` |
| `­­­­­­­-­` | `<M-->` | Decrement the current count |
| `«` | `<M-+>` | Increment the current count |
| `Ù` | |`<M-Y>` | Duplicate the current line *below* the cursor. Directly equivalent to `Yp`
