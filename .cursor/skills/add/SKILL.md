---
name: add
description: >-
  Adds one external resource to Reference Hub from a URL. Use when the user
  invokes /add with a link, or asks to add a reference, resource, or link to
  this hub.
disable-model-invocation: true
---

# Add a reference

Invocation: `/add <url>` plus an optional placement hint.

Add the resource to the live hub and stop. Do not commit, and do not edit `CHANGELOG.md` (single links are not recorded there).

## Steps

1. Take the URL from the message. If the user pasted a Markdown link, use its URL. If the scheme is missing, prepend `https://`. Upgrade `http://` to `https://`.
2. Normalize it:
   - Prefer the page's canonical URL (`rel=canonical` or `og:url`) when it is the same resource.
   - Drop tracking query parameters: `utm_*`, `fbclid`, `gclid`, `mc_cid`, `mc_eid`, `igshid`, `si`, `ref`, `ref_src`.
   - Keep query parameters that identify the resource.
   - Keep a trailing slash on site roots, matching nearby entries.
3. Search the repo for that URL and for the same host with and without `www`. The live tree is only what the root `README.md` category table links to. Ignore any folder that table does not link.
   - Already present: quote the existing line and its file, then stop.
4. Open the page and read the title, canonical link, and enough of the page to say what it is for. Write the description yourself, in English, one line. Do not paste slogans or other site copy.
   - If the page cannot be fetched, ask for the name and a one-line description before writing anything.
5. Choose the file and section from the map below. Read that file before editing. Headings in the file win over this map.
   - Two plausible homes: ask once, naming both, and wait.
   - No heading fits: add a new `##` section immediately above `## Archived`. Do not create a new file or category.
   - Never put a new resource under `## Archived`.
6. Insert the entry in alphabetical order by resource name (case-insensitive) inside that section. Do not reorder the other lines.

```markdown
- [Resource name](https://canonical-url) — What it is for. `tag1` `tag2`
```

- Name: the short product or site name, not the full SEO title.
- Description: one English sentence ending with a period. Say what it is for.
- Tags: 1 to 3, only from the list below. Include `free`, `freemium`, or `paid` when the page makes the pricing clear. Leave pricing off when it is unclear.
- Use a real em dash (`—`) between the link and the description.

7. Re-read the section and confirm the new line is once, in order, and in the format above. Reply with the file, the section, the line added, and the commit message to use if asked later:

```text
add(<category>): <resource name>
```

`<category>` is the short category name: `tools`, `news`, `inspiration`, `archives`, `learning`, `literature`, `benchmarks`.

## Tags

`free` `freemium` `paid` `open-source` `api` `ai` `data` `design` `creative` `news` `academic`

## Where it goes

| If it is… | File | Typical section |
|-----------|------|-----------------|
| A design, image, motion, 3D, sound, writing, or creative-coding app | `01-tools/creative-production.md` | Design and interface; Image and illustration; Motion, video, and 3D; Sound; Writing; Creative coding |
| A generative product for image, video, sound, or text | `01-tools/creative-ai.md` | Image and video; Sound; Writing and ideas |
| A reference manager, notes app, or annotation tool | `01-tools/research-and-source-management.md` | Reference managers; Notes and knowledge bases; Reading and annotation |
| An editor, git host, or docs tool | `01-tools/development.md` | Version control; Editors; Documentation |
| A notebook, analysis language, or data-cleaning library | `01-tools/data-analysis.md` | Environments and notebooks; Libraries; Data cleaning |
| A platform or library for building or running models | `01-tools/ai-and-models.md` | Hubs and platforms; Libraries; Local execution; Experiment tracking |
| A tech publication, launch feed, or tech newsletter | `02-news/tech.md` | Publications; Discussion and launches; AI; Analysis |
| A design, culture, or motion publication or newsletter | `02-news/creative.md` | Publications; Motion and identity; Newsletters |
| An interface, pattern, type, or color gallery | `03-inspiration/design-and-ui.md` | Interface galleries; Patterns and systems; Typography and color |
| A moodboard or visual-search collection | `03-inspiration/references-and-moodboards.md` | Visual research |
| A chart gallery or data-storytelling reference | `03-inspiration/data-visualization.md` | Galleries and guides; Tools |
| A showcase, curated list, or creative-coding community | `03-inspiration/projects-and-community.md` | Curated lists; Discovery; Showcases; Generative art and creative coding |
| A dataset portal or research-data repository | `04-archives-and-datasets/datasets.md` | Search engines and aggregators; Research repositories; Public and institutional data |
| A web archive, cultural collection, or open media library | `04-archives-and-datasets/digital-archives.md` | Web archives; Libraries and cultural collections; Images, type, and sound |
| A course, tutorial, or learning guide | `05-learning/courses-and-guides.md` | Course platforms; Design and visual practice; Creative coding; AI and data; Programming |
| An academic search engine | `06-literature-and-papers/search-engines.md` | General search; Exploration and maps; Specific disciplines |
| A preprint server or open-access source | `06-literature-and-papers/preprints-and-open-access.md` | Preprint servers; Reading and discovery; Open access |
| A model leaderboard or eval suite | `07-benchmarks/ai-and-llms.md` | Leaderboards; Evaluation suites |
| A software, hardware, or web benchmark | `07-benchmarks/software-and-hardware.md` | Software; Hardware; Web |

Pick the more specific home when two rows match. A course about design goes under Learning. An app goes under Tools. A gallery of sites goes under Inspiration. A magazine goes under News.
