# This is a patch-holding fork of go-mysql-server

[links-issue-tracker](https://github.com/promptctl/links-issue-tracker) — the
`lit` CLI — embeds Dolt, which embeds go-mysql-server. This fork is where `lit`'s
patches to go-mysql-server live. It is not a competing project and not a rewrite:
everything here except this file is
[dolthub/go-mysql-server](https://github.com/dolthub/go-mysql-server)'s work,
under its own Apache-2.0 license.

**Branch `lit` is the branch `lit` builds against.** `main` tracks upstream and
carries no patches.

**As of this commit the fork carries no patch to upstream code.** It was created
ahead of the work that needs it, because a patch has to have somewhere to land
before it can be written. Until then, branch `lit` is upstream commit
`0986a7fcf0fe` plus this file.

**The patch ledger and the rebase procedure live in the `lit` repo**, next to
the `go.mod` `replace` directive that consumes them:
**[FORKS.md](https://github.com/promptctl/links-issue-tracker/blob/master/FORKS.md)**.
That file is authoritative. It records what each patch changes, why it exists,
what would let it be dropped, how to rebase this fork onto a newer upstream, and
the check that proves a rebase did not quietly reintroduce a copyleft
dependency. Deliberately none of that is repeated here — one copy cannot go
stale against another.

## License and modification notices

`LICENSE` is upstream's, unmodified. Apache-2.0 section 4(b) requires modified
files to carry prominent notice that they changed; this fork modifies no
upstream file yet, so no such notice exists yet. When one lands, it goes
directly under that file's upstream copyright header and points at the ledger.
Upstream ships no `NOTICE` file, so there is none to carry forward.
