# PowerUP plugins

Free Claude plugins from PowerUP, a retail operations platform. This repo is
public and holds two plugins, listed by one marketplace file at its root.

| | Retail operations | Extension builder |
| --- | --- | --- |
| Who installs it | A store owner or operations manager | Whoever owns the code of a POS extension built with PowerUP |
| Where it runs | Claude chat or Cowork | Claude Code, in the extension's repo |
| Ends in | A review and a plan of actions | A deployed extension in their own Shopify app |

They are two plugins on purpose: different people, different connectors, and
skills that would compete for the same request if mixed. Do not merge them.

**Status (2026-12-12):** decisions only. Nothing is built; the repo holds this
file and the license.

## This repo is public

Everything committed here is read by strangers. Never commit:

- a merchant's name, figures, exports or screenshots, even as a test fixture
  or an example in a skill. Examples use invented stores and numbers;
- code, paths, table names or internal issue numbers from PowerUP's private
  repositories;
- a key, token or connector URL that is not already public.

Test a skill against real data outside the repo and commit only the skill.

## Rules for every skill

- **A skill that does not need PowerUP must work fully without it.** It may
  say what PowerUP would add. It never stops halfway to ask for a sign-up.
- **Stay in the plugin's lane:** retail operations in one, Shopify POS
  extension development in the other. No general-purpose skills.
- **Each rule has one home.** A skill that needs logic another skill owns
  calls that skill; it does not carry a copy. See "Who owns what" below.
- **Write against a category, not a product.** "If a spreadsheet tool is
  connected, offer to save the list there", not "save it to Google Sheets".
- **Check the inputs before advising.** A review that reads stale stock or
  half-attributed sales gives confident wrong advice. Say what is missing and
  stop, or skip the step and say so.
- **Every skill is maintained.** A stale skill under the PowerUP name costs
  more than a missing one. Do not add a ninth without a reason.

## Retail operations plugin

### Where the data comes from

Three routes, and every skill must work on each one it claims:

1. **PowerUP connector**: sales, team, staff weeks, inventory, records; saves
   reports and tasks.
2. **Shopify's store connector**: orders, products, stock per location.
3. **An uploaded report**: an inventory export plus a sales export, from any
   POS.

### Connectors

- **Bundled:** PowerUP and Shopify only. Each bundled connector is a sign-in
  prompt for someone who may not have that tool.
- **Used when present, never bundled:**
  - spreadsheets and files: read a buy plan, targets or exports; write a
    transfer or markdown list back as a sheet. For someone without PowerUP
    this is the only place a plan can live between runs;
  - team chat: send each store manager their part of the plan;
  - staff scheduling: hours worked by store and hour, for the lost-hours
    finding.
- **Left out on purpose:** other POS systems (the upload route covers them),
  accounting tools, email and calendar.

### The eight skills

All eight ship together. The names are working names.

| Skill | Answers | Needs |
| --- | --- | --- |
| Get the data | Called by the others, not asked for directly | Any one route |
| Transfer list | "What should I move between stores?" | Two or more stores |
| Markdown plan | "What do I clear, and when?" | Cost on items |
| Buy plan | "What do I net out of the next order?" | A year of sales |
| Seller coaching | "Who needs coaching, and on what?" | Staff on sales lines |
| Stock health review | How long the stock lasts, where money is stuck, what to stop buying, move or mark down | Stock and a year of sales |
| Sales and selling review | Whether stores grow like for like, where sales are lost, who sells best and why | A year of sales with the year before |
| Make the plan | Turns a review into four to six actions, each with an owner, a date and the dollars at stake | A finished review |

### Who owns what

- **Get the data** owns: finding which route is available, mapping an
  export's columns, the input checks, and stating what this run cannot see.
  Stock checks: last good inventory sync, lines below zero, items with no
  cost, how many units sold match an item in stock. Sales checks: share of
  sales lines with a staff member, staff records with no name, stores opened
  inside the window.
