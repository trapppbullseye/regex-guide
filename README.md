# regex-guide

Regex Guide

A small dependency-free regex cheatsheet with **20 entries** — one page each, plus a
searchable index.

## Contents

- [^\d{3}-\d{3}-\d{4}$](entries/01-d-3-d-3-d-4.html)
- [^[\w.+-]+@[\w-]+\.[\w.]+$](entries/02-w-w-w.html)
- [https?://[^\s]+](entries/03-https-s.html)
- [\b[A-Fa-f0-9]{7,40}\b](entries/04-b-a-fa-f0-9-7-40-b.html)
- [(?&lt;=key=)[^&amp;]+](entries/05-key.html)
- [(\w+)\s+\1](entries/06-w-s-1.html)
- [^\s*$](entries/07-s.html)
- [&lt;([a-z][a-z0-9]*)\b[^&gt;]*&gt;(.*?)&lt;/\1&gt;](entries/08-a-z-a-z0-9-b-1.html)
- [\b(25[0-5]|2[0-4]\d|1?\d?\d)(\.(25[0-5]|2[0-4]\d|1?\d?\d)){3}\b](entries/09-b-25-0-5-2-0-4-d-1-d-d-25-0-5-2-0-4-d-1-.html)
- [\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])](entries/10-d-4-0-1-9-1-0-2-0-1-9-12-d-3-01.html)
- [[A-Z]{2}\d{2}[A-Z0-9]{1,30}](entries/11-a-z-2-d-2-a-z0-9-1-30.html)
- [(?:\+?1[-. ]?)?\(?\d{3}\)?[-. ]?\d{3}[-. ]?\d{4}](entries/12-1-d-3-d-3-d-4.html)
- [\$\{[^}]+\}](entries/13-entry.html)
- [```[\s\S]*?```](entries/14-s-s.html)
- [[ \t]+$](entries/15-t.html)
- [^(?!.*TODO).*$](entries/16-todo.html)
- [(?i)error|warn(ing)?](entries/17-i-error-warn-ing.html)
- [\b(\d{1,3}\.){3}\d{1,3}:\d{2,5}\b](entries/18-b-d-1-3-3-d-1-3-d-2-5-b.html)
- [^#+\s+(.+)$](entries/19-s.html)
- [([a-z])([A-Z])](entries/20-a-z-a-z.html)

## Run it

```
open index.html        # no build step, no server
```

Or serve it: `python3 -m http.server 8000`

## Layout

```
index.html          index with live search
entries/            one page per entry
data/entries.json   the data behind the pages
assets/style.css    dark theme
assets/app.js       search filter
tests/              smoke checks
```

## License

MIT — see [LICENSE](LICENSE).
