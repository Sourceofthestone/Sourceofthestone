# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is `Sourceofthestone/Sourceofthestone` — a GitHub "special" profile repository. Because the repo name matches the account username, GitHub renders this repo's `README.md` directly on the user's public GitHub profile page. It is not a software project: there is no source code, no build system, no package manifest, no tests, and no CI configuration.

The entire repository currently consists of one file, `README.me`, containing the profile bio content (the standard GitHub-generated "👋 Hi, I'm @Sourceofthestone" template with the 👀/🌱/💞️/📫 bullet list).

## Important filename note

GitHub only renders this special profile content when the file is named exactly `README.md`. This repo's content file is currently named `README.me` (note the `.me` extension, not `.md`). Unless this is intentional, it means the profile card is not picking up this content. Do not silently rename the file — flag this to the user before renaming, since it's a meaningful behavioral change to a file they may be relying on as-is.

## Working conventions

- There are no build, lint, or test commands — none apply to this repo.
- Treat edits as copywriting/content edits, not code changes: preserve the first-person, casual bio tone and the existing emoji-bullet format (👋 / 👀 / 🌱 / 💞️ / 📫) unless asked to restructure it.
- The HTML comment block at the bottom of the README (explaining the special-repo behavior) is GitHub's default boilerplate for newly created profile repos — safe to remove if the user wants a cleaner profile, but leave it unless asked.
