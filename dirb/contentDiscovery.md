# Web content discovery: demo.testfire.net

> **Note:** This write-up is for educational purposes only. Testing was done on a practice target or with permission. Do not run these techniques against systems you don't own or aren't authorized to test.

29 December 2026

## Summary

A DIRB scan of `http://demo.testfire.net/` using the small wordlist reported six paths. `/admin` and `/bank` are the most interesting for follow-up. `/con` and `/nul` are likely false positives. No vulnerability is confirmed by this scan alone.

## Target

demo.testfire.net is the Altoro Mutual demo banking site, a deliberately vulnerable application published for security testing practice.

## Method

Tool: DIRB v2.22

```bash
U=http://demo.testfire.net
W=/usr/share/dirb/wordlists/small.txt
dirb $U $W -z 100

```


The `-z 100` option adds a 100 ms delay between requests to limit load on the server.

| Item | Value |
|---|---|
| Start | 17:38:05 |
| End | 17:44:56 |
| Duration | 6 min 51 s |
| Words generated | 959 |
| Requests downloaded | 959 |
| Results | 6 |

## Results

| Path | Status | Size | Assessment |
|---|---|---|---|
| `/admin` | 302 | 0 | Redirects. Possible administration area; check the destination and whether login is enforced. |
| `/bank` | 302 | 0 | Redirects. Likely the banking application area. |
| `/images` | 302 | 0 | Redirects. Probably a static image directory. |
| `/util` | 302 | 0 | Redirects. Possibly utility scripts or pages; worth enumerating. |
| `/con` | 200 | 0 | Likely false positive (see below). |
| `/nul` | 200 | 0 | Likely false positive (see below). |

## Analysis

**Redirects.** A 302 shows that the server handles the path differently from a missing one, but not what is behind it. It may be a directory redirect that adds a trailing slash, or a redirect to a login or error page. The `Location` header will tell which.

**`con` and `nul`.** Both are reserved device names on Windows. An empty 200 response for them suggests the server may be running on Windows and treating them specially, rather than serving real pages. This is an inference and has not been verified.

**Coverage.** The output shows no recursion into the redirecting paths, so their contents were not tested. The small wordlist also covers only common names, and no file extensions were specified.

## Recommended next steps

These have not been run yet.

1. Inspect the headers and redirect targets:

   ```bash
   for p in admin bank images util con nul; do
     echo "== $p"; curl -sI "$U/$p"
   done
   ```

2. Scan inside the main paths:

   ```bash
   dirb $U/admin/ $W -z 100
   dirb $U/bank/ $W -z 100
   dirb $U/util/ $W -z 100
   ```

3. Look for application pages by extension, choosing extensions to match the technology seen in the headers and links:

   ```bash
   dirb $U/bank/ $W -X .jsp,.html -z 100
   ```

4. Browse `/admin` and `/bank` manually and record any login forms or pages reachable without authentication.

## Conclusion

The scan gives a starting map of the site: four redirecting paths to investigate and two probable artefacts. Findings about access control or exposed content depend on the follow-up checks above.
