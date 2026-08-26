# Editorial guidance for writing these skills

These skills describe how to build an App Connect connector for *any* CRM. Every
skill in this set is read and applied across wildly different target CRMs — a
helpdesk, a legal practice-management system, an ATS, a CRM proper. Vocabulary and
examples that feel like "just an example" while writing a skill have a way of
leaking into generated code for an unrelated connector, because the model pattern-
matches on whichever concrete noun appears most often or most recently in the
skill text it just read.

This happened once already: Bullhorn's ATS-specific term "candidate" leaked into
generated source for a connector that had nothing to do with recruiting, because
it was the dominant (and in one case the *only*) worked example in
`appconnect-custom-fields`. That specific instance is fixed, but the underlying
cause — one vendor's vocabulary standing in for "the general case" — is systemic
and will keep recurring unless every skill follows the same rule below.

## The rule

**Any worked example that uses a real CRM's vocabulary or field names must be
paired with at least one contrasting example from a different CRM, in the same
paragraph or list.** Never let a single vendor's term be the only illustration of
a general concept — a reader (human or model) should not be able to tell which of
the two-plus examples is "the real one" and which is "just an example," because
neither is privileged.

Concretely:

- When explaining a *general* mechanism (e.g. "a field whose options vary by
  account, not by contact"), state the mechanism in CRM-neutral language first,
  then point to one or more named examples — don't let the named example's
  vocabulary substitute for the neutral description.
- When enumerating a category of related-record types (deal / matter / ticket /
  opportunity / candidate-record / etc.), always give the full enumeration, not
  just whichever one the most recent reference implementation happens to use.
- Vendor-specific field/entity names (`candidateReference`, `noteActions`,
  `billableStatus`, etc.) belong in a clearly labeled "Reference patterns" /
  "Shipped examples" section, not woven into the main instructional prose that
  explains *how to think about the problem*. A reader following the main flow
  should be able to skip the reference section entirely and still understand
  what to do for their own CRM.
- Rotate which CRM is used as the "default" illustrative example across a skill
  set. If Zendesk (or any one vendor) is the only worked example in every step of
  a skill, that's a smell even if each individual mention is harmless — add a
  second, contrasting vendor to at least one of those steps.
- This applies to code snippets too: a snippet with real field names from one
  connector's source should be labeled with that connector's name in the same
  breath, and, where practical, followed by a one-line note on what the
  equivalent would look like for a differently-shaped CRM.

## Why this is worth a written rule instead of a one-off fix

Fixing each leak after the fact treats the symptom. The root cause is that
these skills are, by design, full of concrete CRM examples (that's what makes
them useful), and concreteness is exactly what makes a single term "sticky"
enough to bleed into unrelated output. A skill-authoring rule that forces
*plurality* of examples wherever a vendor-specific term appears is cheap to
apply and directly targets the mechanism, not just this incident.

## When adding or editing a skill

Before merging a change to any `SKILL.md` in `skills/`, check:

1. Does every vendor-specific term appear alongside at least one contrasting
   vendor's equivalent, in the same list or paragraph?
2. Is vendor-specific vocabulary confined to a labeled reference/example section
   wherever the surrounding prose is explaining a general mechanism?
3. If you grep the file for the CRM name you used most, does it dominate the
   file? If one vendor accounts for most of the concrete examples, add a second.
