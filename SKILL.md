---
name: medical-en-zh-glossary
description: Look up English and Chinese medical terms or abbreviations and check Chinese translations against an English source. Use for terminology questions and bilingual review of medical manuscripts, abstracts, reviewer comments and response letters, especially in thoracic oncology, clinical research and biostatistics. 适用于医学英汉术语查询、缩写核对、译文术语检查和术语补录。
license: CC0-1.0
metadata:
  version: "1.1.0"
---

# Medical English–Chinese Glossary

Run the commands from the skill directory with Python 3.9+ (standard library only).
Resolve input paths relative to the user's working directory before changing directories.
Use UTF-8 plain text or Markdown. The script runs locally.

## Look up a term

```bash
python3 scripts/glossary.py lookup "confounding by indication"
python3 scripts/glossary.py lookup "适应证混杂"
python3 scripts/glossary.py lookup "RFS" --all
```

- For a `[主表]` match, read the context and notes in [the main glossary](references/glossary.tsv). Give the first-mention form and any abbreviation that fits the passage. Honor the user's specified journal or project terminology.
- Distinguish cited sources, editorial preferences and terms marked 未核规范来源. If the query is ambiguous, use the surrounding sentence to resolve it or ask for context.
- Treat `[外部表·未核]` matches as leads. For missing or uncertain terms, consult the relevant Chinese guideline, terminology standard or specialist publication when available. Mark unresolved wording 待核 and explain what remains uncertain.
- An exact main match suppresses the optional local list. Use `--all` for all matches. If a local list is supplied at `references/external-medical-translator.tsv`, it uses the same three columns and only affects lookup.

## Check a translation

```bash
# Bilingual file
python3 scripts/glossary.py check bilingual.md
# Separate Chinese translation and English source
python3 scripts/glossary.py check zh.md --source en.md
```

For 禁用, inspect the flagged translation line against the original context.
For 译文未见, inspect the source line and check for an alternative rendering or an abbreviation.
The script looks for the Chinese term anywhere in the document and does not align sentences.
Report actionable findings with the filename, line, wording and suggested correction. Explain any context-dependent exceptions. A clean scan does not establish translation accuracy.

## Maintain the glossary

Only edit the main table when the task includes glossary maintenance. Check for an existing entry first. Add verified or user-selected terms with a source or a clear note about their status.

```bash
python3 scripts/glossary.py add "$english" "$chinese" "$notes"
python3 scripts/glossary.py lint
```

Keep the UTF-8 tab-separated columns `source`, `target` and `notes`. Use full-width Chinese parentheses in the first-mention form. Record discouraged translations as `NOT a/b` followed by a full-width semicolon if more notes follow. Edit existing rows in place and explain changes in the notes.

Exit codes are 0 for success, 1 for no lookup match or check/lint findings, and 2 for invalid arguments or rejected additions.
