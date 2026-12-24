---
name: company-india-hiring-check
description: Given a company name (or a list, e.g. companies/companies.md), checks whether that company hires software engineers based in India, whether those roles are remote/WFH or office-based, what base package it pays a 5-6 YOE Senior Software Engineer in India, and whether it grants stock/ESOPs to India employees. Trigger on "does <company> hire from India", "check india hiring for <company>", "is <company> remote-friendly for India", "what does <company> pay in India", "does <company> give stock/ESOPs in India", or a request to run this check across a list of companies.
---

# Company India-Hiring Check

Answers five questions for a given company, in this order:

1. **What is the company's actual job portal / careers URL** (the real ATS-backed page or API, not a guess)?
2. **Does it hire software engineers located in India at all** (as full-time remote-from-India, or via a legal India entity/office)?
3. **If yes, is it remote/WFH** (work-from-anywhere-in-India / distributed) **or does it require relocation/on-site** (India office only, or a non-India office requiring relocation)?
4. **What base package does it pay a Senior Software Engineer with 5-6 years of experience in India** (a real sourced range, not a guess)?
5. **Does it grant stock, RSUs, or ESOPs to its India-based employees** at this level?

This is a read-only research skill — it never applies to anything, never fills forms, never logs in. It only produces a verdict + evidence + job portal URL + comp/equity findings per company.

## Inputs

- A single company name ("check India hiring for Deel"), or
- A list of companies (e.g. `companies/companies.md`, or `.claude/skills/job-skill/SKILL.md`'s priority-company table) — run the check per company and produce one consolidated report.

## Verdict categories

For each company, classify into exactly one of:

- **`REMOTE_INDIA`** — confirmed open SWE roles explicitly listing India (or "Remote — Anywhere"/"Global remote") as an eligible location, OR the company is on-record (careers page / public remote policy page) as remote-first with no location restriction that excludes India.
- **`INDIA_OFFICE_ONSITE`** — hires India-based engineers, but only on-site/hybrid at a specific India office (Bangalore, Hyderabad, Gurgaon, etc.) — not remote-from-anywhere-in-India.
- **`HIRES_BUT_NOT_INDIA`** — company hires SWEs and is remote-friendly in general, but India is explicitly excluded from its remote-eligible country list (common for US payroll/tax/visa reasons).
- **`NO_EVIDENCE_OF_INDIA_HIRING`** — no India-based roles, no India office, no remote-eligibility statement mentioning India found after checking the sources below. This means "not found," not "confirmed no."
- **`UNVERIFIABLE`** — career site is a JS SPA that won't render, ATS unknown, or company too new/stealth to have a real careers page. State exactly what was tried and why it failed, per the Link Quality Rules below — don't silently downgrade this to `NO_EVIDENCE_OF_INDIA_HIRING`.

## Process per company

1. **Find and verify the real job portal URL.** Don't guess-and-report a domain pattern — confirm it actually resolves to that company's live job listings before citing it.
   - Start from the company's official domain (confirm via a web search if the domain itself is ambiguous, e.g. a generic-sounding startup name) and try `https://<company-domain>/careers` or `/jobs`.
   - If that's a client-rendered SPA with an empty body (known failure mode — see Link Quality Rules), identify the underlying ATS and record **both** the human-facing careers URL and the direct API endpoint actually used to pull data:
     - Greenhouse: human page `https://job-boards.greenhouse.io/<slug>` or embedded on the company site; API `https://boards-api.greenhouse.io/v1/boards/<slug>/jobs`
     - Lever: human page `https://jobs.lever.co/<slug>`; API `https://api.lever.co/v0/postings/<slug>`
     - Ashby: human page `https://jobs.ashbyhq.com/<slug>`; API `https://api.ashbyhq.com/posting-api/job-board/<slug>`
     - Workable: human page `https://apply.workable.com/<slug>`; API `https://apply.workable.com/api/v1/widget/accounts/<slug>`
     - Many Y Combinator-stage startups (a lot of this list) use Ashby or Greenhouse — guess the slug from the company name/domain first, don't guess randomly past 2-3 tries; if none hit, mark `UNVERIFIABLE` with what was tried (do not report a guessed, unconfirmed URL as the answer).
   - If no dedicated careers page/ATS exists at all (very early-stage startup), check its LinkedIn company page's "Jobs" tab and Wellfound/AngelList listing as a fallback, and report whichever of those actually lists openings as the "job portal" — note that these are weaker evidence than a primary ATS, and say so.
   - The URL reported must be one that was actually fetched and returned real job content during this check, not a template guess — if nothing could be confirmed, say so explicitly rather than printing an unverified URL.
2. **Read every open SWE/engineering req's location field and full JD body** (not just the title) for: "India", "Bengaluru/Bangalore", "Hyderabad", "Remote — India", "Remote — Anywhere"/"Global", or an explicit exclusion list ("US/Canada only", "must be authorized to work in the US").
3. **Check for a public remote policy page** (e.g. "We're remote-first," "Work from anywhere") separately from open reqs — some companies state a policy even when no India-specific req is currently open; note this but still prefer an actual open req as stronger evidence.
4. **Classify** using the verdict categories above, and record the evidence (URL + quote/snippet) that justifies it.
5. **Don't stop at one data point.** A single "Remote" tag on a job board listing is not enough if the JD body contradicts it (same lesson as `job-skill`'s title/body-mismatch rule) — read the body.
6. **Determine Remote/WFH status explicitly**, even though it's implied by the verdict above — report it as its own field so it's scannable without re-reading the verdict:
   - `REMOTE_INDIA` → "Yes — remote/WFH"
   - `INDIA_OFFICE_ONSITE` → "No — office-based" (note hybrid vs. fully on-site if the JD specifies)
   - `HIRES_BUT_NOT_INDIA`, `NO_EVIDENCE_OF_INDIA_HIRING`, `UNVERIFIABLE` → "N/A — not confirmed hiring in India"
