# Maylancer Docs Writing

[![GitHub stars](https://img.shields.io/github/stars/olakunlevpn/maylancer-docs-writing?style=flat-square)](https://github.com/olakunlevpn/maylancer-docs-writing/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-brightgreen.svg?style=flat-square)](LICENSE.md)

A writing-style discipline for your AI coding agent. Write package documentation, README files, and API references in one consistent house voice. Fixed page anatomy, one lead sentence before every code block, a tone that shifts by page depth, a shared phrase bank, and inline caveats instead of warning boxes. The goal is a docs site that reads as if one careful author wrote every page.

This covers writing and structure only, not coding conventions. It pairs with the language skills that handle the actual code.

This is an agent skill that works with Claude Code, Cursor, Cline, Gemini CLI and 40+ other AI coding agents.

## Installation

```bash
npx skills add olakunlevpn/maylancer-docs-writing
```

## The Problem

Docs written by many hands, or by an AI with no house rules, drift into a dozen accents on one site:

- One page opens with a rhetorical question, the next with a wall of abstract nouns
- Code blocks appear cold, with no sentence telling the reader what they are about to see
- An intro page and a reference page use the same chatty tone, so neither feels right
- Every caveat is a different colored box with a different icon
- "Furthermore," "leverage," "seamless," and three-item lists show up on every page

None of it is wrong on its own. Together it reads as authored by a committee, and the reader stops trusting the page.

## The Solution

The skill holds the agent to a fixed structure and a single voice. Every intro page follows the same skeleton. Every code block gets exactly one lead sentence ending in a colon. Tone splits cleanly between inviting intro pages and declarative reference pages. Caveats are plain sentences with an escape-hatch link, never boxes. Connective phrasing comes from a shared bank so the whole site sounds like one author.

## What It Enforces

1. **Fixed page anatomy.** H1, one-line capability statement, `## Introduction`, `### On this page`, then one concept per section in reading order. Inner pages drop the intro layer and open on the first concept.
2. **One lead sentence before every code block, ending in a colon.** Casual invite on intro pages, declarative requirement on reference pages. Never a bare code block.
3. **Tone splits by depth, not topic.** Intro pages use contractions and the odd rhetorical question. Reference pages use full forms, imperative instructions, and zero questions.
4. **Short rhythm.** State the fact, then unpack it in the next sentence. Nothing past roughly 25 words. "This package [verb]s..." is the workhorse opener.
5. **Caveats are sentences, not boxes.** A conditional clause names the edge case, then the requirement plus a link to the page that covers it in depth.
6. **A shared phrase bank.** Fixed phrasing for installs, optional steps, cross-references, and the anchor-link TOC, so consistency does the heavy lifting.

## How to Use

The skill auto-triggers when the agent writes or structures documentation prose. You can also invoke it directly:

**Writing a new package doc:**
```
Write the intro page for this package. Apply maylancer-docs-writing.
```

**Fixing docs that read like a committee wrote them:**
```
Rewrite this reference page in the house voice. Run it through maylancer-docs-writing.
```

## Recap

| Concern | The rule |
|---|---|
| Page shape | Fixed anatomy, one concept per section, order does the sequencing |
| Code blocks | Exactly one lead sentence, ending in a colon |
| Tone | Inviting on intro pages, declarative on reference pages |
| Rhythm | Short sentences, "This package [verb]s..." opener, no filler |
| Caveats | A sentence plus a link, never a warning box |
| Consistency | Pull connective phrasing from the shared bank |

## Where It Fits

This skill decides how the docs read. Others decide how the code reads:

- **maylancer-docs-writing** (this one) -- write documentation in one house voice
- **maylancer-laravel-php** -- Laravel and PHP coding conventions
- **maylancer-javascript** -- JavaScript coding conventions
- **maylancer-security** -- security conventions
- **maylancer-version-control** -- version control conventions

## Files

```
SKILL.md        # Main skill file (loaded by AI agents)
```

## Contributing

Have a rule that belongs here? Open an issue or a pull request.

## License

The MIT License (MIT). Please see [License File](LICENSE.md) for more information.
