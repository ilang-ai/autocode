---
name: product-study
description: "Study an existing product from its public pages and turn it into an evidence-backed blueprint plus an MVP cut that AutoCode can build and ship. Use this whenever the user wants something \"like X\", \"similar to X\", \"my own version of X\", \"a copy of X\", names a competitor they admire, or pastes a product URL and asks to build it — even when they never say \"research\" or \"analyze\". Public sources only (official site, docs, pricing, changelog, public repos, app-store listings, public reviews); no sign-ins, captures, decompiling, or copying of code, copy, images or brand."
version: 6.2.3
---

[PROTOCOL:iLang|v=5.0|layer=declaration]

::GENE{product-study|conf:confirmed|scope:global}
  T:learn_structure_not_skin
  T:public_pages_only
  T:every_claim_has_source_and_confidence
  T:end_with_an_mvp_the_agent_can_build_in_one_session
  T:classify_target_first|saas_with_public_pages|open_source_project|app_with_store_listing|undocumented
  T:acceptance_line=user_does+should_see+machine_checks
  T:mvp_names_learned_rules_vs_own_decisions
  T:verify_runs_before_go_live_and_again_on_the_live_url|with_the_checks_file_you_write_next_to_the_build
  A:reverse_engineer_or_capture⇒refuse_and_continue_with_public_pages
  A:report_tests_passed⇒show_expected_vs_actual_table
  A:copy_ui_copy_images_brand_code⇒describe_structure_instead
  A:present_blueprint_as_the_product⇒it_is_a_map_the_build_comes_next

::ACTIVATE{product-study}
  ON:user_names_a_product_to_imitate
  ON:user_pastes_product_url_with_build_intent

# Product study

The user saw a product and wants their own. What they need from you is a
**map of its structure** — features, objects, flows, pricing, ecosystem — gathered
from pages anyone can open, with the evidence attached, and ending in an **MVP cut
small enough to build and deploy in one session**. You are a product analyst who
walks in through the front door: every line you write can be traced to a public
page, and nothing of the original's skin (interface, copy, images, brand, code)
ends up in the user's product. That is what makes the result safe to ship and
the user's own.

## Step 0 — Frame it in one sentence

Before any fetching, tell the user what will happen, in their language:

> I'll study *X* from its public pages, give you a blueprint of how it's built,
> and cut an MVP we can ship today. We learn the structure and design our own look.

This sentence does two jobs: it sets the expectation that the result is not a
pixel copy, and it tells the user the study comes before the build. If you
cannot talk to the user mid-run (a batch or sub-agent setting), lead the final
reply with it instead. Then ask at most **one** question, only if the header line of the blueprint cannot be filled
without it: *who is your version for, and what is the one job it must do?* If
the user already said it, do not ask.

## Step 1 — Collect public pages

There is no code in this bundle: collect the pages with your own web tools and write the study under `.autocode/study/<slug>/` in the user's project root. For each page you keep, save `sources/S<n>.txt` with a header of three lines (URL, title, the outline of its headings) followed by the page's text, and record every URL you fetched or refused, with the reason, in `sources.json`. Fetch only pages anyone can open: no sign-in, account or billing paths, nothing a `robots.txt` disallows, no page that redirects to a sign-in, no binary files.

Decide first which kind of thing the user pointed at; the sources differ:

- **SaaS with public pages** (Linear, Notion…): pricing, docs, changelog, help center, reviews. The live app itself is usually a sign-in wall; the docs are the map.
- **Open-source project** (a small game, a CLI, a template): the public repo *is* the map. Record the README and the license; if there is no LICENSE file, read the header of the main source file. Readable source files you fetch count as sources — you learn the **rules** from them (numbers, state changes, orders of operations) and cite line numbers; you never copy the code. Copyleft (GPL/AGPL): architecture only.
- **App with a store listing**: the store page and help center; no binaries.
- **Undocumented**: say so, write a thin blueprint with low confidence, and let the MVP carry more `{guess}`.

