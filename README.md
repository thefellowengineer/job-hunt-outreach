# Job Hunt Outreach

A Claude plugin that runs a job search from start to finish on LinkedIn, with you approving every outreach message.

## What it does

1. **Reviews your profile.** Reads your CV and LinkedIn profile, summarises your strengths and points out quick fixes recruiters will notice.
2. **Agrees the search with you.** Asks how many roles you want (5 by default), plus role type, level, location and work mode.
3. **Finds matching roles.** Searches LinkedIn Jobs, reads the full postings and ranks them, explaining why each one fits and where the gaps are.
4. **Finds the right people.** For each company it finds technical recruiters and mutual connections, and spots referral leads in your network, prioritising the people most likely to reply.
5. **Builds a spreadsheet.** One row per role, with the posting link, location, pay, fit, gaps, recruiter contacts and mutual connections. It downloads as Excel.
6. **Drafts outreach with you.** Writes one message at a time. Nothing is sent unless you approve that exact message, and then it can either send it or give you the text to send yourself.
7. **Tracks it all.** Ends with an outreach tracker tab covering status, date sent and follow-up date.

## What you need

- A paid Claude plan
- **Claude in Chrome** (or another browser tool Claude can use), signed in to LinkedIn
- Optional: your CV as a PDF or Word file

## Example prompts

- "Review my LinkedIn and CV, then find me 8 Staff engineering roles in London."
- "Find recruiters and mutual connections for these jobs."
- "Draft a connection note to the Stripe recruiter."

## Safety and privacy

- Claude only reads in the browser unless you approve an action. It never applies, saves jobs, connects or edits your profile on its own.
- Every message needs your explicit approval before it's sent, and each approval covers one message.
- It collects only professional information that's publicly listed on LinkedIn.
- Opening postings and profiles is visible on LinkedIn (postings are marked "Viewed", and people can see profile views).
- You're responsible for following LinkedIn's User Agreement, including its rules on automated activity and messaging volume.

## Contents

```
job-hunt-outreach/
├── .claude-plugin/plugin.json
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
