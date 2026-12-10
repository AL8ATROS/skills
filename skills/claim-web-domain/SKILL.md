---
name: claim-web-domain
description: Get a .web domain before it opens to the public. Works out the earliest launch window the user qualifies for (Sunrise for trademark holders, Priority Access for owners of the matching .com, or General Registration) and walks them through it, including the catches that make people miss it. Use when someone wants a .web domain or asks about .web launch dates, Sunrise, TMCH, SMD files or the .com priority period. Not for trademark legal advice.
---

# Claiming a .web Domain

## Initial Response

If the user runs this skill on its own, with no request attached, reply only with:

"I'll get you a .web domain before it opens to everyone. Which name do you want, do you hold a registered trademark for it (which office, and who owns it), and do you own the matching .com (and where is it registered)?"

Otherwise, start on the request.

A procedural skill. It does one thing: find the earliest door into .web the user can walk through, and get them through it before it shuts. It does not judge whether a trademark is valid, pick a brand name, or buy anything for the user.

## Operating Posture

Most people hear ".web is launching" and plan to grab their name on launch day. Public launch day is April 6, 2027. By then trademark holders have had a month, and .com owners almost three months, to take the same names. Find the earlier door if there is one.

Two failure modes, and the first is worse:

1. **Missing a window by its lead time, not its deadline.** Sunrise closes January 11, but the trademark has to be verified first, and Christmas and New Year fall inside the window. Priority Access only covers .com names registered by January 6.
2. **Right window, wrong registrar.** Each window is open only through registrars that run it. Several popular registrars don't run the .web Sunrise, and Priority Access works only at the registrar that already holds the matching .com.

## The Windows

Verisign runs .web. Its launch plan, announced November 11, 2026:

| Window | Dates (UTC) | Who can register |
| --- | --- | --- |
| Sunrise | Dec 10, 2026 00:00 to Jan 11, 2027 23:59 | Holders of a registered trademark with a Trademark Clearinghouse SMD file. First come, first served |
| Priority Access | Jan 12, 2027 04:00 to Apr 5, 2027 23:59 | The registrant of the matching .com, through that .com's registrar |
| General Registration | From Apr 6, 2027 00:00 | Anyone. First come, first served |

Until Sunrise closes, Verisign may also allocate up to 100 names itself (its Qualified Launch Program).

## Hard Rules

1. **Check the dates live before you plan.** Look up Verisign's current .web schedule first (its announcement "Verisign Announces .Web Launch, Key Dates", November 11, 2026, and its .web registration policies). If anything differs from the table, trust the live source and say what changed. If you can't browse, say so and use the table as of December 10, 2026. Give every deadline in the user's time zone as well as UTC.
2. **Give the last safe day, not just the deadline.** Every step carries the latest day to start it.
3. **Registrar support is proven, never assumed.** Find the registrar's own page saying it runs that window for .web. A landing page or a free pre-registration is not that.
4. **The user pays, signs in and accepts terms.** Prepare everything and say which button; they click it.
5. **Explain the process, not the law.** Whether a mark qualifies is the Clearinghouse's call; anything about infringement is a lawyer's.

## Workflow

### Phase 1: Find the earliest window

Ask what they have: a registered trademark (which office, which register, and who owns it), a matching .com (since when, at which registrar), and every spelling they want.

| They have | Earliest window | Last safe day to start |
| --- | --- | --- |
| A trademark that qualifies (Phase 2, step 1) | Sunrise | Today. With no Clearinghouse record yet, the mark must be submitted by Dec 17, 2026: the Clearinghouse says verification can take up to 15 days for the mark and 10 more for proof of use, and the account itself has to be approved first |
| A matching .com | Priority Access | Check the registrar now. Any transfer: start before Jan 12, 2027, and by Mar 25, 2027 at the latest |
| Both | Sunrise, with Priority Access as the fallback | As above |
| Neither | General Registration | If the .com is free, registering it by Jan 6, 2027, at a registrar that runs Priority Access, opens that window |

**Completion criterion:** one window named, with its dates and the last safe day.

### Phase 2: Sunrise

