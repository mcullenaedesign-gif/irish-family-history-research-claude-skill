# Irish Family History Research Skill for Claude

A Claude skill for Irish genealogy research, 15th to 20th century. It adds an Irish research module to emaynard's [Family History Research Planning Skill](https://github.com/emaynard/claude-family-history-research-skill), which supplies the Genealogical Proof Standard method, Evidence Explained citations, evidence analysis and research logs.

## What the Irish module adds

- **Geography first:** pin down townland, civil parish, barony, Poor Law Union and registration district before searching records.
- **Destroyed censuses:** treats 1821–1851 as lost and suggests substitutes (Tithe Applotment Books, Griffith's Valuation, Valuation revision books, parish registers, estate records).
- **Variant spellings:** Gaelic vs anglicised surnames, forename nicknames, Latin register forms, historic place-name spellings.
- **20th-century land moves:** Irish Land Commission, Keane Index, Land Registry folios.
- **Structured output:** every analysis as Known Facts, Evidentiary Discrepancies, and a prioritised Next Steps Action Plan naming the archives.
- **Land history method:** traces one farm or townland back through the Land Registry folio, censuses, Griffith's Valuation map and printed pages, place-name records, Land Commission index cards, Registry of Deeds memorials (FamilySearch full-text search) and the 1600s Books of Survey and Distribution and 1641 Depositions, then tells it as a two-lane LAND | FAMILY timeline.
- **Accuracy:** dates, access rules and URLs are verified before being stated, or labelled UNVERIFIED; inferences are labelled HYPOTHESIS.

## What you need for it to work

**In Claude:**

| Needed | Why | Without it |
|---|---|---|
| Skills enabled (Claude.ai, Claude app or Claude Code) | To load this skill | Not usable |
| Web search | To verify places, record coverage and archive details | Claude can plan, but labels facts UNVERIFIED |
| A browser Claude can drive (Claude in Chrome, or the desktop app's built-in browser) | To search record sites and read record images | Claude gives you exact search steps to run yourself |
| File upload | To read documents you share (folios, certificates, map screenshots) | Paste the text instead |

**From you:**

- **Starting facts:** at least one ancestor's name, rough dates, religion and any place clue. For land history, the townland and the farm's location (map coordinates or a description).
- **A free FamilySearch account,** signed in in the same browser. This is needed for Registry of Deeds memorials.
- **Some steps only you can do.** Claude will ask you to:
  - complete "verify you are human" checks
  - sign in to sites
  - accept site terms
  - pay small fees (for example, a Land Registry folio copy)
  - run lookups on sites whose terms forbid automated access (landdirect.ie)
- **Patience with offline sites.** Some archive sites (for example, the Down Survey) go offline at times. Claude will route around them where another source holds the same data.

**Paid or offline sources the method may point you to:** Land Registry folio copies, Land Commission files (the current owner applies), the Valuation Office cancelled books, and printed volumes such as the Strafford Inquisition, held in county libraries and the National Library of Ireland.

## How it works

1. **Ask.** Claude asks for what you know, then plans before searching.
2. **Place first.** It pins every ancestor to a townland, civil parish and Poor Law Union, because Irish records are filed by place.
3. **Family records.** It searches civil registration (irishgenealogy.ie), the 1901, 1911 and 1926 censuses, and Catholic parish registers. It suggests substitutes for the destroyed 1821–1851 censuses.
4. **Land records.** It follows `references/land-history-method.md` back in time, layer by layer:
   - the Land Registry folio
   - Griffith's Valuation map and printed pages
   - place-name records
   - Land Commission index cards
   - Registry of Deeds memorials
   - 1600s confiscation records and the 1641 Depositions
5. **Report.** Every reply is split into Known Facts, Evidentiary Discrepancies, and a prioritised Next Steps Action Plan. Unproven links are labelled HYPOTHESIS.
6. **Tell the story.** If you ask, Claude builds a family tree and a two-lane LAND | FAMILY timeline with chapters by era.

## Install

- **Claude.ai / Claude app:** upload `irish-family-history-research.skill` as a skill (where your plan and organization allow skills).
- **Claude Code:** copy the `irish-family-history-research/` folder to `~/.claude/skills/`.

## Privacy

Avoid sharing details of living people with any AI tool. Keep your own findings in your own research log; never commit them to a shared copy of this skill.

## Credits and licence

Based on the Family History Research Planning Skill v1.0.6 by emaynard, MIT licence. The Irish module and changes are released under the same MIT licence. See `LICENSE`.
