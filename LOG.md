# Friction log: Gemara first tutorial, 8 December 2026

Setup: macOS 27.2.1 arm64, Go 1.27.1, CUE v0.18.0 (latest) and v0.15.1 (the version Gemara CI uses). Full list in [VERSIONS.md](VERSIONS.md). Times are Cairo time (EET).

Command used for every case (the tutorial's own command):

```bash
cue vet -c -d '#ControlCatalog' github.com/gemaraproj/gemara@v1.6.0 <file>
```

## Summary, ranked

| ID | Severity | Finding | Already reported? |
|---|---|---|---|
| F1 | High | On a fresh checkout of `gemara` with the latest CUE (v0.18.0), `make tidycheck`, `make cuefmtcheck` and `make lintcue` all fail before I change anything. With CUE v0.15.1 all pass. CONTRIBUTING.md does not name a CUE version. | Yes: [gemara#666](https://github.com/gemaraproj/gemara/issues/666). I added the `tidycheck` result as a [comment](https://github.com/gemaraproj/gemara/issues/666#issuecomment-7500798371). |
| F2 | Medium | Duplicate control id gives `conflicting values 1 and 0` with no line in my file | Yes: [gemara#678](https://github.com/gemaraproj/gemara/issues/678) |
| F3 | Medium | A typo in `metadata.type` gives `N errors in empty disjunction` and lists a different artifact type first | Filed: [gemara#685](https://github.com/gemaraproj/gemara/issues/685) |
| F4 | Medium (question) | `gemara-version: "9.9.9"` is accepted without error | Filed as a question: [gemara#686](https://github.com/gemaraproj/gemara/issues/686) |
| F5 | Low | With CUE v0.18.0, a misspelled field gives one extra error that points only into the schema | CUE behaviour; not a Gemara issue |
| F6 | Low | `does not satisfy list.Contains("EXAMPLE.WEB.ACESS")` is hard to read at first | The tutorial explains it |
| F7 | None | Tutorial steps 1 to 4 work exactly as written | |

Already filed by others and not claimed here: [website#79](https://github.com/gemaraproj/website/issues/79) (Go version for `cue@latest`), [website#83](https://github.com/gemaraproj/website/issues/83) (PATH after updating Go), [website#81](https://github.com/gemaraproj/website/issues/81) (guide gaps). I did not hit #79 or #83 because Go and PATH were already set up.

---

## F7. Tutorial steps 1 to 4 (no friction)

- Pasted the YAML from the tutorial page into `my-catalog.yaml`; it is byte-for-byte the same as [cases/00-tutorial-valid.yaml](cases/00-tutorial-valid.yaml).
- Step 2 (valid file): no output, exit code 0, on both CUE versions.
- Step 3 (`ACCESS` changed to `ACESS`): the first line of the error and the last line, `./my-catalog.yaml:27:12`, are the same as in the tutorial. See [outputs/03-F2-group-typo.cue-latest.txt](outputs/03-F2-group-typo.cue-latest.txt). The output is identical on v0.15.1.
- Step 4 (fixed): no output, exit code 0.
- Not timed: the Gemara module was probably already in my CUE cache, so I cannot say how long the first download takes.

## F1. Contributor checks fail on a fresh checkout with latest CUE (high)

- **What I did:** cloned `gemaraproj/gemara` (`main`, `69e5ebc`) and ran the checks from CONTRIBUTING.md, once with each CUE version. Nothing was changed.
- **Expected:** all checks pass on an unchanged `main`.
- **Got, with CUE v0.18.0:**
  - `make cuefmtcheck` exit 2: `old-style alias syntax (=) is not allowed as of language version v0.18.0 ... metadata.cue:51:4` and `:54:4`.
  - `make lintcue` exit 2: `unknown flag: --verbose`.
  - `make tidycheck` exit 2, and it **rewrites `cue.mod/module.cue`** (it adds `language: version: "v0.15.1"` and reformats `source`), so `git status` shows a modified file after a check that should only check.
  - `make test` exit 0.
- **Got, with CUE v0.15.1:** `tidycheck`, `cuefmtcheck`, `lintcue` and `test` all exit 0.
- **Where the version comes from:** `.github/actions/validate-cue/action.yml` (default `v0.15.1`), `.github/workflows/release.yml` (`v0.15.1`), and `cue.mod/module.cue`.
- **Cause (unverified):** the repo targets CUE v0.15.1; the newest CUE removed the old alias syntax and the `--verbose` flag.
- **Prior art:** gemara#666 (`cuefmtcheck`, `lintcue`, and the question of docs or migration). The `tidycheck` result is an addition to it.
- Raw output: [outputs/make/](outputs/make/) (last 8 lines of each run).

## F2. Duplicate control id (medium, already reported)

Case: [cases/08-F8-duplicate-id.yaml](cases/08-F8-duplicate-id.yaml) (second control reuses `EXAMPLE.WEB.CTL01`).

I expected a message naming the duplicate and a line in my file. I got `_uniqueControlIds."EXAMPLE.WEB.CTL01": conflicting values 1 and 0:` followed by three lines inside the schema cache and none in my file. Same on both CUE versions. This is gemara#678, where the maintainers are already comparing fixes, so I did not file it again.

## F3. Typo in `metadata.type` (medium, new)

Case: [cases/05-F5-type-typo.yaml](cases/05-F5-type-typo.yaml) (`type: ControlCatlog`).

- **Expected:** a message saying `ControlCatlog` is not a valid type, ideally pointing at `ControlCatalog`.
- **Got (v0.18.0):** `metadata.type: 2 errors in empty disjunction:` and then `conflicting values "CapabilityCatalog" and "ControlCatlog"` as the first detail, with the schema's own `ControlCatalog` only in the second. With v0.15.1 it says `3 errors` and also lists `GuidanceCatalog`. In both cases the line in my file is shown: `./cases/05-F5-type-typo.yaml:4:9`.
- **Why it matters:** the first thing a newcomer reads is another artifact type, which can look like the wrong type was chosen.
- Raw output: [latest](outputs/05-F5-type-typo.cue-latest.txt), [v0.15.1](outputs/05-F5-type-typo.cue-v0.15.1.txt).
- **Cause (unverified):** `metadata.type` is an enum of artifact types, so CUE reports every branch of the disjunction.

## F4. `gemara-version` accepts any string (medium, question)

Case: [cases/07-F7-bad-version.yaml](cases/07-F7-bad-version.yaml) (`gemara-version: "9.9.9"`).

I expected an error or at least a hint. I got no output and exit code 0 on both CUE versions. In the schema the field is just `string`. It may be intended (the field says which spec version the author followed). It is a question, not a bug report.

## F5. Extra error on a misspelled field with CUE v0.18.0 (low)

Case: [cases/06-F6-field-typo.yaml](cases/06-F6-field-typo.yaml) (`txt:` instead of `text:`).

- v0.15.1 prints one error: `...txt: field not allowed`, with `./cases/06-F6-field-typo.yaml:30:9`.
- v0.18.0 prints two: first `...text: incomplete value string` (it points only into the schema), then the same `field not allowed` error.
- The useful line is there in both. The extra line is CUE's behaviour, not Gemara's, so I am not reporting it to Gemara.

## F6. `list.Contains` wording (low)

`does not satisfy list.Contains("EXAMPLE.WEB.ACESS")` reads as if the list must contain the typo. It is correct, and the tutorial explains how to read it from the outside in. Informational.
