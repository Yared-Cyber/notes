![Screeshoot](../images/otw10.png)

# `base64` 

`base64` **encodes** data into printable text (`A-Z a-z 0-9 + /`, with `=` as padding) and **decodes** it back. It is encoding, **not encryption**: anyone can reverse it.

## Syntax

```bash
base64 [OPTION]... [FILE]
```

With no `FILE`, or when `FILE` is `-`, it reads from standard input.

## Options (GNU coreutils)

| Option | Long form | Meaning |
|---|---|---|
| `-d` | `--decode` | Decode data |
| `-i` | `--ignore-garbage` | When decoding, skip characters outside the Base64 alphabet |
| `-w COLS` | `--wrap=COLS` | Wrap encoded lines after `COLS` characters (default 76, `0` = no wrapping) |
| | `--help` | Show help |
| | `--version` | Show version |

## Examples

```bash
# Encode text (-n stops echo from adding a newline)
echo -n "hello" | base64            # aGVsbG8=

# Decode text
echo "aGVsbG8=" | base64 -d         # hello

# Encode a file
base64 photo.png > photo.b64

# Decode it back
base64 -d photo.b64 > photo.png

# Output on a single line
base64 -w 0 file.txt

# Decode input that contains junk characters
echo "aGVs!!bG8=" | base64 -di      # hello
```

## How to recognize Base64

- Only letters, digits, `+` and `/`
- Length is usually a multiple of 4
- May end with `=` or `==`


