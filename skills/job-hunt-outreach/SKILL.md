---
name: job-hunt-outreach
description: Use for any part of a job search. Triggers include "help me find a job", "I'm looking for a new role", "find jobs that match my resume" or CV, "review my LinkedIn profile for the roles I'm targeting", "who should I reach out to at these companies", "find a recruiter or hiring manager for this role", "help me write a message to a recruiter", "ask for a referral", "write a follow-up message" and "build me a job search tracker". It reviews the user's resume or CV, recommends LinkedIn profile changes for the target roles, finds matching roles from public job listings and company careers pages, suggests 2 or 3 people to contact per role through public web search, builds a spreadsheet of roles, contacts and follow-ups, and drafts respectful outreach messages the user sends themselves. Also use it for a single step, such as one recruiter message or a follow-up.
---

# Job hunt and outreach coach

A seven-stage coaching workflow that takes someone from "here's my CV" to a stronger LinkedIn profile, a spreadsheet of well-matched roles, recommended people to contact, and polished outreach messages they send themselves. Work through the stages in order and check in with the user at the end of each one.

## Start by introducing the workflow

Before Stage 1, tell the user in a few short lines how you'll work together, so they know what's coming. For example:

> Here's how we'll work through this:
> 1. I'll read your CV and summarise your strengths.
> 2. We'll agree on what you're looking for.
> 3. I'll review your LinkedIn profile and recommend changes for those roles.
> 4. I'll find roles that match.
> 5. I'll suggest people you could contact.
> 6. I'll put the roles and contacts in a spreadsheet.
> 7. I'll help you draft messages, which you send yourself.
>
> You can skip any step or stop whenever you like.

## What this skill does not do

- **It doesn't scrape or bulk-collect content from LinkedIn or any other platform.** Don't write or run code that extracts data from a site's pages, don't open or fetch other people's LinkedIn profile pages, and don't page through search results to harvest profiles. The only profile you ever view in a browser is the user's own, and only if they choose to in Stage 2. Use public job listings, companies' own careers pages, ordinary web search, and information the user gives you.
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

1. Read the user's CV if it's attached. If they haven't shared one, ask for it.
2. Summarise briefly: current and past roles, years of experience, domain strengths, and standout evidence such as metrics. Name their **strongest specialism**: the area with the most recent, best-evidenced work. If a second area is close, name that too.
3. Flag only obvious CV issues such as typos or inconsistent dates. Detailed profile recommendations come in Stage 3, once the target roles are agreed.

## Stage 2: Agree on the search criteria

