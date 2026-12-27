# Impostor

A pass-the-phone party word game. Everyone at the table gets the same secret word, except the impostor, who has to bluff through the round without being caught.

Play it at **https://impostor.lucasferronato.com**

<p>
  <img src="docs/setup.png" alt="Setup screen with players, rules and categories" width="250">
  <img src="docs/word.png" alt="A player holding the card to see the secret word" width="250">
  <img src="docs/reveal.png" alt="End of round screen revealing the impostor and the word" width="250">
</p>

## How to play

1. Add the players (3 to 20), pick how many impostors there are and which word categories are in play.
2. Pass the phone around. Each player presses and holds the card to see the secret word, or to find out they are the impostor. Releasing the card hides it again.
3. The game picks who goes first. In turn, each player says one word related to the secret word, without giving too much away. The impostor has to blend in.
4. Vote on who the impostor is, then tap twice to reveal the answer.

Optionally, the impostor is shown the category as a hint.

## Features

- One phone is enough: no accounts, no rooms, no server.
- Portuguese, Spanish and English, with 120 words per language across six categories. The language follows the browser by default and can be switched on the setup screen.
- Words are not repeated until the selected categories run out.
- Players and settings are remembered in the browser's local storage.
- A single HTML file with no dependencies, no build step and no tracking.

## Run locally

Open `public/index.html` in a browser. That is the whole app.

## Project layout

```
public/index.html   the game: markup, styles, script and word lists
docs/               screenshots used in this README
wrangler.jsonc      Cloudflare deployment config
```

To add words or a new language, edit the `L` object at the top of the script in `public/index.html`. Each language carries its interface strings and its own word lists, so words can be adapted culturally instead of translated one to one.

## Deploy

The site is served as static assets on Cloudflare Workers, with the custom domain declared in `wrangler.jsonc`.

```
npx wrangler deploy
```

If your Cloudflare login has access to more than one account, set `CLOUDFLARE_ACCOUNT_ID` first.

## Credits

AI-assisted development with Claude Code.
