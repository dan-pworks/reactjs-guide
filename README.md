# ReactJS Guide

A practical, TypeScript-first guide to building modern web applications with React 19. It is written for working software engineers who already know JavaScript and want a clear mental model, typed examples, and the judgement to choose the right tool instead of the most popular one.

The material is organized as a roadmap rather than a reference dump: foundations, core concepts, every React hook, architecture, quality, executable guides, quick reference, and a capstone. Each note follows the same shape — mental model, rules, typed example, pitfalls, exercise, and sources — so the guide is as useful for a first read as it is for lookup later.

> **Start here:** [React for Software Engineers — Roadmap](00%20React%20Roadmap.md). It is the index, the reading order, and the map of every decision table in the guide.

## Summary

The guide takes a deliberate position on the parts of React that are easy to get wrong:

- **TypeScript is the default language**, not an afterthought. Props, hooks, context, reducers, API boundaries, and generics are all typed.
- **Vite is used for learning**, because it exposes the mechanics without framework magic. Framework choices (Next.js, React Router, Expo) are discussed where they matter, not assumed.
- **Hooks are grouped by mental model**, not alphabetically. Every hook in React 19.3 has a section, including the ones most guides skip.
- **SOLID is applied pragmatically** to components, hooks, and modules — as a lens for removing coupling, not as ceremony.
- **Security is part of quality**, including XSS, CSRF, CORS, and a complete JWT session architecture that keeps the durable token out of JavaScript's reach.
- **Behaviour is what gets tested**, with Vitest, Testing Library, MSW, and Playwright.
- **Every claim is sourced**, and every note carries a verification date.

| Section | What it covers | Notes |
|---|---|---|
| **1 · Foundations** | What React solves, setup on macOS/Linux/Windows, JSX, components, props, and TypeScript patterns | 4 |
| **2 · Core concepts** | State and one-way flow, lists and keys, events and forms, refs, context, and composition | 4 |
| **3 · Hooks** | Rules, state/context, refs, effects, performance, actions, advanced hooks, and custom hooks | 8 |
| **4 · Architecture** | SOLID in React, server vs client state, data fetching, routing, error boundaries, and folder structure | 3 |
| **5 · Quality** | Testing strategy, accessibility, XSS/CSRF/CORS, performance, and the React Compiler | 3 |
| **6 · Guides** | Build an app, build a feature end to end, add JWT sessions, debug, and translate commands across shells | 5 |
| **7 · Reference** | Hook cheatsheet, TypeScript cheatsheet and glossary, and the React 19 feature/source index | 3 |
| **8 · Capstone** | TaskFlow: a typed task board with CRUD, optimistic updates, routing, tests, and accessibility checks | 1 |

## Table of Contents

### Start here

- [React for Software Engineers — Roadmap](00%20React%20Roadmap.md)

### 1 · Foundations

- [What React Solves](01%20Foundations/01%20What%20React%20Solves.md)
- [Setup and Toolchain (macOS, Linux, Windows)](01%20Foundations/02%20Setup%20and%20Toolchain.md)
- [JSX, Components, and Props](01%20Foundations/03%20JSX%2C%20Components%2C%20and%20Props.md)
- [TypeScript with React](01%20Foundations/04%20TypeScript%20with%20React.md)

### 2 · Core Concepts

- [State and One-Way Data Flow](02%20Core%20Concepts/01%20State%20and%20One-Way%20Data%20Flow.md)
- [State Structure, Lists, Keys, and Conditional Rendering](02%20Core%20Concepts/02%20State%20Structure%2C%20Lists%2C%20Keys%2C%20and%20Conditional%20Rendering.md)
- [Events and Forms](02%20Core%20Concepts/03%20Events%20and%20Forms.md)
- [Refs, Context, and Composition](02%20Core%20Concepts/04%20Refs%2C%20Context%2C%20and%20Composition.md)

### 3 · Hooks

