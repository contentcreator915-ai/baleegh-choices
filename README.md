# Hero Choices

A behavior-learning app for one hero in training. 100 real-life situations across 9 places (home, school, mall, street, building, sport club, supermarket, playground, swimming pool). Each situation shows two picture choices. Tap one: the app answers RIGHT ✔ or NOT THIS ONE ✘, explains why in simple language (max 7 words per sentence), and always ends on the successful choice.

Design principles baked in:
- **Feelings are never "wrong."** Only actions are labeled. Anger and sadness are met with a hero action (deep breath, ask for a hug), never punished.
- **Errorless ending.** A wrong tap gently explains, grays out, and guides to the right choice — every situation ends in success.
- **Voice built in.** The app reads each situation aloud, reads both choices on demand (Hear it button), and speaks every verdict and why — using the device's own English voice, calm rate, no internet needed. One tap on the speaker toggles it fully off (sound-sensitive days).
- **Animated scenes.** Every choice is a mini cartoon: a drawn background for each place (pool, street, classroom...) with the hero character acting out the behavior — shaking with a boom for hitting, zooming across for running, floating hearts for helping. The picture shows the behavior before he reads a word.
- **First-try bonus.** 2 points first try, 1 point after a retry, one star per situation, 100 stars total. Streak fire from 3-in-a-row, and hero ranks: Cadet → Sidekick → Hero → Super Hero → Legend.

## Run it

Open `index.html` in any browser. That's it — one file, no install, works offline after first load (fonts fall back gracefully).

## Publish on GitHub Pages (5 minutes)

1. Go to github.com → **New repository** → name it `hero-choices` → Public → Create.
2. Click **uploading an existing file** → drag in `index.html` and `README.md` → Commit.
3. Repo **Settings** → **Pages** (left sidebar) → Source: **Deploy from a branch** → Branch: **main**, folder **/ (root)** → Save.
4. Wait ~1 minute. Your app is live at:
   `https://YOUR-USERNAME.github.io/hero-choices/`
5. On the phone/tablet: open that link → browser menu → **Add to Home Screen**. It now launches like a real app.

## Editing situations

All content lives in one `DATA` array at the top of the `<script>` in `index.html`. Each situation is one line:

```js
{t:"The situation.", r:["emoji","Right action","Why it is right."], w:["emoji","Wrong action","Why it is wrong."]}
```

Keep every sentence at 7 words or fewer. Add, remove, or reword freely — the counters update automatically.
