# AGENTS.md — guide for AI agents editing the Error Correction Zoo

This file collects the conventions for adding or editing code entries in this
repository (`eczoo_data`). Follow them exactly. See also `CONTRIBUTING.md`,
the entry template `template.yml` / `blank.yml`, and the `scripts/` folders
(described at the bottom) for tooling.

Every error-correcting code is one YAML file under `codes/`. An entry has a
header (`code_id`, `physical`, `logical`, `name`, `introduced`), then
`description`, `protection`, `features:`, `relations:`, and a `_meta` changelog.

## Entry conventions (rules)

**1. First-paragraph rule.** The FIRST paragraph of `description` must be only a
few sentences giving an umbrella overview of the code and its usefulness, and
must contain NO displayed equations (no `\begin{align}` / `\begin{equation}`;
inline `\(...\)` math is fine). Put detailed constructions, check/boundary
matrices, parameter lists, and examples in LATER paragraphs, or in
`\subsection{...}` blocks. The opening paragraph is the entry's at-a-glance
summary and is shown prominently, so heavy math up front defeats its purpose.
(Lint: `scripts/lint/find_incorrect_description_first_paragraphs.py`.)

**2. One-name rule.** In all prose (`description`, `protection`, `features`,
and relation `detail:` fields), refer to each code by ONLY ONE name — its
primary `name` / `short_name`. Alternative names go in the `alternative_names:`
field and are NOT used as working referents in body text. E.g. write "MM
codes", never "MM (AMC) codes" or "AMC codes". When two names actually denote
two different papers'/authors' *constructions* of the same code, distinguish
them by method (e.g. "Koszul-complex formulation" vs "multi-block-complex
formulation"), not by the code's alternative name.

**3. Unquoted `code_id`.** Every `code_id:` value — in the file header AND in
every `relations:` parent/cousin entry — must be UNQUOTED. Each id is a
connected lowercase string, so quoting is unnecessary. Write
`code_id: hypergraph_product`, never `'hypergraph_product'` or
`"hypergraph_product"`. (Other string fields such as `name:` and `detail:`
remain quoted as usual.)

**4. No redundant `short_name`.** Omit `short_name:` when it differs from
`name:` only by the word "code". E.g. name `'Barbell code'` must NOT carry
short_name `'Barbell'`. `short_name` is only for genuine abbreviations or
acronyms (BB, GB, MM, QDS, 2BGA).

**5. Right `features:` key, not `notes:`.** A `notes:` item that actually
describes gates, decoders, fault tolerance, rate, or thresholds belongs under
the matching `features:` key (`general_gates`, `transversal_gates`,
`decoders`, `fault_tolerance`, `rate`, `threshold`). Reserve `notes:` for
genuinely miscellaneous remarks (databases, software, historical asides).
Check every notes item against the features keys before finalizing.

**6. Say `pure`, not "nondegenerate", and hyperlink it.** Express (non)degeneracy
in the zoo's weight-enumerator vocabulary, always as a link:
`\hyperref[topic:quantum-weight-enumerator]{pure}` and `{impure}`. For a
stabilizer code the two notions coincide — it is degenerate if and only if it is
impure (`qubit_stabilizer.yml`) — and a code is pure exactly when every
non-identity stabilizer element has weight at least the distance, so state that
fact rather than asserting "nondegenerate" bare. E.g. "Self-dual
\hyperref[topic:quantum-weight-enumerator]{pure} CSS code that ...". Use
`\hyperref[topic:degeneracy]{degenerate}` only when the decoding-side meaning is
the one intended. Outside the stabilizer setting the equivalence is one-way:
degenerate qubit codes are impure, but impure codes need not be degenerate
(`qubits_into_qubits.yml`).

**7. Typical sentence length.** Write prose sentences in line with the length of
typical sentences in this repo: one main clause plus at most a modifier or two,
one sentence per line. Do not chain several constructions into a single long
sentence with "and"/"whose"/"with"/participles — split it into consecutive
shorter sentences. If a sentence needs re-reading to parse, it is too long. In
particular, avoid the semicolon: a semicolon almost always joins two sentences
that should simply be two sentences. Prefer a period.

**8. Stay hardware-agnostic.** Describe what a code and its operations ARE, not
the machine that runs them. Write "qubit permutation" rather than "atom
rearrangement", and "single-qubit gate layer" rather than "tweezer pulse". Name
a platform only where it is genuinely the point, namely a realization or a
design constraint the construction was built to satisfy. Name it once, in
`realizations:` or in the one sentence explaining the design choice.

**9. Never mix the subspace and subsystem hierarchies.** The subspace and
subsystem branches are kept separate all the way up to their respective KINGDOM
ROOT codes — `qubits_into_qubits` vs `subsystem_qubits_into_qubits`, and
likewise for qudits, Galois qudits, and groups. They meet only above those
roots, at the operator-algebra root (`oa_qubits_into_qubits`). So a subsystem
entry must NEVER take a subspace entry as a parent, primary or secondary, even
when the families are obviously counterparts. E.g. `majorana_subsystem` must
not have `fermions` or `majorana_stab` as a parent; both are cousins, and the
"with no gauge qubits it reduces to X" statement goes in a cousin `detail`.
Each branch instead reaches its own kingdom root through the matching
subsystem entry (`qubit_subsystem_stabilizer`, `subsystem_stabilizer`, …).
(Lint: `scripts/relations/subspace_subsystem_split.py`.)

**10. Logical Paulis and permutation-type gates go in `transversal_gates`.**
For a stabilizer code the logical Pauli operators are themselves transversal
gates, so a statement describing a logical Pauli basis belongs under
`transversal_gates:`, not `general_gates:`. The same holds for qubit-permutation
gates, including those induced by code automorphisms, and for fold-transversal
gates. Reserve `general_gates:` for gates that are not of this form, such as
those requiring lattice surgery, code deformation, or state injection.

**11. Do not record what a source did not study.** Omit anything a paper only
postulates, calls itself merely "compatible with", or leaves to future work.
This includes noise mechanisms the paper explicitly does not model, protocols it
describes but does not benchmark, speculative applications or open directions,
and remarks that a quantity was not or could not be computed. A bound the paper
proves (e.g., \(d\leq 84\)) is a result and belongs; a sentence narrating the
absence of a computation does not. An entry records what is established, not what is anticipated. If a
headline number rests on an unsimulated assumption or an idealized decoder, drop
the number rather than quoting it with a hedge.

**12. Circuit-level statements go in `fault_tolerance`, not `protection`.**
`protection:` is for the code's own error-correcting capability: distance,
parameter bounds, and which errors the code corrects or detects. Anything about
the syndrome-extraction circuit belongs under `fault_tolerance:` instead —
circuit-level distance, hook errors, gate schedules and their depth, and any
logical error rate quoted under a circuit-level noise model. (A genuine
threshold still goes under `threshold:`.)

**13. Run the relation checkers after any hierarchical edit.** Whenever you add,
move, or reparent parents/cousins, run all five from the repo root and fix
what they report:

```
python3 scripts/relations/redundant_primary_parent.py
python3 scripts/relations/redundant_direct_children.py
python3 scripts/relations/check_duplicate_relations.py
python3 scripts/relations/primary_parent_kingdom.py
python3 scripts/relations/subspace_subsystem_split.py
```

They catch, respectively: a primary parent already implied via a
secondary-parent chain; a direct child already reachable through an
intermediate code; duplicate/conflicting relations (both sides declaring
the same cousin, or a pair related as both parent and cousin); and a
primary-parent chain that leaves the code's home kingdom (the PRIMARY parent
determines where the site's hierarchy displays a code, so a cross-kingdom
parent — e.g. a Galois-qudit entry above a purely-qubit code — must be
demoted to secondary and an in-kingdom parent promoted to first); and a parent
edge crossing between the subspace and subsystem hierarchies (rule 9).
`check_duplicate_relations.py`, `primary_parent_kingdom.py`, and
`subspace_subsystem_split.py` exit non-zero on violations.