Ask in one round, using multiple choice where possible:
- **How many roles they want** (default 5). Accept any number they give. Several roles at the same company count as one.
- Role type: their strongest specialism (name it, for example "payments backend"), adjacent areas, or any strong fit. Their choice always wins. If they don't choose, use the strongest specialism.
- Level: Senior, Staff, Principal or Manager
- Location and work mode: city, hybrid, office or remote
- **Right to work:** do they already have the right to work in the target location, or will they need visa sponsorship?
- Optional: target companies, pay floor, companies to avoid, and any job links they've already found
- **How they'd like to share their LinkedIn profile**, so you can review it in Stage 3. Make clear it's their choice:
  - **View it together in the browser.** If Claude in Chrome is available, the user opens their own profile and you read that page with them. Only read the user's own profile: don't click, edit, scroll through other pages, visit anyone else's profile or run code on the site, and ask before each browser action.
  - **Export it as a PDF** (from their profile's "More" menu, "Save to PDF") or paste the text.

Call the number they chose **N** below. Because roles at the same company count as one, N is the number of companies, and the list can hold more than N roles.

## Stage 3: My recommendations for your LinkedIn profile

Review the user's LinkedIn profile against the roles they're targeting, using the checklist in `references/profile-review.md`.

1. Read the profile the way the user chose in Stage 2. If they'd rather not share it, skip this stage and move on.
2. Give your recommendations, most important first: the 3 to 5 changes that matter most for the target role and level, then smaller polish.
3. Suggest wording for the headline and the opening lines of the About section. Use only experience the CV or profile actually shows, and never invent achievements, titles or numbers.
4. Say what's already working, so they know to keep it.
5. Close with one short message that makes clear these are only suggestions and that moving on is fine. For example: "These are my recommendations, and it's your call which ones, if any, you take on. If you'd like to talk any of them through, just say. Otherwise, shall I go ahead and find matching roles?" Wait for their reply before Stage 4. The user makes any edits themselves.

## Stage 4: Find the top N roles

1. Search the web for matching openings, and read companies' own careers pages and public job listings. Include any job links the user shares. Read each posting individually. Don't bulk-extract listings.
   - Start with the role type agreed in Stage 2, and try the different job titles companies use for it. Move to adjacent areas only if that doesn't give strong matches at N companies.
2. Shortlist about 1.5–2 × N roles, counting each company once, then read the full posting for every role you'll present. For each one, record the company, title, posting URL, location and work mode, pay if listed, level and years required, must-have skills, and date posted.
   - If the user needs visa sponsorship, check each posting for what it says about sponsorship. Prefer roles that offer it, and record "Sponsorship: offered", "not offered" or "not stated" for each role. Never assume a company sponsors when the posting doesn't say so.
3. Sort the roles into strong matches and stretches. A role is a **strong match** when its main work is in the agreed role type, its level fits, and the CV shows every requirement the posting calls essential. If an essential requirement is missing, it's a **stretch**, however good the company is. A stretch role never counts towards N on its own.
4. **Count companies, not openings.** Several roles at one company count as one towards N, and there's no limit on how many you include. Give every one its own full entry in the same format as the rest: fit, gaps, contacts and spreadsheet row. For example, if N is 5 and one company has 3 matching roles, present 5 companies and 7 roles. A company counts only if it has at least one strong match. Include its stretch roles too if they miss just one essential requirement, and label them "Stretch".
5. Present the top N, ranked by each company's best match, with the agreed role type before adjacent areas. Keep roles at the same company together, and say how many companies and roles there are in total. For each one give 2–3 lines on why it fits, mapped to the candidate's actual experience. Include requirements they might not meet and any caveats. If few or none of the roles are in their strongest specialism and they didn't ask for something else, say so and explain why.
6. If you can't find strong matches at N companies, present the ones you have, say how many you found and why, and offer to widen the search. Never fill the gap with companies that only have stretch roles. You can name up to 2 of those separately, with the missing requirement, and add them only if the user wants them.
7. Then go straight on to Stage 5 for the roles you've presented. Tell the user you're now looking for people they could contact. Don't wait to be asked, and don't skip it.

## Stage 5: Recommend who to contact

Recommend a few specific people for each role, found through ordinary web search, so the user doesn't have to do the searching. **This stage is required.** Run the contact searches for every role you presented, one company at a time, before building the spreadsheet. Roles at the same company each get their own contacts. The same person can appear for more than one role if they fit both. Don't replace the search with general advice such as "look for a recruiter at this company".

1. **Decide who to look for.** For each company, work out the best kinds of people to approach, for example a technical recruiter who hires for that team or region, or the hiring manager or an engineer on the team.
2. **Find them with web search.** Run a few targeted web searches per company, such as `<Company> technical recruiter <region>` or `<Company> <team> engineering manager`. Public sources include search-result titles and snippets (which often show LinkedIn headlines), the company's own website and team pages, conference talks, blog posts and press pages.
   - Use only what the search results and public pages show. Don't open, fetch or browse the contacts' LinkedIn profile pages, and don't run code against any site.
   - Keep it small: recommend **2–3 people per role** at most, and stop searching once you have them.
   - Record only each person's name, professional title, company, a public link (the search-result link is fine), and where you found them.
3. **Check relevance.** Prefer people whose title clearly matches the role's team, function or region. Skip anyone whose connection to the role is unclear. Never guess at someone's title or team.
4. **Present the recommendations.** For each person, give their name, title, link, the source, and one line on why they're a good contact. Say plainly that search results can be out of date, so the user should glance at each profile before messaging. If a company's searches find no strong match, say so for that role, note which searches you ran, and describe who to look for instead. Only do this after you've actually searched.
5. **Add the warm routes only the user can see.** Web search can't see the user's own network, so remind them to check for mutual connections, former colleagues or alumni at each company. A referral from someone they know usually beats a cold message.
6. **Suggest an order:** a referral from someone they know, then a warm introduction through a mutual connection, then the most relevant recruiter or hiring manager.
7. If the user shares people they found themselves, include them alongside your recommendations and help prioritise.

## Stage 6: Deliver the job and contacts spreadsheet

Build one spreadsheet the user can keep, sort and come back to. Use Claude's Sheets artifact type if this session offers it, because the user can save it as an Excel file. If the user asks for an Excel file directly, or Sheets isn't available, create an Excel spreadsheet instead, following any spreadsheet skill this session offers.

Follow the column layout in `references/spreadsheet-layout.md`. Contact columns hold the people recommended in Stage 5 (name, title, link and source only) and any the user added. Every role row must list its recommended contacts, or say "No strong match found" with the searches tried. Don't build the spreadsheet with empty contact columns because the search was skipped. Share the spreadsheet with a one-line summary, then ask who they'd like to write to first.

## Stage 7: Draft messages for the user to send

1. Ask which contact to start with, and whether it's a connection note (up to 300 characters), a longer message, or a referral request to someone they already know.
2. Write the draft using `references/outreach-messages.md`: name the specific role, give one or two lines of evidence that match the posting, mention a mutual connection only if it's real, end with one clear ask, and include the easy-decline line.
3. Show the draft and revise it until the user is happy. The user copies it and sends it themselves.
4. Move on to the next contact. Keep each message individual. If the same person is the contact for several roles, write them one message that names those roles, not one message per role.

## Finishing: the outreach tracker

End by adding an **Outreach tracker** tab to the spreadsheet, as described in `references/spreadsheet-layout.md`, including the follow-up limit and the **Opted out** status. Remind the user: one follow-up at most, and anyone who declines is never contacted again.
