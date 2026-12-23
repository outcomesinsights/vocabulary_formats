# vocabulary_formats

PCRE that verify the correctness of codes used in various medical terminologies

## Why?

In dealing with various medical terminologies, there are occasions when we need to ensure we are using valid codes from sources such as claims data, vocabulary files, or user-entered data. It is not always feasible to compare these codes to a database of known valid codes. The database may not be up-to-date. There might be codes that are unknown to the database. Access to the database might be difficult to set up.

Sometimes it's easier to see if a code "looks" like a valid code, hence these regexps. The goal is to provide a set of regexps that verify if a code from a given terminology "looks" like the kind of code we expect.

## The published interface — what you may fetch, and what you may rely on

**Six files are the interface. Everything else in this repository is internal.**

| Published artifact                                             | Answers                                                                                  |
| -------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `vocabulary_formats.tsv`, `vocabulary_formats.parquet`         | *does this string look like a code of vocabulary X?* — 38 rows                           |
| `vocabulary_labels.tsv`, `vocabulary_labels.parquet`           | *a document called its vocabulary X — which `vocabulary_id` is that?* — 79 rows          |
| `vocabulary_composition.tsv`, `vocabulary_composition.parquet` | *X is a hybrid we materialize — which published vocabularies is it built from?* — 2 rows |

They sit at the repository root and keep those names. Each `.parquet` is generated from its `.tsv`
by `make all` and carries the same rows and the same columns, so take whichever your consumer reads
more cheaply; `just lint` fails if the two ever drift.

**`checks/` is INTERNAL** — the lint gate, the false-negative harness, the prose report, and
`checks/validation_targets.json` — and so are the `justfile` and the `Makefile`. Read them freely
(the JSON is the evidence behind every guarantee below, declared as data), but do not build against
them: they are the machinery that keeps the tables honest, not part of what ships. No consumer
imports them, which is exactly what lets the tables stay polyglot, and their shape may change
without notice.

### Fetching it

The repository is public, so a consumer can read a file straight from GitHub:

```
https://raw.githubusercontent.com/outcomesinsights/vocabulary_formats/<ref>/vocabulary_formats.tsv
```

`<ref>` is a branch or a commit SHA, and that choice is the whole story:

- **`main` is the tip, and it moves.** Rows get added and regexps get narrowed — ten of them on
  2026-08-13 alone. A narrowing never costs a real code (see below), but it does change what
  *else* the pattern admits, and nothing tells you it happened.
- **A commit SHA is immutable**, and it is the only reproducible pin available here: this repo has
  no tags and no releases. Pin a SHA and re-point it deliberately.

Vendoring a copy is a legitimate third option — all three tables are small and the licence is MIT. Pin
a SHA or vendor; either way the version you are on is explicit. Fetching `main` is the one choice
that hands you drift you cannot see.

### What you may rely on

- **The six names and paths.** When an artifact is retired it is recorded under *Retired
  artifacts* below, with the commit and the date, instead of simply vanishing.
- **`regexp` carries no anchors and no top-level alternation**, so `\A(?:pattern)\z` — or your
  language's equivalent, in the table two sections down — is always safe to build. `just lint`
  enforces both.
- **`regexp` is CASE-EXACT** unless the row declares case-insensitivity with the scoped flag
  `(?i:...)`. No row declares it today. Do not add your own ignore-case flag: it overrides what
  the row says. `just lint` refuses any other inline flag. See *The patterns are case-exact*
  below.
- **No false negative inside a row's declared target.** Every row is scored against the real
  `concept_code` values it claims to cover, and every deliberate exclusion is named with its
  evidence in `checks/validation_targets.json`. `just test` enforces it.
- **Unique keys**: `vocabulary_id` in `vocabulary_formats`; `label` in `vocabulary_labels`, and
  unique **after the label fold**, not merely byte for byte — so a lookup that applies the fold
  can never find two rows; the pair (`vocabulary_id`, `source_vocabulary_id`) in
  `vocabulary_composition`, so a fan-out reaches each source once. `just lint` enforces it.
- **Every id `vocabulary_composition` names exists in our substrate** — the hybrid and each of its
  sources. `just test` enforces it, against the OI build, the only substrate that holds the hybrids.
- **`status` in `vocabulary_labels` is a CLOSED set of four values, and it is what you branch
  on.** A blank `vocabulary_id` is load-bearing, not missing data — but three statuses leave it
  blank for three different reasons, so never gate on the blank alone. `vocabulary_id` is filled
  exactly when `status` is `mapped`, `candidates` exactly when it is `needs_context`; `just lint`
  enforces both. Every id either column names exists in our substrate; `just test` enforces that.
  A label with **no row** is not a fifth status: it is *unadjudicated*, and you must surface it,
  never drop it — see *Looking a label up* below.

### What changes under you

- **Rows are added** to all three tables, and a `regexp` may be **narrowed**: still complete for its
  declared target, but admitting fewer non-codes than the version you last read.
