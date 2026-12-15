# Literature library

Drop papers into `Unsorted/` and run **`/litsort`** in Claude Code. The procedure is in `.claude/skills/litsort/SKILL.md`; the code is `lit.py` next to it.

## What each paper becomes

Each paper gets a key `<firstauthor><year><journal>`, e.g. `prettyman2018epl`, and the parts below: the original in `Raw/`, everything derived from it in `Extracted/`.

| Part | Contents |
| --- | --- |
| `Raw/<Category>/<key>.<ext>` | The original, renamed. Category: `Papers`, `Books` or `ConferenceAbstracts`. |
| `Extracted/Text/<key>.md` | Its text, converted by [Marker](https://github.com/datalab-to/marker), with equations as LaTeX. The front matter gives the key, title, DOI, original file name and extractor. |
| `Extracted/library.json` | **The record**, one per key: `doi`, `title`, `authors`, `year`, `journal`, `type`, `url`, `abstract` (plain text) and `abstract_source` (`crossref`, `datacite`, `openalex`, `paper` or `summary`), `keywords`, `author_keywords`, `topics`, `tags`, `evidence`, `file_version`, `file`, `original_file`, `date_downloaded`, `added`, `n_refs`, `refs_source`, `openalex_id`. |
| `Extracted/library.bib` | Its BibTeX entry, with `doi` and `file` fields. Cite papers by key. |
| `Extracted/references.jsonl` | One line per reference it cites: `citing`, `n`, `doi`, `title`, `authors` (first author), `year`, `journal`, `raw`, `in_library` (the key, if we have that paper). |

`library.json` is the source of truth; `lit.py check` verifies that the `.bib` entries and the Text front matter agree with it.

Other files: `Extracted/journals.json` (journal → abbreviation used in keys), `Extracted/tags.json` (our tag vocabulary; edit freely), `Notes/` (theme-level literature notes: regime shifts on peat moorland, gaps and research directions; start at its `README.md`; per-paper findings stay in each record's `evidence`), `.staging/` (papers being filed), `.venv/` (Python environment for Marker; its models, about 3 GB, are cached in `~/.cache/huggingface`).

## What's in a record

- **`keywords`:** written by Claude after reading the whole paper: 15–40 specific terms (methods, parameters, sensors, sites, events, species), each grounded in the text. `lit.py keywords` is the keyword index.
- **`author_keywords`:** the authors' own, from the paper's Keywords / Index Terms line or PACS codes. Many papers have none.
- **`topics`:** OpenAlex's automatic topics and keywords: generic, sometimes wrong.
- **`tags`:** broad themes from `tags.json` only, following the proposal's structure. `lit.py` refuses tags that aren't there.
- **`evidence`:** what the paper says that matters for the proposal: `finding` items (verbatim quotes with printed page numbers) and `reading` items (our interpretation), kept apart.
- **`file_version`:** set when the file isn't simply the version of record (accepted manuscript, preprint, saved web page, abstract only…), with how to cite its pages.

Use keywords to find a specific thing ("which papers use SNAPHU?") and tags to find everything on a theme. `search` matches all of them, plus the abstract and evidence.

## Searching

From the project root:

```bash
L=Literature/.venv/bin/python; S=.claude/skills/litsort/lit.py
$L $S search critical slowing down          # papers and references (all terms must match)
$L $S search Bradley InSAR --refs-only      # who cites what
$L $S search recovery --tag drought         # only papers tagged drought
$L $S ev bradley2022esurf                   # a paper's evidence and file version
$L $S keywords coherence                    # keywords containing "coherence", with their papers
$L $S tags insar fire                       # papers tagged both insar and fire
$L $S toprefs                               # works cited by 2+ library papers that we don't have
$L $S check                                 # consistency check
```

Or with `jq` and `grep`:

```bash
jq -r 'to_entries[] | "\(.key)\t\(.value.title)"' Literature/Extracted/library.json
jq -r 'to_entries[] | select(.value.file_version) | "\(.key)\t\(.value.file_version)"' Literature/Extracted/library.json
jq -c 'select(.doi == "10.1038/nature10723") | .citing' Literature/Extracted/references.jsonl
grep -il "potential analysis" Literature/Extracted/Text/*.md
```

Or ask Claude, e.g. `/litsort search tipping peat`.

## Where the data come from

- **Metadata and BibTeX:** doi.org content negotiation and the Crossref API.
- **Topics:** OpenAlex.
- **Abstracts:** Crossref (publisher-deposited), otherwise DataCite or OpenAlex, otherwise copied verbatim from the paper.
- **References:** Crossref, with titles filled in from OpenAlex; otherwise OpenAlex; otherwise parsed from the paper's text.
- **Requests** send only DOIs and titles, with a generic user agent.
