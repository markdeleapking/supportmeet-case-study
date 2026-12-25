# SupportMeet

**Write what you are going through and get matched to circles of people who have lived it, plus the programmes, professionals and practical help that fit your situation. Free for members.**

[Live site](https://supportmeet.com) · [Three minute film](https://youtu.be/8pd7v1iVij8) · Built and run by [Mark DeLeap King](https://markdeleapking.com)

![SupportMeet home page](screenshots/desktop.png)

## The problem

Someone gets a diagnosis, loses a job or loses a parent, and the people around them do not quite understand. Elsewhere in the world there are people living the same thing, but finding them means hunting through forums, search results and directories. Most support sites are built to keep you scrolling. They do not start from what you wrote, and they rarely put peers, professionals and practical help in one place.

## What I built

- **Start with your own words.** A member writes a story under a name of their choosing and says what would help: someone to talk to, advice from people who have been there, money or housing help, a professional. There are more than thirty kinds of help to pick from.
- **Matching that files the story.** A language model reads the story against a catalogue of situations and returns up to four matches, the stage the person is at (just started, in it, getting through, through it), the language and any sign of urgency. If nothing fits well, it proposes a new situation and a circle opens for it.
- **Circles by situation, language and country.** Members are placed automatically in a worldwide circle for each situation, a language circle, and a country circle once enough people are near. Chat is live, messages can be translated with one tap, and each member's local time is shown.
- **Support requests that get followed up.** Each kind of help becomes a request. People best placed to answer are told: a buddy, members who lived the same situation (those further along first) and circle members. The asker marks what helped and closes it, and a check-in asks later whether it did.
- **A plan and matched help.** A short checklist of next steps written for the story, plus charities, programmes, professionals and crisis lines for the member's country. Practical needs can start a request on the sister site HelpBLESS in one tap.
- **Rooms for hard moments.** A calm room, a feelings wheel, lanterns, a 3am room, a journal, a safety plan, and a quick exit button on every page.
- **Gatherings and groups.** Member-planned gatherings with prompts, calendar invites and reminders, plus small private groups formed by invitation.
- **Paid extras that keep core support free.** Supporters pay what they can from $5 a month for Plus. Professionals can be listed, featured or put in the spotlight, host small paid programmes and sell one to one sessions. Hospices, funeral homes and employers have partner plans.
- **Sign in with a passkey,** with browser autofill, as well as a password or the OneLifeVibe account.

## Watch it

A three minute film on what SupportMeet is, how one story gets matched, who it is for and what it costs.

<a href="https://youtu.be/8pd7v1iVij8"><img src="screenshots/film.jpg" alt="SupportMeet film on YouTube" width="640"></a>

## Architecture

```mermaid
flowchart LR
  V[Member] --> CF[Cloudflare<br/>WAF, Turnstile]
  CF --> C[Caddy<br/>health checked pool]
  C --> A[Next.js process A]
  C --> B[Next.js process B]
  A --> DB[(Postgres)]
  B --> DB
  A --> M[Story matcher<br/>LLM picks, catalogue validates]
  M --> DB
  DB -- LISTEN and NOTIFY --> S[Live chat over SSE]
  S --> V
  A --> P[Stripe and PayPal billing]
  T[systemd timers<br/>digests, retries, billing sync] --> A
```

## Engineering highlights

- **Live chat with no message broker.** Each process keeps one Postgres `LISTEN` connection and fans events out to the open server-sent event streams. Payloads that would pass the 8000 byte `NOTIFY` limit are sent as an id and the stream loads the row. Streams check circle membership, skip typing hints for blocked members, and clients reconnect and catch up from the last id they saw.
- **A language model suggests, the catalogue decides.** The matcher only sees situations that fit the writer's age band, then the result is filtered again. Summaries shown to circle members are written without names, small places or employers. If the model is unavailable, a keyword matcher takes over, so sharing a story never fails.
- **Crisis language never blocks anyone.** A match shows crisis lines privately to the writer and flags the story for a person on the team. A loss to suicide is treated differently from someone at risk, and emergency numbers are chosen by country. Self-harm and danger reports never auto-hide a post, so a person reaches out instead.
- **Trust is earned, not appointed.** New members can reply and post in circles. Private messages and planning gatherings open after a week, a confirmed email and some real participation. An upheld report takes trust away for a while. Reports from trusted members add up to hide a post until staff look, and nobody is removed by vote.
- **Suggestions with hard gates.** The sister-site picker is a pure function. Crisis, the 3am room and forming circles get nothing but help. Nothing for children after child or pregnancy loss, no shopping when money is tight, and adult services only for adult age bands. A test file covers the rules.
- **Passkeys without extra tables.** Registration and sign-in challenges live in a short-lived signed cookie scoped to the passkey routes and are read once. Sign-in is usernameless, and banned or deleted accounts are refused.
- **Deletion that cannot charge a ghost.** Erasing an account cancels card and PayPal subscriptions first. If one cannot be cancelled, nothing is deleted and a retry continues. Circle messages are blanked so conversations keep their shape, and the account row is anonymised so the address can sign up again.
- **Payment states that match reality.** Bank debits can still be processing after checkout completes, so access is granted only when the payment is paid. Pending payments are re-checked for 21 days before they count as failed. Card and PayPal share one grant path, and a newer paid purchase supersedes an older one.
- **Rate limits that hold across processes.** Most limits are in-process sliding windows. Sign-in and reset limits are also counted in Postgres under a hashed key, so a visitor cannot spread attempts across the two app processes.
- **Deploys with no gap.** Caddy hashes each visitor to one process and drops one that fails its health check. The deploy script restarts the processes one at a time, waiting for each to be healthy and warm, and rolls back if the health check fails.
- **A nonce on every page.** Each HTML response carries its own Content-Security-Policy nonce, so no page is prerendered without one, and a test guards that.
- **Calm by design.** Member content carries no timestamps or "x ago", and lists are reshuffled on every request, so nobody feels pushed to keep up.

## Stack

Next.js (App Router) · React · TypeScript · Tailwind · Postgres · server-sent events · Stripe · PayPal · WebAuthn passkeys · Cloudflare (WAF, Turnstile) · Caddy · systemd timers · Playwright and the Node test runner

## Screens

<p>
  <img src="screenshots/mobile.png" alt="SupportMeet on a phone" width="300">
</p>

---

<sub>The product source is private. This repository documents the product and the engineering decisions behind it. © 2026 [CloudVerg](https://cloudverg.com/) LLC. All rights reserved.</sub>
