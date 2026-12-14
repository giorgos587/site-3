# HAZE BYPASS

The storefront, Discord verification, the delivery chat and the panel.
Plain Node with no dependencies, serving a static front end.

```
site/      what a visitor sees; config.js holds every word and price
server/    the API, sign-in, orders and messages
```

## Run it on your machine

Node 18 or newer. Then, from this folder:

```powershell
node server/server.js
```

It prints the address, plus a line for anything not configured yet. Open
<http://localhost:8700>.

Sign-in and the panel need three environment variables first — the full
walk-through, including the Discord application and the Railway deploy, is
in [server/README.md](server/README.md).

## What you edit

| What | Where |
|---|---|
| Prices, plans, About, Terms, payment methods, vouches, setup hours | `site/config.js` |
| The price the server actually charges | `server/config.js` |
| Who can open the panel | `ADMIN_DISCORD_IDS` |
| Screenshots | `site/media/` |

`site/config.js` is the front end's words. `server/config.js` is the
authority on money: a buyer's browser never sends a price.

## Things that are deliberately empty

- `vouches` in `site/config.js` — paste real ones from your Discord. The
  section and its menu link stay off the page while the list is empty.
- `target`, `targetBuild`, `status` — the strip at the top shows only the
  countdown until you fill them.
- `site/media/` — the Media section hides itself while there is nothing in it.

## Never commit

`server/data/` holds the orders, the messages and the key that signs
session cookies. `.gitignore` already excludes it. Check `git status`
before your first push.