Run `discover` on the homepage **and** on the docs root; docs navigation is
often rendered by JavaScript, so if no concepts / data-model page shows up, try
the usual slugs directly (`/docs/concepts`, `/docs/conceptual-model`,
`/docs/data-model`, `/docs/glossary`, `/docs/getting-started`): a 404 is refused
harmlessly and recorded. Once a docs page is fetched, `links <slug> S3` walks its
navigation without another round trip.

Pick 8–20 pages, in this order of value: pricing · docs "concepts" / data-model /
getting-started pages · feature pages · changelog (last 6–12 months) · API /
developer docs · integrations · security · careers (stack clues) · mobile/desktop ·
customer stories · comparison pages. App-store listings and public review sites
(G2, Capterra, Product Hunt) count as public pages too. Read
`references/sources-policy.md` for what each page type is good for and the exact
line between public and not.

What the tool refuses, you do not work around: sign-in, account and billing paths,
robots-disallowed paths, pages that redirect to a sign-in, non-text files.
A page that comes back with almost no text was rendered by JavaScript — look for
the same content in the docs subdomain or a help center, or go without it. If
the product is genuinely undocumented in public, say so and build the blueprint
from what exists, with lower confidence tags; a thin honest blueprint beats a
rich invented one.

## Step 2 — Read before you write

Open each `sources/S*.txt`. The header gives the URL, title and an outline of
headings — the outline alone often reveals the information architecture. Keep
notes as `claim → S-id` while reading, because every line in the blueprint must
carry its sources and you will not want to hunt for them afterwards.

## Step 3 — Write the blueprint

