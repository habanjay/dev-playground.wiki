---
name: wiki-page-format
description: Convert an attached Markdown article into a polished, discoverable page in this repository's technical wiki. Use when creating or updating a wiki article from draft, demo, transcript, or source material.
---

# Format a Wiki Page

Apply this workflow every time this skill is invoked. Turn the supplied Markdown source into a finished article that fits this repository's wiki. Make the changes in the repository; do not return only a proposed rewrite.

## Invocation

At the start of each invocation, say: "I'm using wiki-page-format skill."

## Workflow

1. Identify the source article and its topic. Inspect the repository's existing wiki pages, navigation files, and asset conventions before editing. Use pages such as `Prototype`, `Behavioral-Patterns`, and `Creational-Patterns` as style references when relevant.
2. Determine the appropriate article filename and topic family. Check whether the page already exists so you update it rather than create a duplicate.
3. Rewrite the article as professional, neutral technical prose. Remove demo labels, placeholder story labels, narrator or speaker references, event/classroom framing, and other created-for-demo wording.
4. Organize the article using the repository's conventions:
   - A clear title prefixed by an appropriate emoji or icon.
   - A concise introduction or intent.
   - A realistic real-world scenario.
   - A code example when the subject involves code.
   - A practical explanation appropriate to the topic.
5. Include at least one visual icon and one Markdown image block. Use an existing relevant asset when available; otherwise add or reference an appropriate asset using the repository's established asset path and naming conventions. Do not leave a broken or merely illustrative image path.
6. Add concise links to relevant existing wiki articles and update the repository navigation so the new page is discoverable.
7. Verify links, image paths, formatting, and that edits are limited to the article, relevant navigation, and necessary assets.

## Content requirements

- Use a concrete, broadly understandable domain scenario, such as restaurant ordering, e-commerce checkout, company onboarding, healthcare appointments, or logistics tracking.
- Keep examples realistic and use domain or team names rather than invented personal names.
- Preserve the wiki's Markdown conventions, including headings, bold text, code fences, badges, emojis, and related-page references.
- Write a technical wiki article, not a walkthrough of a presentation or transcript.
- Avoid duplicating entire sections from related pages; add concise context and cross-links instead.

## Navigation and related pages

Update the applicable files and pages, not every file in each list:

- Add the article to [`_Sidebar.md`](_Sidebar) and [`_Footer.md`](_Footer) where appropriate.
- For design-pattern articles, add links to the relevant pattern group landing page and related pattern pages. For example, creational topics may relate to `Singleton`, `Factory`, `Abstract-Factory`, `Builder`, or `Prototype`; behavioral topics may relate to `Strategy`, `Command`, `Observer`, or `Mediator`.
- For EF Core, database, persistence, or data-access topics, update the relevant pages among `EF-Core-Overview`, `Data-Persistence`, and `Data-Access`. Cover EF Core APIs, providers, migrations, tracking, queries, or configuration in `EF-Core-Overview`; schema, migration, deployment, transaction, or persistence concerns in `Data-Persistence`; and repository, unit-of-work, query-boundary, or data-access patterns in `Data-Access`.
- When the article introduces a database or schema change, add a concise related-page reference and update the relevant database page with the new concept, link, or example.
- For Azure or cloud topics, link the article to `Cloud-Deployment` and `Azure-Fundamentals` when Azure is in scope. Update the Azure section of `_Sidebar.md`, the relevant cloud/Azure links in `_Footer.md`, and related-page lists in those topic pages as appropriate.
- Link to each relevant existing Azure sibling page, including `Azure-Data-Factory` when applicable. Add concise references to specific pages that provide context for the service, deployment model, identity, storage, monitoring, data movement, or other cloud concern. Do not add unrelated links or duplicate sections.

## Completion

Leave a clean, finished Markdown wiki page with a real-world scenario, a relevant image block, and appropriate navigation and cross-links. Report the files changed and any validation performed; call out any required image asset that could not be created or verified rather than leaving a broken reference.
