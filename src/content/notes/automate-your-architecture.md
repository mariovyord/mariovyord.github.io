---
title: "Automate Your Architecture (Because AI Won't Respect It)"
description: "AI agents ship fast and quietly erode your frontend architecture. Rules that only live in your head or a doc won't survive. Rules that fail the build will."
pubDate: "December 22 2026"
tags: ["architecture", "frontend", "ai", "typescript"]
status: "seedling"
---

AI coding agents are great at shipping features and terrible at respecting boundaries. Ask one to "show the customer's bookings on the holidays page" and it will happily reach straight into `customers/data/internal/api-client.ts`, because that's the shortest path to working code.

The diff looks fine. It passes review. A few hundred of those later, your nicely sliced domains are a big ball of mud. That's **architectural rot**. It always happened, but AI makes it happen a lot faster, because the volume of code goes up while the attention per line goes down.

## Docs and Prompts Aren't Enough

The usual defense is to write the rules down: an `ARCHITECTURE.md`, a section in `AGENTS.md`, a few paragraphs in the prompt. That helps, but it's a suggestion. The agent might not read it, might forget it halfway through a long task, or might decide the shortcut is fine "just this once".

Code review doesn't scale either. Nobody spots an illegal import in line 340 of a 1,000-line AI-generated diff.

## Turn Rules into Failing Checks

The fix is old advice that matters more now: **if an architectural rule matters, make a machine enforce it.**

- **Deterministic.** A lint error isn't a suggestion; the build is red or it isn't.
- **Fast feedback the agent understands.** Agents already run the linter and tests and fix what's broken without being asked. An architecture violation becomes just another error in that loop.
- **Living documentation.** A config file that describes your modules and allowed dependencies can't drift out of date, because the build fails the moment it does. It's also the clearest description of your architecture you can hand an agent.

## What to Automate

Most frontend rot comes down to a few rules, all of which tools can check:

1. **Encapsulation.** Modules expose a public API; everything else is private. No deep imports into another module's internals.
2. **Dependency direction.** Features can use UI and data-access code, not the other way around. `shared` depends on nothing app-specific.
3. **Domain isolation.** `holidays` doesn't import from `customers` directly; it goes through an agreed API or shared code.
4. **No cycles.** Circular dependencies are an early sign of tangled modules.

## Tools

You don't need anything fancy. Pick one that fits your stack:

- **[Sheriff](https://sheriff-arch.github.io/sheriff/)**: lightweight, framework-agnostic, ESLint plugin plus CLI. Covers encapsulation and tag-based dependency rules. My default for single-repo TypeScript apps.
- **[Nx module boundaries](https://nx.dev/docs/features/enforce-module-boundaries)**: if you're already in an Nx monorepo, it's built in.
- **[eslint-plugin-boundaries](https://github.com/javierbrea/eslint-plugin-boundaries)**: element types and allowed dependencies, purely in ESLint.
- **[dependency-cruiser](https://github.com/sverweij/dependency-cruiser)**: very flexible rule engine for dependency graphs, great for catching cycles and orphans, and it can draw your graph.

To give you a feel for it, here's what the rules look like in Sheriff:

```typescript
// sheriff.config.ts
import { sameTag, SheriffConfig } from "@sheriff-arch/sheriff-core";

export const config: SheriffConfig = {
  modules: {
    "src/app/shared/<lib>": "shared",
    "src/app/<domain>/<type>": ["domain:<domain>", "type:<type>"],
  },
  depRules: {
    root: ["type:feature", "shared"],
    "domain:*": [sameTag, "shared"],
    "type:feature": ["type:ui", "type:data", "type:model", "shared"],
    "type:ui": ["type:model", "shared"],
    "type:data": ["type:model", "shared"],
    "type:model": "shared",
    shared: "shared",
  },
};
```

That's your whole architecture in about fifteen lines. The agent tries a shortcut, gets a lint error, and has to find the proper way in or ask you.

## Close the Loop

1. **Run it in CI**, not just in the editor, so nothing slips through.
2. **Tell the agent the checks exist.** One line in `AGENTS.md`: *"Architecture rules are enforced by lint. Run it after changes and never silence those errors."*
3. **Guard the rules themselves.** The easiest way for an agent to "fix" a violation is to loosen the config or add an `eslint-disable`. Treat changes to architecture config like changes to CI: a human looks at them.
4. **Start loose, tighten over time.** On an existing codebase, begin with a few rules (no deep imports, no cycles) and add more as you clean up.

Your architecture is only as real as the checks that enforce it. With AI writing more of the code, that's more true than ever.