- [Hooks Overview and Rules](03%20Hooks/00%20Hooks%20Overview%20and%20Rules.md)
- [State and Context Hooks](03%20Hooks/01%20State%20and%20Context%20Hooks.md)
- [Ref Hooks](03%20Hooks/02%20Ref%20Hooks.md)
- [Effect Hooks](03%20Hooks/03%20Effect%20Hooks.md)
- [Performance Hooks](03%20Hooks/04%20Performance%20Hooks.md)
- [Action Hooks](03%20Hooks/05%20Action%20Hooks.md)
- [Advanced Hooks](03%20Hooks/06%20Advanced%20Hooks.md)
- [Custom Hooks](03%20Hooks/07%20Custom%20Hooks.md)

### 4 · Architecture

- [SOLID in React](04%20Architecture/01%20SOLID%20in%20React.md)
- [State Management and Data Fetching](04%20Architecture/02%20State%20Management%20and%20Data%20Fetching.md)
- [Routing, Error Boundaries, Suspense, and Folder Structure](04%20Architecture/03%20Routing%2C%20Error%20Boundaries%2C%20Suspense%2C%20and%20Folder%20Structure.md)

### 5 · Quality

- [Testing](05%20Quality/01%20Testing.md)
- [Accessibility and Security](05%20Quality/02%20Accessibility%20and%20Security.md)
- [Performance and React Compiler](05%20Quality/03%20Performance%20and%20React%20Compiler.md)

### 6 · Guides

- [Build a Typed App from Scratch](06%20Guides/01%20Build%20a%20Typed%20App%20from%20Scratch.md)
- [Build a Feature End to End](06%20Guides/02%20Build%20a%20Feature%20End%20to%20End.md)
- [JWT Authentication and Sessions](06%20Guides/05%20JWT%20Authentication%20and%20Sessions.md)
- [Debugging Playbook](06%20Guides/03%20Debugging%20Playbook.md)
- [Cross-Platform Command Reference](06%20Guides/04%20Cross-Platform%20Command%20Reference.md)

### 7 · Reference

- [Hooks Cheatsheet](07%20Reference/01%20Hooks%20Cheatsheet.md)
- [TypeScript Cheatsheet and Glossary](07%20Reference/02%20TypeScript%20Cheatsheet%20and%20Glossary.md)
- [React 19 Features and Sources](07%20Reference/03%20React%2019%20Features%20and%20Sources.md)

### 8 · Capstone

- [TaskFlow Capstone](08%20Capstone/01%20TaskFlow%20Capstone.md)

## How to use this guide

1. Read the [roadmap](00%20React%20Roadmap.md) first. It explains the phases and the time estimate.
2. Read phases 1–5 in order the first time; they build on each other.
3. Use the [hooks cheatsheet](07%20Reference/01%20Hooks%20Cheatsheet.md) and the [TypeScript cheatsheet](07%20Reference/02%20TypeScript%20Cheatsheet%20and%20Glossary.md) as lookup pages afterwards.
4. Work through the executable guides alongside any phase — they are the fastest way to turn the concepts into habits.
5. Finish with the [TaskFlow capstone](08%20Capstone/01%20TaskFlow%20Capstone.md) and its rubric.

Commands are written for macOS/Linux shells and Windows PowerShell. Code examples are inline and complete enough to copy; imports are omitted only when they are not the point of the example.

## Scope and versions

- **In scope:** web React with TypeScript, Vite, React Router, TanStack Query, testing, accessibility, security, and performance.
- **Out of scope:** React Native and Expo. Native rendering is a different problem with different primitives.

Versions verified against the npm registry and official documentation. Pin them and upgrade deliberately.

| Tool | Version |
|---|---|
| React / React DOM | 19.3.1 |
| TypeScript | 7.0.2 |
| Vite | 8.4.2 |
| Node.js | 26.x LTS |
| Vitest | 5.1.2 |
| Testing Library React | 16.3.3 |
| React Router | 8.5.3 |
| TanStack Query | 5.108.7 |
| React Compiler | 1.0.0 |

## Sources

- [react.dev](https://react.dev/)
- [React for Software Engineers — Roadmap](00%20React%20Roadmap.md)
- [React 19 Features and Sources](07%20Reference/03%20React%2019%20Features%20and%20Sources.md)

Verified 2026-12-12.
