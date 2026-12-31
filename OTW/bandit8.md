![Screenshoot](../images/otw8.png)
# `sort` and `uniq` in Linux

## `sort`

**Definition:** `sort` arranges the lines of a file or input in order and prints the result. It does not change the original file unless you use `-o`.

**Syntax:** `sort [options] [file]`

**Sample file `fruits.txt`:**

```
banana
apple
cherry
apple
```

| Option | Use | Example | Output |
|---|---|---|---|
| (none) | Sort alphabetically | `sort fruits.txt` | apple, apple, banana, cherry |
| `-r` | Reverse order | `sort -r fruits.txt` | cherry, banana, apple, apple |
| `-u` | Keep one copy of each line | `sort -u fruits.txt` | apple, banana, cherry |

**Sample file `numbers.txt`:** `10`, `2`, `33` (one per line)

| Option | Use | Example | Output |
|---|---|---|---|
| `-n` | Sort by number value | `sort -n numbers.txt` | 2, 10, 33 |
| `-nr` | Largest number first | `sort -nr numbers.txt` | 33, 10, 2 |

Other useful options:

- `-f` ignores upper and lower case: `sort -f names.txt`
- `-k` sorts by a chosen column: `sort -k2 marks.txt`
- `-t` sets the column separator: `sort -t, -k2 data.csv`
- `-o` saves the result to a file: `sort fruits.txt -o sorted.txt`

## `uniq`

**Definition:** `uniq` reports or removes repeated lines that are **next to each other**. For this reason it is usually used after `sort`.

**Syntax:** `uniq [options] [file]`

| Option | Use | Example | Output |
|---|---|---|---|
| (none) | Show each line once | `sort fruits.txt \| uniq` | apple, banana, cherry |
| `-u` | Show only lines that appear once | `sort fruits.txt \| uniq -u` | banana, cherry |
| `-d` | Show only repeated lines, one copy each | `sort fruits.txt \| uniq -d` | apple |
| `-c` | Count how often each line appears | `sort fruits.txt \| uniq -c` | 2 apple, 1 banana, 1 cherry |

Other useful options:

- `-i` ignores upper and lower case: `sort -f names.txt | uniq -i`
- `-D` shows every copy of repeated lines (GNU): `sort fruits.txt | uniq -D`

