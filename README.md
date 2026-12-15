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

## Install

- **Claude.ai / Claude app:** upload `irish-family-history-research.skill` as a skill (where your plan and organization allow skills).
- **Claude Code:** copy the `irish-family-history-research/` folder to `~/.claude/skills/`.

## Privacy

Avoid sharing details of living people with any AI tool.

## Credits and licence

Based on the Family History Research Planning Skill v1.0.6 by emaynard, MIT licence. The Irish module and changes are released under the same MIT licence. See `LICENSE`.
