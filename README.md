# Literature library

Drop papers into `Unsorted/` and run **`/litsort`** in Claude Code. Each paper is:

1. identified by its DOI, found in the PDF or by a title search on Crossref;
2. given a key `<firstauthor><year><journal>`, e.g. `prettyman2018epl`;
3. moved to `Raw/<Category>/<key>.pdf`;
4. converted to `Text/<key>.md` by [Marker](https://github.com/datalab-to/marker), with equations as LaTeX;
5. recorded in `library.bib` (BibTeX), `library.json` (DOI, metadata, plaintext abstract, keywords, tags and more) and `references.jsonl` (its reference list).

## Layout

| Path | Contents |
| --- | --- |
| `Unsorted/` | Drop zone |
| `Raw/Papers/`, `Raw/Books/`, `Raw/ConferenceAbstracts/` | Originals, renamed to their key |
| `Text/<key>.md` | Extracted text. The front matter records the DOI, the original file name and the extractor version. |
| `library.bib` | Master BibTeX file. Cite papers by key. Each entry has `doi` and `file` fields; abstracts are in `library.json`, not here. |
| `library.json` | One record per key: `doi`, `title`, `authors`, `year`, `journal`, `abstract` (plain text), `abstract_source` (`crossref`, `openalex` or `paper`), `keywords`, `author_keywords`, `topics`, `tags` (see below), `n_refs`, file paths, date added |
| `references.jsonl` | One line per reference of every paper: `citing`, `n`, `doi`, `title`, `authors` (first author), `year`, `journal`, `raw`, `in_library` (the key, if we have that paper) |
| `journals.json` | Journal name → abbreviation used in keys. It grows as new journals appear. |
| `tags.json` | Our tag vocabulary: about 80 tags in seven groups (EWS methods, other methods, remote sensing, peat science, disturbance and management, places, context). Edit it freely. |
| `.venv/` | Python 3.12 environment for Marker. The models (about 3 GB) are cached in `~/.cache/huggingface`. |

## Keywords, topics and tags

Each paper has four lists of subject terms:

- **`keywords`:** written by Claude after reading the whole paper: 15–40 specific terms such as methods, parameters, sensors, sites, events and species. Each one must be grounded in the text. `lit.py keywords` lists them all with their papers: this is the keyword index.
- **`author_keywords`:** the authors' own, from the paper's Keywords or Index Terms line (or PACS codes). Many papers have none.
- **`topics`:** OpenAlex's automatic topics and keywords. Every paper with a DOI gets them, but they are generic and sometimes wrong.
- **`tags`:** broad themes, chosen by Claude when filing, from `tags.json` only. They follow the proposal's structure: methods, data, peat processes, places, and the gaps in `notes/2026-12-04_project_start.md`.

Use keywords to find a specific thing ("which papers use SNAPHU?") and tags to find everything on a theme. `search` matches all four. To add a tag, put it in `tags.json` first; `lit.py` refuses tags that aren't there.

## Searching

From the project root:

```bash
L=Literature/.venv/bin/python; S=.claude/skills/litsort/lit.py
$L $S search critical slowing down          # papers (title, authors, abstract) and references
$L $S search Bradley InSAR --refs-only      # who cites what
$L $S search recovery --tag drought         # only papers tagged drought (and their references)
$L $S keywords                              # keyword index: every keyword with its papers
$L $S keywords coherence                    # keywords containing "coherence"
$L $S kw <key> --add "SNAPHU" --remove "..."
$L $S tags                                  # tag vocabulary with counts; untagged papers
$L $S tags insar fire                       # papers tagged both insar and fire
$L $S tag <key> --add restoration --remove fire
$L $S enrich                                # fill missing author keywords/topics for papers already filed
$L $S toprefs                               # works cited by 2+ library papers that we don't have yet
$L $S check                                 # consistency check
```

Or use `jq` and `grep` directly:

```bash
jq -r 'to_entries[] | "\(.key)\t\(.value.title)"' Literature/library.json
jq -c 'select(.doi == "10.1038/nature10723") | .citing' Literature/references.jsonl
jq -r 'to_entries[] | select(.value.tags | index("ews")) | .key' Literature/library.json
grep -il "potential analysis" Literature/Text/*.md
```

Or ask Claude, e.g. `/litsort search tipping peat`.

## Where the data come from

- **Metadata and BibTeX:** doi.org content negotiation and the Crossref API.
- **Topics:** OpenAlex.
- **Abstracts:** Crossref (publisher-deposited), otherwise OpenAlex, otherwise copied verbatim from the paper's text.
- **References:** Crossref (publisher-deposited), with titles filled in from OpenAlex. If neither has them, they're parsed from the paper's text.
- **Requests** send only DOIs and titles, with a generic user agent.
