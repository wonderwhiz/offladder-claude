# OffLadder: career coach for Claude, Gemini CLI and any MCP client

Not sure what to do next? Thinking about changing jobs, worried about what AI will do to your profession, or getting ready for an interview?

OffLadder helps people make career decisions by trying small pieces of real work before making expensive or hard-to-undo commitments. This plugin brings that into your AI assistant:

- **More than 1,500 published career guides and toolkits** on choosing a direction, changing careers, AI and work, layoffs, degrees, apprenticeships and retraining, CVs and resumes, cover letters, applications, interviews, offers and pay, with pages written for the UK, the US and Singapore.
- **Write-ups on more than 300 jobs**: whether the work suits you, how people get in, where the job is heading, what AI changes in it and what people move on to.
- **25 emerging directions of work**, each with a small test you can run.
- **36 coaching skills** that teach Claude OffLadder's step-by-step methods.
- **12 read-only connector tools** that look up that library and do one calculation (your financial runway).

No OffLadder account or API key is needed.

Made by [OffLadder](https://offladder.com), whose AI coach Laddie helps people find two directions worth testing and try a real piece of the work.

**Applying this week?** [Practise with three real job descriptions](./JOB-APPLICATIONS.md). Compare a first draft with an example, rehearse a follow-up question and go straight to the employer’s application form. No installation required.

**Preparing for an interview or running a job club?** [Open the free practice library](./job-practice/README.md) for printable exercises, a work sample, study cards, and a way to check where CV word matching can go wrong.

## What it can help you do

- **Find a direction**: explore kinds of work from what you enjoy, compare jobs side by side and design a small experiment before you commit.
- **Navigate AI and work**: see which tasks in your job are changing and which skills are worth building.
- **Change careers**: look at adjacent roles and retraining routes, and work out how long your savings let you test a change.
- **Find and land a job**: tailor a CV or resume without inventing anything, write cover letters and application answers, prepare for interviews and negotiate an offer.
- **Recover after a layoff**: make a calm plan for the first month around your money, your experience and the jobs open to you.
- **Choose what to study**: weigh degrees, apprenticeships, graduate schemes and alternatives to university.

Browse the [guide library](https://offladder.com/answers), the [job library](https://offladder.com/answers/jobs) or [meet Laddie](https://offladder.com). Install help, privacy and support for every assistant: [offladder.com/assistants](https://offladder.com/assistants).

## Install

### Claude Code: the full plugin (skills and connector)

Inside Claude Code:

```
/plugin marketplace add wonderwhiz/offladder-claude
/plugin install offladder@offladder
```

On Claude Code v2.1.275 or later you can do both in one step: `/plugin install offladder --marketplace wonderwhiz/offladder-claude`. Check it with `/plugin` and `/mcp`. If the skills don't show up straight away, run `/reload-plugins` or start a new session.

### Claude Code: the connector only

```
claude mcp add --transport http offladder https://offladder.com/claude/mcp
```

This adds the 12 tools without the 36 skills.

### Claude (web, desktop and Cowork)

Open the plugin directory, search for OffLadder and add it. Where your plan lets you add custom connectors, you can instead add the connector URL `https://offladder.com/claude/mcp`.

### Gemini CLI: the extension

```
gemini extensions install https://github.com/wonderwhiz/offladder-claude
```

Check it with `gemini extensions list` and `gemini mcp list`. The extension adds the connector and loads `GEMINI.md`, which tells Gemini when to use each tool. Gemini CLI also discovers the extension's `skills/` folder as Agent Skills and asks before it activates one.

### Gemini CLI: the connector only

```
gemini mcp add --transport http offladder https://offladder.com/claude/mcp
```

### Any other MCP client

| Setting | Value |
| --- | --- |
| URL | `https://offladder.com/claude/mcp` |
| Transport | Streamable HTTP |
| Authentication | None |
| MCP Registry name | `com.offladder/offladder` |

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
- "I don't know what career I want. Where do I start?"
- "What can I do with a psychology degree?"
- "What retraining help is there in Singapore?"
- "How long can I afford to be out of work?"

## The OffLadder connector

The connector at `https://offladder.com/claude/mcp` needs no account or sign-in, and all 12 tools are read-only:

| Tool | What it does |
| --- | --- |
| `find_career_experiment` | one small experiment to test a named career this week |
| `explore_career_directions` | emerging kinds of work that fit what someone enjoys, each with a test |
| `get_career_direction` | one of OffLadder's 25 emerging directions of work in full, or the list of all of them |
| `look_up_job` | everything OffLadder has written about one of more than 300 jobs: fit, routes in, outlook, what AI changes and what people move on to |
| `compare_jobs` | two or three jobs side by side, without ranking them |
| `browse_jobs` | the jobs written about in one field, such as health, tech or the trades |
| `plan_career_change_runway` | how many months of testing your own savings and costs cover (arithmetic only, not financial advice) |
| `find_career_guide` | searches the guides and toolkits, with a UK, US or Singapore preference when you say where you are |
| `read_career_guide` | the full text of one guide or toolkit, with its sources where it cites them |
| `browse_career_guides` | the guides on one subject, up to 100 at a time with a link to the rest |
| `check_career_change_facts` | exact quotes from the U.S. Bureau of Labor Statistics, O*NET and the World Economic Forum |
| `start_my_reading` | a link to OffLadder's short onboarding |

The connector reads OffLadder's published library and does arithmetic. It does not run Laddie's personalised coaching, search live vacancies, submit applications, look up what a named employer pays or open your OffLadder account, and it never gives a percentage chance that AI will replace a job. Guide counts grow as OffLadder publishes; the tools always search everything live on the site.

## The 36 skills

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

Skills load on their own when your question needs one. In Claude Code you can also call one directly, for example `/offladder:tailor-cv-to-job`. The skills are instructions only; installing the connector by itself (above) gives you the tools without them.

## What this plugin runs, sends and stores

- The skills are instructions for the assistant only. They run no code and send nothing anywhere.
- When the assistant uses an OffLadder tool, it sends `https://offladder.com/claude/mcp` only the words it chose for that question, such as a career name or a short question. The tools read OffLadder's published pages or do arithmetic on numbers you give; they don't sign you in, read or change an OffLadder account, call an AI model, or store what was sent, apart from the short-lived request logs our hosting provider keeps for every page.
- Links in the answers carry `utm_source=claude` so OffLadder can count visits from assistants. Gemini CLI and other MCP clients use the same endpoint, so their visits are counted under the same tag. If you open a link, offladder.com works as its privacy policy describes.
- Nothing reads your files, your other conversations or the assistant's memory.

Privacy policy: https://offladder.com/privacy · Documentation: https://offladder.com/assistants

## Good to know

Directions and experiments are possibilities to test, not a verdict on you. OffLadder is a coach, not a qualified careers, legal or financial adviser. It is for ages 13 and up.

## Support

Email hello@offladder.com with the question you asked and what went wrong.

## License

MIT. See [LICENSE](LICENSE).