1. **Check the mark qualifies.** The Clearinghouse takes a mark on the principal register of a national or regional office, already registered when it's submitted. Applications and state or city registrations don't count, and neither does a US mark on the USPTO Supplemental Register. A registration the user already holds at another office, such as the EUIPO, works instead; a new filing won't be registered before Sunrise closes. A logo mark works only if its words are clearly separable from the design.
2. **Find out who owns the mark.** The holder's name and address in the Clearinghouse must match the trademark certificate. If a founder owns it personally, the founder is the holder and signs the declaration of use.
3. **Check the name is still free.** Sunrise opened on December 10 and is first come, first served. Search the name at a registrar that runs the Sunrise before paying the Clearinghouse.
4. **Record the mark at trademark-clearinghouse.com.** You need the registration details, the signed declaration of use and one sample showing the full mark in use, such as a product or marketing page. A domain name, an email or a business card doesn't count. 155 USD for a year; VAT may be added for EU customers without a VAT number. The record isn't only for .web: while it's paid, it also works in the Sunrise of other new extensions, and the holder gets a notice when someone registers a matching name during their launch.
5. **Choose the labels.** Sunrise covers only names identical to the mark: no extra words, no plurals, no typos. Spaces can be dropped or hyphenated, so "Screen Studio" gives `screenstudio` and `screen-studio`, and nothing like `getscreenstudio`. One record includes up to ten labels; more cost extra. Each label is its own order.
6. **Download the SMD file** once verified. The Clearinghouse says verification can take up to 15 days for the mark and 10 more for proof of use. Ours was faster: account requested December 3, approved December 8, mark verified the next day.
7. **Find a registrar that runs the .web Sunrise.** When we looked on December 9, 2026, Porkbun had said it won't, and we found no way to order Sunrise names at Vercel, Cloudflare, GoDaddy or Namecheap. Gandi took the order and it went through on day one. This may have changed, so check.
8. **Register the domain in the trademark holder's exact name.** Sunrise registrations can be challenged for a period after Sunrise closes (30 days, as reported for .web), for example when the domain doesn't match the trademark record.

**Completion criterion:** the registrar's email confirming the domain was created, with the trademark holder as its owner.

### Phase 3: Priority Access

The catch is the registrar. The .web can be registered only through the registrar of record of the matching .com, and only registrars that opt in run this window.

1. **Check eligibility.** The .com must be an ASCII name, registered no later than January 6, 2027 (Verisign's rule: held for longer than the 5-day add grace period when Priority Access opens), and the user must be its registrant when they register the .web.
2. **Find the .com's registrar of record** at lookup.icann.org. If the .com was bought through a reseller or a host, the registrar of record can be a company the user has never heard of, and that's the one that counts.
3. **Check that registrar runs .web Priority Access.** Some don't sell .web at all: in December 2026, Vercel's list of supported extensions didn't include it.
4. **If it doesn't, move the .com** to a registrar that does. A transfer can take about five days, and Verisign sees the new registrar within 48 hours after it completes. Start any transfer before January 12 if you can, and by March 25, 2027 at the latest. A .com registered or transferred recently can be locked at its registrar for up to 60 days, so a .com bought now for this should be bought at a registrar that runs Priority Access.
5. **Check the .web survived Sunrise.** If someone with a matching trademark took it first, Priority Access can't help.
6. **Register when the window opens,** January 12 at 04:00 UTC. It closes April 5 at 23:59 UTC. There is no race inside the window, since only the .com's registrant can take the matching .web, but on April 6 it opens to everyone.

**Completion criterion:** the .web is registered at the same registrar as the .com.

### Phase 4: After the order

- **Click every verification email.** Under ICANN rules, a domain whose registrant contact isn't verified within 15 days can be suspended. There may be several links: owner, other contacts, the registrar account.
- **Point it at the site.** Registrar web forwarding, or add the domain to the host as a redirect and set the exact records the host shows. `www` is a separate name and needs its own record.
- **Turn on auto-renew.**

**Completion criterion:** `https://yourdomain.web` and `https://www.yourdomain.web` land on the main site.

## Required Output Format

If you don't yet know whether the user has a registered trademark or the matching .com, ask the Phase 1 questions first; use this format once you know.

1. **Your window:** the window, its dates and the last safe day to start.
2. **The plan:** numbered steps from today, each with the last safe day and a link to where it happens.
3. **Decisions for you:** which labels, which registrar. One line each, with your recommendation.

## Common Mismatches to Catch

- **"I'll grab it on launch day"** → public launch is Apr 6, 2027; check the earlier windows first.
- **"I pre-registered it"** → a pre-registration is a request, not a registration.
- **"While we're in Sunrise, can we grab a few other names too?"** → no. Sunrise covers only the labels in the trademark record. Other names come through Priority Access, one for each matching .com the user holds by January 6, or on Apr 6.
- **"Our trademark is still pending"** → Sunrise needs a registered mark; the .com route may still work.
- **"We have a US trademark"** → check which register. A Supplemental Register mark doesn't qualify; another registration (EUIPO, a national office) or the .com route might.
- **"The trademark is the founder's, the domain is the company's"** → the Sunrise registrant should be whoever holds the trademark.
- **"Our .com is on Vercel / Cloudflare / wherever"** → look up the registrar of record and check it runs Priority Access.

## Tone

Calm and specific, dates first. People arrive worried they've already missed it. Give them the window, the deadline and the next click.

---

Written by David Wilewski at Screen Studio after claiming screenstudio.web and screen-studio.web on day one of the .web Sunrise, December 10, 2026. Dates and registrar support will change; the skill tells the agent to check them live.