Before submitting, also run `scripts/relations/find_property_codes.py`, the
lint scripts `spellcheck.py`, `remove_trailing_block_apostrophes.py`, and
`find_incorrect_description_first_paragraphs.py` (all in `scripts/lint/`), and
`scripts/params/check_tableaux.py`.
This is the routine-check list in `scripts/script_list_for_checking.txt`.

**14. Check the code lists after adding a code or changing its relations.** The
lists in `codelists/` select codes mostly by descendancy and cousinhood (e.g.
`descendant_of: color`). A code placed outside the expected branch therefore
drops out of a list where it belongs, and nothing reports it. For each new or
reparented code, run

```
python3 scripts/codelists/count_list_codes.py --code <code_id>
```

It prints the lists that contain the code, then the lists that contain one of
its children or cousins but not the code itself. Go through the second
group. Where the code belongs in a list, fix its relations or add it to that
list's `select`, and say so in the PR. E.g. `3d_xyz_color` has no color-code
ancestor, so `list_color` (descendants of `color` and `twist_defect_color`)
misses it.

**15. Explicit codes with \(d\leq 5\) get a small-distance parent.** An entry
for one explicit code whose distance is at most five also lists a
small-distance family as a parent. Use `small_distance_qubit_stabilizer` for
qubit stabilizer codes only, `small_distance_quantum` for any other block
quantum code, and `small_distance` for classical codes. Never list both quantum
ones, since `small_distance_qubit_stabilizer` descends from
`small_distance_quantum`. Omit the parent only when another parent already
implies it (e.g., `hamming743` inherits `small_distance` through `hamming`),
because the relation checkers flag the redundant edge. These parents feed the
small-code lists (`list_small.yml`, `list_small_qubit_stabilizer.yml`,
`list_small_quantum.yml`), so an explicit code without one drops out of them.

