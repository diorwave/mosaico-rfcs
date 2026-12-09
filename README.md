# Mosaico RFCs

> [!WARNING]
> The RFC process is at an early stage and not stable yet. The way RFCs are
> written, discussed and approved may change.

An RFC (*request for comments*) is a high-level design of a change to
[Mosaico](https://github.com/mosaico-labs/mosaico): the problem it solves,
how it works, its drawbacks and the questions still open.

This repository is where those designs are written and discussed. Everyone
can contribute to a design while it is open: comment on it, question it, or
propose changes to it, until it reaches a shape the maintainers agree on.

Once approved, an RFC becomes an **issue** in the Mosaico repository. To
make the development easier, the RFC can be split into parts, each one a
**sub-issue** of that issue. Each sub-issue is implemented by a single
**pull request**, as the Mosaico [contribution guidelines][contributing]
describe. Instead, when the RFC is not split, a single pull request
implements the issue. See [From an RFC to the code][to-code] for the
details.

## Why RFCs

When a design is too large for a single issue, splitting it across many
issues makes it hard to see as a whole.
RFCs keep these large designs written down, each in a single document:

- **They track how the designs of Mosaico evolve.** Each RFC records a
  design, the alternatives considered and the reasons for the choices
  made. A new RFC that changes an old design shows what changed and why.
- **They are always in one place.** Anyone can read the approved designs
  of Mosaico in this repository, without searching through many issues
  and pull requests.

## When you need an RFC

Most changes do not need an RFC: they can start directly with an
[issue][issues] in the Mosaico repository.

Write an RFC when the design matches at least one of these cases:

- It spans several parts of Mosaico at once, such as the Python SDK, the
  protocol, `mosaicod`, the store and the database.
- It changes a single component of Mosaico considerably, for example a
  new serialization format, a new layout of the store, or a new database
  schema.
- It is too long or too complex for a single issue, which must stay as
  short as possible.
- It needs many issues just to explain the idea, without ever talking
  about the code.

If your idea is big and complex, takes a lot of text to explain, and you
are not sure whether its whole design is reasonable or fits Mosaico, write
an RFC, so that the maintainers can help you shape the design as a whole.

If your idea is a feature that can be explained in a short and clear way,
and it stands alone without affecting other parts of Mosaico, open an
[issue][issues] in the Mosaico repository instead.

**Bugs must never be turned into an RFC: always report them as an
[issue][issues].**

## What an RFC contains

An RFC should be understandable by someone who does not know the code.
Write its sections in the order listed below. The sections marked as
(required) **must** be in every RFC. The others can be added only when the
RFC needs them:

- **Summary** (required): a short description of what the change adds,
  why, and how it works at a high level, so that a reader gets the idea
  without reading the rest of the RFC.
- **Glossary**: the technical terms of the RFC that a reader may not
  know, each explained in simple words.
- **Motivation** (required): the problem it solves, and who is affected by it.
- **Design** (required): how it works, across the parts of Mosaico it
  touches. Explain the new concepts, the data that changes (for example
  ontologies, serialization formats, store layout, database) and the
  components involved. Use diagrams only when they make the design clearer
  than text.
- **Drawbacks** (required): why we should *not* do this.
- **Alternatives** (required): the other designs considered, each
  described in short, without discussing them in depth. An alternative
  worth considering becomes a new RFC.
- **Out of Scope**: the related questions this RFC leaves unanswered,
  because they depend on decisions taken elsewhere. Separate RFCs answer
  them, so these questions do not block the approval of this RFC.
- **Open Questions** (required): what is still to be decided. Write each
  one as a **Question:**, followed by a **Proposal:** when there is one.
  These questions are about the design, so they must be answered before
  the RFC is approved.
- **Implementation Questions**: the questions that can only be answered
  by measuring or testing the implementation, or whose answer does not
  change the design of the RFC. Write them in the same format as the Open
  Questions. Unlike the Open Questions, they do not block the approval of
  the RFC. Each one is answered during the implementation, in the sub-issue
  of the part it belongs to, or in the issue of the RFC when it is not
  split.
- **Implementation Parts**: when the RFC is split into parts, a short
  description of each part and the parts it depends on. Each part becomes
  a sub-issue of the issue of the RFC.

Write the title of the RFC and the names of these sections in title case,
for example `## Open Questions`, and the names of their subsections in
sentence case, for example `### The video`. Wrap the text at 79 columns,
so that it reads well both in an editor and on GitHub.

## The process

Each RFC is written and discussed in a pull request to this repository.

> [!NOTE]
> A pull request marked as **draft** contains an RFC that is still being
> written. Comments on a draft pull request are ignored: wait until it is
> marked as ready for review.

To write an RFC, follow these steps:

1. Fork this repository, create a branch named `my-feature`, and add a
   file `text/0000-my-feature.md`, where `my-feature` is a short,
   descriptive name of the RFC.
2. Write the RFC. Be honest about the drawbacks and the alternatives: an
   RFC that hides them is harder to accept.
3. Open a pull request:
   - Name it `docs(rfc): add <title>`, where `<title>` is the title of the
     RFC, for example `docs(rfc): add My Feature`. See
     [Commit messages](#commit-messages).
   - Do not add the `rfc` label yourself: a workflow adds it because the
     title starts with `docs(rfc)`.
4. Everyone can comment on the pull request, and suggest changes to the
   text. A maintainer drives the review.
5. Address the comments by pushing new commits to the pull request. Do not
   squash or rebase them, so the history of the review stays readable.
   If some changes are talked about in an external context, such as a call
   or a chat, integrate what was said there into the appropriate sections
   of the RFC. When an open question is answered, write the answer in the
   RFC. If a question can only be answered during the implementation, for
   example by measuring something, move it to the **Implementation
   Questions** section.
6. The RFC must be approved by at least **two people: a maintainer and an
   RFC approver**. The RFC approvers are listed in
   [`.github/CODEOWNERS`](.github/CODEOWNERS).
   - **An author who is also a maintainer or an RFC approver cannot approve
     their own RFC.**
   - **An RFC with open questions about the design cannot be approved.**

   Once approved, rename the file with the number that follows the last RFC
   in `text/`: for example, if `text/0001-*.md` and `text/0002-*.md`
   already exist, rename it to `text/0003-my-feature.md`. Then the pull
   request is merged. Maintainers can instead close it when the RFC is
   rejected, or add the `postponed` label to it when the RFC is postponed.

## Postponed RFCs

An RFC is postponed when it is a good idea, but it cannot be done now: the
project has other priorities, or the design depends on something not
decided yet.

A postponed RFC is not rejected: its pull request stays open, with the
`postponed` label. When the RFC can go ahead, explain why in a comment,
and a maintainer removes the label.

## From an RFC to the code

When an RFC is approved, it means the maintainers agree with its design. This
does not mean it will be implemented right away, or exactly as written.

> [!IMPORTANT]
> The author of an RFC is not obliged to implement the RFC. Any other
> contributor can open the issue associated with the RFC, and other
> contributors as well can open the pull request for the issue.

To implement an approved RFC:

1. **Open an issue for the RFC**, in the [Mosaico repository][issues].
   In its description, link the RFC, for example:

   ```markdown
   Designed in [RFC 0003](https://github.com/mosaico-labs/rfcs/blob/main/text/0003-my-feature.md).
   ```

2. **Add the sub-issues**:
   - If the RFC has an **Implementation Parts** section, you **must** add a
     sub-issue to the issue for each part listed there.
   - If the RFC has no **Implementation Parts** section, you do not have to
     add sub-issues, but you can always decide to add them if splitting the
     work makes it easier to implement the RFC.

   In each sub-issue, link the sections of the RFC the part comes from,
   describe how you plan to implement it, and answer the **Implementation
   Questions** of the part. When there are no sub-issues, do all this in
   the issue itself.

3. **Follow the [contribution guidelines][contributing]** of the Mosaico
   repository from there: each sub-issue is solved by a single pull
   request. When there are no sub-issues, a single pull request solves the
   issue itself.

## Changing an approved RFC

- An approved RFC changes rarely. Small corrections can be made with a
  pull request to this repository, but a substantial change needs a new
  RFC.
- While implementing, some details may turn out different from the RFC.
  Explain the differences in the issues or the pull requests of the
  Mosaico repository. If they completely change the design, write a new
  RFC. The old one is not modified, so it records the design as it was
  when it was approved.

## Commit messages

Commits follow the [Conventional Commits](https://www.conventionalcommits.org)
format. Once approved, the pull request of an RFC is squash-merged, and its
title becomes the commit message. So write the title of the pull request
following these rules:

- `docs(rfc)`: the commit that merges a pull request containing a new RFC.
  The scope `rfc` must be used only for a new RFC. Here an example:
  `docs(rfc): add My Feature`.
- `docs`: a commit that changes an approved RFC, for example
  `docs: fix a broken link in My Feature`.
- `chore`: a commit that changes the settings of the repository, such as
  the code owners or the license, for example `chore: add code owners`.
- `ci`: a commit that changes the GitHub workflows, for example
  `ci: check the title of pull requests`.

In the title, the text after the colon starts with a lowercase letter and
does not end with a period: write `docs: fix a broken link`, not
`docs: Fix a broken link.`

When a pull request is opened, or its title is edited, a workflow checks
the title and adds a label to the pull request:

- `docs(rfc)` adds the `rfc` label.
- `docs` adds the `documentation` label.
- `chore` and `ci` add no label.

## Credits

This process is adapted from the
[Rust RFC process](https://github.com/rust-lang/rfcs).

## License

Like Mosaico, the content of this repository is licensed under the
[Apache License, Version 2.0](LICENSE).

[to-code]: #from-an-rfc-to-the-code
[issues]: https://github.com/mosaico-labs/mosaico/issues
[contributing]: https://github.com/mosaico-labs/mosaico/blob/main/CONTRIBUTING.md
