---
name: job-posting-study
description: Use when the user shares one or more job postings for their own job-market study. Logs each posting verbatim, builds a structured record, updates the tracker and, if set up, the site data files, and analyzes the posting against the user's profile.
---

# Job posting study: intake and analysis

A procedure to build a study of the job postings in the user's field, one posting at a time. The lists below come from a study of conversation design and UX roles that involve AI; adapt them to the user's profession when they don't fit.

## Before the first posting
The study lives in these documents. If they don't exist yet, offer to create them, with obvious names:
1. **Repository:** the raw text of every posting, one entry each, in blocks of about 10 postings.
2. **Tracker:** the tables: Role Log (the index of all postings), Role profile, Title and terminology, Skills Matrix, and a Profile match table for the personal analysis.
3. **Profile:** who the user is professionally. If it is missing, interview the user (current role and real work, earlier roles, skills with their level of evidence, what they enjoy and what costs them, what they would learn, direction for the next 3 to 5 years, preferred conditions) and save the answers. It is the reference for the personal analysis.
4. **Optional, site data:** `data/postings.json` and `data/skills.json`, if the user publishes a site (see the repository README).

## Procedure, for each posting
1. **Check and number.** Take the next number from the Role Log and check the posting is not already logged (same company and title). The same role seen in two places is one entry; note both.
2. **Repository.** Add the posting text exactly as shared (only site interface noise removed) with its metadata: date seen, location, work model, type, posting age, applicants, repost or closed status, and whether it came from a jobs listing or a feed post. Don't record people (recruiters, posters, contacts): only the company.
3. **Record.** Extract, using "not stated" instead of guessing:
   - Identification and logistics: title as posted, language, location, work model (remote | hybrid | on-site | not stated), employment type.
   - Timing: age when seen, repost, applicants.
   - Employer: type (vendor | consultancy | in-house | staffing or intermediary | startup | other), origin and size (your reading, no research).
   - Role: seniority, years asked, degree filter, profile type, the role families the posting combines (role fusion), the career path (decided by what the posting requires to be hired) and the focus inside it.
   - Vocabulary: title family (Designer, Engineer, Manager...), whether the user's craft is named (title | body | no), and any gap between title and body.
   - How AI enters the role (if it does): as the product, built in code, as a working tool, or only in the company pitch.
   - Technical load: coding level (none | basic | mandatory), languages, tools and platforms named.
   - Skills: each with its level (must-have | nice-to-have | unclear), using the posting's own words ("required", "preferred", "a plus").
   Mark interpretations as yours: profile type, career path, focus, origin, size.
4. **Skills.** Count each requirement in an existing skill. Skill names are short (3 to 8 words), one practice or tool, in the style of the existing ones, with no lists of examples and no vague words. **Never create a new skill or category without the user's approval:** if nothing fits, propose a name and the closest existing skill.
5. **Tracker.** Add a row to each table and update only the Skills Matrix rows the posting touches (posting numbers with n for nice-to-have and u for unclear, and the count). Update N and the date.
6. **Personal analysis (private).** Read the posting against the Profile on six dimensions: work content (High | Medium | Low), technical load (Within reach | Stretch | Far), visual or other craft load, experience asked, mission or organization, and conditions. Add the relation to the current role (direct evolution | adjacent move | different craft) and a one-line verdict with flags (intermediaries, reposts, title/body mismatch, unverified claims). These describe distance; they never filter what is logged.
7. **Site data (optional).** Add the public record to `data/postings.json` and any new skill to `data/skills.json`. Leave out anything the user wants kept private (for example company names or the personal analysis). Then remind the user to commit and push.

## Reply to the user
1. A short checklist of what was added.
2. An analysis of the posting: what it really asks for, requirement by requirement against the Profile (have | partial | gap), and where it sits on the six dimensions. Fuller for one posting, shorter for a batch.
3. Proposals only when something is genuinely new (a career path, list value or skill that does not fit). Don't apply them unasked.
4. At 10, 25 and 50 postings, offer a review: recount every skill and revise the patterns.

## Rules
- Present options and evidence; don't push the user toward a path.
- Distinguish what the posting says from what was verified.
- Patterns are anecdotal: the sample is what reaches one person's alerts and feed.

## Keeping the skill up to date
When the user states a lasting preference or decision (a new rule, a list value, how they want the reply), propose an edit to this skill so the next session follows it. Don't change it without the user's approval.
