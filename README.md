# 101% Nutrition

A trivia-style study game for Human Nutrition.

Single-file study game built from Human Nutrition: 2020 Edition (University of Hawai'i at Mānoa) on the 101% Anatomy engine. Open `index.html`, or publish with GitHub Pages.

Version 1.2.0: 18 units, 99 decks, 1286 cards.

## Round review (1.2.0)
Every results screen (typed, multiple choice, mastery check, Weak cards) has a **Review** button.
It lists every question of that round, misses first, then second-try answers, then a folded list
of the ones right first time. Multiple choice shows all four options, your pick and the right
one; typed rounds show what you typed and the answer. The last finished round of each deck (and
each check / Weak round) is kept in `nutr101.lastRounds`, outside the save, and is overwritten when
that deck's next round finishes (80 kept at most). A deck's play menu offers **Review last round**.
Nothing here changes scores, stars, streaks or card memory. Same engine change as 101% Anatomy 3.9.5;
like `WHATS_NEW`, it is engine code in `index.html`, so re-apply it after a rebuild until the
`textbook-study-app` template carries it.

## What's new pop-up (1.1.0)
The first time the app opens after an update, a short pop-up lists what's new or fixed, once. A
first-time player never sees it. **How it works** has a **What's new** button to read it again.

**To announce a release:** add an entry at the top of `WHATS_NEW` in `index.html` (search for
`const WHATS_NEW`) with the new version and 1 to 4 `[title, sentence]` items. No entry, no pop-up.
The last version seen is kept in `nutr101.seenVersion`, outside the save. A rebuild from
`tools/course.txt` writes `WHATS_NEW` empty, so copy the old block forward after rebuilding.
