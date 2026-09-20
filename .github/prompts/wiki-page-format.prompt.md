---
description: "Convert an attached markdown page into a polished wiki article for this repository by removing demo content, adding a realistic scenario, inserting icons/images, and linking it through the wiki navigation, related pattern pages and/or pages."
name: "WikiPageFormat"
argument-hint: "Attach the markdown article to convert into a wiki page"
agent: "agent"
---

Convert the attached markdown file into a polished wiki-ready markdown page for this repository.

Follow these rules exactly:

1. Create or update the markdown article in the same style as the repository wiki pages such as [Prototype](Prototype), [Behavioral-Patterns](Behavioral-Patterns), and [Creational-Patterns](Creational-Patterns).
2. Remove DEMO content, placeholder story labels, and any text that records the name of the person speaking or narrator content. Replace that with neutral, repository-style explanatory prose.
3. Remove any obvious created-for-demo wording or sample presentation structure.
4. Rewrite the markdown so it reads like a real professional wiki page rather than an event demo or classroom transcript.
5. Add a realistic real-world scenario. Use a concrete domain example such as a restaurant ordering workflow, an e-commerce checkout, a company onboarding workflow, a healthcare appointment service, or a logistics tracking scenario.
6. Use the page structure already common in the wiki:
   - A strong title with an emoji or icon prefix
   - A short intro or intent section
   - A real-world scenario section
   - A code example section if the topic involves code
   - A practical explanation section suitable for a design-pattern or engineering article
7. Add icons and visual assets similar to the landing page style used in [Prototype](Prototype).
8. Add an image sample using Markdown image syntax, for example a diagram or category artwork in the repository’s asset path. Keep the image path consistent with the wiki’s asset structure.
9. After updating the page content, update the repo navigation by adding the new page links into the existing wiki navigation files:
   - [_Sidebar.md](_Sidebar)
   - [_Footer.md](_Footer)
   - Pattern group landing pages such as [Behavioral-Patterns](Behavioral-Patterns) and [Creational-Patterns](Creational-Patterns)
   - For EF Core, database, persistence, or data-access topics, update the appropriate database pages as well:
     - [EF-Core-Overview](EF-Core-Overview) for EF Core APIs, providers, migrations, tracking, queries, or configuration
     - [Data-Persistence](Data-Persistence) for database schema, migrations, deployment, transactions, or persistence concerns
     - [Data-Access](Data-Access) for repositories, units of work, query boundaries, or data-access patterns
   - For Azure or cloud topics, update the cloud and Azure navigation and cross-links:
     - Always link the article to [Cloud-Deployment](Cloud-Deployment) and [Azure-Fundamentals](Azure-Fundamentals) when Azure is in scope.
     - Add the article to the Azure section of [_Sidebar.md](_Sidebar), the Azure/cloud links in [_Footer.md](_Footer), and the related-page lists in [Cloud-Deployment](Cloud-Deployment) and [Azure-Fundamentals](Azure-Fundamentals) when appropriate.
     - Link to every relevant existing Azure sibling page, including [Azure-Data-Factory](Azure-Data-Factory), rather than leaving Azure articles isolated from the cloud topic family.
     - If the article covers an Azure service, deployment model, identity, storage, monitoring, data movement, or another cloud concern, add concise related-page references to the specific Azure and cloud documents that provide context. Do not add unrelated Azure links or duplicate whole sections.
   - When the article introduces a database or schema change, add a concise related-page reference and update the relevant database page with the new concept, link, or example. Do not add unrelated database links or duplicate content.
10. Add cross-links from related pages where appropriate so the article is discoverable by topic family, for example:
   - Creational pages: [Singleton](Singleton), [Factory](Factory), [Abstract-Factory](Abstract-Factory), [Builder](Builder), and [Prototype](Prototype)
   - Behavioral pages: [Strategy](Strategy), [Command](Command), [Observer](Observer), [Mediator](Mediator)
   - Database and persistence pages: [EF-Core-Overview](EF-Core-Overview), [Data-Persistence](Data-Persistence), and [Data-Access](Data-Access)
11. Preserve the repository’s wiki formatting conventions, including Markdown headings, bold text, code fences, badges, emojis, and related page references.
12. The output should be a clean markdown page that looks like an article in a technical wiki, not a hand-written demo walkthrough.

When producing the revised article:

- Prefer meaningful, professional wording instead of “DEMO”, “speaker”, “Name of the person speaking”, or other conversational placeholders.
- Use realistic domain names or teams instead of invented personal names.
- Ensure the examples are broadly understandable to a technical audience.
- Include at least one visual icon and one image example consistent with the style already shown in [Prototype](Prototype).
- Add a link to the new article from the navigation and related pattern pages in the current repository.
- For Azure articles, link the page through the complete Azure/cloud topic family: [Cloud-Deployment](Cloud-Deployment), [Azure-Fundamentals](Azure-Fundamentals), all relevant existing Azure sibling pages such as [Azure-Data-Factory](Azure-Data-Factory), [_Sidebar.md](_Sidebar.md), and [_Footer.md](_Footer.md).
- For EF Core or database-related articles, also update the relevant pages among [EF-Core-Overview](EF-Core-Overview), [Data-Persistence](Data-Persistence), and [Data-Access](Data-Access), including migration or schema references when the article changes database behavior.

Expected result:

A finished wiki article page with category icons, one real-world scenario example, an image block, and repository navigation references across the wiki.