- **Columns may be added.** Read columns by NAME, never by position.
- **`notes`, and `source` in `vocabulary_formats`, are prose for humans.** They carry per-row
  measurements and reasons; do not parse them. The exception is `source` in `vocabulary_labels`,
  which has a pinned grammar that `just lint` parses (see that table's columns below); a row
  seen again gains an entry there, so expect it to grow.

### Retired artifacts

- **`vocabulary_formats.csv` — retired 2024-06-21**, commit `446f5cb`, replaced by
  `vocabulary_formats.tsv` (tabs, so a regexp containing a comma needs no quoting). There is no
  redirect, the raw URL 404s, and it is not coming back — ruled 2026-08-13.
  **Switching a consumer off that URL is not a one-line change:** the CSV's patterns were anchored
  with `^…$` and today's patterns are bare, so swap the URL *and* bind the boundary in the same
  change, or the matching silently widens.

## What the Default Row Targets: Claims-Observable Codes

**The primary goal is to recognise codes we would expect to see in claims data — mostly billable.** For each vocabulary, the DEFAULT row targets that. Anything broader — the full vocabulary, retired concepts, alternate encodings — belongs in a **named variant**, never in the default.

This has always been the intent; it simply was not written down. The `.DOTLESS` variants exist because Medicare claims data often reports those codes without the dot, which is a claims-shaped concern from the repo's first commit.

Two consumers pull in opposite directions here, which is why the split matters:

1. **Claims canonicalization** — billable, claims-observable codes, canonicalized before an exact join against a concept table.
2. **Literature validation** — any real code a paper printed, including vocabularies that never appear on a US claim. SNOMED is in this repo for this reason, not because it shows up in claims.

Variants serve both without either winning. The failure mode to guard against is the **default quietly widening to mean "everything real"**: that is how the `NDC` row came to reject 26% of its own vocabulary while nobody noticed the purpose had blurred.

Corollary for the two tables: `vocabulary_formats.tsv` answers *"does this look like a code of vocabulary X?"*, and `vocabulary_labels.tsv` answers *"what vocabulary is this label naming?"*. Neither answers *"is this a real code?"* — that is a lookup against the concept table, and it belongs to the caller.

## The patterns carry NO anchors — the caller supplies the boundary

**Every `regexp` value matches a complete code and nothing more, but it is stored without `^`, `$`, `\A`, `\z` or `\b`. Binding it to a boundary is the caller's job, and the caller must do it.**

Do not treat this as a small ergonomic detail. Used bare, a pattern matches a code *inside* a longer string, so `I10 and some trailing prose` passes the `ICD10CM` row. And for the short rows it is far worse than that: `HCPCS_MODIFIER`, `CPT4_MODIFIER` and `CPT4_HCPCS_MODIFIER` are all `[0-9A-Z]{2}`, and `DRG` is `\d{3}`. Unanchored, `[0-9A-Z]{2}` is true for **any** value containing two consecutive capital letters or digits — the check does not weaken, it stops existing.

This is deliberate, because the correct anchor differs by language and by job:

| Language     | Whole-string validation                                                                                                                             |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Ruby         | `/\A(?:#{pattern})\z/` — **not** `^…$`, which are LINE anchors in Ruby, so `"A00\nDROP TABLE codes"` would pass                                     |
| Python       | `re.fullmatch(pattern, s)`, or `re.compile(rf"\A(?:{pattern})\Z")`                                                                                  |
| R, base      | `grepl(paste0("^(", pattern, ")$"), x, perl = TRUE)`                                                                                                |
| R, stringr   | `str_detect(x, paste0("^(", pattern, ")$"))` — `str_detect` alone is an unanchored search. stringr is ICU, not PCRE, and takes no `perl =` argument |
| SQL / DuckDB | `regexp_full_match(code, pattern)`                                                                                                                  |

To *find* codes inside free text rather than validate a known string, anchor on code boundaries instead of string ends — `(?<![0-9A-Za-z])(?:PATTERN)(?![0-9A-Za-z])`. Shape alone is rarely enough for prose: a scanner usually also needs context (a parenthetical, or a lead-in such as "codes" or "classifiable to"). See the Principles in `CLAUDE.md`.

**Wrap the pattern in a non-capturing group when you anchor it.** Several rows are alternations, and `\A` + `a|b` + `\z` binds the anchors to the first branch only. Every row is a single self-contained expression so that `(?:…)` always works — keep it that way when adding rows.

## The patterns are case-exact — a row declares case-insensitivity with `(?i:...)`

**A `regexp` matches the case it is written in.** `i16.5` does not look like an ICD-10-CM code, and
the `ICD10CM` row rejects it (Ryan, 2026-10-31, seed `vfm-8k1`). A row that is case-insensitive
says so with the scoped flag `(?i:...)` around the part that ignores case. Python, Ruby, PCRE and
RE2 (DuckDB) all accept that form. No row declares it today: a census of the full Athena concept
table found no lower-case code in any vocabulary with a row, except the SNOMED UUIDs.

Case-exact does not always mean upper case. `SNOMED.WITHRETIRED` admits UUIDs in lower-case hex
only, because that is how all 464,018 of them are published.

What this means for a consumer:

- **Do not compile a row with an ignore-case flag** (`re.IGNORECASE`, Ruby `/i`, `(?i)`). The flag
  overrides the row's own declaration, so `i16.5` would pass again.
- **If your source writes codes in lower case, change the case yourself**, in a named and recorded
  step before validation. That is a decision about your source, not about the vocabulary.
- **A detector that scans prose** may ignore case on purpose. That is a caller decision too.
- `just lint` refuses a global flag such as `(?i)`. Every caller wraps a row in a group, and
  Python 3.11 refuses to compile a global flag there, while Ruby applies it to the rest of the
  group. It refuses every other inline flag as well, because the letters differ by dialect.

Changed 2026-10-31 (`vocabulary_formats-7a1`): before that date, many rows admitted lower case
through `[A-Za-z]` or `\w`. See `CHANGELOG.md`.

## Skewed Towards Valid — permissive is the FLOOR, not the goal

The point of these regexps is to see if a code _could_ be possibly valid. If the goal is to ensure
that only known, valid codes are permitted, these are not the regular expressions to use.

**The tie-break is an ORDERING, applied in this order:**

1. **COMPLETENESS — never a false negative within the row's declared target.** Absolute. A regexp
   that rejects a code its row is meant to cover is wrong, and nothing about it redeems that.
2. **NARROWNESS — between two regexps that are both complete, prefer the narrower one.** Tolerate a
   false positive only as far as staying complete requires: if a plain regexp excludes it for free,
   exclude it. Judge those false positives against ordinary *prose*, not only against sibling
   vocabularies; these patterns are used to find codes in text.
3. **PERMISSIVENESS BREAKS TIES.** When narrowing would put a real code at risk — one published now,
   or one plausibly published next year — stay wide.

Completeness and the tie-break are what "we'll favor the more permissive" used to say here on its
own. Narrowness is what that summary left out, and widening a row that was already complete buys
nothing.

**False negatives are judged against the row's declared target, not against the whole vocabulary.**
A 9-digit NDC failing the claims-default `NDC` row is correct; the same code failing `NDC.COMPLETE`
is a bug. Within a row's stated target, a false negative is never acceptable.

### The worked example: `ICD10CM` cuts both ways

**For permissiveness — too restrictive disqualifies codes that do not exist yet.** ICD-10-CM
introduced codes starting with `U`, particularly for COVID-related diagnoses, and regexps exist
that mark those as invalid; that kind of regexp is overly restrictive for our purposes. Positions
2-3 of the row are deliberately still `\w` for the same reason: FY2026 introduced `QA0`, the first
ICD-10-CM category ever to carry a letter in position 2, and the permissive tail is why this row
needed no edit at all — while a consumer that had respelled the shape more strictly
(`[A-Z][0-9][0-9A-Z]`) silently stopped seeing an entire chapter.

**For narrowness — and yet that same row was narrowed twice on 2026-08-12, both times for free.**
Position 1 must be a letter: the old `\w{3}(\.\w{1,4})?` accepted 16,100 of 17,564 `ICD9CM` codes as
valid ICD-10-CM, and the `.DOTLESS` variant's `\w{3,7}` accepted 17,562 of them — nearly the whole
ICD-9 vocabulary. Position 2 is a digit or the literal `QA`: `\w` there also matched 426 ordinary
word-tokens (`ABC`, `ALL`, `ARE`, `Age`, `Air`). Both narrowings cost **zero in-target false
negatives** across all 100,035 published ICD-10-CM codes; the single code either one costs, `NOD.X`,
was retired in 2009 and is excluded in the open, with its evidence, in
`checks/validation_targets.json`.

"Favor the more permissive" would have argued against two changes that cost nothing and fixed a lot.
That is the case for the ordering: completeness is absolute, narrowness is a duty, and permissiveness
only breaks ties.

Basically, if the regexp yields a false negative, it's not an acceptable regexp. If it yields a
small number of false positives, we'll allow the ones a plain regexp cannot remove without
endangering rule 1.

## Tab Seperated Values (TSV) Format

This repository contains a TSV file of regexps that have been gathered from various sources. Tabs were chosen over commas to avoid needing to quote regexps that contain commas. This file is intended to be modified.

### Parquet Format

We needed a Parquet file for one of our projects, so we created it and decided to share it.

Run `make all` to generate the Parquet file.

Here are the columns:

- vocabulary_id
  - Preferably the OMOP-related vocabulary_id associated with the terminology
  - e.g. ICD9CM, NDC, CPT4
  - variants
    - If the regexp is meant to apply to a specific variation of the expected code format, add a suffix to the vocabulary_id
    - e.g. ICD9CM and ICD10CM codes are often reported in Medicare claims data without the "." (dot) in the code so we'd name them ICD9CM.DOTLESS and ICD10CM.DOTLESS
- regexp
  - The PCRE that matches the codes in the terminologies.
- source
  - URL to where regexp was found, if applicable
- notes
  - Information relevant to the regexp, such as limitations, reason for the variant, etc

## `vocabulary_labels.tsv` — the id-normalization registry

A second table, in the same TSV + Parquet shape, answering a different question: **"a document called
its vocabulary _X_ — which `vocabulary_id` is that?"** The format regexps say what a code should look
like; this says which vocabulary a label refers to. The two join on `vocabulary_id`.

It is a **registry, not just a mapping**. Every label encountered in the wild is recorded *verbatim* —
the verbatim string is the row key, so provenance is never lost — and each row records one
adjudicated decision in `status`: a `vocabulary_id` in our substrate, or a **blank** with the reason
for it. A blank is load-bearing: it makes an unsupported vocabulary *visible* instead of letting a
code set silently vanish. But a blank is not one answer — read `status` to learn which.

Columns:

- `label` — the vocabulary name as it appeared in the source, one row per spelling the label fold
  (below) keeps distinct. Never normalized in the file; a lookup applies **the label fold** to both
  sides and compares the results.

- `vocabulary_id` — the target in our substrate, which **includes OI supplemental vocabularies**
  (e.g. `CPT4_HCPCS`), not just stock OHDSI ids. Filled if and only if `status` is `mapped`. Blank
  in the TSV reads back as NULL from the Parquet; both mean the same thing.

- `candidates` — for a `needs_context` row only, the vocabularies the label could mean, as
  `|`-separated `vocabulary_id`s (e.g. `ICD10CM|ICD10|ICD10PCS|ICD10GM|ICD10CN`): at least two,
  none repeated, each one present in our substrate. Blank on every other row. Machine-readable, so
  split it on `|`; do not parse `notes` for it. (Whether `multi_vocabulary` rows will also list
  their components here is deliberately undecided — seed `vfm-bmg`. Today they are blank.)

- `status` — why the row is where it is. A CLOSED set of four values; a value outside it is a bug,
  and `just lint` fails on one. The distinction matters because three of them share a blank
  `vocabulary_id` for entirely different reasons:

  - `mapped` — resolves to a `vocabulary_id`.
  - `unsupported` — not in OHDSI or our supplementals *as of now*. Revisit when a release adds it.
  - `multi_vocabulary` — the label names SEVERAL vocabularies at once. The remedy is a
    producer-side **split** into per-vocabulary code sets, not a single mapping and not waiting on
    OHDSI.
  - `needs_context` — the label names a family; which vocabulary it means is decided per paper from
    `candidates`. The remedy is a per-paper resolver that **picks** one of them — not a split, and
    not a default. A bare `ICD-10` is the example: WHO `ICD10` and US `ICD10CM` have disjoint
    concept_ids, papers print either under that label, and so no single mapping is right for every
    paper (ruled 2026-09-30). Conflating this with `multi_vocabulary` would send a set that needs a
    pick to a splitter.

- `source` — where the label was observed, as provenance a machine can read (ruled 2026-09-30).
  The value is one or more **entries** separated by `|` — the same list delimiter as `candidates`,
  so `|` means *list* everywhere in this table. Each entry is:

  ```
  <producer>:<run>[;<key>=<count>]...
  ```

  - `<producer>` — the tool that saw the label: letters, digits, `_`, `.`, `-` (`litmine`,
    `code_collector`).
  - `<run>` — which run of it: anything without `;`, `|` or whitespace (`pilot-2026-07`,
    `harvest-2026-09-10`, `vocabulary_labels.py@<sha>` for a row moved from a producer's code).
  - `;<key>=<count>` — optional, repeatable, keys unique within the entry, counts non-negative
    integers **for that run alone** (`sets=117;papers=10`).

  e.g. `litmine:pilot-2026-07;sets=117;papers=10|code_collector:harvest-2026-09-10;sets=267;papers=84`.
  **A later run APPENDS an entry and never overwrites one**, and no run appears twice on a row —
  counts are per run, so a repeated run would double-count it. `just lint` parses every entry of
  every row and fails on one that does not fit.

- `notes` — anything a future reader needs so they don't "fix" a deliberate decision, and **the
  evidence for the row** — how its target was checked, not just what the target is (see the intake
  loop below).

Note that a mapping may deliberately **widen**: `CPT` maps to `CPT4_HCPCS`, which covers CPT *and*
HCPCS. That is correct for binding — a CPT code resolves in the hybrid — and costs nothing, because
the verbatim label stays the row key. What a widened target is *made of* is not this table's
business: `vocabulary_composition.tsv` (below) says `CPT4_HCPCS` draws on `CPT4` and `HCPCS`, which is
what a lookup keyed on published vocabularies, such as editions, must fan out through.

### The label fold: how a lookup compares labels

A lookup does not compare labels byte for byte. It **folds** the label it was handed and every row's
`label`, then compares the folded strings. The fold is part of the contract (ruled 2026-09-30):
implement exactly these three steps, in this order, and nothing else.

1. **Dashes are made uniform, never removed.** Every character in Unicode general category `Pd`
   (dash punctuation: `-`, U+2010 hyphen, U+2011 non-breaking hyphen, en and em dashes, …), plus
   U+2212 MINUS SIGN, becomes an ASCII `-`. **U+00AD SOFT HYPHEN is deliberately not a dash**: it is
   an invisible line-break hint, and turning it into `-` would invent a dash the author never
   printed. It is left as it is.
2. **Whitespace is collapsed.** Whitespace means exactly the Unicode `White_Space` property, these
   25 code points: U+0009–U+000D (tab, line feed, vertical tab, form feed, carriage return),
   U+0020 SPACE, U+0085 NEXT LINE, U+00A0 NO-BREAK SPACE, U+1680, U+2000–U+200A, U+2028, U+2029,
   U+202F, U+205F and U+3000 IDEOGRAPHIC SPACE. Each run becomes one space, the ends are trimmed,
   and whitespace **adjacent to a dash** is dropped, so `ICD - 10` folds to `icd-10`. Spaces
   anywhere else stay: `ICD 10 CM`, `ICD-10-CM` and `ICD10CM` are three different labels, and
   each has its own row. Name the set, do not reach for a language's whitespace predicate: Python's
   `str.isspace()` and regex `\s` (and a bare `str.strip()`) also treat U+001C–U+001F, the ASCII
   file, group, record and unit separators, as whitespace, and the fold does not. Ruby's
   `/\p{White_Space}/` is this set exactly; Python's `re` has no `\p{…}`, so write the set out.
3. **Case is ignored**, by Unicode case folding (Python `str.casefold()`, Ruby
   `String#downcase(:fold)`).

Stripping dashes and spaces altogether was considered and **rejected**: it would merge spellings
that are different labels. `checks/lint.py` holds the reference implementation (`fold_label`,
self-tested on hand-built labels every run), and `just lint` fails if two rows fold to the same
string, because that would be one lookup key with two answers. So a new spelling the fold already
covers gets no row of its own. Append a `source` entry to the row it folds onto.

### Looking a label up: five outcomes, and a missing row is not a decision

Producers extract the vocabulary label **verbatim**, with no enum at extraction time, and this
registry is the only place a label is normalized (ruled 2026-08-04). So a lookup has **five**
outcomes, not four — the four statuses, plus the label having no row at all:

| Lookup result           | What it is                                                              | What the consumer does                                                                                                                                              |
| ----------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| row, `mapped`           | **ADJUDICATED.** Resolves to one vocabulary.                            | Bind the code set to `vocabulary_id`.                                                                                                                               |
| row, `unsupported`      | **ADJUDICATED.** We looked; it has no OHDSI home as of now.             | Drop the set — an expected, counted drop.                                                                                                                           |
| row, `multi_vocabulary` | **ADJUDICATED.** The label names several vocabularies at once.          | Split the set into per-vocabulary sets (habitat rule 4).                                                                                                            |
| row, `needs_context`    | **ADJUDICATED.** The label names a family; the paper decides which one. | Pick one of `candidates` using the paper's own context. A lookup that cannot pick must **surface** the set as undecided — never default to a candidate, never drop. |
| **no row**              | **UNADJUDICATED.** Nobody has ever looked at this label.                | **Surface and count it.** It is an error condition that needs a human, never a quiet drop.                                                                          |

The first four are decisions. The fifth is the *absence* of one, and it must never be treated like
a blank `vocabulary_id`: a consumer that drops "not found" the way it drops `unsupported` silently
loses a code set that may be perfectly mappable, and reports it identically to one we deliberately
declined. That is the omission failure habitat rule 7 names as the primary risk — and with verbatim
extraction across thousands of papers, the unseen label is the **common** case, not the edge.

**The consumer contract, plainly:** a label lookup returns either *found + decision* or *unseen*.
*Unseen* is an error condition requiring a human. The remedy is a new row here, never a
consumer-side guess.

There is deliberately **no `unseen` status**, and there never will be: a row means someone looked.
`just lint` rejects any status outside the four. Emitting the report of unseen labels is the
**producer's** job; this repository holds data, not that mechanism.

### The intake loop: how an unseen label becomes a row

Since the 2026-08-04 ruling — *"extract vocabulary as it is written in the paper and we will use
that information to form a comprehensive mapping in vocabulary_formats"* — this table is a
**product the harvest keeps feeding**, not a list written once. A label travels:

1. **The producer emits the unseen labels, with counts.** A harvest (litmine, code_collector)
   reports every label its lookup returned *no row* for, with how many code sets and papers carried
   it in that run. This is the producer's code, never this repository's.
2. **A domain agent adjudicates it.** Per habitat routing, the OHDSI-vocabulary specialist (Odie)
   or the vocabulary-pipeline specialist (Vincent) decides the status and authors the target —
   `vocabulary_id`, `candidates`, or a blank with its reason — and **validates it against the real
   concept table**.
3. **The row lands here, with provenance and evidence.** `label` verbatim; `source` gets an entry
   for the run that surfaced it (or, for a label already on a row, an entry is **appended** to that
   row's `source`); `notes` records the evidence.
4. **`make all` regenerates the parquet**, and `just lint` and `just test` must pass: lint checks the
   row's shape and its `source` grammar; test checks that every id it names exists in the substrate.

**`notes` must carry EVIDENCE, not an assertion.** A target stated without being checked against
real `concept_code`s is a guess. The existing rows set the bar:

- `NHIS (Korean National Health Insurance Service) procedure code` → `EDI`: *"52 of the 99 distinct
  pilot codes (HA401, HA402, ...) exact-match EDI concept_codes and the rest share its format."*
- `DRG` → `DRG`: *"all 26 distinct pilot codes exact-match DRG concept_codes."*
- An `unsupported` row names what was checked and came up empty: *"Checked against EDI, KCD7, KDC,
  KNHIS and Korean Revenue Code - no match."*

Exact-matching code strings is evidence, not proof — the Japanese extent-of-disease row records
that its codes collide 4/4 with NAACCR and DRG by accident. Resolve a label by what it *means*, and
use the concept table to confirm it. For a row moved here from a producer's own code (for example
code_collector's label tables), the ruling that decided it counts as the evidence: cite it, with its
date.

## `vocabulary_composition.tsv` — what a hybrid vocabulary is built from

A third table, same TSV + Parquet shape, answering: **"`X` is a vocabulary we materialize by
merging others — which published vocabularies is it built from?"** One row per (hybrid, source)
pair. Today it holds one hybrid, `CPT4_HCPCS`, and its two sources.

Columns:

- `vocabulary_id` — the hybrid, as it appears in our substrate (e.g. `CPT4_HCPCS`). Repeats once
  per source.
- `source_vocabulary_id` — one published vocabulary the hybrid draws its codes from (`CPT4`,
  `HCPCS`). The pair (`vocabulary_id`, `source_vocabulary_id`) is unique, and both ids exist in our
  substrate.
- `notes` — the **evidence** for the row: how the hybrid was measured to decompose, not an
  assertion that it does.

**Why it exists (ruled 2026-09-30, `vocabulary_formats-909`).** The label registry deliberately
widens `CPT`, `CPT-4` and `HCPCS` to `CPT4_HCPCS`, and that is right for binding. But anything
keyed on the *published* vocabulary — which edition was in force, the table a producer keeps as
`vocabulary_edition` — has rows for `HCPCS`, never for `CPT4_HCPCS`. Resolve a label, then ask for
its editions, and the natural join finds **nothing**; it fails as missing data, not as a mismatch.

**The consumer contract: to look up editions (or anything else keyed on a published vocabulary)
for a hybrid, fan out through this table.** `CPT4_HCPCS` → {`CPT4`, `HCPCS`}; look each source
up; the union is the answer. For `CPT4_HCPCS` that means `HCPCS` finds its own editions (CMS,
quarterly), and `CPT4` honestly finds **none**: Athena builds CPT4 entirely from UMLS, we hold no
UMLS licence, and so CPT4 has no edition rows and cannot gain any. An empty result for a source is
a true answer, not a gap to fill.

**Never emit edition rows for a hybrid.** `CPT4_HCPCS` has no publisher, no release and no cadence
of its own; an edition row for it would be invented, not derived. A vocabulary with no row here as
`vocabulary_id` is not a hybrid — look it up directly.

The composition is stated **once, as data**, so the Ruby catalog and the Python producers read it
instead of each re-deriving it. Rejected: binding editions through the source vocabulary in every
consumer (it pushes the knowledge into each of them), and a column on `vocabulary_formats.tsv`
(that table is keyed on regexp rows, so it would repeat the fact across every `CPT4_HCPCS`
variant).

## What "never reject a real code" is measured against

Every regexp here is validated against the real `concept_code` values in an OHDSI build before it
ships. A handful of vocabularies also contain rows that are *not codes*: UMLS source markers
(`V-CPT`, `V-SRC`), OMOP metadata (`Global period 90 days`), placeholder rows whose `concept_code` is
just the `concept_id` (`45532996`, named "Invalid ICD10 Concept, do not use"), and upstream defects.
Those are deliberately **not** matched — an exclusion is always a documented decision, never a silent
miss.

Classification tiers are excluded the same way and for the same reason: `CPT4 Hierarchy` groupers and
`HCPCS Class` (BETOS) categories are not billable codes.

**That validation re-runs — it is not a claim in the `notes` column.** `checks/validation_targets.json`
declares as data what each row is held to: which `vocabulary_id`s and `concept_class_id`s make up its
target, whether retired concepts count, any code transform (`.DOTLESS`, `.UNPADDED`, `.NOBEHAVIOR`),
and every deliberate exclusion **with the evidence** — `concept_id`, `invalid_reason`,
`concept_class_id` — that makes it not-a-code. `just test` pulls each target out of the concept
table and requires every code in it to match that row's regexp, bound the way a caller binds it. As
of 2026-08-13 all 34 rows score **0 false negatives over 8,662,422 codes**.

A row's target is its *own*, never the whole vocabulary: the 9-digit NDCs the claims-default `NDC`
row rejects are out of target and correct, while the same codes failing `NDC.COMPLETE` would be a
bug. Changing what a row is held to means editing that declaration, in the open, next to the reason.

## What "as narrow as a plain regexp reasonably gets" is measured against

**Ordinary prose, not just sibling vocabularies.** `just prose` scores every row against real
running text and reports what it admits — how many distinct word-tokens match, and how many of those
are ordinary English words rather than code-shaped strings. Two corpora, both optional, both
skipped with a message when absent: the FY2026 **ICD-10-CM tabular** (21,248 distinct tokens from
25,160 notes and 46,881 code descriptions — clinical prose) and the litmine pilot's **20 PubMed
Central papers** (17,570 tokens — literature prose, where a loose row costs the most).

This is a **report, not a gate**. It never fails a run, because a high number can be perfectly
honest: every two-character string really is a valid HCPCS modifier. When a row cannot be narrowed,
the answer is to **say so in its `notes`**, not to tighten it into a false negative.

The 2026-08-13 sweep (`vocabulary_formats-wir`) scored all 34 rows and narrowed ten of them, each
with its own before/after pair and each re-validated at **0 in-target false negatives**:

| Row                            | Ordinary words admitted (tabular corpus), before → after | What the evidence was                                                                                 |
| ------------------------------ | -------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `EDI`                          | 7,637 → **0**                                            | lengths are exactly 5/8/9 and positions 4-5 are digits in all 442,551 codes                           |
| `ICD10.DOTLESS`                | 5,565 → **15**                                           | `\w{3,7}` was most of the dictionary; codes are letter+digit+alnum                                    |
| `ICD10PCS`                     | 5,708 → **2,323**                                        | the PCS spec bars `I` and `O` from every axis; 197,095 codes agree                                    |
| `NDC.ALPHANUM`                 | 2,899 → **0**                                            | all 1,302,950 codes begin with the 5-digit FDA labeler segment                                        |
| `CPT4_HCPCS.WITHMODIFIERS`     | 1,269 → **111**                                          | narrowed on the code branch; the `\w{2}` branch is what remains                                       |
| `CPT4_HCPCS`                   | 1,158 → **0**                                            | both parents already require digits in positions 2-4                                                  |
| `ICD10`                        | 439 → **15**                                             | plus the chapter branch enumerated to the 22 real WHO numerals                                        |
| `ATC`                          | 47 → **27**                                              | level 1 is a closed set of 14 anatomical main groups                                                  |
| `HCPCS`, `HCPCS.WITHMODIFIERS` | 0 → 0, 111 → 111                                         | narrowed for free (all codes are letter + 4 digits), but neither admitted English words to begin with |

**Cross-vocabulary numbers alone would have argued against most of this.** Narrowing `ICD10CM`'s
position 2 removed *zero* cross-vocabulary false positives and 426 ordinary word-tokens; the sweep
exists because that first number said "do not bother" and was wrong.

**Some rows cannot carry their own weight in a text scan, and their `notes` now say so.**
`HCPCS_MODIFIER`, `CPT4_MODIFIER`, `CPT4_HCPCS_MODIFIER` and every `.WITHMODIFIERS` row admit
ordinary two-letter words (*of, in, to, at, is, be*) because that is what a modifier looks like.
`DRG`, `RxNorm`, `ICD03_Morphology.NOBEHAVIOR` and the `.DOTLESS`/`.UNPADDED` rows admit bare
numbers — including years — for the same reason. `ICD10PCS` remains the loosest row in the table
even after narrowing. Those rows need context from the caller (a field that already holds a code, a
parenthetical, a lead-in), and recording that is worth more than a narrowing that would cost a real
code.

## Commands

```bash
just lint    # THE GATE. Structural: regexps compile, no anchors, no top-level alternation,
             # no inline flag except the scoped (?i:...) case declaration,
             # unique keys, parquet in sync with the TSV, every row's target declared,
             # every vocabulary_labels row's status/vocabulary_id/candidates consistent,
             # every label unique after the label fold,
             # every vocabulary_composition pair unique.
             # No database, no network, seconds — run it before every commit.
just test    # The false-negative harness above, plus: every id vocabulary_labels and
             # vocabulary_composition name exists in the substrate. Needs an OHDSI
             # concept table and skips cleanly, with a message, when there is not one
             # on the machine.
just prose   # The prose-adversary report. What each row admits from real running text.
             # Never fails; score a candidate beside the row it would replace with
             #   just prose --try 'ICD10=[A-Z][0-9][0-9A-Z](\.[0-9A-Z]{1,4})?'
make all     # Regenerate every parquet after editing a TSV (`just parquet` calls this).
```

All three tee a timestamped log into `claude_stuff/` and print its path. `just test` reads its
substrate from `VOCABULARY_FORMATS_ATHENA_CSV` (a stock Athena `CONCEPT.csv`) and
`VOCABULARY_FORMATS_OI_DUCKDB` (`vocabulation`'s untrimmed build, `full_vocabs.duckdb`, the only
place the OI-minted vocabularies `CPT4_HCPCS` and `ICD03_*` exist; its `synpuf_test_data.duckdb` is
trimmed, so the check reports SNOMED, RxNorm, and others as missing); `just prose` reads its corpora from
`VOCABULARY_FORMATS_TABULAR_DUCKDB` and `VOCABULARY_FORMATS_PAPERS_DIR`. None of the four has a
default: each host sets them in an untracked `.env` at the repo root, which the justfile loads
(`set dotenv-load`). Copy `.env.example`, which lists the names without values, and fill in this
machine's paths. An unset variable makes its check SKIP loudly, naming the variable — a skip, never
a pass.

**Narrowing a row means running both.** `just prose` says what the change bought; `just test` says
what it cost. A narrowing that costs even one in-target code is a bug, whatever it bought.

## Contributing

Contributions are welcome!

## The `context` and `use` columns

Added 2026-08-26 (`vocabulary_formats-5i7`). Both are CLOSED SETS — a value outside
them is a bug, not an extension. They exist so a consumer can **ask** the table a
question it previously had to **measure**: `code_collector` bound all 37 rows over
2,020,962 characters of real article text to discover which were usable as detectors,
and the next consumer would have repeated that.

### `context` — what data must this row survive?

| value        | meaning                                                                                                                                            |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `claims`     | administrative claims. May print forms the concept table never contains — `DRG.UNPADDED` is `\d{1,3}` because claims report `12` for `012`.        |
| `literature` | published papers. Also prints forms no concept_code contains — `NDC.PUBLISHED` exists for hyphenated `0002-7510-01`.                               |
| `vocabulary` | the OHDSI concept table itself, canonical forms only. `ICD10PCS`'s `{1,7}` is right here because a 3-character hierarchy parent IS a concept_code. |
| `unstated`   | nobody has said. **Not a synonym for "any"** — it means the question has not been answered for this row.                                           |

⚠️ **Measuring a row against every concept_code is necessary and NOT sufficient.**
The vocabulary holds canonical forms; the wild holds presentations of them. `\d{1,3}`
looked pointlessly wide against a concept table storing padded DRG codes, and
narrowing it would have silently dropped real claims data. Only a stated `context`
catches that.

⚠️ 28 of 37 rows are `unstated`, and they were left that way deliberately. An invented
context is worse than an admitted gap — it would read as knowledge.

### `use` — validator, detector, or both?

| value                | meaning                                                                             |
| -------------------- | ----------------------------------------------------------------------------------- |
| `validator`          | safe with `fullmatch` on a string you already have. **Every row is at least this.** |
| `validator,detector` | also safe bound with `\b` and scanned over prose.                                   |

Assigned by MEASUREMENT, not judgement: a row is `detector` if it matched fewer than
**2 per 10k characters** over the corpus above. The gap in the data is wide — the
cleanest flooding row sits at 17.5 and the noisiest detector-safe row at 1.8 — so the
threshold is not doing delicate work.

**A validator and a detector want opposite things**, which is why one row rarely
serves both when a vocabulary is hierarchical. `ICD10PCS`'s `{1,7}` is correct as a
validator and matched 852.7 per 10k as a detector; `CPT4.WITHMODIFIERS`' `|\w{2}`
alternative is correct (those 686 two-character modifiers are real codes) and matched
340.5. Both got detector-only siblings — `ICD10PCS.BILLABLE`, `CPT4_HCPCS.CODEONLY` —
rather than having their defaults narrowed.

**Validator-only is a legitimate permanent answer.** Every vocabulary with a hierarchy
has short codes at the top of it — `A` in ATC, `79` in CPT, `250` in ICD-9 — and under
a no-false-negative rule those cannot be dropped, so they cannot be detected. A
consumer needing them must key on the document naming the vocabulary, not on shape.
