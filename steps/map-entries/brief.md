# Approved plan inputs

Use the following record as planning data.

```json
{
  "run_id": "run_mxc1mdte_28hcj2",
  "step": "map-entries",
  "objective": "Add Map support to clsx in src/index.js only. Leave src/lite.js and every other file untouched, and add no file to the repository. The work splits into four parts that follow the ticket order. (1) Core Map handling (TICKET-001): in the argument-processing path, test `instanceof Map` before the plain-object branch. This detects direct Maps and subclasses. A Map from another realm fails the test and keeps the plain-object behavior. Iterate entries in insertion order. Emit `String(key)` only when the value is truthy under plain JS truthiness and the stringified key is non-empty. Never inspect or expand values. (2) Nesting and composition (TICKET-002): the existing array recursion routes a Map at any depth into the same Map handler. A Map that is a value of a plain object or of another Map is only a truthy value and is never inspected. Space joining reuses the existing separator logic, so an empty or no-output Map adds no token and no stray space. (3) Regression and full verification (TICKET-003): existing behavior for strings, numbers, arrays, plain objects and falsy arguments is unchanged. A single assertion script covers AC-001 to AC-013. It is supplied to `node --input-type=module` through stdin (a heredoc) or `--eval`, never saved as a file in the repository. It imports src/index.js by absolute path or file URL. The unmodified-code baseline for AC-013 comes from one method that does not touch the working tree. The script runs `git show HEAD:src/index.js` through `child_process.execFileSync` and imports the output as a `data:text/javascript` URL (base64-encoded). It writes no file, and it does not use `git stash`, `git checkout` or `git restore`. After the comparison, the working tree is confirmed unchanged by comparing `git diff | shasum` taken before and after, and by running `git status --porcelain`. (4) Scope check (TICKET-004): confirm that only src/index.js changed. Confirm that no untracked file exists and that no dependency, test suite, config or build file was added. The constraint ordering is: Map detection uses `instanceof` only, values are never expanded, and the change stays confined to src/index.js.",
  "verification": "All assertion checks run as one script piped to `node --input-type=module` through stdin or `--eval`. The script is never saved in the repository. It imports `clsx` from the absolute path of src/index.js. AC-001: assert `clsx(new Map([['a',true],['b',1]])) === 'a b'`. AC-002: assert `clsx(['x', new Map([['a',true]])]) === 'x a'` and `clsx([[['x',[new Map([['a',1]])]]]]) === 'x a'`. AC-003: assert a Map with keys z, a, m inserted in that order and all values truthy gives exactly 'z a m', not sorted. AC-004: build a Map with values false, 0, '', null, undefined, NaN and 0n plus one truthy entry, and assert the result is exactly that truthy entry's key. AC-005: build a Map with values {}, [], a function, '0' and a nested Map holding truthy entries, and assert the output is exactly the outer keys, with no key from the value objects, arrays or nested Maps. AC-006: assert a Map with keys 1, {}, Symbol('x'), null and true, all with truthy values, gives exactly '1 [object Object] Symbol(x) null true'. AC-007: assert a Map with a '' key and a truthy value plus non-empty keys emits no empty token, that the result equals its trim(), and that it contains no double space. AC-008: assert `clsx(new Map()) === ''`, that an all-falsy Map gives '', and that a Map whose only truthy entry has key '' gives ''. AC-009: assert `clsx('a', new Map(), 'b') === 'a b'` and `clsx('a', [new Map([['x',0]])], 'b') === 'a b'`. AC-010: define `class M extends Map {}` and assert `clsx(new M([['a',1]])) === 'a'`. AC-011: create a Map with `vm.runInNewContext('new Map([[\"a\",1]])')` and assert `clsx(m) === ''`. AC-012: assert `clsx({a:new Map([['b',1]])}) === 'a'`. AC-013: assert `clsx('a',0,null,undefined,false,['b',{c:true,d:0}],{e:1}) === 'a b c e'`. Also compare a set of similar existing-type inputs (strings, numbers, nested arrays, plain objects, falsy values) against the baseline. The baseline is `git show HEAD:src/index.js` read via `execFileSync` and imported as a base64 `data:text/javascript` URL. No file is written and no `git stash` is used. Before and after this comparison, record `git diff | shasum` and `git status --porcelain`, and assert both are identical, so the working tree is shown to be unchanged. AC-014: run the full script covering AC-001 to AC-013 this way, and check that the exit code is 0 (`echo $?`) and no assertion errors are printed. Also confirm the script is not stored anywhere in the repository. AC-015: run `git diff --name-only` and check the output is exactly `src/index.js`, with `src/lite.js` absent. AC-016: run `git diff -- package.json package-lock.json yarn.lock pnpm-lock.yaml` and check it is empty. Run `git diff --stat` and check it shows only src/index.js and no test, config or build file and no added dependency. Run `git status --porcelain` and check it lists only ` M src/index.js`, with no untracked files such as test, config, build, assertion or baseline files.",
  "acceptance_ids": [
    "AC-001",
    "AC-002",
    "AC-003",
    "AC-004",
    "AC-005",
    "AC-006",
    "AC-007",
    "AC-008",
    "AC-009",
    "AC-010",
    "AC-011",
    "AC-012",
    "AC-013",
    "AC-014",
    "AC-015",
    "AC-016"
  ],
  "requirements": [
    {
      "id": "FR-001",
      "text": "`src/index.js` MUST detect a `Map` argument passed directly to `clsx` using `instanceof Map` only."
    },
    {
      "id": "FR-002",
      "text": "`src/index.js` MUST detect a `Map` nested inside an array argument, at any array depth, using `instanceof Map`. It MUST process that `Map` by the same rules as a direct `Map`."
    },
    {
      "id": "FR-003",
      "text": "For each `Map` entry, in insertion order, `clsx` MUST emit `String(key)` when the value is truthy under plain JS truthiness."
    },
    {
      "id": "FR-004",
      "text": "`clsx` MUST skip any entry whose value is falsy. Falsy values are `false`, `0`, `''`, `null`, `undefined`, `NaN` and `0n`."
    },
    {
      "id": "FR-005",
      "text": "`clsx` MUST NOT expand or inspect `Map` values. An object, array, function, nested `Map` or the string `'0'` used as a value counts only as truthy and emits the key only."
    },
    {
      "id": "FR-006",
      "text": "`clsx` MUST convert every key with `String(key)`, whatever its type: number, object, Symbol, `null`, and so on. Examples: an object key gives `'[object Object]'`, and a Symbol key gives its `String()` form such as `'Symbol(x)'`."
    },
    {
      "id": "FR-007",
      "text": "`clsx` MUST skip an entry whose `String(key)` result is the empty string. It MUST NOT emit empty tokens."
    },
    {
      "id": "FR-008",
      "text": "Emitted `Map` keys MUST be separated from each other and from other output by single spaces, as for existing array and object handling. The result MUST have no leading, trailing or double spaces."
    },
    {
      "id": "FR-009",
      "text": "A `Map` that emits no keys, whether empty or with all values falsy, MUST contribute nothing to the output. `clsx(new Map())` MUST return exactly `''`."
    },
    {
      "id": "FR-010",
      "text": "Subclasses of `Map` MUST be handled as `Map`s. A `Map` from another realm fails `instanceof Map` and MUST keep today's plain-object behavior, contributing nothing from its entries."
    },
    {
      "id": "FR-011",
      "text": "A `Map` reached as a value of a plain object, or as a value inside another `Map`, MUST NOT be inspected. It counts only as a truthy value under the existing object rule or FR-003."
    },
    {
      "id": "FR-012",
      "text": "Existing behavior for strings, numbers, arrays, plain objects and falsy arguments MUST remain unchanged."
    },
    {
      "id": "FR-013",
      "text": "The change MUST be confined to `src/index.js`. `src/lite.js` and all other files MUST remain unmodified."
    },
    {
      "id": "NFR-001",
      "text": "Verification MUST use `node --input-type=module` assertions that cover direct `Map`, nested `Map`, insertion order, non-string keys, truthy and falsy values, the empty `Map`, subclasses and no value expansion. They MUST exit with code 0. Measurement: run the assertion script against `src/index.js` and check the exit code."
    },
    {
      "id": "NFR-002",
      "text": "The change scope MUST be verified with `git diff --name-only`. Its output MUST list only `src/index.js`. Measurement: compare the command output to that single path."
    },
    {
      "id": "NFR-003",
      "text": "The change MUST NOT add dependencies, a test suite, configuration or build changes. Measurement: confirm in `git diff` that `package.json` and the lockfiles are unchanged."
    }
  ],
  "acceptance": [
    {
      "id": "AC-001",
      "text": "Given `src/index.js` with Map support, when `clsx(new Map([['a', true], ['b', 1]]))` is run in a `node --input-type=module` assertion, then the result is exactly `'a b'` (FR-001, FR-003, FR-008).",
      "requirement_ids": [
        "FR-001",
        "FR-003",
        "FR-008"
      ]
    },
    {
      "id": "AC-002",
      "text": "Given a Map nested in arrays at depth one and at depth three, when `clsx(['x', new Map([['a', true]])])` and `clsx([[['x', [new Map([['a', 1]])]]]])` are run, then the results are exactly `'x a'` for both (FR-002, FR-008).",
      "requirement_ids": [
        "FR-002",
        "FR-008"
      ]
    },
    {
      "id": "AC-003",
      "text": "Given a Map with keys inserted in the order `'z'`, `'a'`, `'m'` and all values truthy, when `clsx` is called with it, then the result is `'z a m'`, in insertion order and not sorted (FR-003).",
      "requirement_ids": [
        "FR-003"
      ]
    },
    {
      "id": "AC-004",
      "text": "Given a Map with entries whose values are `false`, `0`, `''`, `null`, `undefined`, `NaN` and `0n`, plus one truthy entry, when `clsx` is called with it, then only the truthy entry's key is emitted (FR-004).",
      "requirement_ids": [
        "FR-004"
      ]
    },
    {
      "id": "AC-005",
      "text": "Given a Map whose values are `{}`, `[]`, a function, `'0'`, and a nested `Map` that has truthy entries, when `clsx` is called with it, then only the outer keys are emitted. No key from the value objects, arrays or nested Maps appears in the output (FR-005, FR-011).",
      "requirement_ids": [
        "FR-005",
        "FR-011"
      ]
    },
    {
      "id": "AC-006",
      "text": "Given a Map with keys `1`, `{}`, `Symbol('x')`, `null` and `true`, all with truthy values, when `clsx` is called with it, then the result is exactly `'1 [object Object] Symbol(x) null true'` (FR-006).",
      "requirement_ids": [
        "FR-006"
      ]
    },
    {
      "id": "AC-007",
      "text": "Given a Map with an entry whose key is `''` and a truthy value, plus entries with non-empty keys, when `clsx` is called with it, then no empty token is emitted and the result has no leading, trailing or double spaces (FR-007, FR-008).",
      "requirement_ids": [
        "FR-007",
        "FR-008"
      ]
    },
    {
      "id": "AC-008",
      "text": "Given an empty Map, a Map whose values are all falsy, and a Map whose only truthy entry has the key `''`, when `clsx` is called with each, then each result is exactly `''` (FR-009, FR-007).",
      "requirement_ids": [
        "FR-009",
        "FR-007"
      ]
    },
    {
      "id": "AC-009",
      "text": "Given an empty Map or a no-output Map placed between other arguments, as in `clsx('a', new Map(), 'b')` and `clsx('a', [new Map([['x', 0]])], 'b')`, when these are run, then both results are exactly `'a b'` (FR-008, FR-009).",
      "requirement_ids": [
        "FR-008",
        "FR-009"
      ]
    },
    {
      "id": "AC-010",
      "text": "Given `class M extends Map {}`, when `clsx(new M([['a', 1]]))` is run, then the result is `'a'` (FR-010).",
      "requirement_ids": [
        "FR-010"
      ]
    },
    {
      "id": "AC-011",
      "text": "Given a Map created in another realm (for example with `vm.runInNewContext('new Map([[\"a\", 1]])')`), when `clsx` is called with it, then the result is `''` because it is treated as a plain object (FR-010).",
      "requirement_ids": [
        "FR-010"
      ]
    },
    {
      "id": "AC-012",
      "text": "Given a plain object whose value is a Map with truthy entries, such as `clsx({ a: new Map([['b', 1]]) })`, when it is run, then the result is `'a'` and `'b'` is not emitted (FR-011).",
      "requirement_ids": [
        "FR-011"
      ]
    },
    {
      "id": "AC-013",
      "text": "Given the existing argument types, when `clsx('a', 0, null, undefined, false, ['b', { c: true, d: 0 }], { e: 1 })` and similar inputs are run, then the results are identical to those from the unmodified code, which is `'a b c e'` for this input (FR-012).",
      "requirement_ids": [
        "FR-012"
      ]
    },
    {
      "id": "AC-014",
      "text": "Given the full assertion script covering AC-001 to AC-013 is run with `node --input-type=module` against `src/index.js`, when it finishes, then it exits with code 0 and prints no assertion errors (NFR-001).",
      "requirement_ids": [
        "NFR-001"
      ]
    },
    {
      "id": "AC-015",
      "text": "Given the finished change, when `git diff --name-only` is run, then the output is exactly `src/index.js`, and `src/lite.js` is absent from it (FR-013, NFR-002).",
      "requirement_ids": [
        "FR-013",
        "NFR-002"
      ]
    },
    {
      "id": "AC-016",
      "text": "Given the finished change, when `git diff` is inspected for `package.json`, lockfiles, test files, configuration and build files, then none of them are modified and no dependency is added (FR-013, NFR-003).",
      "requirement_ids": [
        "FR-013",
        "NFR-003"
      ]
    }
  ],
  "tickets": [
    {
      "id": "TICKET-001",
      "story_points": 5,
      "depends_on": [],
      "acceptance_ids": [
        "AC-001",
        "AC-003",
        "AC-004",
        "AC-005",
        "AC-006",
        "AC-007",
        "AC-008",
        "AC-010",
        "AC-011"
      ]
    },
    {
      "id": "TICKET-002",
      "story_points": 3,
      "depends_on": [
        "TICKET-001"
      ],
      "acceptance_ids": [
        "AC-002",
        "AC-009",
        "AC-012"
      ]
    },
    {
      "id": "TICKET-003",
      "story_points": 5,
      "depends_on": [
        "TICKET-002"
      ],
      "acceptance_ids": [
        "AC-013",
        "AC-014"
      ]
    },
    {
      "id": "TICKET-004",
      "story_points": 1,
      "depends_on": [
        "TICKET-003"
      ],
      "acceptance_ids": [
        "AC-015",
        "AC-016"
      ]
    }
  ]
}
```
