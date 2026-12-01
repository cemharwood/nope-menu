# Nope Menu: Product Requirements Document

**Status:** v1 live at [cemharwood.github.io/nope-menu](https://cemharwood.github.io/nope-menu/)
**Last updated:** 1 December 2026

## 1. Problem

"Where do you want to eat?" "I don't mind, you pick." "How about Italian?" "Hmm, not Italian."

Most people find it hard to say what they *do* want to eat, but easy to say what they *don't*. The usual back-and-forth is slow, a bit frustrating, and often ends on a compromise nobody was excited about.

## 2. Solution

Nope Menu is a quick, phone-friendly web app that turns this around. It doesn't ask "what do you want?". It lets her rule things out, then has her choose between what's left, two at a time, until one cuisine wins.

## 3. Goals

- Help a couple decide on a cuisine in **under 2 minutes**.
- The person deciding should feel the choice was **theirs**, not one pushed on them.
- **Zero friction:** no account, no install, no sign-in. Open the link and go.
- Work well one-handed on a phone.

### Non-goals (v1)

- Picking a specific restaurant, or booking or ordering (it links out to Google Maps).
- Individual dishes. The menu stays at cuisine level.
- Accounts, syncing between devices, or anything social (the meal diary is stored on the phone only).
- Dietary or allergy filtering (vegetarian, gluten-free, etc.).

## 4. Users

- **Primary:** the person who "doesn't mind" (in the original use case, the girlfriend). She makes the eliminations and picks.
- **Secondary:** the partner who opens the app and hands over the phone.

## 5. User flow

```
Intro ──► Mood (optional) ──► Dealbreakers (optional) ──► Cross out ──► This or that ──► Winner
  └────────────── "Skip to cross out" ─────────────────────────┘
```

Every step can be skipped or gone back to, and anything removed can be put back.

### 5.1 Mood (optional)

Two single-choice questions. These **only reorder** the options; they never remove any.

| Question | Options |
|---|---|
| How hungry? | Light bite · Proper meal · Starving |
| What kind of food? | Comfort food · Fresh & light |

- Each option shows example cuisines and a running "Top matches so far".
- Good matches (within 2 points of the best score) get a green dot later in the flow.

### 5.2 Dealbreakers (optional)

Three hard filters. Each one says exactly which cuisines it removes.

| Dealbreaker | Meaning |
|---|---|
| No spicy food | Cuisines where most dishes come with chilli heat as standard |
| No heavy food | Rich, filling food: creamy curries, pizza and pasta, pies and roasts, burgers and BBQ |
| No fried or greasy food | Deep-fried and oily food: fish and chips, fried chicken, takeaway classics |

A cuisine ruled out by a dealbreaker can still be brought back by tapping it on the cross-out screen.

### 5.3 Cross out

- 20 cuisines in four collapsible regions: Asian, European, The Americas, Middle Eastern & African.
- Tap a cuisine to cross it out, or "Nope" a whole region at once.
- Everything can be undone: "Bring back" works for a single cuisine or a whole region, and "Bring everything back" resets the lot.
- "Just pick one for us" gives a random pick from what's left.
- A sticky button starts "This or that" with every remaining cuisine.

### 5.4 This or that

- Two cuisines are shown at a time. The one she picks stays in; the other is knocked out.
- It goes through **every** remaining cuisine, which takes n − 1 picks. The weakest mood matches come up first, so the strongest meet near the end.
- "Neither" knocks out both, and "Either's fine" picks one at random.
- "Undo last pick" steps back one round, and any knocked-out cuisine can be put back. "Back to the list" leaves this or that.
- Taps are ignored while a pick is animating, so a double tap can't skip a round.

### 5.5 Winner

- The winning cuisine, with three dishes to try.
- A "Find [cuisine] nearby" link opens a Google Maps search.
- "Actually, nope" rules it out and offers the runner-up (the last one knocked out). After a random pick, it runs this or that on the rest instead.
- "Back to the list" returns to cross out, where only what *she* crossed out is crossed. "Start over" resets everything.
- The pick is saved to local history, so next time the cross-out screen can show "picked 3 days ago".

### 5.6 Meal diary

- A week view (Mon–Sun, with previous and next weeks) with breakfast, lunch and dinner slots for each day.
- A slot can be any of the 20 cuisines, "Home-cooked", "Skipped", or a short typed note.
- Every winner is saved as that night's dinner. "Actually, nope" swaps it for the new pick.
- **Planning ahead:** tapping today's or a future dinner offers "Help her pick". A banner then shows which night the pick is for.
- **Recommendations:** a cuisine logged on the same day or a day either side drops 3 points. Two days away drops 1. It's tagged on the cross-out and this-or-that cards, but nothing is removed.
- **Storage:** on the phone only (`localStorage`), with no account. Picks from before the diary are moved into it as dinners.

### 5.7 Health goals

A setting picked once and remembered on the phone. It's reached from the mood screen and the meal diary. Goals add to the same score as mood answers, so they only reorder and add green dots. They never remove anything.

| Goal | Effect |
|---|---|
| Eat lighter | Fresh +2, heavy −2 |
| Less fried food | Fried −3 |
| More veg | Veg-friendly cuisines +2 |
| More protein | Protein-rich cuisines +2 |
| Balance the week | After 2+ heavy meals in the last 3 days (from the diary): heavy −2, fresh +2 |

There are deliberately no calorie or nutrient counts and no "good/bad" food labels. Goals work at cuisine level, so they're a rough guide.

### 5.8 Edge cases

- **Everything ruled out:** an empty-state screen with ways to put things back.
- **One option left:** goes straight to the winner.

## 6. The menu

There are 20 cuisines. Similar ones are merged (e.g. "Mexican & Tex-Mex", "Indian & South Asian"). Each cuisine has:

- name and a line saying what it covers
- price level (1–3)
- dealbreaker tags (`spicy`, `heavy`, `fried`)
- mood tags (`comfort`, `fresh`, `quick`)
- three example dishes
- a Google Maps search term

| Region | Cuisines |
|---|---|
| Asian | Chinese, Japanese, Korean, Thai, Vietnamese, Indian & South Asian, Malaysian & Indonesian |
| European | Italian, British, Greek, Spanish & Portuguese, French, German & Eastern European |
| The Americas | American, Mexican & Tex-Mex, Caribbean, South American |
| Middle Eastern & African | Turkish, Middle Eastern, African |

The data lives in one plain-text block in `index.html` (see the README), so editing it doesn't need code changes.

## 7. Non-functional requirements

- **Platform:** a single static HTML page with no build step, no backend and no dependencies besides Google Fonts. Hosted on GitHub Pages.
- **Mobile first:** works at 375px wide with no sideways scrolling, and has large tap targets and a sticky main button.
- **Theme:** light and dark, following the system setting.
- **Navigation:** each step is a browser history entry, so the phone's back gesture steps back through the app. Finished steps in the header can be tapped to jump back.
- **Resilience:** progress is saved for the browser tab, so a refresh or app switch doesn't lose it.
- **Sharing:** link preview (title, description, image), app icon and web app manifest for "Add to Home Screen".
- **Accessibility:** real buttons with `aria-pressed` and `aria-expanded`, and visible focus states.
- **Privacy:** no analytics and no data leaves the device. History lives in `localStorage` only and the app works fine if storage is blocked.
- **Performance:** loads instantly. It's one small file.

## 8. Success measures

This is a personal project, so success is informal:

- A decision gets made in one go most of the time, without falling back to "you pick".
- She uses it again without being asked.
- Few "Actually, nope" or start-over moments after a winner is shown.

## 9. Decisions log

| Decision | Why |
|---|---|
| Ask what she *doesn't* want | Easier to answer than "what do you want?" |
| Cuisines only, merged | Individual foods made the list too long and too specific |
| Mood reorders, never removes | A soft hint shouldn't hide options she might still want |
| Only 3 dealbreakers | More felt like too many and overlapped with cross out |
| "Had lately" step removed | Cross out already covers it |
| "Familiar/new", "Sharing plates", "Special occasion" removed | Too vague; any cuisine can be shared or fancy |
| This or that covers every remaining option | Nothing left in gets skipped without her choosing |
| Collapsible regions on cross out | The full list was too big on a phone |

## 10. Open questions and ideas

- **Dessert:** a "Dessert after?" add-on on the winner screen (ice cream & gelato, waffles & crêpes, cakes & bakery, cookie dough & milkshakes, Asian desserts), rather than a 21st cuisine. Not decided.
- Dietary filters (vegetarian, halal, gluten-free) as extra dealbreakers.
- Location-aware results instead of a Maps search link.
- Not yet tested on a real phone.
