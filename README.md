# AI design job market

An exploratory study of LinkedIn job postings for conversation design, UX and related roles that involve AI. It looks at what the postings ask for, how job titles compare with the work they describe, and how design roles fuse with UI, engineering and other fields.

**Live site:** https://sofiabiondi.github.io/ai-design-job-market/

## What this is, and what it is not

- The sample is the postings that reached one person's LinkedIn job alerts and feed, from November to December 2026, mostly in Argentina and Latin America, plus remote roles. It is not a random sample of the market. The counts describe this sample, not the market.
- Each posting was read and coded by hand, with help from Claude. Some fields are an analyst's reading, not something the posting states: the career path and focus, the profile type, the role families a posting combines, and the company's origin and size.
- Company names are not published. Each posting is identified by its number.

## What the site shows

- **Overview:** the main figures: entry barriers, career paths and role fusion, skills by career path, how conversation design appears, work conditions and demand.
- **Skills:** skill groups, the skills each one merges, and the tools the postings name.
- **Roles:** role fusion (UX with UI and engineering) and the gaps between titles and the work in the body.
- **Postings:** every posting, with its details.

## Files

| File | What it holds |
|---|---|
| `index.html` | The whole site: layout, styles and charts, with no build step and no external libraries. |
| `data/postings.json` | One record per posting (fields such as title, career path, focus, work model, years asked, skills and their level). |
| `skill/SKILL.md` | The Claude skill used to log and analyze each posting, in a generic version to adapt. |
| `data/skills.json` | The skill groups, the merged skills and the literal skills the postings name, with the parent of each one. |

## Adapting it to another profession

The folder `skill/` holds `SKILL.md`, a Claude skill to run the same study for your own field: paste a posting and it logs it, builds the record and analyzes it against your profile (a section you fill in). Add it to Claude as a skill (or paste it into a project's instructions), then share your first posting: if your study documents don't exist yet, Claude offers to create them and asks about your profile first.

1. Fork or copy this repository.
2. Replace `data/postings.json` with your own postings, keeping the same fields. Skill levels are `m` (must-have), `n` (nice-to-have), `u` (unclear) and `i` (implied).
3. Replace `data/skills.json` with your own skill groups and skills. Every skill key used in a posting must exist in `items`.
4. Change the career paths and labels in the script in `index.html` (for example `FAMS`, the list of career paths) to fit your field.
5. To view it locally, serve the folder with any static server (for example `python -m http.server`) and open `http://localhost:8000`. Opening `index.html` directly from disk does not load the data.
6. To publish, turn on GitHub Pages for the repository (Settings, Pages, deploy from the main branch).

## About

A personal research project by Sofia Biondi, a conversation designer, built while learning Git, GitHub Pages and Claude Code.
