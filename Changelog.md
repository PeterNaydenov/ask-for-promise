## Release History



### 3.2.3 ( 2026-12-30)
- [x] Dev deps update. Vite - v.8.4.6;
- [x] Dev deps update. Typescript - v.7.1.2;
- [x] Security: Overrides for 'glob' (v.14.0.9) and 'minimatch' (v.11.0.31) in the dev dependencies of 'mocha' and 'c8'. Fixes the moderate 'minimatch' advisory GHSA-p9q2-3w37-w9wr (CPU DoS when compiling patterns). `npm audit` reports 0 vulnerabilities;
- [x] Build: The CommonJS and UMD bundles were rebuilt with Vite 8.4.6. The source and its behaviour are unchanged;



### 3.2.2 ( 2026-10-31)
- [x] Fix: Timed tasks remain alive until their promise settles, and list timeouts now deliver the same results array through `promise` and `onComplete`. Re-arming a timeout replaces the previous timer;
- [x] Compatibility: Removed the runtime dependency on `WeakRef`; document the required runtime APIs;
- [x] Docs: Correct error-first callback guidance and TypeScript type-only imports; include the README image and changelog in the package;
- [x] Build: Build before testing at publish time, and verify the packed package from external TypeScript consumers;
- [x] Test: Await asynchronous assertions in the original tests and fail on unhandled rejections. Verify both runtime entry points after installing the packed package, and run npm's JavaScript entry point for Windows compatibility;
- [x] Build: The build moved from Rollup to Vite. Vite builds with Rolldown and resolves the modules on its own. The 'rollup' and the three '@rollup/plugin-*' dev dependencies are gone;
- [x] Fix: '@rollup/plugin-node-resolve' was removed from the build. It was not needed, and its 'deepmerge' dependency had a prototype poisoning advisory with no fixed version;
- [x] The UMD bundle calls the AMD loader with the standard 'define ( dependencies, factory )' signature;
- [x] Test: The generated distributions are checked. The UMD bundle, the CommonJS bundle and the package entry points behave the same;
- [x] Test: The examples of the skill are run against the source and the shipped bundle. A change in the bundle that breaks a documented example fails the suite now;



### 3.2.1 ( 2026-10-11)
- [x] Fix: `require('ask-for-promise')` was typed with the ESM declarations (TypeScript reported the default export as not callable). Added `types/index.d.cts` and per-condition `types` in `exports`;
- [x] Fix: `askForPromise.sequence` / `askForPromise.all` types rejected valid steps (functions with parameters, plain return values, promises in `all`);
- [x] Types: `each` callback is now typed (`EachContext`, `EachCallback`); `askForPromise(list)` returns `AskListObject` with `promises: AskObject[]` and a numeric `index`; `timeout` returns the same object type; `expMsg` is optional;
- [x] Fix: rejections that the caller handled still crashed Node with an unhandled rejection: (1) any rejection in list mode — `onComplete` used a second, unobserved `Promise.all`; (2) `cancel()` on a task with an active `.timeout()` — the internal timer cleanup had no reject branch. List mode now shares one `Promise.all`, the timer is cleared on rejection too, and the internal timeout race is marked handled. Tests in `test/05.rejections.test.js`;
- [x] Docs: README "Long chain" example chained off `onComplete` (which returns `undefined`) and called a task object as a function. Rewritten with `task.promise.then`;
- [x] Fix: calling `timeout` from the `each` callback context threw `TypeError` (lost `this`), in both single and list mode;
- [x] Fix: single-mode `each` now passes `undefined` as the `index` argument, as documented, so extra args no longer shift into the `index` slot;
- [x] Build: `tsc --noEmit` now checks the shipped declarations against type tests in `test/types/` (ESM and CJS, via the package `exports`);
- [x] JSDoc: source now passes a strict `checkJs` type check (enabled in `tsconfig.json`, so the build enforces it). Added `AskListObject`, `EachListCallback`, `StepFunction` typedefs and `@overload`s for `askForPromise`;
- [x] Types: `.d.ts` / `.d.cts` now carry the JSDoc descriptions, so editors show docs on hover;
- [x] Removed a dead self-reference (`listOfPromiseObjects.promises`) in list mode;
- [x] Dev deps update. Rollup - v.4.64.5;
- [x] Skill: moved from `.agents/skills/` to top-level `skills/ask-for-promise/` so any agent can discover it, and shipped it in the npm package. Rewritten to the Agent Skills spec (agentskills.io): third-person description, `license`/`metadata` fields, self-contained references (`references/api.md`, `references/examples.md`) instead of paths into this repo, and three evaluations in `evals/evals.json`. Fixed wrong guidance (chaining off `onComplete`, list mode for unbounded events) and added the list-mode unbound `done` gotcha;



