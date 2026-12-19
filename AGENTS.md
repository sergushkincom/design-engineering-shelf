# AGENTS.md

Read [docs/PROJECT.md](docs/PROJECT.md) first. The README is the shelf. Keep the passport true when the shelf or the checks change.

## Repo conventions

- Write in plain English.
- Follow the Legend in `README.md` for every shelf entry.
- Full sections: Start here, Books, Courses, Certifications, Skills & prompts, Talks, People. Format: `- **[Title](url)** — Author · Type · Price · Time · Level · **Verdict** — Why it's here, and the caveat.`
- Short sections: Currently, Backlog. Format: `- **[Title](url)** — Author · Type — Note.`
- `*(to add)*` is allowed until a section has a real entry.
- List only things Denys has used. Untried items go to Backlog.
- Do not invent a verdict, a price, or a time cost.
- When shelf content changes, update Last updated and add a Changelog line for the month.
- Suggestions from other people stay as issues. Add a suggested item only after Denys has used it.
- Keep `LICENSE` as MIT.

## Static-first cost rules

- Keep this repo a Markdown shelf on GitHub. The README is the product.
- Add a site, a JavaScript app, a package manager, or a hosting account only when Denys asks.
- Keep the checker on the Python standard library. Format checks and tests run with the interpreter alone.
- CI is two small jobs: entry format on every pull request, and a link check on README changes plus a weekly run.
- Bump Last updated only when the shelf content changed.
- Keep secrets, paid APIs, and request-billed services out of this repo.
- Prefer a one-line README edit over a new tool.

## Build and test

There is no build step and no install step.

```bash
python3 -m unittest discover -s tests -v
python3 scripts/check_entries.py README.md
```

CI lives in `.github/workflows/format.yml` (Python 3.12) and `.github/workflows/links.yml` (lychee on `README.md`). Put links that block bots in `.lycheeignore` and check those by hand.

## PR style

- One change per pull request.
- Title and body in plain English: what changed, why, and which checks you ran.
- Keep the body free of generated-by lines, agent trailers, and request-thread links.
- Leave the merge to the owner.
- Leave unrelated files alone.
