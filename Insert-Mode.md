Certain commands only do things while in insert mode. A list of insert mode mappings in vanilla vim can be found [here](http://stackoverflow.com/documentation/vim/953/inserting-text/4841/insert-mode-shortcuts#t=201612081816409101571). A list of V-specific mappings can be found here:

| Name | Mnemonic | Description |
|------|----------|-------------|
| `¬{char1}{char2}` | `<M-,>` | Insert every character in the range `[char1 - char2]`. For example, `¬az` will insert the lowercase alphabet, and `¬<C-a>}` will insert all of printable ASCII.

#Repchar

One of the best insert commands is "repchar". The mnemonics are `<M-1>`, `<M-2>`, `<M-3>`... and they make *n* copies of the next character to be typed. Currently this doesn't work with two digit numbers (although I may change this in the future). Here are all of the repchar commands currently implemented:

| char | Mnemonic | Number of repeats |
|------|----------|-------------------|
| `±` | `<M-1>` | 10 |
| `²` | `<M-2>` | 20 |
| `³` | `<M-3>` | 3  |
| `´` | `<M-4>` | 4  |
| `µ` | `<M-5>` | 5  |
| `¶` | `<M-6>` | 6  |
| `·` | `<M-7>` | 7  |
| `¸` | `<M-8>` | 8  |
| `¹` | `<M-9>` | 9  |