### 3.2.0 ( 2026-07-19)
- [x] `each` callback now receives the item `index` as a second argument;
- [x] Removed the `state` field from the `each` callback — it was always `'pending'` and never reflected the real promise state;
- [x] Test 'Array of promises (each)' was passing on assertions that never ran; rewritten as `async` and now actually verified;
- [x] Fix: `.timeout()` now also calls `task.done(expMsg)` when the timer fires, so the underlying `task.promise` settles with the fallback value (previously it stayed pending, leaking any in-flight resources and disagreeing with `onComplete`); for list mode each still-pending sub-promise is replaced with the fallback, while sub-promises that already settled keep their real value;
- [x] Fix: dropping a `task` with an active `.timeout()` no longer retains the askObject (and the per-item askObjects in list mode) for the full `ttl`. Wrapped `done`/`cancel` now `clearTimeout` the active handle on settlement, and `_timeout` holds the askObject via a `WeakRef` so the setTimeout callback doesn't pin it. All internal methods that used to capture `askObject` via closure now use `this` (or a WeakRef), since V8's tracing GC does not reclaim cycles where a closure on the object captures the object itself. Verified with `--expose-gc` and `FinalizationRegistry`: askObjects are now collected as soon as the user drops the reference;
- [x] Fix: `.timeout()` no longer ships a no-op `Promise.resolve(main)` call;
- [x] Fix: `askForPromise.sequence` and `askForPromise.all` used to silently swallow rejections from their step functions — a rejected step promise left the returned task pending forever, and a synchronous `throw` inside a step propagated out of the function instead of rejecting the task. Both now forward step failures (rejections, sync throws, and bad-list-entry TypeErrors) to `task.cancel(err)`, so calling code can `await task.promise` uniformly;
- [x] Build: removed unused `@types/node` devDependency;
- [x] Build: added `prepublishOnly` script so `dist/` is always rebuilt before publish;
- [x] New: added `.agents/skills/ask-for-promise/` — a Mavis skill that helps AI agents route a developer's use case to the right API (single mode, `sequence`, `all`, `timeout`, list mode with `.each`) and avoid the known gotchas. Lint clean; verified against a race-3-API-calls eval (with-skill picked single mode, surfaced the `done()`-with-no-value gotcha, and gave a tighter answer than the no-skill baseline);




### 3.1.1 ( 2026-04-21)
- [x] Fix: Types are not visible in npm package;


### 3.1.0 ( 2025-10-23 )
- [x] Typing updates; 
- [ ] Bug: Types are not visible in npm package;



### 3.0.2 ( 2025-10-01)
- [x] Dev dependencies package updates;



### 3.0.0 ( 2024-12-17)
- [x] Method 'each' added;
- [x] Documentation update;
- [x] Improvment of type definitions;
- [x] Method 'onComplete' can receive second argument - reject function;



### 2.0.3 ( 2024-01-31)
- [x] Fix: Folder 'dist' missing in npm package;



### 2.0.1 ( 2024-01-28)
- [x] Package.json: "exports" section was added. Allows you to use package as commonjs or es6 module without additional configuration;
- [ ] Bug: Folder 'dist' missing in npm package;



### 2.0.0 ( 2024-01-06)
- [x] Ask-for-promise becomes a ES6 module;



### 1.5.0 ( 2023-10-27)
- [x] JsDoc types;



### 1.4.0 ( 2023-10-15 )
- [x] AskForPromise.all - execute a list of promise functions in parallel;
- [x] AskForPromise.sequence - execute a list of promise functions in sequence;



### 1.3.0 (2017-07-16)

- [x] Promise with timeout;
- [x] Tests for promise with timeout;
- [x] Code Refactoring;
- [x] Documentation update;



### 1.2.2 (2017-02-04)

- [x] Documentation update;





### 1.2.1 (2016-07-10)

- [x] 'onComplete' function was added;
- [x] Documentation update;
- [x] Test cases for 'onComplete' function;
- [ ] Browser version



### 1.1.2 (2016-06-13)

 - [x] Fix typo in documentation;



### 1.1.1 (2016-06-13)

 - [x] Array as argument;
 - [x] Documentation update;
 - [x] Test case;
 - [ ] Browser version



### 1.0.0 (2016-03-12)

 - [x] Node.js module;
 - [x] Test package;
 - [x] Example file;
 - [ ] Browser version
