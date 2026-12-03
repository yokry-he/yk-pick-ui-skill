English | [中文](./README.md)

# yk-pick-ui-skill

A UI skill router for Cursor, Claude Code, Codex, and similar coding agents. The skill id is `pick-ui-skill`. The GitHub repository name is `yk-pick-ui-skill`.

Before designing, writing UI, making a prototype, or working on motion, use it to choose which skills to load, confirm those skills are installed locally, then load only the selected skills that are installed and follow their steps. Do not load several taste or direction skills that compete with each other.

The full rules are in [SKILL.md](./SKILL.md). This page describes the same behavior and does not add a second set of rules.

## When to use it

Use this skill first when building an interface, a prototype, a marketing page, motion, or a design review.

If the user names a skill with `/` or `@`, or specifies one by a clear name (for example “use hallmark” or “follow 花叔’s set”), that name wins.

## Install

```bash
npx skills add yokry-he/yk-pick-ui-skill
```

## How routing works

Priority:

1. The user names or clearly specifies a skill: follow that skill, then use the stackable rules below to decide whether a companion skill is also required.
2. Otherwise follow the selection rules and pick only the single best primary skill. When unsure, pick one and tell the user which one in a short sentence.

Selection stops at the first match, from top to bottom:

1. HTML high-fidelity prototypes, slides, animation showcases, infographics, App Store promo images, Xiaohongshu posts, or the user wants to see design directions first: use `huashu-design`. First show three direction drafts and wait for the user to choose. This does not apply to production web apps or systems that need a backend.
2. Animation, gestures, motion review, layout shift, choreography, or “feel” problems: start with `ask-emil`, then load only the one Emil skill it points to (or a few companions), such as `animate`, `choreograph`, `gestures`, `review-animations`, or `fix-layout-shift`.
3. A professional company site or marketing landing page, with emphasis on avoiding a generic AI look: use `design-taste-frontend`.
4. A new site or page from scratch that should look designed rather than generated, and the user has not named an existing style system: use `hallmark`. Do not use it to change an existing design unless the user explicitly names Hallmark.
5. Admin, dashboards, design systems, accessibility, type or color systems, cross-platform UI, or reviewing and fixing interface quality: use `ui-ux-pro-max`.
6. Stress-testing an interface with extreme data: use `break-ui`.
7. Choosing a component library: use `pick-ui-library`.
8. A quick exploration of one direction before production implementation: use `prototype`.
9. Swift / SwiftUI: use `write-swift`. React Native / Expo animation: use `animate-expo`.

Stackable skills:

- When developing or editing frontend pages, components, or HTML prototypes in a real project, always also load `前端UI规范` (id: `ui`) and follow its tokens and constraints. It can be used together with any primary skill above.
- The primary skill owns direction or category. One specific Emil skill may be loaded in addition for motion or feel.
- Do not load `design-taste-frontend`, `hallmark`, and `huashu-design` together. They compete for style direction.

After the choice is confirmed installed, load that skill’s full instructions immediately, then start the work. If a skill has a required process (for example `huashu-design` must produce three directions first), do not skip it. When you mention a skill you used, write it as a clickable skill link.

## When a skill is not installed

After choosing the primary skill, and `ui` / `前端UI规范` or Emil companion skills when they are also required, confirm they are installed locally before doing the work.

Look for a directory that matches the skill id or the `name:` field in that skill’s `SKILL.md` (aliases are in the table below):

- Sibling directories of this skill (the usual place)
- In the project: `.agents/skills/`, `.claude/skills/`, `.cursor/skills/`, `.codex/skills/`
- In the user home directory: `~/.agents/skills/`, `~/.claude/skills/`, `~/.cursor/skills/`, `~/.codex/skills/`

A skill counts as installed when a matching `SKILL.md` exists in any one of those places. If the Emil set was installed as the whole `emilkowalski/skills` repository, check whether the individual subdirectory exists.

If a chosen skill is not installed, the agent must:

1. Stop. Do not switch to a substitute that would change the design direction, and do not continue from memory.
2. Tell the user which UI skill is missing, with the install command and repository URL (see the table below). If several are missing, list each one, required skills first.
3. Wait until the user installs it or explicitly chooses an alternative before continuing.

You may mention other UI skills in those directories that are also not installed. Do not treat a skill you did not select as a blocker. If `ui` is not installed, say so as well; do not skip the project spec silently.

## Companion skills

| Skill | Also seen as | Install |
| --- | --- | --- |
| `huashu-design` | 花叔Design | `npx skills add alchaincyf/huashu-design` · [alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design) |
| `design-taste-frontend` | taste-skill, Taste Skill | `npx skills add Leonxlnx/taste-skill` · [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) |
| `hallmark` | Hallmark | `npx skills add Nutlope/hallmark` · [Nutlope/hallmark](https://github.com/Nutlope/hallmark) |
| `ui-ux-pro-max` | UI/UX Pro Max | `npx ui-ux-pro-max-cli init --ai <claude\|cursor\|codex>` or see [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| `ask-emil`, `animate`, `animate-expo`, `animation-performance`, `animation-vocabulary`, `apple-design`, `ask-sonner`, `break-ui`, `choreograph`, `emil-design-eng`, `find-animation-opportunities`, `fix-layout-shift`, `gestures`, `improve-animations`, `learn-taste`, `mobile-native`, `pick-ui-library`, `prototype`, `remove-animations`, `review-animations`, `write-swift` | Emil Kowalski skills | `npx skills add emilkowalski/skills` · [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| `ui` | 前端UI规范 | A local or in-project skill. It is not shipped in this repository. If it is missing, tell the user it is the project’s frontend spec skill and must be placed in a local skills directory. |

`ui` / `前端UI规范` is not part of this repository and is not installed by `npx skills add yokry-he/yk-pick-ui-skill`.

## Repository files

| File | Contents |
| --- | --- |
| [SKILL.md](./SKILL.md) | The skill itself. Routing, the missing-skill check, and the companion catalog follow this file. |
| [README.md](./README.md) | Chinese documentation. |
| [README.en.md](./README.en.md) | This file. It stays in sync with the Chinese README. |
| [CONTRIBUTING.md](./CONTRIBUTING.md) | How to propose changes. |
| [LICENSE](./LICENSE) | MIT. |

## License

[MIT License](./LICENSE). Copyright (c) 2026 Yokry He.
