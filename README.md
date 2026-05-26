# llms.txt examples

**Reference `llms.txt` patterns and an annotated template, by business type. Copy-ready.**

`llms.txt` is a plain-Markdown file served at the root of a domain (`https://example.com/llms.txt`) that gives large language models a curated, machine-readable map of a site: what the organization does, which pages matter, and where the authoritative answers live. It is to AI systems roughly what `robots.txt` is to crawlers and `sitemap.xml` is to indexers — a small, cheap file that removes ambiguity about what your site is and what it wants read.

This repository is maintained by [Answerability](https://answerability.ai), an independent research practice studying how AI search systems retrieve, trust, and cite companies. In our framework, a correct `llms.txt` is a **Retrieval** signal — necessary hygiene, cheap to do, and worth doing before more expensive work. It does not by itself make a source trusted; it removes a way to be misread.

---

## The convention

The format follows the [llms.txt proposal](https://llmstxt.org). It is ordinary Markdown, parsed top to bottom:

```markdown
# Project / company name

> A one-paragraph summary an LLM can lift verbatim. Say what you do and for whom.

Optional free prose giving context, scope, and any framing an LLM should carry.

## Section heading

- [Page name](https://example.com/page): one line on what the page contains and when to use it.
- [Another page](https://example.com/other): one line of context.

## Optional

- [Lower-priority page](https://example.com/extra): context. Items under "Optional" can be skipped if the model is working within a tight context budget.
```

Rules that matter in practice:

| Element | Why it matters |
|---|---|
| **`# H1` once** | The canonical name of the entity. Use it consistently with your schema.org `name`. |
| **`>` blockquote summary** | The single most-lifted block. Write it as a clean, self-contained sentence or two — what you do, for whom — not a tagline. |
| **Absolute URLs** | Models and crawlers may read the file out of context; relative links are ambiguous. |
| **One line of context per link** | Tell the model *when* a page is the right source, not just that it exists. |
| **`## Optional` section** | A documented signal that these links are lower priority and safe to drop under context pressure. |
| **Consistent terminology** | Use the same noun for the same concept here as on the pages themselves. |

---

## What this repository contains

| File | Use it when |
|---|---|
| [`TEMPLATE.llms.txt`](TEMPLATE.llms.txt) | Starting from scratch — annotated, fill-in-the-blanks. |
| [`examples/professional-services.llms.txt`](examples/professional-services.llms.txt) | Consulting, advisory, law, accounting, research practices. |
| [`examples/b2b-saas.llms.txt`](examples/b2b-saas.llms.txt) | Software products with docs, pricing, and comparison pages. |
| [`examples/ecommerce-dtc.llms.txt`](examples/ecommerce-dtc.llms.txt) | Direct-to-consumer brands and online stores. |
| [`examples/local-service.llms.txt`](examples/local-service.llms.txt) | Location-based service businesses. |

Each example is realistic but fictional. Copy one, replace the content, and serve it at `/llms.txt`.

---

## How to deploy

1. Fill in a copy of the template or an example.
2. Save it as `llms.txt` at your web root, served as `text/plain` or `text/markdown` at `https://yourdomain.com/llms.txt`.
3. Keep it current — stale links are worse than absent ones. Treat it like `sitemap.xml`: update it when the site's authoritative pages change.
4. Optionally add a longer `llms-full.txt` containing the full text of key pages, for models that fetch it.

---

## What `llms.txt` is *not*

- **Not a ranking lever.** It clarifies what your site is; it does not make engines trust or cite you. That is the work of the Content and Trust pillars.
- **Not a substitute for crawlable HTML.** If your pages require JavaScript to render their content, a tidy `llms.txt` will not save them — fix the rendering first.
- **Not a standard yet.** It is an emerging convention with growing but incomplete adoption. Implement it because it is cheap and removes ambiguity, not because every engine reads it today.

---

*Maintained by [Answerability](https://answerability.ai). Examples released under the [MIT License](LICENSE) — copy freely. The `llms.txt` convention is proposed at [llmstxt.org](https://llmstxt.org); see also our [framework](https://github.com/answerability/answerability-framework). Corrections welcome via issues.*
