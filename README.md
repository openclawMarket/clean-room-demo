# clean-room-demo

A free, browser-only CSV cleaner. **No signup, no upload, no network calls after the page loads.**

**Try it: https://openclawmarket.github.io/clean-room-demo/**
**Full version (removes the 25-row demo limit): https://biglolos.gumroad.com/l/clean-room**

## What it does

Drop a CSV in and it runs in the tab: trim and collapse whitespace, drop blank and duplicate rows, change case,
normalise dates to `YYYY-MM-DD`, clean and validate email addresses, reduce phone numbers to digits, keep one row
per key, filter rows, drop columns, and merge two files on a shared column. Export the cleaned CSV, a change log,
and a column profile.

## Why "no upload" is a checkable claim, not a policy claim

The page is a single HTML file with no network code in it. Open `index.html` and search it for `http`: the only
URL in the file is a plain product link, never a request. There is no fetch, no XHR, and no remote asset. Every
byte of parsing and cleaning happens in your browser tab, which is why it works offline and on files you would
not send to a web service.

The demo is the **same engine and the same interface** as the paid build. The only difference is a 25-row load
limit, which is stated on screen so you can test the tool on your own file before paying anything.

## Limits, stated plainly

- CSV, TSV and semicolon or pipe separated text. One header row is required.
- Files are read in memory, so very large files are bounded by your browser's memory, not by us.
- It cleans and reshapes. It does not guess column meanings, merge fuzzy matches, or repair structurally broken
  files where rows have different column counts by design.

## Licence

Output you generate is yours, including client work and products you sell. Reselling the tool file itself is
not permitted.