**16. A normal-form entry parents only codes built in that form.** Containment
is judged up to local equivalence. A family into which every member of another
family can be brought by qubit permutations and local Clifford gates is that
family in normal form: `cpc` and `cluster_state` for `qubit_stabilizer`, and
`cws` for USt codes (`non_stabilizer`). A normal-form entry is a child of the
family it normalizes, and its parent detail states the universality. It is a
parent only of codes built in that form (e.g., `ring_cpc` under `cpc`). Every
other subfamily attaches to the family entry, with a cousin to the normal-form
entry where the form adds something. E.g. `qubit_css` takes `qubit_stabilizer`
as its parent and keeps `cpc` as a cousin. Otherwise a normal-form entry would
have to parent every subfamily of the family it normalizes.

**17. No distance-one parameters.** No entry, code list or PR description gives
code parameters whose distance is one, such as \([n,n,1]\), \([[n,k,1]]\) or
\(((n,K,1))\), or states that a code has distance one. Describe such a code in
words instead, e.g., the full space \(\mathbb{F}_2^n\), or a code that does not
detect every single-qubit error. Jump-code parameters \(((n,K,t))_w\), whose
last entry counts correctable jumps, are not distance parameters.

## Relation semantics

- Relations are declared on the CHILD, in its `relations.parents` list; the
  site build auto-generates the reverse (parent → child) link and the reverse
  cousin link. Do not declare both directions by hand.
- **Parent** means IS-A: every code in the family is a special case of the
  parent family. If even one established subfamily falls outside the parent,
  use a **cousin** instead. Cousin = related/overlapping, neither contains the
  other. When in doubt, prefer cousin — an over-broad parent claim distorts the
  hierarchy.
