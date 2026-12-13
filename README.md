# Job Hunt Outreach

A Claude plugin that coaches you through a job search: matching roles to your CV, planning who to contact, and writing respectful, personalised outreach messages that you send yourself.

## What it does

1. **Reviews your profile.** Reads your CV, plus your LinkedIn profile if you export it as a PDF or paste it in. It summarises your strengths and points out quick fixes recruiters will notice.
2. **Agrees the search with you.** Asks how many roles you want (5 by default), plus role type, level, location and work mode.
3. **Finds matching roles.** Uses web search, public job listings and companies' own careers pages, reads each posting, and ranks the roles, explaining why each one fits and where the gaps are.
4. **Plans who to contact.** For each company it tells you who to look for (a recruiter for that team, an engineer who could refer you, or a mutual connection), gives you search phrases to run yourself, and helps you prioritise the people you choose.
5. **Builds a spreadsheet.** One row per role, with the posting link, location, pay, fit, gaps, who to look for and your chosen contacts. It downloads as Excel.
6. **Drafts your messages.** Writes one personalised message at a time for you to review, edit and send yourself.
7. **Tracks it all.** Ends with an outreach tracker tab covering status, date sent, one follow-up date and opt-outs.

## What it doesn't do

- **No scraping.** It doesn't extract or bulk-collect content from LinkedIn or any other platform. It works from public job listings, company careers pages, web search, and what you give it.
- **No sending.** It never sends messages for you. You copy each draft and send it from your own account.
- **No mass outreach.** It helps with a small number of individual, relevant messages, not bulk campaigns.
- **No collecting data about people.** It doesn't look up or store information about recruiters or other individuals. You choose who to contact and share only what you want to.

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

- "Here's my CV. Find me 8 Staff engineering roles in London that fit."
- "Who should I reach out to for these roles, and how do I find them?"
- "Draft a short note to this recruiter for the Stripe role."

## Data handling

- The plugin uses only what you share in the conversation and public job information from the web.
- It doesn't send data to any service of its own, and it has no servers or scripts.
- The spreadsheet it creates belongs to you, in your Claude account.

## Contents

```
job-hunt-outreach/
├── .claude-plugin/
│   ├── plugin.json
│   └── icon.png
├── README.md
├── LICENSE
└── skills/job-hunt-outreach/
    ├── SKILL.md
    └── references/
        ├── spreadsheet-layout.md
        └── outreach-messages.md
```

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You're free to use, share and adapt this plugin, including commercially, as long as you credit Tamanna Gupta and say if you changed it.
