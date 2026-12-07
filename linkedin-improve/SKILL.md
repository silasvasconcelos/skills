---
name: linkedin-improve
description: Audits a LinkedIn profile for Recruiter search, job matching and ATS filters, produces a prioritized report, then applies the chosen improvements with confirmation. Use when analyzing, optimizing or reviewing a LinkedIn profile.
---

# Improve a LinkedIn profile for Recruiter, matching and ATS

This skill audits the given LinkedIn profile, produces a report of findings and prioritized improvements and, with the user's approval, applies the chosen improvements to the profile (or hands over ready-to-paste text).

Use it whenever the user asks to analyze, review, audit, optimize or improve a LinkedIn profile, pastes a linkedin.com/in/ URL, or talks about being found by recruiters, keywords, headline, "About", Open to Work or ATS (Greenhouse, Lever, Workday, Gupy, etc.), even without saying "ATS".

It is written to work in any agent (Claude Code, Claude.ai, Claude desktop, Cursor, Codex, Windsurf, Copilot, etc.). That is why the instructions describe **capabilities** ("a browser you control", "a structured question tool") instead of tool names. Use whatever your environment offers and fall back to the next option when something is missing.

Talk to the user in their own language (the profile text you suggest follows the language of the profile section, see Step 5).

## Principles behind everything

1. **Report before any edit.** Nothing changes on the profile before the user has seen the report, picked the improvements and picked the application mode. Editing a public profile is visible to the user's network (it can trigger notifications) and hard to undo without a trace, so explicit confirmation is required.
2. **Never invent facts.** Titles, dates, metrics, certifications, languages and skills must be real. When an improvement depends on data you don't have (e.g., an impact number), ask the user or leave a `[fill in: …]` placeholder. False information hurts the candidate in interviews and reference checks, and diverges from the resume sent to the ATS.
3. **Market language, not keyword stuffing.** LinkedIn itself says repeating keywords does not improve search ranking. The goal is to use the terms recruiters actually search for, in the right fields, with evidence in context.
4. **No ranking promises.** LinkedIn people search is proprietary and personalized to the searcher. Talk about "improving findability and fit", never "ranking #1".
5. **Privacy (LGPD/GDPR).** Don't suggest adding sensitive or unnecessary data (age, marital status, national ID numbers, full address, religion, health, ID photos). Point out that Open to Work and resume sharing have privacy controls but do not guarantee full concealment from the current employer.
6. **Respect the user's account.** Never ask for or type a password; if a login or verification screen appears, ask the user to sign in themselves in the browser. Browse at a human pace, only on the user's own profile (or the profile they named and are entitled to edit), with no bulk scraping. Aggressive automation can breach LinkedIn's terms and lock the account.

## How to ask the user questions

If your environment has a question tool with options (multiple choice, decision card, form), use it. Otherwise ask in plain text with numbered options and wait for the answer. Ask one question at a time at the decision points (Steps 2, 6 and 7) and recommend an option.

## Workflow

### Step 1 — Understand the goal

Collect, in a single message (accept partial answers and move on):

- Profile URL (e.g., `https://www.linkedin.com/in/username/`). If the user says "my profile", use `https://www.linkedin.com/in/me/` when a signed-in browser is available.
- **Target roles** (1 to 5), seniority and field. E.g., "Senior Backend Developer / Python Software Engineer".
- Desired location and work model (on-site, hybrid, remote; home country or abroad).
- Search languages (jobs posted in Portuguese, English or both).
- Optional but very valuable: text or links of **target job postings** (ideally 15 to 30; 3 to 5 already help). They become the keyword base.
- Optional: current resume (PDF/DOCX/text), to check consistency with the profile.
- Whether they are currently employed and want discretion (affects Open to Work).

If the user has no job postings, derive terms from the target roles using your market knowledge and say that this list is an estimate.

### Step 2 — Detect ways to access the profile and ask which to use

Check which capabilities exist in **this** environment (look at the available tools; tools loaded on demand count too). Map them to the options below, show the user **only the ones that exist**, in recommended order, and ask which they want:

