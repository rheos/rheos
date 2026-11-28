# Robin Goodwin

I'm a senior full-stack developer based in British Columbia, Canada, and the founder of [Novadiem Studio](https://novadiem.com). I build production web applications and tools for agent-assisted work.

I've worked in software for more than 25 years and was the first developer on MyFonts.com. I design systems, write code and keep them running.

## Selected work

### rheoStream

rheoStream keeps my work records and agent memory in one self-hosted system. Recallatron holds persistent memory, Relationships keeps shared contact records, Leads tracks opportunities, Current tracks work, and Finance keeps a personal ledger. All five modules are implemented; I use Current as my daily work queue.

Each workspace has its own Postgres database. Web and MCP clients use the same permission checks, and background jobs have persistent status records and retry support. The reference instance is live, with current limits documented in the repository.

[Code and status](https://github.com/rheos/rheostream) · [Architecture tour](https://github.com/rheos/rheostream/blob/main/docs/architecture/code-tour.md) · [Design explainer](https://youtu.be/pFBLNHC59XU)

### The Bureau

I use The Bureau to coordinate agents on studio projects. Specialists work in separate contexts. Reviewers get the files they need without the conversation that produced them, and checks tie each response to specific file versions. Decisions and handoffs stay on disk so interrupted work can resume.

It's published for inspection, with its review limits documented in the repository. It has no open-source license and is not a supported self-serve product.

[Code and workflow](https://github.com/Novadiem-Studio/bureau) · [Review tour](https://github.com/Novadiem-Studio/bureau/blob/main/docs/checkpoint-review-tour.md) · [Case study](https://novadiem.com/work-bureau)

### Nutrifax

Production software that turns recipes into Canadian nutrition labels using government nutrient data. I designed and built the application, including the calculation pipeline, PDF generation and subscription billing.

[Product](https://nutrifax.app) · [Case study](https://novadiem.com/work-nutrifax)

### GrowOperative and FOAF

A local-food exchange using trusted relationships and mutual credit. I designed the original system and led the early development team. Later, I took over the development work and rebuilt the platform. The FOAF Ruby service implements the credit ledger; the broader protocol remains in development.

[Product](https://growoperative.app) · [Application code](https://github.com/rheos/growoperative-api) · [Protocol code](https://github.com/FOAF-Foundation/foaf-protocol-ruby) · [Case study](https://novadiem.com/work-growoperative)

## Smaller tools

- [M.O.T.](https://github.com/rheos/mot) was my operations desk before rheoStream. Retired in November 2026; the code remains available for inspection.
- [gsc-mcp](https://github.com/rheos/gsc-mcp) gives agents read-only access to Google Search Console analytics and URL inspection.

## Working stack

Python, TypeScript, Ruby, Next.js, React Native, FastAPI, Rails, MySQL, PostgreSQL, SQLite, Docker, AWS and Linux.

## Work with me

[More work and case studies](https://novadiem.com/work) · [Contact](https://novadiem.com/contact)