- A relation `detail:` should describe the actual relationship and cite it. If
  a `detail` reads "X is a Y" it is asserting a parent relation, so it should
  not sit under `cousins:`.
- A parent `detail:` says what distinguishes THIS code inside the parent family
  — the extra constraint or structure it imposes, and what that constraint
  buys. Do NOT use it to contrast the code with its SIBLING codes: a reader of
  one child should not have to learn another child's construction to understand
  this one. Where a cross-child comparison is genuinely useful, it belongs in
  the parent entry, which can describe each child in turn.

## File placement

- Put the `.yml` where its primary-parent chain lives in the `codes/` tree. A
  code that HAS CHILDREN conventionally gets its own directory named after it,
  but this is NOT required: a child may sit as a sibling file next to its
  parent in the same directory (this is common in the repo). Directory nesting
  is organizational only; the hierarchy is defined entirely by `relations`, not
  by the folder tree.
- An entry that carries ANCILLARY FILES (a figure it `\includegraphics`, or any
  other companion asset) DOES get its own directory named after its `code_id`,
  with the `.yml` and the assets inside it and sharing that name — e.g.
  `small_distance/small/18/stab_18_4_4/{stab_18_4_4.yml,stab_18_4_4.svg}`.
  Reference the figure by bare basename, `\includegraphics{stab_18_4_4}`, with
  no path and no extension. An entry with no ancillary files stays a lone
  `.yml` file.

## `_meta` changelog

Add a changelog entry (most-recent-first) with your `user_id` and date
(`'YYYY-MM-DD'`) for each edit. New contributors are added to
`users/users_db.yml` in the "Code Contributors" section (leave out `zooteam:`).

## Scripts (`scripts/`)

Refer to these folders for available tooling; each script has a docstring/header
describing its exact behavior and usage.

