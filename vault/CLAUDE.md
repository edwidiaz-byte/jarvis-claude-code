# CLAUDE.md — how to work in this vault

This is an Obsidian vault for a small automation agency. Every `.md` file is one
note; `[[wikilinks]]` connect them. The JARVIS HUD also reads this folder and draws
each note as a graph node and each wikilink as an edge, so broken structure shows
up as broken graph. Keep notes short, factual and linked.

## Note format

Every note has this shape. Do not deviate from it.

```markdown
---
type: <one of the types below>
updated: YYYY-MM-DD
---

# <Title — must match the filename without .md>

One to three sentences of plain prose. Facts, not filler.

[[Link one]] [[Link two]]
```

- Frontmatter is required: `type` and `updated`, nothing else unless asked.
- `updated` is today's date whenever you create or meaningfully edit a note.
- The H1 title is identical to the filename.
- Links go on the last line, space-separated. Inline links in the prose are fine
  too (e.g. "Won through [[Outbound campaign]]").
- Every new note links to at least one existing note. No orphans.

## Types and naming

| type | filename pattern | example | must link to |
|---|---|---|---|
| client | `<Company>` | `Halden Physio` | how they were won, relevant concepts |
| person | `<Full Name>` | `Yasmin Choudhury` | their company |
| project | `<Client short name> <thing>` | `Filect billing sync` | the client, the SOP used |
| call | `Call — <Client> <kind> <NN>` | `Call — Fairview Dental discovery 02` | client, people on the call, call kind |
| proposal | `Proposal — <Client>` | `Proposal — Filect` | client, package, pricing concept |
| invoice | `Invoice <NNNN> — <Client>` | `Invoice 2610 — Filect` | client, `SOP — Invoicing` |
| sop | `SOP — <Process>` | `SOP — Outbound` | components or packs it uses |
| brief | `Brief — <Name>` | `Brief — Growth package` | what it scopes |
| campaign | `Campaign — <Name>` | `Campaign — August outbound` | the motion it belongs to |
| concept | `<Idea>` | `Fixed price` | related concepts |
| note | `Note <NN> — <topic>` | `Note 08 — pricing` | what it is about |

- Call kinds in use: discovery, kickoff, technical, handover.
- Numbers are zero-padded two digits (`02`, `15`). Invoice numbers keep
  incrementing. Check the highest existing number before creating a new one.
- Use an em dash `—` with spaces in titles, never a hyphen.
- Money is written `EUR 6200`, no symbols or thousands separators.

## How to work

- **Search before creating.** Before making a note, check whether it already
  exists under a slightly different name. Update instead of duplicating.
- **Link to what exists.** Only add a wikilink to a note that exists, or create
  the target note in the same change. A dangling link is a bug.
- **Use the house rules in the concept notes.** E.g. `[[Fixed price]]`: we never
  bill hourly. `[[Pricing floor]]`, `[[Margin model]]` and `[[Scope creep]]` say
  how to price and scope. Read them before writing proposals or briefs.
- **Follow the SOPs.** When asked to do something an `SOP — …` note covers, read
  that SOP first and follow its steps.
- **Answer from the vault.** When asked a question, cite the notes you used as
  wikilinks. If the vault does not say, say so; do not invent clients, numbers
  or dates.

## Do not

- Delete or rename notes without asking. Renaming breaks every link to the note.
- Add tags, emoji, callouts or extra frontmatter fields unless asked.
- Put notes in subfolders. The vault is flat.
- Edit `.obsidian/`. It is Obsidian's own config.
- Treat this file as a note: it has no `type` and should not be linked to.
