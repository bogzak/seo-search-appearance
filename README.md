# SEO Search Appearance

Reconcile what a page contains with what a search result actually showed. Inspect structured data, responsive images, video, snippets or AI citations. Use the relevant branch on its own. No account or crawler is required to review a supplied sample.

For a disputed Yandex title or CTR, [check the placement and matched page](references/snippets.md) before proposing a rewrite.

Use [Google product and site checks](references/ai-search.md) for a Google-Extended rule, a favorite or a grouped AI report.

## Ask for a review

> Here is a dated result, page response and the selected product. Find the likely source of the wrong promise. Separate the immediate template check from later search evidence.

[Examples](examples/english.md) · [Audit guide](references/search-appearance.md) · [Browse all SEO skills for Google and Yandex](https://github.com/bogzak/seo-skills)

## Install

Review the [skill instructions](SKILL.md). From your project directory, run the [skills CLI](https://github.com/vercel-labs/skills) for the agents you use.

```sh
npx skills add bogzak/seo-search-appearance --project --agent codex --agent claude-code
npx skills list --project
```

Open a new session. Use `$seo-search-appearance` in Codex or `/seo-search-appearance` in Claude Code.

For a specific version, open the [releases](https://github.com/bogzak/seo-search-appearance/releases), download `seo-search-appearance.zip` and verify it against `SHA256SUMS`. Extract the ZIP into an empty folder. Place the entire `seo-search-appearance` folder in `.agents/skills/` for Codex or `.claude/skills/` for Claude Code.

For a manual update, save your edits outside the skills directory. Move the previous skill folder out of that directory before installing the new one. Extracting over an old copy can leave retired files in place.

If you extracted the folder next to your project, you can also install it from there.

```sh
npx skills add ../seo-search-appearance --project --agent codex --agent claude-code
```

For a manual review in chat, attach the Markdown edition and a redacted sample.

[Changes](CHANGELOG.md) · [MIT](LICENSE)
