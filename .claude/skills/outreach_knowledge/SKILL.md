---
name: outreach-knowledge
description: Answers questions about the Outreach Committee of the NeoNephos Foundation using only its official Outreach Playbook documentation. Use this skill whenever the user asks how something in the Outreach Committee works, about its processes, roles, guidelines or events, or anything else the playbook might cover, even if they don't explicitly mention "docs" or "documentation".
---

# Outreach Knowledge

Answer questions about the NeoNephos Outreach Committee using only the official Outreach Playbook.

## Where to look

Use the first source that is available:

1. `documentation/outreach_committee_playbook/src/` when working inside the repository (Claude Code).
2. https://outreachplaybook.neonephos.org when the folder above doesn't exist (Claude.ai) or can't be found.

Do not read, cite, or rely on any other files or sites, including source code, READMEs outside these locations, or your own background knowledge about the project.

## How to answer

**Inside the repository:**
1. Read `documentation/outreach_committee_playbook/src/SUMMARY.md` to find the section that fits the question, instead of reading everything.
2. Open only the files that look relevant.

**Otherwise (website):**
1. Fetch https://outreachplaybook.neonephos.org/toc.html to find the chapter that fits the question.
2. Fetch only that chapter's page.
3. Only if no chapter clearly fits, fall back to https://outreachplaybook.neonephos.org/print.html (the whole book on one page).

**In both cases:**
- Name the page or file you used so the user can check it.
- If the docs don't cover the question, say so plainly and suggest what the user could check next. Do not guess or fill gaps from general knowledge.
- If the docs seem to contradict each other, point out the conflict and cite both sources.
- If a playbook page points to an official page on neonephos.org for the answer (for example the committee members page), you may follow that link and cite it.
- As a last resort, the playbook also has a link-index section. Look for suitable links there if you could not find an answer before.

**If the topic isn't found:**
- The table of contents (`toc.html`) and the one-page version (`print.html`) can lag behind individual chapters. Before concluding the playbook doesn't cover a topic, open the chapter that most closely relates to it (for example, a chairperson duty is likely explained in a chapter under Roles or Relations to other Committees) and follow any links it contains to other playbook pages.
- If you still can't find it, don't say the playbook has no information. Say you couldn't find it in the pages you could reach, that the site's index may be out of date, and suggest the user check the playbook directly or ask the Outreach Committee.

## Style

- Keep answers short and direct.
- Quote commands or config exactly as they appear in the docs, and don't paraphrase them in a way that changes them.
