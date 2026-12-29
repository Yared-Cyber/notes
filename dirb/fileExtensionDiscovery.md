# File extension discovery: demo.testfire.net

> **Note:** This write-up is for educational purposes only. Testing was done on a practice target or with permission. Do not run these techniques against systems you don't own or aren't authorized to test.

29 December 2026

## Summary

A DIRB scan of the site root for `.jsp` and `.txt` files reported six `.jsp` pages and no `.txt` files. The login, search and feedback pages are the most useful for further testing. No vulnerability is confirmed by this scan alone.

## Target

demo.testfire.net is the Altoro Mutual demo banking site, a deliberately vulnerable application published for security testing practice.

## Method

Tool: DIRB v2.22

```bash
U=http://demo.testfire.net
W=/usr/share/dirb/wordlists/small.txt
dirb $U $W -X .jsp,.txt -z 100
```

`-X` appends each extension to every word, and `-z 100` adds a 100 ms delay between requests.

| Item | Value |
|---|---|
| Start | 17:48:34 |
| End | 18:02:28 |
| Duration | 13 min 54 s |
| Words generated | 959 |
| Requests downloaded | 1918 (959 words × 2 extensions) |
| Results | 6 |

![DIRB extension scan output](images/dirb-jsp-scan.png)

## Results

| Path | Status | Size | Assessment |
|---|---|---|---|
| `/account.jsp` | 302 | 0 | Redirects, possibly because no user is logged in. |
| `/feedback.jsp` | 200 | 8351 | Accessible page, likely with a form that takes user input. |
| `/index.jsp` | 200 | 9227 | Accessible page, likely the home page. |
| `/login.jsp` | 200 | 8360 | Accessible page, likely the login form. |
| `/logout.jsp` | 302 | 0 | Redirects, which is common for a logout action. |
| `/search.jsp` | 200 | 6866 | Accessible page, likely handles search input. |

## Analysis

**Technology.** The `.jsp` pages indicate a Java web application.

**Input points.** Login, search and feedback functions accept data from users, so they are the natural places to test how input is handled.

**Protected pages.** The redirect from `/account.jsp` needs checking: confirm where it goes and that no account content is returned without a session.

**Stray output.** The `--> Test` lines appear to be leftovers of DIRB's progress display, not findings.

**Coverage.** Only the site root was scanned, using a small wordlist and two extensions.

## Recommended next steps

These have not been run yet.

1. Check where the redirects go:

   ```bash
   curl -sI "$U/account.jsp"
   curl -sI "$U/logout.jsp"
   ```

2. Run the same extension scan inside the directories found earlier:

   ```bash
   dirb $U/admin/ $W -X .jsp,.txt -z 100
   dirb $U/bank/ $W -X .jsp,.txt -z 100
   ```

3. Open the login, search and feedback pages in a browser and note each form field and parameter.

## Conclusion

The scan identified the main public pages and two that redirect. The forms are the next area to examine.
