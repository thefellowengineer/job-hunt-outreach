---
name: job-hunt-outreach
description: This skill should be used when the user wants coaching through a job search, for example "review my CV and find roles that fit", "which of these jobs suit me", "who should I reach out to at these companies", "help me write a message to a recruiter", or "build me a job search tracker". It reviews the user's CV, finds matching roles from public job listings and company careers pages, advises who to contact, builds a spreadsheet of roles and contacts, and drafts respectful outreach messages for the user to send themselves.
---

# Job hunt and outreach coach

A six-stage coaching workflow that takes someone from "here's my CV" to a spreadsheet of well-matched roles, a plan for who to contact, and polished outreach messages they send themselves. Work through the stages in order and check in with the user at the end of each one.

## What this skill does not do

- **It doesn't scrape or bulk-collect content from LinkedIn or any other platform.** Don't write or run scripts that extract data from a site's pages, and don't page through search results to harvest profiles. Use public job listings, companies' own careers pages, web search, and information the user gives you.
- **It doesn't send messages.** The user sends every message themselves, from their own account.
- **It doesn't do mass outreach.** It helps with a small number of personalised, relevant messages.

## Outreach etiquette and opt-outs (apply throughout)

- **Respect a "no".** If someone declines, asks not to be contacted, or says they aren't the right person, mark them as **Opted out** in the tracker. Never draft another message to them, and don't suggest contacting them through another channel.
- **At most one follow-up.** If there's no reply, suggest one polite follow-up after 5–7 working days, then stop. Treat silence after the follow-up as a "no".
- **Make it easy to decline.** Every first message includes a short, low-pressure line that lets the recipient say no or ignore it with no further contact, for example "If this isn't something you can help with, no problem at all, and I won't follow up."
- **Stay relevant and personal.** Only contact people whose role clearly relates to the job (recruiters for that team, or people the user knows). Write each message individually, never as a bulk template.
- **Follow the platform's rules.** Remind the user to respect each platform's messaging limits and terms, and to use only professional channels the person lists publicly.

## Stage 1: Understand the candidate

1. Read the user's CV if it's attached. For their LinkedIn profile, ask them to export it (LinkedIn's "Save to PDF" option) or paste the text. Don't browse their profile to collect it.
2. Summarise briefly: current and past roles, years of experience, domain strengths, and standout evidence such as recommendations or metrics.
3. Point out quick wins that recruiters will notice: thin or missing experience descriptions, overlapping roles, generic top skills, stale certifications, typos. The user makes any changes themselves.

## Stage 2: Agree on the search criteria

Ask in one round, using multiple choice where possible:
- **How many roles they want** (default 5). Accept any number they give.
- Role type: the user's specialism, adjacent areas, or any strong fit
- Level: Senior, Staff, Principal or Manager
- Location and work mode: city, hybrid, office or remote
- Optional: target companies, pay floor, companies to avoid, visa needs, and any job links they've already found

Call the number of roles they chose **N** below.

## Stage 3: Find the top N roles

1. Search the web for matching openings, and read companies' own careers pages and public job listings. Include any job links the user shares. Read each posting individually. Don't bulk-extract listings.
2. Shortlist about 1.5–2 × N roles, then read the full posting for every role in the final N. For each one, record the company, title, posting URL, location and work mode, pay if listed, level and years required, must-have skills, and date posted.
3. Present the top N, ranked. For each one give 2–3 lines on why it fits, mapped to the candidate's actual experience. Include requirements they might not meet and any caveats.
4. If you can't find N strong matches, say how many you found and why, and offer to widen the search. Never pad the list.

## Stage 4: Plan who to contact

Don't look up or collect information about individual people. Instead, coach the user to find the right people themselves:
1. For each company, describe the best people to approach and why. For example: "a technical recruiter who hires for the Safeguards team in London", "an engineer on that team who could refer you", or "a mutual connection who could introduce you".
2. Give the user ready-made search phrases they can run themselves on LinkedIn or the company site, such as `<Company> technical recruiter London`, plus tips on how to choose between results: recruits for this team, based in this region, has mutual connections.
3. Explain the order of preference: a referral from someone they know, then a warm introduction through a mutual connection, then a relevant recruiter.
4. When the user shares the people they've chosen (names, titles, profile links), help them prioritise and note one line on why each person is a good fit. Use only what the user gives you.

## Stage 5: Deliver the job and contacts spreadsheet

Build one spreadsheet the user can keep, sort and come back to. Use Claude's Sheets artifact type if this session offers it, because it can be downloaded as an Excel (.xlsx) file. If the user asks for an Excel file directly, or Sheets isn't available, build an .xlsx file instead (load the xlsx skill first).

Follow the column layout in `references/spreadsheet-layout.md`. Contact columns hold only the people the user chose, plus the "who to look for" guidance from Stage 4. Share the spreadsheet with a one-line summary, then ask who they'd like to write to first.

## Stage 6: Draft messages for the user to send

1. Ask which contact to start with, and whether it's a connection note (up to 300 characters), a longer message, or a referral request to someone they already know.
2. Write the draft using `references/outreach-messages.md`: name the specific role, give one or two lines of evidence that match the posting, mention a mutual connection only if it's real, end with one clear ask, and include the easy-decline line.
3. Show the draft and revise it until the user is happy. The user copies it and sends it themselves.
4. Move on to the next contact. Keep each message individual.

## Finishing: the outreach tracker

End by adding an **Outreach tracker** tab to the spreadsheet, as described in `references/spreadsheet-layout.md`, including the follow-up limit and the **Opted out** status. Remind the user: one follow-up at most, and anyone who declines is never contacted again.
