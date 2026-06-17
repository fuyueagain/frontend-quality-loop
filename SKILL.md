---
name: frontend-quality-loop
description: Use when developing, auditing, or improving a frontend whose page feels slow, visually dated, inconsistent, cluttered, unpolished, needs first-use dependency setup, or when reviewing feedback from a frontend quality loop run to improve future agent behavior
---

# Frontend Quality Loop

## Overview

Coordinate existing diagnostic, design, implementation, and verification skills so frontend work happens in the right order. Use this as the orchestration layer, then load the named specialist skills when each phase begins.

## Dependency Preflight

Run this before the main loop when the user is using this skill for the first time, explicitly asks to check setup, or a required sub-skill is unavailable. Do not run network checks on every invocation.

Use `/home/yuuki/.agents/skills/frontend-quality-loop/.preflight-ok` as the local preflight marker when this skill is installed in the default user skill directory. Treat the marker as valid only when its `dependency_hash` matches the dependency list below. If the marker is valid, do not ask the user to confirm dependency setup again. Recheck only when the marker is missing, the dependency hash changed, the user asks to recheck, or a needed skill is missing at runtime.

Required skills:

- `systematic-debugging`: root-cause analysis for slow loads, hangs, jank, failed builds, and unexpected behavior. Source: installed agent skill.
- `verification-before-completion`: final evidence gate before claiming completion. Source: installed agent skill.
- `frontend-design`: substantial visual design and redesign work. Source: `https://github.com/anthropics/skills`, skill `frontend-design`.
- `web-design-guidelines`: visual, UX, accessibility, responsiveness, and production-polish audits. Source: `https://github.com/vercel-labs/agent-skills`, skill `web-design-guidelines`.

Optional plugin skills:

- `vercel-plugin:vercel-react-best-practices`: React and Next.js performance guidance. Source: Vercel plugin.
- `vercel-plugin:nextjs` or `vercel-plugin:next-best-practices`: Next.js routing, Server Components, caching, data loading, images, and fonts. Source: Vercel plugin.
- `vercel-plugin:shadcn`: shadcn/ui composition and implementation guidance. Source: Vercel plugin.

If any required skill is missing, report the missing skill name, why it matters, source repository or plugin, current GitHub stars or skills.sh install signal when network access is available, and the install command. Do not write star counts into this skill; fetch them when reporting. Do not install automatically. Ask once before installing, and make the question cover all missing skills.

After successful dependency setup, write a JSON marker:

```json
{
  "version": 1,
  "dependency_hash": "frontend-quality-loop-required-v1",
  "checked_at": "YYYY-MM-DD",
  "skills": {
    "systematic-debugging": "present",
    "verification-before-completion": "present",
    "frontend-design": "present",
    "web-design-guidelines": "present"
  }
}
```

If the user declines installation, continue with a degraded plan and name the skipped capabilities. If new skills were installed, tell the user to restart Codex to pick up new skills.

## Loop

1. Define the target surface.
   - Identify the app route, component, user flow, and current complaint.
   - Establish how to run the app locally and what verification commands exist.
   - If the user only says "slow" or "ugly", inspect the project before assuming the framework.

2. Diagnose performance first.
   - Use `systematic-debugging` for slow loads, hangs, layout jank, regressions, failed builds, or any unexpected behavior.
   - Use `vercel-plugin:vercel-react-best-practices` for React or Next.js performance, render waterfalls, bundle weight, data loading, image/font usage, memoization, and component structure.
   - For Next.js projects, also use `vercel-plugin:nextjs` or `vercel-plugin:next-best-practices` when routing, Server Components, caching, metadata, images, fonts, or data fetching are involved.

3. Improve visual quality after root causes are known.
   - Use `frontend-design` when creating or substantially redesigning screens, components, layouts, visual systems, or interaction patterns.
   - Use `web-design-guidelines` when auditing an existing UI for design, accessibility, usability, visual hierarchy, responsiveness, and production polish.
   - Use `vercel-plugin:shadcn` when the project already uses shadcn/ui or the requested implementation should follow shadcn composition patterns.

4. Implement narrowly.
   - Preserve the project's existing framework, design system, component boundaries, and styling conventions.
   - Fix performance causes before adding visual complexity.
   - Avoid unrelated refactors and do not mask slow code with only skeletons, spinners, or animation.

5. Verify before completion.
   - Use `verification-before-completion` before claiming the page is fixed or improved.
   - Run available lint, typecheck, tests, and builds as appropriate.
   - For browser-visible work, run the app and use Playwright screenshots or snapshots across desktop and mobile viewports.
   - Confirm the target route loads, primary content is visible, layout has no obvious overlap, and the change did not introduce console errors.

## Project Reminders

If the user asks to make this loop persistent for a repository, add a short instruction file in that repo, such as `AGENTS.md`, `.codex/instructions.md`, or the repository's existing agent instructions file. Keep it project-specific and reference this skill by name instead of duplicating all details.

Recommended repository instruction:

```markdown
When working on frontend performance or visual quality, use `$frontend-quality-loop` first. Follow its sequence: diagnose performance with systematic debugging and React/Next.js best practices, then run visual/design review, then verify with tests, build, and browser checks before completion.
```

## Post-Run Review

When the user gives feedback after a `frontend-quality-loop` run, treat it as loop improvement input, not ordinary chat feedback. The user does not need `@`; prefer `$frontend-quality-loop` or plain text naming this skill.

Use this review prompt when the user asks how to give feedback or wants to improve the loop:

```text
Review this $frontend-quality-loop run:

- Skipped steps:
- Shallow steps:
- Missed trigger words:
- Rule that should be added:

Classify each item as trigger failure, order failure, verification failure, scope failure, or output failure. Update the skill only for cross-project repeatable failures; recommend project AGENTS.md for project-specific conventions.
```

Feedback categories:

- Trigger failure: The task matched this skill but the agent did not use it. Add concrete symptoms or synonyms to the frontmatter description, such as janky, sluggish,卡顿, slow first load, outdated UI, or visual polish.
- Order failure: The agent improved visuals before diagnosing performance. Strengthen the loop sequence or add a stop condition.
- Verification failure: The agent claimed completion without tests, build, browser check, mobile check, screenshot, console check, or route-level verification. Add an observable verification requirement.
- Scope failure: The agent changed product direction, replaced the design system, added large dependencies, or refactored unrelated code. Add a stop condition.
- Output failure: The agent produced vague advice without file paths, route names, screenshots, metrics, or actionable next steps. Add an output contract.

Only update this skill when the feedback describes a repeatable cross-project behavior. For one repository's preferences, add a short instruction to that repository's `AGENTS.md`, `.codex/instructions.md`, or existing agent instructions file.

After editing this skill, run:

```bash
python3 /home/yuuki/.codex/skills/.system/skill-creator/scripts/quick_validate.py /home/yuuki/.agents/skills/frontend-quality-loop
```

## Stop Conditions

Pause and ask the user before changing product direction, replacing the design system, switching frameworks, adding large dependencies, or making destructive git/file operations.
