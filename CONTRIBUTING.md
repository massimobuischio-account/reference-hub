# How to contribute

## Adding an entry

1. Find the category (folder) and the most suitable topic file.
2. Add the entry **in alphabetical order** in the right section, using this format:

   ```markdown
   - [Resource name](https://url) — One-line description. `tag1` `tag2`
   ```

3. Always use `https://` and the canonical URL (without tracking parameters such as `utm_*`).
4. Description: one line, in English, in your own words; explain *what it is for*.
5. Tags: 1 to 3, chosen from the list below when possible.

## Standard tags

| Tag | Meaning |
|-----|---------|
| `free` | Free to use without significant limitations |
| `freemium` | Free plan with paid features |
| `paid` | Requires a subscription or license |
| `open-source` | Source code available |
| `api` | Offers a programmatic API |
| `ai` | Related to artificial intelligence / machine learning |
| `data` | Provides or processes datasets |
| `design` | Relevant to design and visuals |
| `creative` | Useful for image, motion, sound, writing, or other making |
| `news` | Reports current events, criticism, or a regular briefing |
| `academic` | Oriented toward academic research |

## Creating a new category or subcategory

- **Subcategory**: copy `_templates/subcategory.md` into the category folder, rename it to `kebab-case.md`, and add the link in the category `README.md`.
- **Category**: create a folder `NN-category-name/` (two-digit sequential number), copy `_templates/category-README.md` as `README.md`, and add the row to the table in the main `README.md`.

## Removing or archiving an entry

- Dead link with no alternative: remove the entry and note it in `CHANGELOG.md`.
- Resource no longer maintained but still useful: move it to the `## Archived` section of the file, with the note `(no longer maintained)`.

## Commit conventions

```
add(category): resource name
update(category): what changes
remove(category): resource name — reason
docs: changes to README/CONTRIBUTING
```