- **The four small skills own their step.** The reviews run them for that
  step and hold no copy of the logic:
  - Transfer list: a size at a store that has not sold there in a year, while
    another store sold it in the last 90 days and has one or none left;
  - Markdown plan: the slow tail and stock that sold nothing, share of stock
    already marked down, discounts as a share of sales, a clearing schedule;
  - Buy plan: carryover and over-cover netted out of the next order;
  - Seller coaching: each seller with real volume against the house
    benchmark, and what the best seller does differently.
- **Stock health review** keeps: overall cover (days of supply and turns, for
  the company and each store), the ladder by product (days of supply at 90
  and 365 days, split into "over 90 days" and "not selling"), and seasonal
  stock (each category against what it sold in the same coming months last
  year, so summer stock in November reads as carryover, not dead).
- **Sales and selling review** keeps: like-for-like growth (new stores and
  online shown apart), what moved (transactions, average sale, units per
  transaction; traffic and conversion where counters exist), when (by day of
  week and hour against last year), and setup gaps.
- **Make the plan** owns the output. Without PowerUP the plan is a document,
  or a sheet if a spreadsheet tool is connected. With PowerUP the actions are
  saved as a report, tasks, stock lists and coaching plans, and the next run
  reports progress against them.

Not settled yet, decide before writing the skill concerned: which skill owns
depth and breadth (styles ranked by units sold), the size-share comparison,
and the store benchmark (units per transaction, add-on rate, average sale by
store).

### Where the nudge goes

Suggesting a connector happens only in **Get the data** and **Make the
plan**, never inside the analysis:

- at the start, once: if they upload a file while a connector is available,
  say it can pull the data itself next time;
- where a step is skipped: "No staff on this export, so the seller table is
  skipped. Shopify or PowerUP has it.";
- at the end: what saving the plan into PowerUP adds, which is that next
  month's run remembers this one.

### Build order

1. Get the data, with a real run on the Shopify route and the upload route
   before anything else is written. Both are untested, and they are the main
   risk across all eight skills.
2. The four small skills, each tested alone against a real merchant's data.
3. The two reviews: their own steps plus calls to the small skills.
4. Make the plan.

## Extension builder plugin

Not mapped in detail yet. What is decided:

- **Connectors:** Shopify's developer MCP (docs and API schemas, not the
  store connector), GitHub, and PowerUP only if the extension calls
  PowerUP's backend.
- **Skills, as a first sketch:** set up a Shopify app, deploy the extension,
  test it on POS, change it safely.
- **The merchant's own code never goes in the plugin.** A published plugin is
  the same for everyone. Their code is handed over as a repo or a download,
  with a `CLAUDE.md` at its root that says what the code is and points here.

## Checks to add

- **Connector drift.** The retail skills name PowerUP connector tools, which
  are defined in PowerUP's private codebase. A tool renamed there breaks a
  skill here without any error. Planned: a CI check that compares the tool
  names the skills use against the live connector's tool list. Until it
  exists, check the names by hand before a release.

## Not verified, read the current docs first

- The plugin and marketplace manifest format, and whether one marketplace
  file can list both plugins as assumed above.
- The public Claude plugin directory's submission and listing rules.
- The convention for declaring optional connectors by category.
- What Shopify's store connector can pull at a real merchant's volume: a
  year of orders and stock per location.
- Whether every figure a skill needs is returned by the PowerUP connector
  today. Hourly transactions, last-sold age and markdown share were not, as
  of this date.

## Where it lives

- The repo will move to a PowerUP organisation on GitHub and may be renamed.
  Do not hard-code the owner or repo name in a skill; the README's install
  command is the one place it appears.
- The plugins are promoted from pages on the PowerUP Hub, which link here.
- License: MIT.

## Commits

- Start the subject with a [gitmoji](https://gitmoji.dev/).
- Subject at most 50 characters including the emoji; body wrapped at 72.
- A blank line between subject and body.
