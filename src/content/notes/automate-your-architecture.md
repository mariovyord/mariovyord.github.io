---
title: "Automating Frontend Architecture When Coding with AI"
description: "Why architectural rules need to be enforced by tools, not docs, once AI writes a big part of your code."
pubDate: "December 22 2026"
heroImage: "/images/automate-your-architecture.jpg"
tags: ["architecture", "frontend", "ai", "typescript"]
status: "seedling"
---

AI coding agents are great at shipping features and terrible at respecting boundaries. Ask one to "show the customer's bookings on the holidays page" and it will happily reach straight into `customers/state/customers.mapper.ts`, because that's the shortest path to working code.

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
2. **Dependency direction.** Components get their data from stores, and only stores talk to the backend. `shared` depends on nothing app-specific.
3. **Domain isolation.** `holidays` doesn't import from `customers` directly; it goes through an agreed API or shared code.
4. **No cycles.** Circular dependencies are an early sign of tangled modules.

## An Example Structure

Rules need a structure to protect. A layout that works well for most frontend apps, especially ones built on a design system:

```
src/app/
├── api/            # client generated from OpenAPI, never edited by hand (more below)
├── shell/          # app frame: layout, routing, global single-instance services (auth, error handling)
│   ├── layout/
│   └── auth/
├── shared/         # reusable, stateless building blocks: design system, utils, helpers
│   ├── ui/
│   └── util/
├── holidays/       # a domain (business area)
│   ├── index.ts              # public API: what the shell needs, like routes
│   ├── state/                # stores: call the generated API, hold the state
│   │   ├── index.ts          # exports the store and the types components need
│   │   ├── holidays.store.ts
│   │   └── holidays.mapper.ts  # not exported, so private
│   ├── holiday-list/         # a view
│   │   ├── holiday-list.ts
│   │   └── holiday-filters/  # child component, only used by this view
│   └── holiday-details/
└── customers/      # another domain, same idea
```

Components stay flat and close to the view that uses them. The only extra folder is `state/`, and it's there for a reason: it gives the rules something to grab onto.

Every module has an `index.ts` that acts as its public API. Anything not exported from it is off-limits to the rest of the app, which is exactly the shortcut from the intro. (Only module roots get one: an `index.ts` in a component folder would turn it into a module of its own.)

The rules that make it work:

- **`shell`** puts the app together: layout, routing, and global services that exist once per app. It can use domains and `shared`, and domains can use its services.
- **`shared`** is the bottom layer: reusable utils and components with no app-wide state. It knows nothing about the rest of the app, not even `shell`.
- **`api`** is generated code. Inside a domain, only `state` may use it, so components never call the backend directly.
- **Inside a domain:** components → `state` → `api`. Components get both data and types from `state/index.ts`, which re-exports whatever models they need. Nothing reaches sideways into another domain.

So how does the holidays page show customer bookings? Usually the router in `shell` composes domains: each route lazy-loads a domain's view, and a page can combine views from several domains. If two domains really need to share something, that's a signal to move it into `shared` or to give one domain a small, explicit public API. Either way, it's a deliberate decision instead of a sneaky import.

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
  entryFile: "src/main.ts",
  modules: {
    // first matching pattern wins, so specific ones go first
    "src/app/api": "api",
    "src/app/api/<generated>": "api", // generators often create subfolders
    "src/app/shell/<lib>": "shell",
    "src/app/shared/<lib>": "shared",
    "src/app/<domain>/state": ["domain:<domain>", "type:state"],
    "src/app/<domain>": ["domain:<domain>", "type:view"],
  },
  depRules: {
    root: ["shell", "shared", "api", "type:view"], // main.ts, app.routes.ts, app.config.ts
    api: "api",
    shell: ["shell", "shared", "api", "type:view"],
    shared: "shared",
    "domain:*": [sameTag, "shell", "shared", "api"],
    "type:view": ["type:state", "shell", "shared"], // components: no API
    "type:state": ["shell", "shared", "api"], // stores: API allowed
  },
};
```

That's your whole architecture in about twenty lines. The agent tries a shortcut, gets a lint error, and has to find the proper way in or ask you.

Sheriff doesn't check for circular dependencies, so pair it with dependency-cruiser or the `import/no-cycle` ESLint rule to cover that one too.

## Beyond Imports: Generate, Don't Write

The same thinking applies beyond module boundaries. Anything the agent writes by hand, it can get wrong. Anything that's generated or checked, it can't.

The biggest example is API code. Left alone, an agent will guess endpoint paths and invent response fields. Instead, generate the client and types from an OpenAPI spec (with [openapi-generator](https://openapi-generator.tech), [Orval](https://orval.dev), or [Hey API](https://heyapi.dev)) and never edit them by hand. Now an endpoint that isn't in the spec doesn't compile, and backend changes show up as type errors.

The generated code goes into the `api/` module, and the dependency rules keep data flowing one way:

```
api (generated services) → state (stores) → components
```

The same goes for your design system. When an agent needs a button, it will often grab the underlying library directly (say, Angular Material) instead of your design system component, bypassing its styling, theming, and accessibility. ESLint's built-in `no-restricted-imports` makes that an error everywhere except the design system itself:

```javascript
// eslint.config.js
{
  files: ["src/app/**/*.ts"],
  ignores: ["src/app/shared/ui/**"],
  rules: {
    "no-restricted-imports": ["error", {
      patterns: [{
        group: ["@angular/material/*"],
        message: "Use the design system components from shared/ui instead.",
      }],
    }],
  },
}
```

Strict TypeScript, a formatter, and tests the agent runs itself all follow the same logic: the less the agent decides freely, the fewer ways it can go wrong.

## Close the Loop

1. **Run it in CI**, not just in the editor, so nothing slips through. With Sheriff that's `npm run lint` plus `npx sheriff verify`, which checks the whole project, including files nobody touched.
2. **Tell the agent the checks exist.** One line in `AGENTS.md`: *"Architecture rules are enforced by lint. Run it after changes and never silence those errors."*
3. **Guard the rules themselves.** The easiest way for an agent to "fix" a violation is to loosen the config, add an `eslint-disable`, or edit generated code. Treat changes to architecture config and API specs like changes to CI: a human looks at them.
4. **Start loose, tighten over time.** On an existing codebase, begin with a few rules (no deep imports, no cycles) and add more as you clean up.

## Final Thought

Architecture that only lives in people's heads or in a document slowly erodes. That was true before AI, it just happens faster now.

The good news is that the fix is cheap. A small config file, a lint step, and generating code wherever possible are enough to turn your architecture from a set of good intentions into something the build actually checks, for humans and agents alike.

## Further Reading

- https://sheriff-arch.github.io/sheriff/
- https://nx.dev/docs/features/enforce-module-boundaries
- https://github.com/javierbrea/eslint-plugin-boundaries
- https://github.com/sverweij/dependency-cruiser
- https://openapi-generator.tech
- https://orval.dev
- https://heyapi.dev
