This repo is a place to explore the idea of [[hashes as pointers]] to content that can be shared and used to make more content.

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

# Motivation
There are three basic problems with the current friendly web UI (ChatGPT/Claude/Gemini) that I'm trying to solve here:
- It doesn't necessarily give users a way of publishing conversations. When it does, it doesn't offer any promise of durability. I want to be able to publish conversations and know they will be there for years.
- Tool use can be like cooking with boxing gloves. This is especially true when doing things like image generation where a model is constructing a prompt for another model to produce an image. Being able to see and tweak the inner conversation would be really helpful.
- Vendors only support easily mixing and matching at the API level. At the web UI chat level they have limited to no support for each other.
- This is my take on the Unix philosophy applied to URLs having the potential to be small programs that can be easily shared and recomposed as needed.

# See
- [[Ideas]]
- [[Patterns]]