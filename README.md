# CCCb

Measures how alike two pieces of text are. It does not decide what that similarity means.

CCCb is part of ≡TACK, the whole library of repositories this project belongs to. It is a plug-in for [CCC](https://github.com/wking53214/CCC) (the Cognitive Continuity Constitution), the repo that keeps records and decides what a match means.

## What it measures

Both measurements are deterministic and need no outside dependencies.

| Measurement | Question it answers | Module |
|---|---|---|
| Duplicate | Is the overlap between two texts too long and specific to be coincidence? Short shared phrases are ignored; long, specific ones count. Produces an estimated coincidence score from the length of the matched text, using a fixed English information estimate (about 1.3 bits per character). Before comparing, both texts are folded (Unicode NFKD, combining marks removed, and a short table of Cyrillic and Greek lookalikes mapped to Latin letters). A match that lies wholly inside one of the bundled license texts (Apache-2.0, MIT) does not count. Each 40-character chunk is aligned at no more than 32 positions per text. | `cccb.matching` |
| Recurrence | Do two texts share enough meaningful vocabulary to look like the same pattern seen again? Compares sets of significant words (Jaccard overlap, threshold 0.5). Catches shared wording, not the same idea expressed differently. | `cccb.recurrence` |

`cccb.TextMatcher` bundles both behind three calls:

- `add(item_id, text)` returns nothing.
- `duplicate_of(text)` returns `(item_id, anti_probability, match_length)`, or `None` when nothing matches.
- `recurrence_of(text)` returns `(item_id, score, matches)`, or `None` when nothing matches.

`anti_probability` is the heuristic coincidence score described above. Indexes live in memory only, so a caller that persists texts must re-add them after a restart.

The package also exports `anti_probability_of_coincidental_match`, `best_match_against`, `MatchResult`, `ShingleIndex`, `RecurrenceDetector`, `concept_set` and the constants `DUPLICATE_THRESHOLD`, `MINIMUM_MATCH_LENGTH`, `RECURRENCE_THRESHOLD` and `MINIMUM_SIGNATURE_SIZE` (`cccb/__init__.py`). Link imports `concept_set`, `RECURRENCE_THRESHOLD` and `MINIMUM_SIGNATURE_SIZE` from `cccb.recurrence` directly.

## Quick start (standalone, no CCC)

Install from a clone with `pip install .` (or from GitHub with `pip install "cccb @ git+https://github.com/wking53214/CCCb.git"`; no package named `cccb` is published on the package index). Python 3.11 or newer. Then:

    from cccb import TextMatcher

    matcher = TextMatcher()
    matcher.add("note-1", "The quarterly ledger reconciliation failed on the third attempt because the hash chain was broken at row nine hundred.")

    matcher.duplicate_of("The quarterly ledger reconciliation failed on the third attempt because the hash chain was broken at row nine hundred, again.")
    # ('note-1', 1.6343221227561543e-46, 117)
    matcher.recurrence_of("the ledger reconciliation failed on the third attempt because the hash chain was broken")
    # ('note-1', 0.6923076923076923, (('note-1', 0.6923076923076923),))
    matcher.duplicate_of("A short unrelated sentence.")
    # None

The three calls ran as shown on 2026-12-09 at `9a2b148`, Python 3.13. The default thresholds are in "Settings in force".

## Role Within ≡TACK

- **What it is.** A text similarity measurement plug-in for CCC.
- **Authority matrix.** Evaluation, including the yes or no. Each of the two deterministic measures (duplicate and recurrence) ends in a cut-off whose default is set in this package and can be overridden by the caller (see "Settings in force"): `duplicate_of` and `recurrence_of` return a match, or `None`. CCC also holds its own duplicate and recurrence cut-offs and applies them again to every answer (INSPECTED 2026-12-05 in CCC `9f06466`, `ccc/system.py` and `ccc/text_matching.py`), so a match counts only if it also passes CCC's line, and CCC's line is the one that decides. CCCb keeps no records: its indexes hold the texts a caller adds, in memory only. It does not enforce, authorize, authenticate or define policy beyond those cut-offs. Its optional CNS connector only builds a bindable finding.
- **Does not own.** What a match means (CCC), or the verdict (CNS binds it).
- **Depends on.** The standard library. CNS is an optional extra.
- **Depended on by.** CCC (optional `match` extra), Link (optional `match` extra), observe-perceive (its `chain` extra, used by its CCC adapter), and CNS (optional connector). The three that pin CCCb pin three different commits. See the table below (checked 2026-12-10).
- **Fail behavior.** Without CNS, asking for a digest raises `CnsNotInstalled`. The duplicate measure is easy to slip past (case, spacing, short spans), and a match does not prove a text is genuine.

EXECUTED 2026-11-17 at `5d27a12`, Python 3.13, in two fresh environments. With only this package and pytest installed (the command in "Tests"): 36 passed, 1 skipped (the connector test file, which needs CNS). With the `cns` extra installed and `CCCB_REQUIRE_CNS=1`, the way CI's second job runs: 129 passed, 0 skipped, at CNS v4.0.0 (the pin then) and at v4.1.0. `ruff check .` is clean with the CI's ruff version. The manual sweep script: 0 of 4,500 cases short. Not run locally: Python 3.11 and 3.12. Re-run 2026-12-09 at `5b36c4a`, Python 3.13: 41 passed, 1 skipped with only this package and pytest installed; 134 passed, 0 skipped with the `cns` extra at CNS v4.4.0 and `CCCB_REQUIRE_CNS=1`. GitHub CI covers Python 3.11 and 3.12, with and without CNS: on `70c5ad5` (run 48410090358) all four jobs passed, 41 passed and 1 skipped without CNS, 134 passed with it, and ruff was clean.

## Where this fits in ≡TACK

CCCb is a shared library, not a stage in any chain. In the evidence spine (the chain below) it serves one stage, CCC.

    HERALD --> TIE --> Conservation_Kernel --> Governance_Gateway --> CCC
                                                                       ^
                                                      CCCb plugs in here, from outside

- **The spine.** HERALD reads a document and extracts claims. TIE records them as evidence. Conservation_Kernel checks the transformation. Governance_Gateway checks admission. CCC judges whether the claim enters its store. CNS composes the chain and decides nothing. CCC's README owns this diagram.
- **Three jobs.** CCC decides what a match means. CCCb measures how alike two texts are. CNS binds a verdict to the content it judged.
- **Not a spine repo.** CNS's spine script does not mention CCCb, and none of HERALD, Conservation_Kernel or Governance_Gateway references it.

Who uses it (checked 2026-12-10 against each repo's main; "commits behind" is `git rev-list --count` from the pin to CCCb main `70c5ad5`):

| Repo | How it uses CCCb |
|---|---|
| [CCC](https://github.com/wking53214/CCC) | Optional `match` extra, pinned to `9419341`, 15 commits behind main. Since that commit the package files are unchanged; the rest is docs, the CNS pin and one one-line test edit. Runtime code never imports CCCb; 11 test files do. |
| [Link](https://github.com/wking53214/Link) | Optional `match` extra, pinned to older `8e3c779`, 47 commits behind main and before the alignment fix. `link/calibration.py` imports `TextMatcher`, `link/grounding.py` imports from `cccb.recurrence` (when `flag_similar` is on), and `examples/walkthrough.py` and two test files import it. |
| [observe-perceive](https://github.com/wking53214/observe-perceive) | Its `chain` extra pins `2391191`, 59 commits behind main. Its CCC adapter uses a sibling `CCCb` folder first when one exists, and the installed pin otherwise. |
| [CNS](https://github.com/wking53214/CNS) | Lists CCCb as an optional connector that loads `cns.gate` on demand. The spine script does not call it. |

## Using it with CCC

    from ccc import CCCSystem
    from cccb import TextMatcher

    system = CCCSystem(
        text_matcher=TextMatcher(),
        allow_unguarded_writes=True,    # demo only
        allow_unverified_humans=True,   # demo only
    )

Since CCC's guard change (2026-11-14), `CCCSystem(text_matcher=TextMatcher())` alone raises `UnguardedSystemError` (EXECUTED 2026-11-17 against CCC `2379de8`). The two flags switch CCC's guards off for a demo. A real application passes a `write_permission` and a `human_verifier` in their place; see CCC's README.

CCCb was split out of CCC at commit `d039efd`. Full history is in CCC's git log.

## What it does not do

- It stores no records and does not decide what a match leads to. Whether a duplicate counts as a new occurrence, or a recurrence may raise an anomaly, is CCC's rule. CCCb makes a yes or no first, against the numbers in "Settings in force", and CCC then applies its own cut-offs to that answer again (CCC refuses a matcher whose cut-off is stricter than its own).
- The duplicate measure is easy to slip past. It needs a 40-character shared span, treats upper and lower case and spacing as different, and reads only the first 50,000 characters. An upper-cased copy, a copy with doubled spaces, or an identical 38-character text is not called a duplicate. The recurrence measure flagged all of these when checked by hand on 2026-11-10 (no test in this repo covers it), and CCC counts a recurrence as an occurrence, so a resubmission can advance a pattern. CCC lists this as a known limit.
- It does not prove a text is genuine. Two forgeries can match each other perfectly. A match only means the overlap is unlikely to be accidental.
- It is not semantic. Meaning-based similarity is handled separately: Ecology's `EcologySemanticIndex` implements CCC's `SemanticIndex` interface (read, not run, on 2026-11-10; see docs/STATUS.md; not re-checked since).
- It imports nothing from CCC or CNS when it loads. A test checks this with CNS blocked.

## Settings in force

| Setting | Value |
|---|---|
| Duplicate threshold | 1e-9 |
| Minimum match length | 40 characters |
| Recurrence threshold | 0.5 |
| Minimum signature size | 4 significant words |
| Maximum comparison length | 50,000 characters |

The two thresholds are defaults. A caller can pass its own to `TextMatcher(duplicate_threshold=..., recurrence_threshold=...)`, each a number above 0 and at most 1 (anything else raises), and the matcher then uses those; the other three are module constants, not arguments.

The duplicate score is a heuristic estimate, not a calibrated probability: the entropy figure is a fixed English estimate, and the score does not account for searching across many prior records.

## Determinism

The same texts give the same answers in every process. Nothing in the package reads a clock, uses randomness or depends on the order of a hash set: candidate ids are visited in sorted order, and the best duplicate is chosen by score, then match length. `tests/test_matching_determinism.py` checks this by running the measurement in fresh interpreters under many hash seeds and comparing the output. Not checked: other Python versions or operating systems, and other Unicode database versions (the text folding uses Unicode NFKD, whose output could in principle differ between builds).

## Optional CNS connector

CCCb runs without CNS. To use the connector, install the extra from a clone with `pip install '.[cns]'`, or from GitHub with `pip install "cccb[cns] @ git+https://github.com/wking53214/CCCb.git"`. The connector's error message prints the GitHub form with `@main` added (`cccb/cns_connector.py`, `INSTALL_HINT`), which installs whatever main is at the time rather than a pinned commit, because the short form `pip install 'cccb[cns]'` does not work: no package named `cccb` is published on the package index (EXECUTED 2026-11-17). The extra pins CNS to the tag `v4.4.0`. Without CNS, asking for a digest raises `CnsNotInstalled` and nothing else changes.

The connector (`cccb/cns_connector.py`) is the only place that knows CNS exists. It builds a finding for an ordered pair of texts: a hash of each text (the texts are not copied), the score, the package's default thresholds (`DUPLICATE_THRESHOLD`, `RECURRENCE_THRESHOLD`; a `TextMatcher`'s own cut-offs are not seen by the connector), and whether the measurement cleared its threshold. A finding can be digested with CNS, and `binds` checks that a CNS gate result carries the same subject and digest as that finding. Change either text, swap the pair, or change a threshold, and the binding fails. Binding does not prove who issued the result, that it passed, or that anything was authorized.

CNS's side of the seam is `cns_composition/consumers.py`, named in CNS's connection list (`contracts/cns-links.json`), where CCCb is listed as two-way (checked 2026-12-10 at CNS `ebfa813`).

The connector does not build gates, verdicts, or chains. It is a tested contract. No running flow in CCC or CNS calls `binds` from this package yet. (CCC calls its own verdict-binding method, which is a different function.)

[docs/STATUS.md](docs/STATUS.md) is a dated snapshot from 2026-11-10. Its pins and test counts predate the ones above.

## Tests

Install with `pip install '.[dev]'` and run `pytest` from the repository root. Tests that need CNS skip when it is not installed. In CI, the CNS job installs the extra (`pip install '.[cns]'`) and sets `CCCB_REQUIRE_CNS=1`, which fails instead of skipping. Lint runs with ruff.

## License

Apache-2.0, copyright 2026 William N. King. See `LICENSE` and `NOTICE`.