7. **Research the base package for a 5-6 YOE Senior Software Engineer in India.** Use levels.fyi, Glassdoor India, AmbitionBox, or Blind — search something like "`<company>` senior software engineer salary India levels.fyi" or "`<company>` SDE2/SSE India salary AmbitionBox". A few searches per company is enough; don't exhaustively dig. Report a real sourced range in LPA (lakhs per annum), e.g. "~45-65 LPA", and cite the source. If a specific open req's JD states a range, prefer that and say so. **If no India-specific comp data exists anywhere** (common for small/early-stage startups, or companies that only publish US comp), report "Unknown — no India-specific comp data found" — never substitute US figures or guess.
8. **Research stock/equity for India employees.** Check the same comp sites, or the company's own careers/benefits page, or news coverage of its equity program. Report as "Yes — RSUs", "Yes — ESOPs", "No — cash-only comp", or "Unknown" if nothing concrete is found. Don't assume a company grants equity in India just because it does so for US employees — some companies restrict RSU grants to specific entities/countries.

## Link Quality Rules (reused from `.claude/skills/job-skill/SKILL.md`)

- HTTP 200 is not proof of a real page — some ATS pages return 200 with a literal "this role no longer exists" or soft-404 body. Read the rendered text, not just the status code.
- JS-rendered SPA career pages often return an empty body even with JS rendering enabled, because jobs load via a further async API call the fetch tool won't follow — go straight to the ATS API (see step 1) instead of retrying the scrape.
- If a company's ATS can't be identified after reasonable attempts, report `UNVERIFIABLE` with what was tried — never guess or imply a verdict you didn't actually confirm.

## Output format

For a single company, a short block:

```
## <Company>
Job portal: <verified careers/ATS URL> (<ATS name, e.g. "Greenhouse">)
Verdict: <CATEGORY>
Remote/WFH: <Yes — remote/WFH | No — office-based | N/A — not confirmed hiring in India>
Base package (5-6 YOE Senior SWE, India): <~XX-YY LPA, source> | Unknown — no India-specific comp data found
Stock/Equity (India): <Yes — RSUs | Yes — ESOPs | No — cash-only comp | Unknown>
Evidence: <url> — "<short quote from JD/policy page>"
Checked: <ATS/pages actually hit>
```

If the job portal itself couldn't be confirmed, say so in that field instead of printing a guess, e.g. `Job portal: UNVERIFIABLE — tried <domain>/careers (empty SPA), Greenhouse/Lever/Ashby slug guesses, LinkedIn Jobs tab (no listings)`.

For a batch (e.g. all of `companies/companies.md`), produce one such block per company, then a summary table at the end (Company | Job Portal URL | Verdict | Remote/WFH | Base Package | Stock/Equity) sorted with `REMOTE_INDIA` first, then `INDIA_OFFICE_ONSITE`, then the rest — so the user can scan for the companies worth pursuing first and go straight to their career page. If the result is being merged into `companies/job-skill-companies.md`, use that file's exact column names ("Base Package (5-6 YOE Senior SWE, India)" and "Stock/Equity (India)") so the two stay consistent.

## Relationship to `job-skill`

This skill only answers the India/remote-hiring *question* — it does not search for specific open reqs matching Shubham's profile, score fitness, or generate resumes/cover letters. If a company comes back `REMOTE_INDIA` or `INDIA_OFFICE_ONSITE` and the user wants to actually apply, hand off to `/job-skill search` (or add the company to its priority list in `.claude/skills/job-skill/SKILL.md`) rather than duplicating that work here.
