---
name: knowledge-base
description: >-
  Sets up and maintains a private markdown knowledge base with a map page,
  topic folders, cost tables, and a docs folder. Use when the user asks to
  start a knowledge base or wiki, record costs, quotes, or project documents,
  or file a source document onto an existing knowledge-base page.
---

# Knowledge base

One private git repo per subject. A property, a house, and an app each get their own repo. The repo holds the pages and the source files that are safe to keep. Identity documents stay out.

## Shape

```
wiki/<Subject>.md          # map
wiki/<topic>/<page>.md
docs/<kind>/               # source files, linked from the page they belong to
```

Create the map and the topic folders the user names. Add a page when it has a job. Do not add empty pages for work that has not started. List that later work on the map instead.

Use the real name of the record. A municipal bill is a municipal account. Property rates are one charge on it.

Link pages with relative markdown links, and link each page back to the map.

Git does not store an empty folder. A `.gitkeep` holds a folder until the first real file arrives, then remove the placeholder.

## Map page

```markdown
# <Subject>

<One sentence on what this record is for.>

## Where things stand

<Current state in a few lines.>

## <Topic>

- [<Page>](<topic>/<page>.md) <what the page records.>
```

## Costs

Write amounts in a markdown table on the page they belong to. A total is a number typed on the page. Changing a row does not change the total until it is edited.

A cost line is money the user has paid. A fee added to a loan is not a payment. Record it with the loan, and leave it out of the paid total.

## Documents

Keep in `docs/` and link from the page: municipal accounts, quotes, invoices, plans, and fee accounts already paid.

Keep out of the repo: title deeds, loan agreements, bond statements, identity documents, FICA packs, and debit-order mandates. Put the useful facts on the wiki page instead.

Never write an identity number into a page. Do not commit a source file that was supposed to stay out.

## From a source document

1. Read the document. If it is a scan, render the pages and read those.
2. Update the page the document belongs to. Leave fields blank when the document does not answer them.
3. If the user corrects a figure, the correction wins. Say so when it differs from the document.
4. Save an allowed file under `docs/<kind>/` and link it from the page. Do not save an excluded file into the repo.
