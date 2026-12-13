---
name: job-hunt-outreach
description: This skill should be used when the user wants help with a job search from start to finish on LinkedIn, for example "find me jobs that match my CV", "review my LinkedIn and find roles", "who should I reach out to at these companies", "find recruiters for these jobs", "help me cold message recruiters", or "build me a job search tracker". It reviews the user's CV and LinkedIn profile, finds the number of matching roles they ask for, finds recruiters and mutual connections, delivers a spreadsheet of roles and contacts, then drafts outreach messages and sends each one only after the user approves it.
---

# Job hunt and recruiter outreach

A six-stage workflow that takes someone from "here's my profile" to a spreadsheet of matched roles and contacts, then to personalised outreach messages, approved one at a time. Work through the stages in order and check in with the user at the end of each one. Never skip the approval gates.

**What's needed:** browser access to LinkedIn, such as Claude in Chrome, while the user is signed in. Without it, fall back to web search for jobs, say that the recruiter and mutual-connection stages need LinkedIn access, and ask the user to paste their profile or attach a CV.

## Ground rules (apply throughout)

- **Read-only in the browser unless the user approves.** Searching, scrolling and reading are fine once the user has agreed to browser use. Never apply, save a job, connect, follow, endorse or edit the profile. Send a message only as described in Stage 6. If the user wants to approve every browser action, ask before each one.
- **Tell the user about side effects.** Opening job postings marks them "Viewed" on LinkedIn, and viewing a profile can show up in that person's "who viewed your profile".
- **Never invent facts.** State only titles, pay, requirements and connections that were actually read. If a spreadsheet cell comes only from a search-result snippet, or the posting doesn't say, write "Not listed" or "From search results only". Never guess.
- **Keep personal data minimal.** Collect only professional, publicly listed information (name, title, location, profile URL). Don't gather contact details from outside LinkedIn.
- **No arbitrary caps.** Deliver the number of roles the user asks for. Don't quietly cut the list short. If there aren't enough strong matches, say how many were found and why, and offer to widen the search.
- **Respect the platform.** Keep the pace of browsing similar to a person's, and follow the user's lead on how many messages to send.

## Stage 1: Understand the candidate

1. If a CV is attached, read it. If none is attached, ask for it, or offer to work from LinkedIn alone.
2. With permission, open the user's LinkedIn profile (`linkedin.com/in/me/`) and read it. Scroll to the bottom so the lazy-loaded sections load (Experience, Education, Skills, Recommendations), then read the page text again.
3. Summarise briefly: current and past roles, years of experience, domain strengths, and standout evidence such as recommendations or metrics.
4. Point out quick wins that recruiters will notice: an empty or one-line Experience entry, overlapping roles, generic top skills, stale certifications, typos in Featured posts. Don't change anything.

## Stage 2: Agree on the search criteria

Ask in one round, using multiple choice where possible:
- **How many roles they want** (default 5). Accept any number they give.
- Role type: the user's specialism, adjacent areas, or any strong fit
- Level: Senior, Staff, Principal or Manager
- Location and work mode: city, hybrid, office or remote
- Permission to search LinkedIn Jobs in the browser, or to use web search only
- Optional: target companies, pay floor, companies to avoid, visa needs

Call the number of roles they chose **N** below.

## Stage 3: Find the top N roles

1. Search LinkedIn Jobs with the level and title keywords plus the location, filtered to the past 2–4 weeks. Run a second search that adds the user's domain keywords (for example "trust safety integrity"). Specialist searches turn up better matches than generic ones. For a large N, run more searches and page through the results.
2. Shortlist about 1.5–2 × N roles, then open and read the full posting for every role in the final N. For each one, record the company, title, posting URL, location and work mode, pay if listed, level and years required, must-have skills, date posted, applicant count, and LinkedIn's "job match" rating.
3. Present the top N, ranked. For each one give 2–3 lines on why it fits, mapped to the candidate's actual experience. Include requirements they might not meet and any caveats (for example exposure to disturbing content, or years required).
4. Note any "People you can reach out to" names shown on the postings. They're useful as referral leads in Stage 4.
5. Optionally, add a few runner-up roles outside the main specialism.

## Stage 4: Find recruiters and mutual connections

For each of the N companies:
1. Search LinkedIn People for `<Company> technical recruiter <City>`. If that finds nothing useful, try `<Company> recruiter`, `<Company> talent`, or a search without the city.
2. To get exact profile URLs, read the result cards with a small read-only script. For example, collect `main a[href*="/in/"]` links whose text contains the connection-degree bullet (•), and strip the query string from each href.
3. Rank each person by how likely they are to reply:
   - Engineering or technical recruiter, rather than a go-to-market, sales or executive recruiter
   - Based in the job's location or region
   - Shares mutual connections with the user (more is better)
   - Recruits for the relevant team (for example "Applied AI" or "Safety")
4. Keep 2–4 people per company, with their name, profile URL, title, location, mutual-connection count, and one line on why they were picked. Say plainly when there's no strong local recruiter, and give the next-best option.
5. Record warmer routes too: engineers in the user's network at each company, who are referral candidates, and mutual connections who could make an introduction.

## Stage 5: Deliver the job and contacts spreadsheet

Build one spreadsheet the user can keep, sort and come back to. Use Claude's Sheets artifact type if this session offers it, because it can be downloaded as an Excel (.xlsx) file. If the user asks for an Excel file directly, or Sheets isn't available, build an .xlsx file instead (load the xlsx skill first).

Follow the column layout in `references/spreadsheet-layout.md`. Share the spreadsheet with a one-line summary, then ask which contacts the user wants to message first.

## Stage 6: Draft and send messages, one at a time, with approval

1. Ask which contact to start with, and whether this is a connection note (up to 300 characters), an InMail, or a referral request to someone the user already knows.
2. Write the draft using `references/outreach-messages.md`: name the specific role, give one or two lines of evidence that match the posting's requirements, mention a mutual connection if there's a real one, and end with one clear ask. No flattery and no padding.
3. Show the draft and ask the user to approve it or edit it. Revise until they're happy.
4. When the user explicitly approves that exact message, either send it from their LinkedIn or give them the final text to send themselves, whichever they choose. Before sending, confirm the recipient and the exact text. An approval covers only that one message. Never send anything that wasn't approved, and never send to anyone the user didn't pick.
5. After each message, confirm what went to whom, then move on to the next contact.

## Finishing: the outreach tracker

End by adding an **Outreach tracker** tab to the spreadsheet, as described in `references/spreadsheet-layout.md`. Share the updated spreadsheet with a one-line summary of what was sent and what's still pending.
