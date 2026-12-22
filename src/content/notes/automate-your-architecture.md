---
title: "Automating Frontend Architecture When Coding with AI"
description: "Why architectural rules need to be enforced by tools, not docs, once AI writes a big part of your code."
pubDate: "December 22 2026"
tags: ["architecture", "frontend", "ai", "typescript"]
status: "seedling"
---

AI coding agents are great at shipping features and terrible at respecting boundaries. Ask one to "show the customer's bookings on the holidays page" and it will happily reach straight into `customers/data/api-client.ts`, because that's the shortest path to working code.

The diff looks fine and passes review. But a few hundred of those later, your nicely sliced domains turn into a big ball of mud. That's **architectural rot**. It has always happened, but AI speeds it up: the volume of code goes up while the attention per line goes down.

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

1. **Encapsulation.** Modules expose a public API (usually an `index.ts`); everything else is private. No deep imports into another module's internals.
2. **Dependency direction.** Features can use UI and data-access code, not the other way around. `shared` depends on nothing app-specific.
3. **Domain isolation.** `holidays` doesn't import from `customers` directly; it goes through an agreed API or shared code.
4. **No cycles.** Circular dependencies are an early sign of tangled modules.

## An Example Structure

Rules need a structure to protect. A layout that works well for most frontend apps:

```
src/app/
├── shell/          # app frame: layout, routing, global single-instance services (auth, error handling)
│   ├── layout/
│   └── auth/
├── shared/         # reusable, stateless building blocks: UI kit, utils, helpers
│   ├── api/        # client generated from OpenAPI, never edited by hand (more below)
│   ├── ui/
│   └── util/
├── holidays/       # a domain (business area)
│   ├── feature/    # pages and smart components
│   ├── ui/         # presentational components
│   ├── data/       # API calls, state
│   │   ├── index.ts          # public API: only what's exported here is visible outside
│   │   ├── holidays.store.ts
│   │   └── api-client.ts     # not exported, so private to this module
│   └── model/      # types and domain logic
└── customers/      # another domain, same inner structure
```

Every module folder has an `index.ts` that acts as its public API. Anything not exported from it is off-limits to the rest of the app, which is exactly the shortcut from the intro.

The rules that make it work:

- **`shell`** puts the app together: layout, routing, and global services that exist once per app. It can use domains and `shared`, and domains can use its services.
- **`shared`** is the bottom layer: reusable utils and components with no app-wide state. It knows nothing about the rest of the app, not even `shell`.
- **Inside a domain:** `feature` → `ui` / `data` → `model`. Never the other way around, and never sideways into another domain.

So how does the holidays page show customer bookings? Usually the router in `shell` composes domains: each route lazy-loads a domain's feature, and a page can combine features from several domains. If two domains really need to share something, that's a signal to move it into `shared` or to give one domain a small, explicit public API. Either way, it's a deliberate decision instead of a sneaky import.

The exact names don't matter much. What matters is that the rules are written down somewhere a tool can check them.

## Tools

You don't need anything fancy. Pick one that fits your stack:

- **[Sheriff](https://sheriff-arch.github.io/sheriff/)**: lightweight, framework-agnostic, ESLint plugin plus CLI. Covers encapsulation and tag-based dependency rules. My default for single-repo TypeScript apps.
- **[Nx module boundaries](https://nx.dev/docs/features/enforce-module-boundaries)**: if you're already in an Nx monorepo, it's built in.
- **[eslint-plugin-boundaries](https://github.com/javierbrea/eslint-plugin-boundaries)**: element types and allowed dependencies, purely in ESLint.
- **[dependency-cruiser](https://github.com/sverweij/dependency-cruiser)**: very flexible rule engine for dependency graphs, great for catching cycles and orphans, and it can draw your graph.

Here's the structure above expressed as Sheriff rules:

```typescript
// sheriff.config.ts
import { sameTag, SheriffConfig } from "@sheriff-arch/sheriff-core";

export const config: SheriffConfig = {
  modules: {
    // first matching pattern wins, so specific ones go first
    "src/app/shell/<lib>": "shell",
    "src/app/shared/<lib>": "shared",
    "src/app/<domain>/<type>": ["domain:<domain>", "type:<type>"],
  },
  depRules: {
    root: ["shell", "shared"],
    shell: ["shell", "type:feature", "shared"],
    "domain:*": [sameTag, "shell", "shared"],
    "type:feature": ["type:ui", "type:data", "type:model", "shell", "shared"],
    "type:ui": ["type:model", "shared"],
    "type:data": ["type:model", "shell", "shared"],
    "type:model": "shared",
    shared: "shared",
  },
};
```

That's your whole architecture in about twenty lines. The agent tries a shortcut, gets a lint error, and has to find the proper way in or ask you.

## Beyond Imports: Generate, Don't Write

The same thinking applies beyond module boundaries. Anything the agent writes by hand, it can get wrong. Anything that's generated or checked, it can't.

The biggest example in most frontends is API code. Left alone, an agent will guess endpoint paths, invent response fields, and write a slightly different `User` type in three places. Instead:

1. **Get the OpenAPI spec first.** If your backend already publishes one, use it. If not, push for one, or write it together with the backend team before building the feature. It's the contract.
2. **Generate the client and types** from it with a tool like [openapi-generator](https://openapi-generator.tech), [Orval](https://orval.dev), or [Hey API](https://heyapi.dev).
3. **Treat generated code as read-only.** Regenerate it whenever the spec changes, never edit it by hand.

Now the agent can't call an endpoint that doesn't exist. If it's not in the spec, it doesn't compile. And when the backend changes the contract, the type errors point to exactly what needs fixing.

There's one loophole: nothing stops the agent from writing a raw `fetch` next to the generated client. Close it with ESLint's built-in `no-restricted-globals` (for `fetch`) or `no-restricted-imports` (for things like Angular's `HttpClient` or axios), allowed only inside `shared/api/`.

Strict TypeScript, a formatter, and tests the agent runs itself all follow the same logic: the less the agent decides freely, the fewer ways it can go wrong.

## Close the Loop

1. **Run it in CI**, not just in the editor, so nothing slips through. With Sheriff that's `npm run lint` plus `npx sheriff verify`, which checks the whole project, including files nobody touched.
2. **Tell the agent the checks exist.** One line in `AGENTS.md`: *"Architecture rules are enforced by lint. Run it after changes and never silence those errors."*
3. **Guard the rules themselves.** The easiest way for an agent to "fix" a violation is to loosen the config, add an `eslint-disable`, or edit generated code. Treat changes to architecture config and API specs like changes to CI: a human looks at them.
4. **Start loose, tighten over time.** On an existing codebase, begin with a few rules (no deep imports, no cycles) and add more as you clean up.

## Final Thought

Architecture that only lives in people's heads or in a document slowly erodes. That was true before AI, it just happens faster now.

The good news is that the fix is cheap. A small config file, a lint step, and generated code where you can turn your architecture from a set of good intentions into something the build actually checks, for humans and agents alike.

## Further Reading

- https://sheriff-arch.github.io/sheriff/
- https://nx.dev/docs/features/enforce-module-boundaries
- https://github.com/javierbrea/eslint-plugin-boundaries
- https://github.com/sverweij/dependency-cruiser
- https://openapi-generator.tech
- https://orval.dev
- https://heyapi.dev
