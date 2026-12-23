# Build a DOI index from Nature bibliographic records

<!-- adc-guide-date=2026-12-23 -->

Use a DOI index to merge bibliographic exports without losing source links or silently treating corrections and retractions as ordinary articles. This walkthrough adapts the [Ace Data Cloud guide to the Nature Journal Papers Dataset](https://platform.acedata.cloud/blog/nature-papers-dataset-research-knowledge-base?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=nature_doi_index_readme_source_blog). It indexes **metadata**, not article text.

## What you need

- Python 3.9 or later; no packages, API key, or network access for the demo.
- To use real records, download the [public reference kit (ZIP)](https://cdn.acedata.cloud/previews/datasets/contact-catalog-20261001/nature-papers-public-reference-kit-v6.zip) and locate its JSONL file and field dictionary. The kit described by Ace Data Cloud contains five traceable records from the main journal *Nature*, not the whole Nature Portfolio. It shows the schema, not the coverage or quality of a delivery batch.

The preview fields are `doi`, `title`, `journal`, `published_date`, `document_type`, `source_url`, and `reference_origin`. The demo keeps the whole input record in each group so a reviewer can trace conflicting metadata back to its source.

## 1. Make a tiny fixture

Save the following three lines as `sample.jsonl`. The titles and identifiers are synthetic; their links are not meant to resolve.

```jsonl
{"doi":"10.0000/demo.1","title":"A catalog example","journal":"Example Journal","published_date":"2025-01-10","document_type":"article","source_url":"https://doi.org/10.0000/demo.1","reference_origin":"export-a"}
{"doi":"https://doi.org/10.0000/DEMO.1","title":"A Catalog Example","journal":"Example Journal","published_date":"2025-01-10","document_type":"article","source_url":"https://doi.org/10.0000/demo.1","reference_origin":"export-b"}
{"doi":"10.0000/demo.2","title":"Correction to a catalog example","journal":"Example Journal","published_date":"2025-02-01","document_type":"correction","source_url":"https://doi.org/10.0000/demo.2","reference_origin":"export-a"}
```

## 2. Group by DOI without choosing a winner

Save this as `index_dois.py`. The normalizer accepts bare DOIs and DOI resolver URLs and applies a basic shape check. It does not resolve DOIs or assert that an identifier exists. A record without a usable DOI goes into a separate review file, never into a shared blank-DOI group.

```python
import json
import re
import sys
from pathlib import Path
from urllib.parse import unquote, urlsplit

FIELDS = ('title', 'journal', 'published_date', 'document_type')


def normalize_doi(value):
    if not isinstance(value, str):
        return None
    value = value.strip()
    if value.lower().startswith(('http://', 'https://')):
        parsed = urlsplit(value)
        if parsed.hostname not in {'doi.org', 'dx.doi.org'}:
            return None
        value = unquote(parsed.path.removeprefix('/'))
    return value.lower() if re.fullmatch(r'10\.\d{4,9}/\S+', value) else None


inp, index_path, review_path = map(Path, sys.argv[1:])
if len({p.resolve() for p in (inp, index_path, review_path)}) != 3:
    raise SystemExit('Use three distinct paths.')
groups, review = {}, []
with inp.open(encoding='utf-8-sig') as file:
    for number, line in enumerate(file, 1):
        if not line.strip():
            continue
        try:
            row = json.loads(line)
            if not isinstance(row, dict):
                raise ValueError('expected an object')
            doi = normalize_doi(row.get('doi'))
        except ValueError:
            review.append({'line': number, 'reason': 'invalid record', 'raw': line.rstrip('\n')})
            continue
        if doi is None:
            review.append({'line': number, 'reason': 'missing or malformed DOI', 'record': row})
            continue
        groups.setdefault(doi, []).append(row)

with index_path.open('w', encoding='utf-8') as out:
    for doi, rows in sorted(groups.items()):
        conflicts = [field for field in FIELDS
                     if len({json.dumps(row.get(field), sort_keys=True) for row in rows}) > 1]
        print(json.dumps({'doi': doi, 'conflicts': conflicts, 'records': rows}, ensure_ascii=False), file=out)
with review_path.open('w', encoding='utf-8') as out:
    for item in review:
        print(json.dumps(item, ensure_ascii=False), file=out)
duplicates = sum(len(rows) - 1 for rows in groups.values())
print(f'dois={len(groups)} duplicate_rows={duplicates} review_rows={len(review)}')
```

Run against the fixture, using disposable output paths (the script replaces both output files):

```sh
python3 index_dois.py sample.jsonl index.jsonl review.jsonl
```

Expected: `dois=2 duplicate_rows=1 review_rows=0`. The `10.0000/demo.1` group retains both origins and flags a title conflict; `10.0000/demo.2` remains a separate correction. Open `index.jsonl` to inspect both entries. Switch `sample.jsonl` to the actual JSONL path from the kit to inspect real records; counts will differ.

## 3. Decide what downstream search can show

- Filter on the delivered `document_type` vocabulary, not a title substring. Keep notices searchable; do not infer which article a correction or retraction applies to unless you have an explicit relationship or have verified it separately.
- Treat a missing DOI or a disagreement on type or publication date as a review item. Do not silently drop it or merge records on title alone.
- Before accepting a delivery, agree on target journals and years, required fields, DOI validation, duplicate and missing-field thresholds, how notices are represented, and permitted uses. This in-memory demo is for small inputs; use a staging table keyed by normalized DOI for larger deliveries.

## Common failures

| Symptom | Check |
| --- | --- |
| Every row goes into review | Use the JSONL records, not the CSV or the field dictionary. Each nonblank line should contain one JSON object. |
| A DOI passes locally but will not resolve | The check is syntactic only. Keep resolution checks separate; do not treat the synthetic fixture as live data. |
| The same paper appears twice with different DOIs | This demo does not perform fuzzy identity matching. Verify the records and their relationship before merging. |
| No abstracts or PDFs appear | The public kit contains bibliographic facts only. Confirm rights for full-text processing, training, commercial use, or redistribution before adding other content. |

## Sources

- [Ace Data Cloud: Nature Journal Papers Dataset and research knowledge bases](https://platform.acedata.cloud/blog/nature-papers-dataset-research-knowledge-base?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=nature_doi_index_readme_source_blog) — preview schema, scope, licensing boundaries, and delivery checklist.
- [Nature Journal Papers Dataset product page](https://platform.acedata.cloud/services/nature-papers?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=nature_doi_index_readme_product) — catalog and delivery inquiry.
