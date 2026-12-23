# Study notes

Our research notes on the material this fork takes from its parent, [namnc/crypto-notes](https://github.com/namnc/crypto-notes). They live only on the `study` branch.

- `main` follows the parent. Nothing of ours goes there.
- `notes/` and `tools/` are the parent's. Read them here, but don't edit them on this branch.
- `study-notes/` is ours. Keeping to it lets `main` merge in without conflicts.

## Adding a note

Write one file per parent note, under the same name: `study-notes/000013-pq-vrf.md` is about `notes/000013-pq-vrf`. Something that spans several notes gets a plain topic name, such as `study-notes/lattice-assumptions.md`. Start from this, and add a row to the index:

```markdown
# <title>

Source: [notes/<name>](../notes/<name>/README.md), read at commit <hash>

## What it claims
## What we checked
## Open questions
## References
```

The commit matters because the parent may change a note after we have read it. This shows what has changed since:

```bash
git diff <hash> main -- notes/<name>
```

Keep the parent's claims apart from what we have checked ourselves.

## Taking updates from the parent

Sync `main` with the parent on GitHub ("Sync fork"), then:

```bash
git fetch origin main && git switch study && git merge origin/main
```

## Index

| Note | Source | Read at | Status |
|---|---|---|---|
