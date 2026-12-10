# CLAUDE.md

<!-- The sections down to "Checks before pushing" (the context graph, the
notes and the compliance checks included) are the same in every irmahs-labs
repo; change them in irmahs-labs/template first. Replace the examples and the
sections after it for this app. -->

## Git branches

Always pull before making changes: run `git fetch origin` and start from the latest `origin/main` before the first edit.

- On a branch whose PR is open, bring it up to date with `origin/main` first
- On `main`, or on a branch whose PR is already merged, create a new branch from `origin/main` instead

Always name the branch after the feature or fix it contains, never a random or generated name.

- Format: `<type>/<feature-name>` in lowercase kebab-case
- Types: `feat`, `fix`, `chore`, `docs`, `refactor`
- Examples: `feat/contact-form`, `fix/dark-mode-contrast`, `docs/claude-md`
- If the session assigns a generic branch (for example `claude/<random-words>`), create a feature-named branch instead and push there

## Pull requests

- Never push to `main`. Every change goes in through a pull request.
- Open the PR and stop there: never merge it, not even when CI is green. Irma reviews and clicks merge.
- Deploys run on merge to `main`. Re-run a deploy only when Irma asks.

## The context graph and the notes

Irma's notes on every irmahs.dev app are in her Obsidian notes, the repo irmahs/my-obsidian-notes (checked out at `~/Dev/my-obsidian-notes`), under `Self Hosted/`.

- Before starting work, read `Self Hosted/Context Graph.md` from that repo's `origin/main`: how irmahs.dev and every subdomain fit together (the proxy, the account service, which app talks to which, where each keeps its data). Without a checkout, read it with `gh api repos/irmahs/my-obsidian-notes/contents/Self%20Hosted/Context%20Graph.md -H "Accept: application/vnd.github.raw"`.
- When a change alters what the app is or does, update the notes too:
  - `Apps.md`, the app's section;
  - `Technologies.md`, if it adds, removes or changes a technology;
  - `Context Graph.md`, if it changes a subdomain, a redirect, a link between apps, who asks whom (sign-in, admin checks, internal calls), or where data lives. Update both the graph and the table.
- The notes go in through their own pull request, like any other change: a branch from the notes repo's `origin/main`, never their `main`. The local checkout is often left on an old branch, so work in a `git worktree` of `origin/main` rather than touching it. Link the app's PR in the notes PR.

## Footer and privacy

Every irmahs.dev app's footer links the legal pages (legal notice, privacy, terms of use, cookies), which live on irmahs.dev: copy `src/components/site-links.tsx` from an existing app (irmahs-labs/minigames) and put it in the footer. The privacy policy there (`src/lib/legal.ts`) describes what the apps collect by kind, not app by app, with every cookie and outside service named: a new app or a change that brings a new kind of personal data, a new cookie, or a new outside service updates it in the same change; one that keeps the same kinds of data does not. Collect only what the app needs, and nothing that needs a consent banner (no analytics, ads or tracking cookies; CNIL guidelines 2020-091).

## The compliance checks

Every app was checked against these on 2026-12-02 (irmahs-labs/auth#25 and the PRs that followed in each app). A new app follows them from its first commit:

- **Rate limits per visitor.** Every route that reaches the database, the account service or an outside API has a limit. Key it on the account when signed in, else on the visitor's address from Cloudflare's `CF-Connecting-IP` first, then `X-Forwarded-For` (for local runs): behind Cloudflare and Caddy, `X-Forwarded-For` is a Cloudflare server, which lumps visitors together. Keep the addresses in memory only, never stored or logged. Cap request bodies and, for WebSockets, message sizes.
- **Fonts served by the app.** Fontsource packages or `next/font`, never `fonts.googleapis.com` or `fonts.gstatic.com`: every visit would send the visitor's address to Google.
- **Outside APIs from the server.** The browser talks only to the app and `auth.irmahs.dev` (and Google's picture host, for a signed-in visitor's photo); the server calls any outside API, so the visitor's address never reaches it. A new outside service is named in the privacy policy in the same change.
- **No secret in the browser.** Keys, tokens and database addresses stay on the server; only public `VITE_*` values reach the build. The shared CI's `browser-files` check looks for them in the built files.
- **Who someone is** comes only from the account service, asked with the visitor's cookie; never an account id from the request body. Writes check the request's `Origin`.
- **Anything paid** (an AI model, a paid API) has a daily cap in the app and a spending limit at the provider. A chat bot says it is an AI and never states, invents or guesses a policy, price or promise.
- **No face scans or biometrics**, and nothing that sends texts or emails without consent.

## Checks before pushing

```sh
npm run check      # Ultracite (oxlint + oxfmt); CI fails on it
npm run typecheck
npm test           # vitest
npm run build
```

The PostToolUse hook in `.claude/hooks/ultracite.sh` runs Ultracite and the typecheck on every file you edit.

## What this is

What the app is, where it runs (`<name>.irmahs.dev`), and what it is built with.

## Design

Apps use Cute Matcha's app look (the _Apps_ section of Irma's Cute Matcha design system), in both of its themes, with colours from its role tokens. Say here which parts of the app follow it and how.
