# Spec-only unit

This unit's specification is derived from DOCUMENTATION ALONE. There is
no source axis: no per-source columns, no per-source grammars, and
nothing in this tree is a diff between sources.

```
spec/structured_nl.yaml   one flat `statements:` list. Each statement
                          carries the documentation `path` it restates
                          and the VERBATIM `source_quote` from that
                          file, which is what links it to its passage
                          by identity rather than by permalink
spec/base.pg              shared IR well-formedness fragments, never
                          run alone
spec/gen/<statement>.pg   one generator per formalized INPUT statement,
                          compiled as its own file composed with
                          `base.pg`; `baseline.pg` is the default an
                          output statement gets when its property
                          constrains every input
spec/input_constraints.yaml   flat `constraints:`; each `rule` is a
                          verbatim excerpt of ITS statement's generator
spec/output_spec.yaml     flat `constraints:`; each property names the
                          one statement it formalizes, and that
                          statement names the generator it is checked on
```

Every statement is formalized exactly once — by one generator
constraint (input side) or one property (output side) — or it records
`status: unformalized` with its reason and flows into spec-gap review.
A property is checked only on the generator its statement names, so an
execution count for one property is a count of runs that property
actually claimed something about.
