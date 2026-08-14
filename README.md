# SpecTriad specification bundles

This repository holds accepted SpecTriad specification bundles: executable
property-based-test (PBT) specifications of individual compiler
transformations, derived independently from documentation, implementation,
and repository examples, together with the evidence needed to replay them.

## Layout

```
units/<unit-id>/
  spec/                 structured NL statements, input grammars, and
                        input/output constraints, one column per source
  pbt-provenance.json   per-property source-statement and code-under-test
                        links with content hashes (when the exporting
                        workspace recorded them)
  intent-freeze.json    the write-once documentation-intent snapshot taken
                        before the authoring agent saw any compiler output
                        (when the exporting workspace recorded one)
  seeds/corpus.json     the frozen seed corpus: per seed, the generating
                        source column, the recorded acceptance verdict, and
                        the input content hash
  manifest.json         unit id, spec hash, subject source revision, target
                        runtime version, and the exporting workspace identity
```

## Provenance rules

* Every seed record is read out of a recorded target-run event log whose
  events carry the exact `spec_hash` in `manifest.json`. Seed corpora are
  never produced by re-running the compiler at export time.
* Each source column's spec states only what that source states; input
  constraint rules are verbatim excerpts of their grammar.
* `manifest.json` names the declared subject source revision the PBTs were
  generated from. Replays against a different revision are measurements of
  that other revision, not of this bundle's provenance.

## Acceptance

Exports arrive as `export/<unit>-<spec-hash-prefix>` branches with an open
pull request. Merging the PR into `main` is the maintainer acceptance step:
the `main` commit SHA is the bundle revision that observatory reports cite.
An export whose exact spec hash is already on `main`, or already on an open
export branch, is a no-op.