| Option | Available when | Reads the profile | Edits the profile |
|---|---|---|---|
| A. User's own browser via extension (e.g., Claude in Chrome) | There are tools that control the user's Chrome/browser | Yes, with the existing signed-in session | Yes |
| B. App/IDE built-in browser (e.g., Claude desktop's browser, Cursor/Windsurf browser) | There are tools for a browser built into the app | Yes (user may need to sign in there) | Yes |
| C. Browser automation (Playwright/Puppeteer/browser-use via MCP or script) | There is a browser MCP or a shell with Playwright installed | Yes, with the user signing in in a visible window | Yes, carefully |
| D. Computer control (computer use / screenshots and clicks) | There are screen-control tools | Yes, slower | Yes, slower |
| E. Profile PDF | Always | User opens the profile > **More** > **Save to PDF** and sends the file | No, delivers text to paste |
| F. Pasted text | Always | User copies and pastes each section | No, delivers text to paste |
| G. LinkedIn data export | Always (takes minutes to hours) | Settings > Data privacy > **Get a copy of your data** (Profile.csv, Positions.csv, Skills.csv, Education.csv, Certifications.csv, Languages.csv) | No |

Notes for the recommendation:
- Prefer A when it exists: it uses the user's real session and needs no login.
- An anonymous (signed-out) visit or web fetch of the public profile almost always comes back incomplete or blocked; don't rely on it as the main source.
- LinkedIn's PDF leaves out some sections (e.g., full skills list, Featured, recommendations, Open to Work preferences). If the chosen option can't read everything, list what is missing and ask the user only for that.
- If no browser option exists, say so in one line and offer E, F or G.

### Step 3 — Collect the profile data

Read the profile as text (page text/accessibility tree) rather than screenshots whenever possible; it is faster and more accurate. Open the detail pages so truncated items aren't missed:

- `/in/<id>/` (top: name, headline, location, URL, About, Featured, Open to Work)
- `/in/<id>/details/experience/`
- `/in/<id>/details/skills/`
- `/in/<id>/details/education/`, `/details/certifications/`, `/details/courses/`, `/details/projects/`, `/details/languages/`, `/details/recommendations/`, `/details/volunteering-experiences/`, `/details/publications/`

Expand the "see more" links. Also note: whether the profile has a version in another language, whether the URL is customized, whether there is a photo and banner, and the Open to Work preferences (visible only to the profile owner).

Build a structured summary (section → current content) and use it as the basis of the report. Don't save personal data to disk beyond what the report needs.

### Step 4 — Build the target taxonomy

From the target job postings (or the target roles, if there are no postings), extract:

- **Equivalent titles** in the relevant languages (e.g., "Software Engineer" / "Engenheiro de Software" / "Backend Developer").
- **Seniority** wording used in the postings (Junior/Mid/Senior, Staff, Lead, Specialist).
- Most frequent **skills**, with synonyms and acronyms (e.g., "Amazon Web Services" and "AWS"; "CI/CD"; "Product Management" and "Gestão de Produto").
- Required versus nice-to-have requirements, languages, certifications mentioned.
- **Gaps**: frequent terms in the postings that don't appear on the profile. Separate gaps the user **has** but didn't write down (fixable on the profile) from those they **don't have** (career development; don't put them on the profile).

### Step 5 — Audit and produce the report

Check each item of the checklist below against the profile and the taxonomy. For each problem found, create a finding with a sequential ID (M01, M02, …).

#### Why each area matters (basis for prioritization)

- **Experience titles** feed Recruiter's job title filter; seniority and function are derived from them. The title should be the name the market recognizes (it may carry the equivalent: "Systems Analyst III (Senior Software Engineer)"), without departing from the real title.
- **The skills filter** considers listed skills **and** evidence in the headline, About, experience descriptions, certificates, courses and other parts of the profile. LinkedIn maps term variations to standardized skills, so use the standard names.
- **Location, industry, languages and seniority** are structured Recruiter filters: empty or wrong fields drop the profile from entire searches.
- **Featured is not indexed by search**: its effect is on human readers, not filters.
- **Resumes saved** on LinkedIn can, if the user allows it, feed discovery and matching; Recruiter can show titles and skills extracted from them. Hence the importance of consistent employers, titles, dates and education between profile and resume.
- **External ATSs** (Greenhouse, Lever, Workday, Ashby, Gupy, etc.) parse the resume/PDF: graphics, photos, text boxes, tables, headers/footers and columns get in the way; image files aren't read; text must be selectable. When an application uses profile data (Easy Apply, "import from LinkedIn"), the profile content becomes the source.

#### Checklist with default priority

Adjust priority to the context and explain when you depart from the default.

**Critical** (drops the profile out of filters or creates inconsistency)
- Current experience missing, untitled, or with an internal/obscure title that matches no target role.
- Titles without seniority when it actually exists, or seniority that differs from the resume.
- Dates, employers, titles or education inconsistent between profile and resume, or unexplained gaps/overlaps.
- Location missing or incompatible with the target jobs (city/region/country).
- Headline without the target role (headline with only generic phrases like "Passionate about technology").
- Key skills from the postings missing from the whole profile, when the user has them.

**High** (greatly improves fit and matching)
- Headline (up to 220 characters): target role + 3 to 5 core skills + specialization/domain; most important terms first.
- About (up to 2,600 characters): opening lines with role, years of experience and specialty; short paragraphs with skills in context, results, and a list of technologies/skills at the end; no keyword stuffing.
- Experience descriptions (up to 2,000 characters each): 3 to 6 bullets with action + context + measurable result + technologies used.
- Skills: up to 100, with the 5 most relevant at the top (pinned), standardized LinkedIn names, and **linked to the experiences, education and certifications** where they were used.
- Terms in the relevant languages and acronyms covering how postings phrase them (e.g., "AWS (Amazon Web Services)").
- Languages listed with proficiency level (a Recruiter filter).
- Certifications with issuer, date and credential ID/URL, when postings require them.
- Open to Work preferences: up to 5 job titles, locations, work models, employment type and start date, aligned with the target roles.
- Profile industry consistent with the target field.

