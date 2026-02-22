# Day 5 Lab — JavaScript to TypeScript Migration
## SwiftPay API Utilities

A single JavaScript file of API utility functions. Your task: migrate it to TypeScript
using **only Day 4 concepts** — generics, constraints, and utility types.

---

## Setup

```bash
npm install

# Run the JS version first — read the output
npm start

# After converting, type-check with:
npm run check

# Run the TypeScript version:
npm run start:ts
```

---

## Your Task

### Step 1 — Run the JS version
```bash
npm start
```
Read the output. Everything runs, but there are **2 hidden bugs** in the logic.
You will find them when TypeScript types are added.

### Step 2 — Rename the file
```bash
mv src/api.js src/api.ts
```

### Step 3 — Run the type checker
```bash
npm run check
```
Errors will appear. Read each one — do not fix randomly.

### Step 4 — Work through the file top to bottom

Each function has a comment telling you which Day 4 concept to apply:

| Function | Concept |
|---|---|
| `wrapResponse` | Generic interface `ApiResponse<T>` + generic function |
| `echo` | Generic function `<T>(value: T): T` |
| `findById` | Generic constraint `T extends { id: string }` |
| `merge` | Multiple type parameters `<T, U>` → `T & U` |
| `applyUpdate` | Utility type: `Partial<T>` |
| `toListItem` | Utility type: `Pick<T, keys>` |
| `toPublicTransaction` | Utility type: `Omit<T, keys>` |
| `getStatusLabels` | Utility type: `Record<K, V>` |

### Step 5 — Fix the 2 bugs TypeScript reveals
TypeScript will flag two lines in the demo section as errors.
Read the error messages carefully — they point directly at the bugs.

---

## Success Criteria

- [ ] `npm run check` passes with zero errors
- [ ] No `any` types anywhere
- [ ] All 8 functions have typed parameters and return types
- [ ] Both bugs found and fixed
