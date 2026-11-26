# The Customer Is Always Something

A mobile-first customer service training game. One self-contained HTML file, no dependencies, no server needed.

## Play it
Open `index.html` in any browser, or upload it to GitHub Pages / any web host. Progress saves in the browser (localStorage).

## What's inside
- 91 simulated customer encounters (13 in each of 7 skill branches)
- 56 lessons in the Library
- 91 unlockable Phrase Cards (the Playbook)
- 8 ranks, Trainee to Customer Service Legend
- Rush modes: Daily (5), Holiday (10), Black Friday (15), with hearts

Branches: Calm Core, Tactical Empathy, De-escalation Language, Ethical Persuasion, Boundaries & Policy, Reading People, Safety & Escalation.

## Editing and adding content
`source/` holds the pieces: `head.html` (styles, branch and rank lists), `lessons*.js`, `s1.js` to `s6.js` (scenarios), `tail.html` (game engine).

A scenario looks like:

    SC(id, branch, minRank, title, customerName, emoji, archetype, realProblem, startMood,
       [ [customerLine, [ [yourOption, quality 0|1|2, customerReply, coachNote], ... 3 options ]], ... steps ],
       lessonText,
       [phraseCardText, phraseCardNote]);

Quality: 2 = strong, 1 = okay, 0 = backfires. Put new scenarios in a new file (e.g. `source/s7.js`), add it to the `cat` line in `build.sh`, then run `./build.sh`.

## Testing
From the `tests/` folder (needs Node):

    node test.js   # checks every scenario's structure
    node run.js    # plays every scenario best and worst, plus Rush mode

## Known gaps (honest list)
- Several steps have two weak options and one strong one (not a strict 2/1/0 spread). It plays fine; it just varies.
- Scenarios are single-path (choose, see reaction, move on). There is no free-typed response mode yet.
- Not yet tested on a physical phone, only simulated.
- Content is written as general-purpose retail/service training, not specific to any company's policies.