- `scripts/relations/` — hierarchy tools. Checkers: `redundant_primary_parent`,
  `redundant_direct_children`, `check_duplicate_relations`,
  `primary_parent_kingdom`, `subspace_subsystem_split`, `find_property_codes`,
  `outside_folder_descendants`. Queries: `ancestors`,
  `ancestor_tree`, `children`, `children_tree`, `cousins`. Also
  `dedup_codes.py`, a **ladder of stabilizer/CSS-code equivalence tests** (requires
  `numpy` + `pynauty`; run `--selftest`, or `--json codes.json [--lc]`). Cheapest
  first — each early rung can only PROVE *inequivalence*, the merge is made by an
  exact certificate:
  (A) **weight-enumerator invariants** — genus-1 (`stab_weight_enumerator`) and the
  strictly finer genus-2/3/4 support enumerators (`stab_weight_enumerator_genus2`/
  `_genus3`/`_genus4`: the joint support distribution over pairs / triples /
  4-tuples, each seeing one more order of multi-element *alignment*); all are
  local-Clifford + permutation invariants, computed over distinct supports weighted
  by multiplicity. They see the X–Z alignment (not just the classical `C_X`/`C_Z`
  marginals) and work for **non-CSS** codes too: pass `stab=` (an `m×2n` symplectic
  generator matrix, e.g. from `pauli_to_symplectic`). Cost grows as `distinct^g`:
  genus-1/2 are routine screens, genus-3 is affordable on structured codes, and
  **genus-4 is a last-resort tie-breaker** (`O(distinct^4)`; run it only on a
  stubborn pair, parallelising `_genus4_partial` across processes). A higher genus
  can still tie — an equal invariant never *proves* equivalence, only rungs C/D do;
  (B) **classical component check** (`classical_parts_compatible`) — `C_X`/`C_Z`
  must be individually permutation-equivalent (necessary, NOT sufficient: the
  classical parts can match while no single permutation aligns both);
  (C) **permutation equivalence** — certificates with DIFFERENT soundness.
  `css_codeword_certificate` (CSS) is BASIS-INDEPENDENT and sound in BOTH directions
  (equal ⟺ permutation-equivalent); its graph is built over the *codewords* (the
  whole rowspaces), so use it whenever the block ranks fit under its `cap_k` (it
  returns `None`, i.e. declines, above that). `stab_perm_certificate` is the same idea
  for **any stabilizer code, CSS or NON-CSS** — a graph over the whole stabilizer
  *group* with per-qubit slots coloured by Pauli type (X/Z/Y); also sound both ways,
  declines above `cap_m` (wrapped by `stab_perm_equivalent` with a genus-1 screen).
  `canonical_certificate` (CSS; nauty on the coloured *Tanner* graph over generator
  ROWS) is MERGE-SOUND ONLY: equal cert proves equivalence, but an **unequal cert
  proves nothing** — never read it as inequivalence. `_perm_equivalent` picks the
  right CSS one (codeword cert when it applies, Tanner fallback otherwise). The
  default (no `--lc`) merge uses this;
  (D) **CSS local-Clifford + permutation equivalence** (`css_lc_perm_equivalent`,
  the `--lc` flag) — the full "physical" equivalence, decided by enumerating the
  CSS-preserving single-qubit-Clifford frames (only `I`/`H` per covered qubit) and
  testing each frame's image with the rung-C certificate. On codes small enough for
  the codeword cert this is a true DECISION (True proves equivalence, False proves
  inequivalence); on larger codes it falls back to the Tanner cert where only True
  stays sound, so it takes a `decisive=` flag (raises rather than return an unsound
  False by default; dedup passes `decisive=False` to accept safe under-merging).
  **Footgun: `rref` your generators first** — the Tanner certificate is
  per-*presentation*, so a redundant generating set (e.g. all plaquettes of a toric
  code) gives a spurious mismatch; the routines reduce by default. But note `rref`
  only canonicalises for a *fixed column order* — two permutation-equivalent codes
  still reduce to different bases, which is why the Tanner cert is merge-only and
  why the basis-independent codeword cert exists. All rungs are *sound-toward-
  separation* (a missed merge only costs time; a wrong merge would transplant a
  code's verdict onto a different code). **When you need a definitive
  equivalent/inequivalent verdict (not just a merge), rely on the codeword cert /
  the `decisive` path — an unequal Tanner cert alone is never a proof.**
- `scripts/lint/` — prose/format linters: `find_incorrect_description_first_paragraphs`
  (rule 1), `spellcheck` (+ `spellcheck_wordlist.txt`), `remove_trailing_block_apostrophes`,
  `standardize_citation_locators`, `link`, and `pick_unchecked_yml.sh`.
- `scripts/bib/` — bibliography/citation tooling: extract arXiv IDs, DOIs,
  manual cites and presets; append reference counts.
- `scripts/queries/` — external lookups: `query_qecdb`, `semantic_scholar_recommend`.
- `scripts/codelists/` — code-list tooling: `count_list_codes` (list sizes; with
  `--code <code_id>`, the lists that contain a code and the lists that miss it
  while containing a relative, per rule 14).
- `scripts/params/` — code-parameter checks (Python >= 3.10 and `PyYAML` only).
  `check_tableaux.py` (routine) reads every Pauli tableau displayed in an entry
  (`array`/`smallmatrix` blocks with I/X/Y/Z cells, and "cyclic permutations of
  the Pauli string" sentences). It computes \(n\), \(k\), the exact distance and
  purity from the stabilizer weight enumerator via the quantum MacWilliams
  identity. It then checks them against the \([[n,k,d]]\) in the entry's `name`
  and against a rule-6 `pure`/`impure` claim. On a mismatch it prints a
  minimum-weight logical as a witness, and it exits non-zero. Tableaux that list
  one row per X-type/Z-type generator pair must be added to `DOUBLED_ROWS`, and
  gauge-generator tableaux of subsystem codes to `GAUGE_TABLEAUX`. A coverage
  floor makes it fail rather than pass silently if it finds too few tableaux.
  Run `--selftest` for the brute-force self-test and `--list` for one line per
  tableau. Computed values check transcriptions; they are not a citable source
  (rule 11).
- `scripts/script_list_for_checking.txt` — the routine set of checks to run
  before submitting changes.

## Computing code distances

Use these tools to check a claimed \([[n,k,d]]\), to catch a transcription
error, or to find a minimum-weight logical operator. As with
`check_tableaux.py`, a computed distance is a check, not a citable source
(rule 11): the entry cites the paper that established the distance. For an
explicit tableau in an entry, `check_tableaux.py` already computes the exact
distance. For a larger code, write its check matrices as MatrixMarket files
(`hx.mtx`, `hz.mtx`; one-based coordinates) and use the tools below.

- **QEDist** (https://github.com/yeon-lee/QEDist; Python >= 3.10 and a C++17
  compiler; `python -m pip install .` in a clone) certifies the exact distance
  of a binary (qubit) CSS code, and the fault distance of a Stim circuit or
  detector error model. A completed search with `--cutoff W` proves
  \(d\geq W+1\), a checked weight-\(D\) logical proves \(d\leq D\), and the
  result's `status` is `EXACT_DISTANCE` when the two meet.

  ```
  qedist import-matrices hx.mtx hz.mtx --output code.json
  qedist certify code.json --cutoff <d-1> --workers <threads> --out runs/<name>
  qedist audit runs/<name>
  ```

  Read `distance_lower_bound` and `distance_upper_bound` in the result. Exit
  code 10 (`WITNESS_FOUND`) means QEDist found a logical of weight at most the
  cutoff, so the claimed \(d\) is too high. Exit code 75 means the search did
  not finish: repeat the command with `--resume` and a larger
  `--seconds-per-shard`. Without `--resume`, `--out` must name a new directory.

  A declared symmetry (`cyclic_period`, or `symmetry_generators` such as the
  group translations of a two-block group-algebra code) is verified against
  both check spaces before it is used to cut the search.
- **dist-m4ri** (https://github.com/QEC-pages/dist-m4ri; C, needs the M4RI
  library) has an exhaustive connected-cluster search (`method=2`, the same
  kind of search as QEDist), a randomized random-window search for low-weight
  logicals (`method=1`), and a default `method=3` that runs both to bracket the
  distance. For a CSS code, `finH=hx.mtx finG=hz.mtx` gives \(d_Z\); swap the
  two files for \(d_X\). `dist_m4ri method=2 dstop=<d> timeout=0 finH=hx.mtx
  finG=hz.mtx` proves \(d_Z\geq d\). The default `timeout` is 60 s, after which
  only a bracket is reported. Its `start=` option trusts an unverified symmetry.
- **QDistRnd** (GAP package, part of the full GAP distribution;
  `LoadPackage("QDistRnd");`) finds low-weight logicals of any stabilizer code
  over a Galois field. `DistRandCSS(HX, HZ, num, mindist, 0 : field := GF(q))`
  returns an upper bound on \(d_Z\), negative once it finds a logical of weight
  at most `mindist`, and `DistRandStab` handles non-CSS codes. It never proves
  a lower bound. Its `ReadMTXE` reads only `%%MatrixMarket matrix coordinate
  integer general` files and treats line 2 as a comment, so put a `%` line
  there.

The randomized searches (QDistRnd, dist-m4ri `method=1`) give upper bounds
only: failing to find a lighter logical is evidence, not proof. Only a
completed exhaustive search (QEDist, dist-m4ri `method=2`) proves a lower bound.
To check a claimed \(d\) of a qubit CSS code, find a weight-\(d\) logical with
dist-m4ri `method=1`, then rule out lighter ones with QEDist `--cutoff <d-1>`.
In a November 2026 comparison of the three tools, these were the fastest for
each step; dist-m4ri `method=2` was faster only on codes that took a few
seconds or less.
