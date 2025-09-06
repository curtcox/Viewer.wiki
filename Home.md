This repo is a place to explore the idea of hashes as pointers to content that can be shared and used to make more content.

```mermaid
graph TD

hash --> page --> server --> hash
```

Which is to say that pages can be used to produce more pages and not that they know or predetermine what pages they will be used to produce.
They can, however, point to past pages. Pointing to an immediate predecessor is a really useful thing.
Failing that, there is no reliable way to determine how a page was produced.

```mermaid
graph TD

page --> a[-1] --> b[-2] --> c[-3]
```

Strictly speaking, there is no reliable way to determine origin at all.
Claims of origin are just claims, albeit immutable ones.
