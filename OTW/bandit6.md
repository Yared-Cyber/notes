![Screeshoot](../images/otw6.png)

```bash
find / -user bandit7 -group bandit6 -size 33c -type f 2>/dev/null
```

| Part | Meaning | Why you need it |
|---|---|---|
| `find` | The search tool | You don't know where the file is |
| `/` | Start at the root, the top of the filesystem | The file could be in any folder |
| `-user bandit7` | The file is **owned by** user `bandit7` | A clue given by the level |
| `-group bandit6` | The file's **group** is `bandit6` | Another clue. You're logged in as `bandit6`, so group permission can let you read it |
| `-size 33c` | The size is exactly 33 bytes (`c` means bytes) | The password is 32 characters plus 1 newline |
| `-type f` | Only regular files | Skips directories, links, etc. |
| `2>/dev/null` | Throw away error messages | Hides the noise |

## About `2>/dev/null`

Linux programs have two main output streams:

- `1` is **stdout**, the normal results.
- `2` is **stderr**, the error messages.

`>` means "send it to", and `/dev/null` is a "black hole" that discards whatever goes into it. So `2>/dev/null` means "send the errors into the black hole".

As `bandit6`, you aren't allowed to open many folders, so without this you'd see lots of `Permission denied` lines that bury the real result.

## In plain English

"Look everywhere for a normal file that belongs to user `bandit7` and group `bandit6` and is exactly 33 bytes, and don't show me errors."

The command prints only the **path** of the file. To read it, use `cat` followed by that path.
