# Family trip site

A static, password-protected page for family. How it works, how to update it and how to preview it
are in [README.md](README.md). There is no build step for the page itself and no test suite.

- This repo is public, and pushing to `main` publishes it within minutes. Ask Greg before pushing.
- Never put trip places, dates, booking references or the password in code, docs, commit messages
  or pull requests.
- Never commit anything from `private/` or `.local/`, or a plan export. Only the encrypted
  `data/days.enc.json` is published.
- Don't edit `data/days.enc.json` or the version in `sw.js` by hand; `tools/build-family.mjs`
  writes both.
- When previewing, bind the server to 127.0.0.1, or the private files are reachable on the network.