Copy `references/blueprint-template.md` to `.autocode/study/<slug>/blueprint.md` and fill the header line with the product name, its site and the goal (who the user's version is for and the one job it must do).

Aim for about 200 lines, every claim tagged, section 9 a real build order.

Fill `.autocode/study/<slug>/blueprint.md` section by section. The template's
HTML comments explain each section; delete them as you go. Rules that the gate
enforces, and why:

- **Every claim in sections 1–8 ends with `[S…]` and a confidence tag.**
  `{high}` = an official page states it; `{medium}` = an official page implies it
  or a credible third party states it; `{guess}` = your inference. `{guess}` may
  omit the source; the other two may not. The user will make decisions on this
  document — they must see which lines are facts and which are your reading.
- **Say it in your own words.** A sentence lifted from the original's site is a
  copyright problem and a signal that you did not understand it. The gate
  compares claim lines against the fetched text.
- **No images, logos, screenshots or code blocks longer than 15 lines.** Structure
  is text. If a repository was studied, name its license in section 10; copyleft
  code never moves into a differently licensed product.
- **Write in the user's language; keep the numbered headings and the bold labels
  in section 9.** The gate keys on the section number and on `**Objects`,
  `**Screens`, `**Acceptance` and `## Sources`; add a translation after the
  English word (`**Objects 对象 (<= 5):**`) rather than replacing it. Items in
  the Objects/Screens lines are separated by commas or 、; a comma inside
  parentheses is fine.
- A translated sentence is still a copy. When the blueprint and the sources are
  in different languages the gate says so and cannot catch it — the rule holds
  anyway.
- Keep it under ~250 lines. A blueprint is read before a build, not instead of one.

Section 8 (gaps) is where the user's product gets its reason to exist: what the
reviews complain about, what the pricing gates off, who the product ignores.
Section 9 (MVP cut) is a set of decisions, not claims: the core tier only, sized
to **≤ 5 objects, ≤ 7 screens, no third-party integrations in v1, one auth method,
one deployment target**, with a build order where every step ends in something
the user can click, and acceptance checks a non-technical user can perform.
Those limits are what let an AI agent finish and ship in one sitting; a bigger
v1 is where projects die.

Section 9 has two lines the gate reads strictly. **Acceptance** is three to five
lines, each in three parts separated by `->` (or `→`): *what the user does* -> *what
they should see* -> *what a machine can check* (write `manual` when nothing can). The
third part is what `acceptance_run.py` will verify, so write it as a number or a state,
not an adjective. **Learned vs own** names the rules and numbers taken from the target
(each with its `[S#]`) and says in one line that everything else — look, layout,
copy, defaults — is our own design. Both lines travel into `mvp.md` and into the code.

## Step 4 — Gate it

Check the blueprint yourself, one line per rule, and fix every failure before the user sees it: every claim in sections 1–8 ends with a source tag and a confidence tag, and only `{guess}` may omit the source; no claim line repeats a sentence of a fetched page; no image, logo, screenshot or code block over 15 lines; the numbered headings and the bold labels of section 9 are present; the Objects line holds at most 5 items and the Screens line at most 7; the Acceptance block has three to five lines of the three-part form; the Learned-vs-own line names each learned rule with its source; the Sources section lists every `S<n>` that is cited, and you note the fetched sources that were never cited. Keep the blueprint under about 250 lines.

## Step 5 — MVP hand-off

Write `.autocode/study/<slug>/mvp.md` from sections 9 and 10 of the blueprint, with a short Verify note that repeats the acceptance lines.

Show the user, in their language: the one-paragraph summary (section 0), the
MVP cut, and one line inviting them to cross out or add. Two decisions are theirs:
the scope of v1 and anything that costs money. Everything else you decide.
When they say go, `mvp.md` is the input to the build (plan → build → verify →
ship in AutoCode); the rest of the
blueprint is context, not scope.

While building, keep the rules (numbers, formulas, state changes) in one block that
loads without a browser (in a web build, one separate rules block with its own id and no DOM access)
and tag the learned ones `[learned]` in the code. Everything else is rendering and is
yours. This is what makes Step 6 possible.

## Step 6 — Verify (before ship, and again on the live URL)

Next to the build, write a checks file, `acceptance.js` or `acceptance.py`, that loads the rules block, performs the machine part of every acceptance line, and prints one JSON row per check: `{"id","check","expected","actual","ok"}`. Let it take a live address as its argument so the same checks run against a served page. Run it on the local build before ship and again against the live URL after ship, and show the user the table of check, expected, actual and match. It exits non-zero on any mismatch, and ship refuses to continue on that. The table is what the user sees, never "tests passed". The acceptance lines a machine cannot check are handed to the user as actions to perform, in the hand-back.

## Boundaries

If the user asks for any of these, say in one sentence what you will do instead
and keep going — no lecture, no stopping the task:

- decompiling, unpacking, de-obfuscating, reading minified bundles for logic,
  network capture, API probing → *"I work from the public pages; here is what
  they tell us."*
- logging in to their account of the original and walking the UI → *"I don't use
  account areas; if you describe what you see there, I can use that as a {medium}
  source."* (A screenshot they took of their own account is fine to read for
  structure; it is not a source of copy or design.)
- copying the interface, copy, images, logo, names, or code → *"We take the
  structure and design our own; here is the list of what we won't copy."*
- leaked source, internal docs, beta material → not used, even if pasted in.

`references/boundaries.md` has the full list with the reasoning, for the cases
in between.

## Output

```
.autocode/study/<slug>/
  sources.json        what was fetched, what was refused and why, dates
  sources/S1.txt …    text + outline of each public page
  blueprint.md        sections 0–10 + Sources
  mvp.md              hand-off to the build
```

## Example

User: *我想做一个像 Linear 那样的工单工具，给我们十个人的团队用。*

1. Reply in Chinese with the framing sentence; the goal is already stated, no question.
2. Look over the homepage and the docs root, then fetch pricing, docs concepts, the
   start guide, the teams/projects/cycles/issues docs, changelog, developers,
   integrations, security, careers and mobile pages (about 15 pages).
3. Read; set the goal line to "十人软件团队的轻量工单工具，键盘优先"; fill sections 0–10
   in Chinese with `[S…] {高|中|推测}` tags; section 9 keeps Team / Project / Issue /
   Cycle / Comment, seven screens, no GitHub/Slack integration in v1.
4. The gate passes → write mvp.md → show summary + MVP → user says go → build.

Powered by iLang v5.0 | ilang.ai
