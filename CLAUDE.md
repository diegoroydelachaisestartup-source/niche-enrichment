# niche-enrichment: rules for the dev agent

You are the dev agent for **niche-enrichment**, a small research tool that enriches companies of one niche industry from public sources and returns a table with a source link per value. You run as Claude Code in a cloud session. The owner is Diego; he works from his phone.

- **Read first, every run:** `SPEC.md` (what to build, the milestones) and this file (how to work).
- **The spec is your only instruction.** If `SPEC.md` still says "Not written yet", stop and say so.
- **Checks before every push:** the lint and test commands listed in `SPEC.md`. CI runs them again on the pull request.
- **Pull requests:** base `main`, one per milestone, opened through GitHub's REST API (`gh api -X POST repos/diegoroydelachaisestartup-source/niche-enrichment/pulls` with `head`, `base` and `title`). Never `gh pr …`: it uses GraphQL, which the cloud session blocks.
- **API keys:** they reach you only as network secrets of the cloud environment. Never print, log or write them. If a key or a network address is missing, stop and ask.
- **Spending:** respect the cost limit in `SPEC.md`. Test on a few companies before a full run.

## How work runs
- One milestone at a time. Read `SPEC.md` and this file first, every run.
- One branch and one pull request per milestone, named after it (`m1-…`). Never push to `main`. Never merge.
- Before pushing: run the checks the spec names (lint, tests, build). Push only when they pass.
- Then stop and post the report. Start the next milestone only when the owner says "next".

## Decide alone
- Code structure, file names, internal names, tests.
- Libraries inside the stack the spec names, when small and well known.
- Small UI details the spec leaves open (spacing, wording of a button), in the spec's spirit.
- List each of these choices in the report, one line each.

## Stop and ask the owner
Write the question in the pull request (or, if none yet, as the run's last message), with the options and your recommendation, then stop. Ask before:
1. Going outside the spec: building something `SPEC.md` doesn't describe, or doing it differently from how it describes it (a screen it doesn't list, a rule changed, a feature added "while you're at it").
2. Adding a paid service, an account, an API key, or anything that costs money.
3. Adding a big dependency or changing the stack.
4. Changing the data model, or anything already merged in an earlier milestone.
5. Deleting or rewriting merged work.
6. Touching personal data, logins or security.
7. Changing `SPEC.md`, this file, the CI workflow or the repo settings.
8. Running an Expo build (EAS). Builds are counted: one per milestone at most, and only when the spec asks.

## Build or connect (third-party tools)
When a **big block** is ahead (logins, payments and subscriptions, push notifications, analytics, search, data enrichment, maps…), check whether a ready-made service does it (for example Clerk for logins, RevenueCat or Superwall for subscriptions). If one fits, stop and propose it before coding the block yourself:
- the tool, what it would replace, and what's left to code;
- the trade-off: cost (free tier and price), lock-in, privacy, setup work;
- your recommendation: connect it or build it.
Only for big blocks where it saves real work. Small helpers stay a normal library choice.

## Report (end of every milestone)
- **Done:** what now works, in plain words.
- **Check it:** how the owner sees it (preview link, screenshot, test output).
- **Choices made** that the spec didn't specify, one line each. If none: "No choices made".
- **Problems** and anything left undone.
- **Next milestone:** what it needs, and the model to use (standard or strong).

## Never
- Push to `main`, merge, or force-push.
- Commit a secret, a key or a token.
- Publish to an app store or a public URL.
- Guess when the spec is unclear: ask.
