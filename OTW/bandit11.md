![Screenshoot](../images/otw11.png)

# The `tr` Command

`tr` (translate) is a small Linux tool that **replaces, deletes or squeezes characters**. It reads only from standard input, so you feed it with a pipe or `<`.

```bash
tr [OPTIONS] SET1 [SET2]
```

## When to Use It

Use `tr` for quick character-level changes, such as converting case, removing unwanted characters, cleaning up extra spaces or decoding ROT13. It is simpler than `sed` or `awk` for these jobs. It can't replace whole words, so use `sed` for that.

## Options

| Option | Meaning | Example |
|---|---|---|
| (none) | Translate SET1 to SET2 | `echo abc \| tr 'a-z' 'A-Z'` → `ABC` |
| `-d` | Delete characters in SET1 | `echo a1b2 \| tr -d '0-9'` → `ab` |
| `-s` | Squeeze repeated characters into one | `echo "a    b" \| tr -s ' '` → `a b` |
| `-c`, `-C` | Use the complement (everything *not* in SET1) | `echo a1b2 \| tr -cd '0-9'` → `12` |
| `-t` | Cut SET1 to the length of SET2 | `echo abc \| tr -t 'abc' 'x'` → `xbc` |

## Character Classes

`[:lower:]`, `[:upper:]`, `[:digit:]`, `[:alpha:]`, `[:alnum:]`, `[:space:]` and `[:punct:]`

## Common Examples

```bash
tr '[:lower:]' '[:upper:]' < file.txt    # uppercase a file
tr -d '\r' < win.txt > unix.txt          # remove Windows carriage returns
tr ' ' '\n' < file.txt                   # put each word on its own line
```

## ROT13 with `tr`

```bash
echo "Hello World" | tr 'A-Za-z' 'N-ZA-Mn-za-m'    # Uryyb Jbeyq
tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt              # decode a file
```

Running ROT13 a second time decodes the text, because it shifts by half the alphabet.

## How the Mapping Works

Because Linux handles uppercase and lowercase letters separately, each string is split into two halves:

* `A-Z` → `N-ZA-M` (Uppercase):
  * `A-M` (the first 13 letters) maps to `N-Z` (the last 13 letters).
  * `N-Z` (the last 13 letters) wraps around to `A-M` (the first 13 letters).
* `a-z` → `n-za-m` (Lowercase):
  * `a-m` maps to `n-z`.
  * `n-z` wraps around to `a-m`.
