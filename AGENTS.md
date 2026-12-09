# AGENTS.md

Guidance for AI agents working in this repository.

## Source of truth

[README.md](README.md) is the source of truth for the RFC process: when an
RFC is needed, what it contains, how it is written, discussed, approved and
numbered. Read it before doing any work here, and follow it.

This file does not repeat the rules of the README, so that they cannot
drift apart. If this file and the README ever disagree, the README wins.
If the README changes, follow the new version.

## What to check

Before writing, editing or reviewing an RFC, check it against these
sections of the README:

- [When you need an RFC](README.md#when-you-need-an-rfc): the change
  really needs an RFC, and is not a bug.
- [What an RFC contains](README.md#what-an-rfc-contains): the sections,
  their order, which ones are required, the casing of titles and the
  wrapping of the text.
- [The process](README.md#the-process): the name of the branch and of
  the file, the title and the label of the pull request, and how the file
  is renamed once the RFC is approved.
- [Changing an approved RFC](README.md#changing-an-approved-rfc): whether
  a change to an approved RFC is a small correction or needs a new RFC.
- [Commit messages](README.md#commit-messages): the type and scope of
  each commit.

## Working rules

- Do not invent rules that are not in the README. When the README does not
  cover a case, ask the user.
- Every RFC merged into `text/` is approved. In an approved RFC, only fix
  small mistakes, such as typos or broken links. Never change its design,
  not even to match how it was implemented: a new design needs a new RFC.
  See [Changing an approved RFC](README.md#changing-an-approved-rfc).
- Write every change to the RFC process in the README, never only in this
  file.
- After changing the README, check the links in this file: if a section
  they point to was renamed or removed, update them.