**Medium** (mainly human or credibility effect)
- Professional photo and field-related banner.
- Custom URL (`linkedin.com/in/first-last`).
- Recent recommendations (ideally at least 2 to 3 tied to the target skills).
- Featured with portfolio, projects, articles (remember they aren't searchable).
- Projects, courses, publications, volunteering with linked skills.
- Complete education (institution, degree, dates).

**Conditional** (only applies in certain contexts; explain the context)
- Second-language profile (e.g., English), if the target jobs are international or at companies that recruit in that language.
- Open to Work visibility ("Recruiters only" versus "All LinkedIn members"), depending on whether the user is employed and wants discretion.
- Sharing the resume with recruiters and saved resumes, according to privacy preference.
- Specific certifications, if the field requires them (e.g., AWS, PMP, CPA).
- Name with credentials/pronunciation, if relevant to the field.
- Resume ATS adjustments (file format, columns, tables), if the user sent a resume.

#### Report format

Deliver the report **in the conversation** and, if a file system or document format is available, also as a Markdown file (e.g., `linkedin-ats-report-YYYY-MM-DD.md`). Write it in the user's language. Use exactly this structure:

```markdown
# LinkedIn profile ATS optimization report
Profile: <URL> · Date: <date> · Target roles: <list> · Data source: <option used>

## Executive summary
- Overall ATS readiness score: <0–100> (explain the criterion in 1 line)
- <3 to 5 sentences with the most important findings>
- Totals: <n> critical · <n> high · <n> medium · <n> conditional

## Target keywords
| Term (and variations) | Frequency in postings | On profile? | Where to add |

## Suggested improvements
### M01 · <short title> · Priority: Critical
- **Section:** <e.g., Experience > Company X>
- **Problem:** <what is there today, quoting the current text>
- **Impact:** <why it affects Recruiter / matching / ATS / human reading>
- **Fix:** <what to do>
- **Suggested text:** <ready text, within character limits; use [fill in: …] for missing data>
- **Evidence:** <posting/term/source that justifies it>
- **Validation:** <how to check afterwards, e.g., "search the role on LinkedIn with a location filter">
- **Status:** Pending

(repeat, ordered by priority: Critical, High, Medium, Conditional)

## Career gaps (not fixable on the profile)
<skills the postings ask for that the user doesn't have; development suggestions>

## Questions for the user
<missing data needed to complete the suggested texts>
```

Write the suggested text in the language the section is published in.

### Step 6 — Ask which improvements to apply

After delivering the report, ask:

1. **Apply all** improvements.
2. **Apply only selected ones** (the user gives IDs, e.g., "M01, M03, M07", or "all critical and high").
3. **Report only** for now (stop here, with the report delivered).

Before moving on, resolve the `[fill in: …]` placeholders of the chosen improvements by asking the user. Don't apply text with an open placeholder.

### Step 7 — Ask the application mode

Ask:

1. **One at a time (recommended):** for each improvement, show before and after and wait for "apply", "adjust" (with the requested change) or "skip".
2. **Apply directly:** show the final list of changes once, get a single "ok" and apply them all in sequence, reporting at the end.

If the access chosen in Step 2 can't edit (options E, F, G), explain that you'll deliver each text ready to copy, with the LinkedIn path where to paste it, in the same mode (one at a time or all at once).

Before the first edit, remind the user they can turn off **sharing profile updates with their network** (shown in the experience/position edit form), so contacts aren't notified of every change.

### Step 8 — Apply safely

For each approved improvement:

1. Open the matching edit form (pencil icon on the section; in Skills, "Add skill"; in Open to Work, the preferences section).
2. Replace only the agreed field. Don't change other fields in the form.
3. Check character limits before saving.
4. Save, reload the section and verify the published text is the approved one.
5. Update the item's status (Applied / Skipped / Adjusted / Failed — with reason).

If an unexpected screen appears (security check, captcha, login, Premium pop-up), stop and ask the user to resolve it. If an edit fails twice, hand the text to the user to paste manually and move on to the next one.

Without an editing tool: for each item, deliver "Where to paste: Profile > <section> > ✏️ > <field>" and the ready text in a code block.

### Step 9 — Wrap-up

Deliver:

- Final table with ID, improvement, priority and status.
- Updated report (file, if any).
- How to validate: after a few days, check "Search appearances" on the profile dashboard; ask someone with Recruiter (or use people search) to search the target role with location and skill filters.
- Maintenance: review every 3 to 6 months or when changing target role; keep resume and profile consistent; update linked skills with each new experience.
- If the user sent a resume: recommendations so the file passes ATS parsing (selectable text, single column, no tables, text boxes, images or data in headers/footers; standard section headings; titles and dates matching LinkedIn).

## Quick before-and-after examples

**Headline**
- Before: `Passionate about technology | Looking for new challenges`
- After: `Senior Software Engineer | Python, Django, AWS | APIs and distributed systems for fintechs`

**Experience title**
- Before: `Analyst III`
- After: `Systems Analyst III (Senior Backend Developer)` (as long as it reflects the actual role)

**Experience bullet**
- Before: `Responsible for the backend.`
- After: `Cut payments API response time by 40% by moving queries to PostgreSQL with partial indexes and Redis caching.` (number confirmed by the user)
