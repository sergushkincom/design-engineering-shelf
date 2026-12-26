# design-engineering-shelf

Project passport for [github.com/sergushkincom/design-engineering-shelf](https://github.com/sergushkincom/design-engineering-shelf).

The README is the product. GitHub renders it. The shelf is a short, first-person list of resources for designers who build.

Maintained by [Denys Sergushkin](https://sergushkin.dev).

## Goals

- Keep a small list of books, courses, certifications, skills, talks, and people that changed how Denys works.
- Give each recommended item a price, a time cost, a level, and a verdict, plus who it is for and the caveat.
- Keep Start here to at most five items, in the order a product designer moving toward design engineering and agentic UX should take them.
- Keep Backlog as a separate list of things to try later. Each Backlog line is a short note.
- Keep the entry format checkable, so a broken line fails CI.

## Audience

Product designers moving toward design engineering and agentic UX. Also anyone who wants Denys's own notes before spending money or weeks on a resource.

A reader should be able to tell why an item is here, who it is for, and when to skip it.

## What is done

- README structure: How I pick, Legend, Start here, Books, Courses, Certifications, Skills & prompts, Talks, People, Currently, Backlog, Changelog, Contributing, License.
- Certifications: five full entries with verdicts.
- Currently: two short entries for work in progress.
- Backlog: short entries for items not yet used.
- Books: three full entries (AI Engineering, Co-Intelligence, The Alignment Problem).
- Changelog for October, November and December 2026.
- MIT license.
- `scripts/check_entries.py` and unit tests. CI runs them on every pull request and on pushes to `main`.
- Weekly lychee link check of `README.md`, also on demand and on pull requests that touch the README or the link-check files.
- Issue form for shelf suggestions.

Start here, Courses, Skills & prompts, Talks, and People still use the `*(to add)*` placeholder. Open issue #4 asks for real entries in Start here, Books, and Courses.

## What is next

- Fill Start here and Courses with items Denys has actually used.
- Fill Skills & prompts, Talks, and People the same way, after the work is done.
- Move a Backlog item into a full section only after it has been read, taken, passed, or used, with price, time, level, and a verdict.
- Remove an entry when Denys stops recommending it.
- Keep Last updated and the Changelog in step with real content changes.

## Constraints

- One person vouches for every line. Suggestions arrive as issues. The maintainer adds an entry after using the thing.
- Full entries follow the Legend. Currently and Backlog use the short form.
- Prices are rough USD and change.
- Placeholders stay until there is a real recommendation.
- Links point at official pages.
- Last updated is edited by hand when content changes. A daily date bump was removed because it changed the date with no new content.
- The checker uses the Python standard library only. CI uses Python 3.12.
- Keep `LICENSE` as MIT.
- Write the shelf in English.
