# One-Stop-Food-Recipe

食谱改造: change any recipe to suit your taste, portions and tools, then cook it step by step.

A plain HTML, CSS and JavaScript website. Visitors need no account. One small server function talks to the AI.

| File | What it is |
|---|---|
| `public/index.html` | The five pages and design |
| `public/strings.js` | All words, in three languages |
| `public/icons.js` | Pictures (Fluent Emoji, MIT licence in `icons-license.txt`) |
| `netlify/functions/ask.mjs` | The private AI connection |

## Put it online

1. **Get an AI key.** Sign in to https://aistudio.google.com and create a Gemini API key. Keep it private.
2. **Connect Netlify.** Sign in to https://app.netlify.com with GitHub, add a new project, import from GitHub and choose this repository. Leave the build settings as they are.
3. **Add the key in Netlify**, not in any file here. This repository is public, so anyone can read it. Open the project's environment variables and add `GEMINI_API_KEY` with your key as the value.
4. **Deploy again** so the site picks up the key, then open your Netlify address and make a recipe.

Every change pushed to this repository updates the website by itself.

## Cost and limits

- While your Google project has no billing set up, Google stops at its free limit instead of charging you. If you turn billing on, set a budget first.
- Each visitor can make about 20 requests a minute. The whole site stops at about 200 a day. Change that with an environment variable called `DAILY_LIMIT`.
- Typing a food uses one extra request, to find textures that suit it. The ready-made foods do not.
- To use another Gemini model, set `GEMINI_MODEL`. The default is `gemini-3.5-flash-lite`. When it is busy, the site tries again by itself, then uses `GEMINI_BACKUP_MODEL`, by default `gemini-3.1-flash-lite`.
- On the free tier Google may use what people type to improve its products. Tell visitors not to enter private details.

## If recipes do not appear

- "Service is not available": the key is missing or wrong, or you have not deployed again since adding it.
- "Too many requests" or "Today's limit": wait, or raise the limit.
- Anything else: open the function called `ask` in Netlify and read its log.

AI can make mistakes. Always check food labels for allergens.
