# eschow.com redirect

GitHub Pages site for `eschow.com`. Every page forwards to the same path on
https://esmitnick.com (query string and `#hash` kept), so old links like
`eschow.com/projects/2014/11/9/the-nword-project/` land on the rebuilt pages.

- `index.html` handles `/`; `404.html` handles every other path. They're identical.
- `CNAME` sets the custom domain.
- The real site lives in `eschow/eschow.github.io`.
