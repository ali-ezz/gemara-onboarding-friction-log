# Gemara onboarding friction log

One newcomer's log of the [Gemara first tutorial](https://gemara.openssf.org/tutorials/first-control-catalog/) and the usual first-contribution checks of [gemaraproj/gemara](https://github.com/gemaraproj/gemara). I ran it on **8 December 2026** (Cairo, about 02:30 to 03:00).

It is a log, not a fix list. Everything in it was run on that day, and the exact output is in [`outputs/`](outputs/). Where something may be intended, I wrote it as a question.

## What is in here

| Path | What |
|---|---|
| [`LOG.md`](LOG.md) | The findings, ranked by severity, each with the command, what I expected and what I got |
| [`cases/`](cases/) | The tutorial file and five small variants, each with one change |
| [`outputs/`](outputs/) | Raw output of every case with both CUE versions, and of the `make` checks |
| [`VERSIONS.md`](VERSIONS.md) | Tool versions and commits used |

## Run it yourself

```bash
go install cuelang.org/go/cmd/cue@latest
for f in cases/*.yaml; do
  echo "--- $f"
  cue vet -c -d '#ControlCatalog' github.com/gemaraproj/gemara@v1.6.0 "$f"; echo "exit code: $?"
done
```

To compare with the CUE version the Gemara CI uses:

```bash
GOBIN="$PWD/bin-v0.15.1" go install cuelang.org/go/cmd/cue@v0.15.1
./bin-v0.15.1/cue version
```

## Not covered

gemara-mcp, grcli, the go-gemara OSCAL export, the how-to guides, Windows, and a first-ever install on a clean machine (my Go and CUE module caches already existed, so I did not time the first download).

## Licence

MIT, see [LICENSE](LICENSE).
