# Job Hunt Outreach

A Claude plugin that coaches you through a job search: matching roles to your CV, planning who to contact, and writing respectful, personalised outreach messages that you send yourself.

## What it does

1. **Reviews your profile.** Reads your CV, plus your LinkedIn profile if you export it as a PDF or paste it in. It summarises your strengths and points out quick fixes recruiters will notice.
2. **Agrees the search with you.** Asks how many roles you want (5 by default), plus role type, level, location and work mode.
3. **Finds matching roles.** Uses web search, public job listings and companies' own careers pages, reads each posting, and ranks the roles, explaining why each one fits and where the gaps are.
4. **Recommends who to contact.** For each role it uses ordinary web search to suggest 2–3 relevant people, such as a recruiter for that team or the hiring manager. It gives each person's name, title, a public link and why they're a good contact, and reminds you to check your own network for referrals.
5. **Builds a spreadsheet.** One row per role, with the posting link, location, pay, fit, gaps, recommended contacts. It downloads as Excel.
6. **Drafts your messages.** Writes one personalised message at a time for you to review, edit and send yourself.
7. **Tracks it all.** Ends with an outreach tracker tab covering status, date sent, one follow-up date and opt-outs.

## What it doesn't do

- **No scraping.** It doesn't extract or bulk-collect content from LinkedIn or any other platform, and it never opens or fetches LinkedIn profile pages. It works from public job listings, company careers pages, ordinary web search results, and what you give it.
- **No sending.** It never sends messages for you. You copy each draft and send it from your own account.
- **No mass outreach.** It helps with a small number of individual, relevant messages, not bulk campaigns.
- **Minimal information about people.** When it recommends contacts, it notes only their name, professional title, company and a public link, at most 2–3 people per role. It doesn't build profiles or gather personal details.

## Respecting opt-outs

Every message is written so the recipient can easily say no, and the plugin enforces these rules:

- **Each first message includes an easy-decline line**, such as "If this isn't something you can help with, no problem at all, and I won't follow up."
- **At most one follow-up.** If there's no reply after 5–7 working days, it suggests one short, polite follow-up, then stops.
- **No means no.** If someone declines or asks not to be contacted, the tracker marks them **Opted out (do not contact)**, and the plugin won't draft anything further to them through any channel.
- **Relevant contacts only.** It only suggests approaching people whose role relates to the job, or people you already know.
- **Platform rules.** It reminds you to follow each platform's messaging limits and terms.

## What you need

- A paid Claude plan
- Your CV as a PDF or Word file, or your LinkedIn profile exported as a PDF
- Optional: job links you've already found

## Example prompts

- "I've attached my CV and my LinkedIn profile as a PDF. Go through both and tell me what my strongest selling points are, and flag anything a recruiter might see as a gap or weakness. Then find me 8 senior backend engineering roles in the US, remote or hybrid, posted in the last couple of weeks. For each one, tell me why it's a match and what I might be missing."
- "For the top 5 roles you found, I want to reach out to people instead of just applying cold. For each one, recommend 2 or 3 people I could message, like the recruiter who hires for that team or the hiring manager, with their title and a link, and tell me why each one is a good fit. Then tell me what order I should approach them in."
- "Out of the people you recommended for the Senior Platform Engineer role at Northwind Analytics, I also found that an old colleague of mine works there now. I've pasted her name and title below. Who should I message first, and how should I approach my old colleague differently from the recruiter?"
- "Draft a short connection note to the technical recruiter at Contoso Cloud for the Staff Software Engineer role. Keep it under 300 characters, mention my 6 years working on trust and safety systems, and make it easy for them to say no. Show it to me before anything else so I can tweak the wording."
- "Put everything so far into a spreadsheet I can keep: one row per role with the job link, location, pay, why it's a match and who I'm planning to contact. Then add an outreach tracker tab with who I've messaged, when, the follow-up date, and mark anyone who said no as opted out."

## Data handling and privacy

- The plugin uses only what you share in the conversation and public job information from the web.
- It doesn't send data to any service of its own, and it has no servers or scripts.
- The spreadsheet it creates belongs to you, in your Claude account.
- Full details are in the [privacy policy](https://github.com/thefellowengineer/job-hunt-outreach/blob/main/PRIVACY.md).

## Troubleshooting

- **It found fewer roles than I asked for.** It only lists roles that genuinely fit. Ask it to widen the location, level or role type.
- **A job link doesn't open or the role has closed.** Postings change quickly. Ask Claude to recheck the listing on the company's careers page.
- **It won't send messages for me.** That's by design. The plugin drafts each message, and you send it yourself.
- **A recommended contact looks out of date.** Search results can lag behind job moves. Check the person's current role before messaging, or ask Claude for an alternative.
- **I don't have my LinkedIn profile as a file.** On LinkedIn, open your profile, choose "More" and then "Save to PDF", or paste the text into the chat.

## Support

Report problems or suggest improvements by opening an issue at [github.com/thefellowengineer/job-hunt-outreach/issues](https://github.com/thefellowengineer/job-hunt-outreach/issues).

## Contents

One skill, `job-hunt-outreach`, with two reference guides: a spreadsheet layout and an outreach message guide. There are no scripts, servers or executable files.

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You're free to use, share and adapt this plugin, including commercially, as long as you credit Tamanna Gupta and say if you changed it.
