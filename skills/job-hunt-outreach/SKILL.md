---
name: job-hunt-outreach
description: This skill should be used when the user wants coaching through a job search, for example "review my CV and find roles that fit", "which of these jobs suit me", "who should I reach out to at these companies", "help me write a message to a recruiter", or "build me a job search tracker". It reviews the user's CV, finds matching roles from public job listings and company careers pages, recommends a few relevant people to contact using public web search, builds a spreadsheet of roles and contacts, and drafts respectful outreach messages for the user to send themselves.
---

# Job hunt and outreach coach

A six-stage coaching workflow that takes someone from "here's my CV" to a spreadsheet of well-matched roles, recommended people to contact, and polished outreach messages they send themselves. Work through the stages in order and check in with the user at the end of each one.

## What this skill does not do

- **It doesn't scrape or bulk-collect content from LinkedIn or any other platform.** Don't write or run code that extracts data from a site's pages, don't open or fetch LinkedIn profile pages, and don't page through search results to harvest profiles. Use public job listings, companies' own careers pages, ordinary web search, and information the user gives you.
- **It doesn't build profiles of people.** When it suggests contacts, it records only their name, professional title, company and a public link, and nothing about their personal life.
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

## Stage 4: Recommend who to contact

Recommend a few specific people for each role, found through ordinary web search, so the user doesn't have to do the searching.

1. **Decide who to look for.** For each company, work out the best kinds of people to approach, for example a technical recruiter who hires for that team or region, or the hiring manager or an engineer on the team.
2. **Find them with web search.** Run a few targeted web searches per company, such as `<Company> technical recruiter <region>` or `<Company> <team> engineering manager`. Public sources include search-result titles and snippets (which often show LinkedIn headlines), the company's own website and team pages, conference talks, blog posts and press pages.
   - Use only what the search results and public pages show. Don't open, fetch or browse LinkedIn profile pages, and don't run code against any site.
   - Keep it small: recommend **2–3 people per role** at most, and stop searching once you have them.
   - Record only each person's name, professional title, company, a public link (the search-result link is fine), and where you found them.
3. **Check relevance.** Prefer people whose title clearly matches the role's team, function or region. Skip anyone whose connection to the role is unclear. Never guess at someone's title or team.
4. **Present the recommendations.** For each person, give their name, title, link, the source, and one line on why they're a good contact. Say plainly that search results can be out of date, so the user should glance at each profile before messaging. If you can't find a strong match, say so and describe who to look for instead.
5. **Add the warm routes only the user can see.** Web search can't see the user's own network, so remind them to check for mutual connections, former colleagues or alumni at each company. A referral from someone they know usually beats a cold message.
6. **Suggest an order:** a referral from someone they know, then a warm introduction through a mutual connection, then the most relevant recruiter or hiring manager.
7. If the user shares people they found themselves, include them alongside your recommendations and help prioritise.

## Stage 5: Deliver the job and contacts spreadsheet

Build one spreadsheet the user can keep, sort and come back to. Use Claude's Sheets artifact type if this session offers it, because the user can save it as an Excel file. If the user asks for an Excel file directly, or Sheets isn't available, create an Excel spreadsheet instead, following any spreadsheet skill this session offers.

Follow the column layout in `references/spreadsheet-layout.md`. Contact columns hold the people recommended in Stage 4 (name, title, link and source only) and any the user added. Share the spreadsheet with a one-line summary, then ask who they'd like to write to first.

## Stage 6: Draft messages for the user to send

1. Ask which contact to start with, and whether it's a connection note (up to 300 characters), a longer message, or a referral request to someone they already know.
2. Write the draft using `references/outreach-messages.md`: name the specific role, give one or two lines of evidence that match the posting, mention a mutual connection only if it's real, end with one clear ask, and include the easy-decline line.
3. Show the draft and revise it until the user is happy. The user copies it and sends it themselves.
4. Move on to the next contact. Keep each message individual.

## Finishing: the outreach tracker

End by adding an **Outreach tracker** tab to the spreadsheet, as described in `references/spreadsheet-layout.md`, including the follow-up limit and the **Opted out** status. Remind the user: one follow-up at most, and anyone who declines is never contacted again.
