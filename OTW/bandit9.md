![Screenshoot](../images/otw9.png)

# `strings` 

**Use:** It shows the readable text inside a file, even a program or image.

**Format:**

```bash
strings [option] filename
```

| Option | Use | Example |
|---|---|---|
| (none) | Show text with 4 or more characters | `strings data.txt` |
| `-n` | Set the minimum length | `strings -n 8 data.txt` |
| `-a` | Search the whole file | `strings -a program` |
| `-f` | Show the file name | `strings -f data.txt` |
| `-t d` | Show the position in decimal | `strings -t d data.txt` |
| `-t x` | Show the position in hex | `strings -t x data.txt` |
| `-e s` | Read normal ASCII text (default) | `strings -e s data.txt` |
| `-e l` | Read 16-bit little-endian text (common in Windows) | `strings -e l app.exe` |
| `-e b` | Read 16-bit big-endian text | `strings -e b data.bin` |

## With other commands

| Command | Use |
|---|---|
| `strings data.txt \| grep '=='` | Show lines that have `==` |
| `strings data.txt \| grep -i pass` | Find "pass" in any letter case |
| `strings data.txt \| less` | Read long output page by page |
| `strings data.txt > out.txt` | Save the output to a file |


# `strings -e` Option

**Use:** `-e` means **encoding**. It tells `strings` how the text is stored in the file.

```bash
strings -e TYPE filename
```

| Type | Meaning | Bytes per character | Example |
|---|---|---|---|
| `s` | 7-bit, normal ASCII (default) | 1 | `strings -e s data.txt` |
| `S` | 8-bit, includes extended characters | 1 | `strings -e S data.txt` |
| `l` | 16-bit, little-endian | 2 | `strings -e l app.exe` |
| `b` | 16-bit, big-endian | 2 | `strings -e b data.bin` |
| `L` | 32-bit, little-endian | 4 | `strings -e L data.bin` |
| `B` | 32-bit, big-endian | 4 | `strings -e B data.bin` |

## Little-endian and big-endian

How the letter `A` (hex `41`) is stored in 16-bit:

| Order | Bytes |
|---|---|
| Little-endian (`l`) | `41 00` |
| Big-endian (`b`) | `00 41` |

To know whether the file is in what is ecoded we use the command **find** 

```bash
file data.txt
```

| Output says | Meaning | Use |
|---|---|---|
| `ASCII text` | 7-bit text | `strings -e s` (default) |
| `UTF-8 text` or `ISO-8859 text` | Uses 8-bit bytes | `strings -e S` |
| `UTF-16, little-endian` | 16-bit | `strings -e l` |
| `UTF-16, big-endian` | 16-bit | `strings -e b` |
| `data` | Binary or unknown | Check the bytes yourself |
