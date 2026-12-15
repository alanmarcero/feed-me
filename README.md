# feed-me

An AI agent skill that plans, places, cancels, and reconciles ezCater meal-program lunches against a daily stipend and personal dietary rules. It opens the live ordering site in a browser, prices hidden option modals, stays at `$0.00` out of pocket, and reports back in short greentext.

![feed-me preview](docs/screenshots/preview.png)

## Goals and hard rules

`SKILL.md` orders decisions around three goals, in priority order:

1. Try new foods: an untested dish that clears every gate beats a previously liked dish.
2. Hit macro goals: protein floors and calorie or carb ceilings read from `dietary-preferences.md` act as gates.
3. Stay hands-off: act first, minimize questions, and verify every placed order automatically.

Several constraints are enforced on every run:

- Never enter a credit card. Any checkout prompt for payment stops the build and backs it down until the total reads `$0.00`.
- Claim every open day independently using that day's own subsidy, skipping dates recorded under Days off.
- Spend inside the post-tax band (`$18.00` to `$19.99` on a `$20.00` stipend at 7% meals tax, which equals `$16.83` to `$18.68` pre-tax).
- Order one real menu item (plus at most one upgrade or add-on), check that utensils are unchecked on the review page, and validate special-instructions notes to one short, polite, actionable ask.
- Never type or request a password; pause at the login screen and let the user sign in.
- Keep responses in greentext for receipts and reports, and switch to plain English for kitchen notes and any question that needs a user decision.

## Modes

| Mode | Invocation | Behavior |
|---|---|---|
| Order | `/feed-me` | Reads menus for every open day, plans rotation across the batch, places one order per day, and runs a lazy sync |
| Full sync | `/feed-me sync` | Scrapes Upcoming, Completed, and Canceled tabs plus every detail page to reconcile `order-history.md` and `dietary-preferences.md` without placing orders |
| Lazy sync | Automatic after order/cancel, or `/feed-me lazy sync` | Reads all three tab lists and opens detail pages only for new, newly rated, incomplete, or changed rows |
| Refine | `/feed-me refine` | Reads local files only, compares rules against ratings, surfaces gaps, and settles cheat-day preferences |
| Cancel | `/feed-me cancel <which>` | Verifies a pending order on the Upcoming tab, cancels it, and marks the date under Days off for plain cancellations |
| Swap | `/feed-me cancel <which> and reorder` | Builds a replacement draft first, cancels the original, confirms `$0.00` total on the freed subsidy, places the replacement, and syncs |
| Advise | Paste menus or ask for options | Returns a ranked slate without placing orders |

## Ranking, rotation, and reviews

Every build is estimated component by component (protein, sides, starch, bread, cheese, sauce, oil) and recalculated on the review page before submission.

- Format rotation tags orders as `salad`, `carb-base`, `protein-plate`, `bowl-no-grain`, or `soup-forward`. No format repeats back to back, `carb-base` appears at most once in three orders, and any rolling window of four covers at least three formats.
- Past orders carry two return signals from ezCater's 0-4 rating scale and repeat history: Anchors (rated 4 and re-ordered) beat untested options on ties; Loved kitchens (rated 4 once) allow repeats; Habits (re-ordered without a 4) act as backups; ratings of 1 or 0 retire the dish.
- Cheat day triggers when a top-rated favorite cuisine lands on a menu and cannot hit a macro floor inside the budget; the skill asks before bending the macro gate while keeping allergies and `$0.00` out of pocket fixed.
- Preferences carry provenance tags: `stated` rules change only when the user says so, `derived` rules update when ratings stop backing them up, and `provisional` rules are tested on future runs.

## Personal data files

`dietary-preferences.md` and `order-history.md` live locally in the skill directory and are listed in [`.gitignore`](.gitignore) so personal dietary limits and order logs stay out of the public repo. If neither file exists yet, `/feed-me` runs a full sync from the ezCater account first, derives provisional rules, asks up to five targeted questions (allergies first), and proceeds.

## Install and browser drivers

Copy `SKILL.md` into your local skills directory, or ask your agent to install `https://github.com/alanmarcero/feed-me`:

```bash
mkdir -p ~/.claude/skills/feed-me
cp SKILL.md ~/.claude/skills/feed-me/SKILL.md
```

Live ordering uses the first browser driver available in the session:

1. Playwright MCP (`browser_navigate`, `browser_evaluate`, `browser_click`, `browser_snapshot`) in terminal sessions.
2. The Claude desktop built-in browser pane (`mcp__Claude_Browser__*`).
3. [Claude in Chrome](https://claude.com/chrome) (`mcp__claude-in-chrome__*`), required for unattended scheduled runs because Chrome retains the ezCater login session across runs.

With no browser driver available, the skill runs in advise-only mode on pasted menus.

## Scheduled runs

For automated daily morning checks, sign in to `mealprogram.ezcater.com` once in Chrome with the Claude in Chrome extension active, enable the Chrome connection in Claude desktop, create a daily morning scheduled task invoking `/feed-me`, and run it once interactively to approve tool permissions. Keep Claude desktop open and the Mac awake at fire time; the scheduled prompt launches Chrome and opens a window if none is open.

## Files

- [`SKILL.md`](SKILL.md): complete ordering, scraping, macro estimation, rotation, cancel/swap, refine, and scheduling specification
- [`.gitignore`](.gitignore): keeps `order-history.md` and `dietary-preferences.md` local
- [`LICENSE`](LICENSE): MIT license
- [`docs/screenshots/preview.png`](docs/screenshots/preview.png): greentext receipt, spend-band math, rotation tags, and ranking tiers

## Notes

Protein and calorie numbers are component-level estimates because ezCater listings do not publish full nutrition facts.

## License

[MIT](LICENSE)
