# Nope Menu

A web app for the "I don't mind, you pick" dinner moment. Instead of asking what she wants, it asks what she *doesn't* want and narrows down from there.

**Live app:** https://cemharwood.github.io/nope-menu/ · **Explainer site:** https://cemharwood.github.io/nope-menu/about.html

## How it works

1. **Mood** (optional): how hungry she is, and whether she fancies comfort food or something fresh and light. This only changes the order; good matches get a green dot.
2. **Dealbreakers** (optional): no spicy, no heavy, or no fried/greasy food. Each one shows exactly which cuisines it removes.
3. **Cross out**: 20 cuisines in four regions. Tap one to cross it out, or nope a whole region. Anything can be brought back.
4. **This or that**: every cuisine left, two at a time, until one wins. Undo a pick or put a knocked-out cuisine back at any point.

The result shows a few dishes to try and a link to find that cuisine nearby on Google Maps. "Actually, nope" offers the runner-up.

The phone's back gesture steps back through the app, and progress survives a refresh. Each cuisine shows a rough price (£ to £££).

## Meal diary

Tap **Meal diary** for a week view with breakfast, lunch and dinner for each day. Log a cuisine, "home-cooked", "skipped" or a short note. Each dinner pick is saved automatically, and you can tap a future dinner to plan that night.

Anything logged within two days of the night you're picking for moves down the order and gets a yellow tag ("last night", "lunch today"). Nothing is removed. The diary is stored on the phone only (no account), so clearing the browser's data deletes it.

## Health goals

Set from the mood screen or the meal diary, and remembered on the phone: **Eat lighter**, **Less fried food**, **More veg**, **More protein** and **Balance the week** (after two or more heavy meals in three days, lighter food moves up). Goals only change the order and add green dots, like mood answers. Nothing is removed, and there are no calorie counts.

## Running it

It's a single page with no build step (plus icons, `manifest.json` and `og.png` for the link preview). Open `index.html` in a browser, or host it anywhere that serves static files (GitHub Pages works).

## Editing the cuisines

All cuisines live in the `GROUPS` block near the top of the script in `index.html`, one line each:

```
id|Name|what it covers|price 1-3|dealbreaker tags|mood tags|three dishes|map search
```

- Dealbreaker tags: `heavy spicy fried`
- Mood tags: `comfort fresh quick`, plus `veg protein` for health goals (and `treat familiar different social`, unused for now)
