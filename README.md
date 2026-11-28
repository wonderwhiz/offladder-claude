# OffLadder: career change coach for Claude

OffLadder helps people change careers in small tests instead of guesses. This plugin teaches Claude OffLadder's methods for 36 career moments: testing a career before committing, finding and comparing directions, mapping the route into a job, working out how long you can afford a change, the month after a layoff, the whole job search from CV to offer, asking for a raise, deciding whether to quit and resigning well. It also connects Claude to OffLadder's no-login connector: 12 read-only tools over more than 300 written, sourced career guides and write-ups on more than 200 jobs.

Made by [OffLadder](https://offladder.com), whose AI coach Laddie helps people find two directions worth testing and try a real piece of the work.

## Install

- **Claude (web, desktop and Cowork)**: open the directory, search for OffLadder and add the plugin.
- **Claude Code**: `/plugin install offladder --marketplace wonderwhiz/offladder-claude`
- **Gemini CLI**: `gemini extensions install https://github.com/wonderwhiz/offladder-claude`
- **Any MCP client**: add the remote server `https://offladder.com/claude/mcp` (Streamable HTTP, no sign-in). It is also listed in the official MCP Registry as `com.offladder/offladder`.

## What's inside

### Skills (36)

**Work out what's next**

| Skill | Use it when you want to… |
| --- | --- |
| `test-a-career` | try a career with a small real-world experiment before you quit anything |
| `find-career-directions` | find two or three directions worth testing when you don't know what you want |
| `compare-two-careers` | put two or three careers side by side and pick which to test first |
| `get-into-a-job` | map the route, qualifications, time and cost into a specific job |
| `make-sense-of-a-career-test` | turn Myers-Briggs, Holland code or CliftonStrengths results into directions to try |
| `future-proof-against-ai` | see how AI changes your job task by task, and what to move towards |
| `move-into-tech-or-ai` | move into tech or AI work from another field, with or without coding |
| `informational-interviews` | reach out to people in a field and run an informational interview |

**Change careers**

| Skill | Use it when you want to… |
| --- | --- |
| `plan-a-career-change` | plan a career change at any age, without quitting first or retraining blindly |
| `change-careers-at-40-or-50` | change careers later in working life, using what you already know |
| `afford-a-career-change` | work out your runway in months and size the plan to it |
| `retrain-as-an-adult` | choose between an apprenticeship, course, bootcamp or degree, and how to pay |
| `leave-your-profession` | work out what's next after teaching, nursing, law, the military, academia and more |
| `go-freelance-or-independent` | test freelancing, consulting or a side business before leaving a job |
| `decide-whether-to-quit` | decide whether to quit, stay and change something, or move internally |
| `resign-well` | work out notice, write the resignation letter and handle a counter-offer |

**Layoffs, gaps and returning**

| Skill | Use it when you want to… |
| --- | --- |
| `after-a-layoff` | make a calm 30-day plan after a layoff or redundancy |
| `go-public-after-a-layoff` | write the "I'm looking" post, pick the Open to Work setting and sort replies into leads |
| `explain-a-gap-or-layoff` | explain a gap, layoff, firing or short jobs on a CV and in interviews |
| `return-to-work-after-a-break` | come back to work after caring, illness, study or a long break |
| `find-remote-or-flexible-work` | find real remote, part-time or flexible work and ask for flexibility |

**Find and land a job**

| Skill | Use it when you want to… |
| --- | --- |
| `run-a-job-search` | set up a weekly job search, use referrals and spot scam job posts |
| `write-a-cv-from-scratch` | write a first CV or rebuild an old one |
| `tailor-cv-to-job` | tailor your CV or resume to a job description, honestly and ATS-friendly |
| `write-cover-letter` | write a short cover letter for one specific job |
| `answer-application-questions` | draft answers to application form and screening questions |
| `update-linkedin-for-a-career-change` | rewrite your LinkedIn headline and About section for the job you want |
| `share-your-work-in-public` | turn a small experiment into an honest post, comment or headline in a new field |
| `use-ai-in-your-job-search` | use Claude and other AI tools in a job search without sounding generic |
| `prepare-for-interview` | prepare likely questions, STAR stories and "tell me about yourself" from the job post |
| `follow-up-on-applications` | follow up after applying or interviewing, and track applications |

**Offers, pay and the new job**

| Skill | Use it when you want to… |
| --- | --- |
| `negotiate-a-job-offer` | research pay, answer the salary question, negotiate or compare offers |
| `ask-for-a-raise-or-promotion` | build the case for a raise or promotion and plan the conversation |
| `start-a-new-job` | get through the first week, first payslip and probation |

**Students, graduates and teenagers**

| Skill | Use it when you want to… |
| --- | --- |
| `choose-a-path-as-a-student` | choose a major, degree route, apprenticeship or first job |
| `help-a-teenager-explore-careers` | for parents and teachers helping a teenager explore work |

Skills load on their own when your question needs one. In Claude Code you can also call one directly, for example `/offladder:tailor-cv-to-job`.

### The OffLadder connector

The plugin adds OffLadder's remote MCP server at `https://offladder.com/claude/mcp`. It needs no account or sign-in, and all 12 tools are read-only:

- `find_career_experiment`: one small experiment to test a named career this week
- `explore_career_directions`: emerging kinds of work that fit what someone enjoys, each with a test
- `get_career_direction`: one of OffLadder's 24 emerging directions of work in full, or the list of all of them
- `look_up_job`: everything OffLadder has written about one of more than 200 jobs: whether it suits you, how people get in, where it is heading, what AI changes in it and what people move on to
- `compare_jobs`: two or three jobs side by side, without ranking them
- `browse_jobs`: the jobs written about in one field, such as health, tech or the trades
- `plan_career_change_runway`: how many months of testing your own savings and costs cover (arithmetic only, not financial advice)
- `find_career_guide`: searches OffLadder's career guides (career changes, layoffs, AI and jobs, degrees, CVs and resumes, cover letters, applications, interviews, pay)
- `read_career_guide`: the full text of one guide, with its sources
- `browse_career_guides`: every guide on one subject, such as CVs and applications, layoffs, interviews and pay, or students and first jobs
- `check_career_change_facts`: exact quotes from the U.S. Bureau of Labor Statistics, O*NET and the World Economic Forum
- `start_my_reading`: a link to OffLadder's short onboarding

OffLadder doesn't list open vacancies or look up what a named employer pays, and it never gives a percentage chance that AI will replace a job.

## Things to ask

- "I'm a teacher thinking about UX design. How could I test it this weekend?"
- "Here's a job post and my CV. Tailor my CV to it without making anything up."
- "Is it too late to change careers at 45?"
- "I was laid off yesterday. What should I do this month?"
- "Help me prepare for my interview on Thursday. Here's the job description."
- "Will AI take my job as a paralegal?"
- "They offered me £45k. How do I ask for more?"
- "I posted about my layoff and got 60 comments. Which ones should I reply to?"
- "I just tested UX research for 15 minutes. Help me post about it without sounding like AI."
- "I've been home with my kids for six years. How do I go back to work?"
- "Will AI replace accountants? What should I move towards?"
- "Nursing or teaching: what would each really be like, and how could I try both?"
- "I have 12,000 saved and spend 2,500 a month. How long can I afford to test a career change?"
- "How do I become an electrician, and how can I tell if I'd like it first?"
- "Should I quit my job without another one lined up?"
- "My 15-year-old has no idea what they want to do. How can I help?"

## What this plugin runs, sends and stores

- The skills are instructions for Claude only. They run no code and send nothing anywhere.
- When Claude uses an OffLadder tool, it sends `https://offladder.com/claude/mcp` only the words it chose for that question, such as a career name or a short question. The tools read OffLadder's published pages or do arithmetic on numbers you give; they don't sign you in, read or change an OffLadder account, call an AI model, or store what was sent, apart from the short-lived request logs our hosting provider keeps for every page.
- Links in the answers carry `utm_source=claude` so OffLadder can count visits from Claude. If you open one, offladder.com works as its privacy policy describes.
- Nothing reads your files, your other conversations or Claude's memory.

Privacy policy: https://offladder.com/privacy · Documentation: https://offladder.com/claude

## Good to know

Directions and experiments are possibilities to test, not a verdict on you. OffLadder is a coach, not a qualified careers, legal or financial adviser. It is for ages 13 and up.

## Support

Email hello@offladder.com with the question you asked and what went wrong.

## License

MIT. See [LICENSE](LICENSE).
