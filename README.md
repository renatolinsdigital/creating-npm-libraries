# Creating and publishing libraries on NPM
*Essential notes by Renato Lins*

![Repository banner](./banner/banner.png)

A library is code you write once and reuse many times: in your other projects, in your team's products, or in the projects of strangers around the world. The npm registry is where most of the JavaScript ecosystem shares that code, and publishing to it is simpler than it looks: a folder, a `package.json` file, a version number, and one command. What takes care, and what this tutorial focuses on, is everything around that command: choosing what goes into the package, making it work for both ESM and CommonJS consumers, versioning it honestly, releasing it in a repeatable way, and recovering when a release goes wrong.

__npm, the registry and npmjs.com:__ The word "npm" is used for three different things. There is the __command-line tool__ (`npm`) that comes with Node.js, the __registry__ (the public server at `registry.npmjs.org` that stores every published package), and the __website__ (npmjs.com), where each package has a page, a search and download statistics. Publishing means sending a package from the first to the second; the third one just displays the result.

__A running example:__ Along the tutorial we build `@your-scope/string-kit`, a tiny TypeScript library with three string helpers (`capitalize`, `slugify` and `truncate`). It is small on purpose, so the attention stays on the publishing process and not on the code. Wherever you see `@your-scope`, replace it with your own npm username or organization.

__Tested with:__ The example library was built, packed, installed and published end to end with Node.js 24, npm 11.13 and TypeScript 7.0, against a local test registry (see BONUS I), and the outputs shown in this tutorial are the real ones. The steps that need a real npmjs.com account, namely `npm login`, publishing to npmjs.com and the trusted publishing setup of Section 18, cannot be rehearsed that way: they follow npm's official documentation, and the `npm stage` and `npm trust` commands were checked against npm 12.2. npm's authentication rules are changing quickly (see Section 18), so when in doubt, the documentation at __docs.npmjs.com__ wins over these notes.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    A["1. Write<br/>code and tests"] --> B["2. Build<br/>compile to dist/"]
    B --> C["3. Check<br/>npm pack and dry run"]
    C --> D["4. Publish<br/>npm publish"]
    D --> E[("npm registry")]
    E --> F["5. Consume<br/>npm install"]
    D -.-> G["6. Maintain<br/>new versions, tags<br/>and deprecations"]
```

## Table of Contents

- [1. Considerations: Why publish a library on npm](#1-considerations-why-publish-a-library-on-npm)
- [2. How publishing works: from your folder to node_modules](#2-how-publishing-works-from-your-folder-to-node_modules)
- [3. Before you start: tools and accounts](#3-before-you-start-tools-and-accounts)
- [4. Choosing a package name and scope](#4-choosing-a-package-name-and-scope)
- [5. Creating the project](#5-creating-the-project)
- [6. Writing the library code](#6-writing-the-library-code)
- [7. Understanding package.json for libraries](#7-understanding-packagejson-for-libraries)
- [8. Module formats and the exports field](#8-module-formats-and-the-exports-field)
- [9. Building the library](#9-building-the-library)
- [10. Choosing what gets published](#10-choosing-what-gets-published)
- [11. Dependencies in libraries](#11-dependencies-in-libraries)
- [12. Testing the package before publishing](#12-testing-the-package-before-publishing)
- [13. Versioning with SemVer](#13-versioning-with-semver)
- [14. Documenting and licensing](#14-documenting-and-licensing)
- [15. Publishing the first version](#15-publishing-the-first-version)
- [16. Publishing a new version: the release routine](#16-publishing-a-new-version-the-release-routine)
- [17. Prereleases and dist-tags](#17-prereleases-and-dist-tags)
- [18. Automating releases from CI](#18-automating-releases-from-ci)
- [19. When something goes wrong](#19-when-something-goes-wrong)
- [20. Security checklist](#20-security-checklist)
- [Proposed exercises and answers](#proposed-exercises-and-answers)
- [BONUS I - Practicing with a local registry (Verdaccio)](#bonus-i---practicing-with-a-local-registry-verdaccio)
- [BONUS II - Notes on publishing React component libraries](#bonus-ii---notes-on-publishing-react-component-libraries)
- [Quick reference: the commands of this tutorial](#quick-reference-the-commands-of-this-tutorial)

---

### 1. Considerations: Why publish a library on npm

__Reuse without copy-paste:__ Code copied between projects drifts apart: a bug fixed in one copy stays alive in the others. A package has a single source of truth, and every project that uses it can upgrade when it is ready.

__Versioned, predictable upgrades:__ Every release has a version number that never changes its content once published. Consumers choose when to move to a newer version, and the version number tells them how risky the move is (see Section 13).

__One install command for everyone:__ `npm install your-package` works on any machine that has Node.js, in your editor's terminal, in CI servers and in your teammates' computers, with no extra setup.

__Types and documentation travel with the code:__ TypeScript declaration files (`.d.ts`) and the README are part of the package, so editors can autocomplete your functions and explain them while people use your library.

__Public or private:__ Public packages are free. Private packages on npm require a paid plan, and there are alternatives such as GitHub Packages or a self-hosted registry (BONUS I shows how to run one locally).

__What you learn:__ Maintaining a package teaches API design, semantic versioning, backwards compatibility, release hygiene and supply-chain security, which are skills that carry over to any software project.

Publishing is not always the right answer. Before creating a package, check whether something simpler solves your case:

| Situation | Simpler alternative |
|---|---|
| The code is used by one application only | Keep it in a folder of that application |
| Several applications in one repository share code | Workspaces (the `"workspaces"` field of `package.json`) |
| You need to share code privately with a team | A private registry or GitHub Packages |
| You want to try a library while developing it | `npm install ../my-library` (installs from a local folder) or `npm link` |

---

### 2. How publishing works: from your folder to node_modules

Before typing commands, it helps to have the vocabulary straight:

| Term | Meaning |
|---|---|
| __Package__ | A folder that contains a `package.json` file. It is what you publish. |
| __Registry__ | A server that stores packages and answers `npm install`. The default one is `https://registry.npmjs.org`. |
| __Tarball__ | A `.tgz` archive with the package files. It is what is uploaded to, and downloaded from, the registry. |
| __Version__ | A label such as `1.4.2`. Once published, a version can never be changed or reused. |
| __dist-tag__ | A named pointer to a version. `latest` is the one `npm install` uses by default. |
| __Scope__ | An owner prefix, such as `@your-scope/`, that groups packages under a user or organization. |

The next diagram shows the journey of your code. Notice the dotted line: `npm pack` is a way to look at what would be uploaded, but `npm publish` does not use its result (Section 16 explains why that matters).

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    SRC["Your project folder<br/>package.json, dist/, README..."] -->|"npm publish<br/>packs the folder and uploads it"| REG[("npm registry<br/>registry.npmjs.org")]
    SRC -.->|"npm pack<br/>writes a .tgz to inspect"| TGZ["name-X.Y.Z.tgz<br/>only for inspection"]
    REG -->|"npm install"| NM["Consumer project<br/>node_modules/your-package"]
    REG --- WEB["npmjs.com<br/>package page, search, statistics"]
```

When someone runs `npm install @your-scope/string-kit`, npm asks the registry for the package's metadata, picks the newest version that satisfies the requested range, downloads that version's tarball, verifies its integrity hash, unpacks it into `node_modules/` and records the exact version in the consumer's lockfile (`package-lock.json`). Your library never "runs" on the registry: the registry is just a very reliable file server with a version index.

---

### 3. Before you start: tools and accounts

You need three things: Node.js (which includes npm), an npm account and, strongly recommended, a Git repository.

__Node.js and npm:__ Install the LTS version from __nodejs.org__ (the bonus section of my [JavaScript quickstart](https://github.com/renatolinsdigital/javascript-quickstart#bonus---running-javascript-on-your-machine-using-nodejs) covers the installation and version managers such as nvm). Then check the versions:

```bash
node --version
npm --version
```

__An npm account:__ Create one at __npmjs.com__ and confirm your e-mail address. Then enable __two-factor authentication (2FA)__ in the account settings. It protects your packages from account takeover, and some of the newest publishing features described in Section 18 require it.

__Logging in from the terminal:__

```bash
npm login     # authenticates your machine (by default it opens your browser)
npm whoami    # prints your npm username when the login worked
```

__A Git repository:__ npm does not require Git, but you will want it: the `repository` field links your npm page back to the code, Git tags mark each release, and the automation of Section 18 runs from GitHub.

Ps. All commands in this tutorial work the same in Bash, PowerShell and Command Prompt. Where a command spans several lines, the `#` comments are valid in both Bash and PowerShell.

---

### 4. Choosing a package name and scope

The name is the first thing to decide, because it is the hardest one to change later (a package can be renamed only by publishing a new package). The rules:

- Lowercase letters, digits, hyphens, dots and underscores only, URL-safe, with no spaces, not starting with a dot or an underscore, and at most 214 characters (scope included).
- An __unscoped__ name (`string-kit`) must be unique in the whole registry. First come, first served.
- A __scoped__ name (`@your-scope/string-kit`) only needs to be unique inside your scope. The scope is your npm username or an organization you created on npmjs.com (organizations are free for public packages).
- npm may reject names that are too similar to an existing package (for example, one that differs only by punctuation), as a protection against typosquatting.
- Avoid names that imitate someone else's brand or package. npm has a dispute policy and can transfer or remove packages that violate it.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A(["Pick a name"]) --> B{"Publish under your own scope?<br/>@username/name or @org/name"}
    B -- Yes --> C["The name only needs to be<br/>unique inside your scope"]
    B -- No --> D["Run: npm view the-name"]
    D --> E{"What came back?"}
    E -- "404 Not Found" --> F["Probably free<br/>(npm can still reject names<br/>too similar to existing ones)"]
    E -- "Package details" --> G["Taken: choose another name<br/>or move to a scope"]
    C --> H(["Name chosen"])
    F --> H
```

You can ask the registry whether a name exists with `npm view`. A free name answers with a 404 error, which is the good news here:

```bash
npm view zz-this-name-should-not-exist-9f3a1c version
# npm error code E404
# npm error 404 Not Found - GET https://registry.npmjs.org/zz-this-name-should-not-exist-9f3a1c - Not found
```

__Scoped packages and visibility:__ Scoped packages are __private by default__ on npm, and private packages need a paid plan. To publish a scoped package publicly you must say so explicitly, either with `npm publish --access public` or, more conveniently, with `"publishConfig": { "access": "public" }` in `package.json` (Section 7). Unscoped packages are always public.

---

### 5. Creating the project

Create a folder, start Git and let npm generate the first `package.json`. Passing `--scope` makes npm prefix the name for you:

```bash
mkdir string-kit
cd string-kit
git init
npm init --scope=@your-scope
```

Without `-y`, `npm init` asks questions (name, version, description, entry point, test command, repository, keywords, author, license). With `npm init --scope=@your-scope -y` it accepts all the defaults and produces this:

```json
{
  "name": "@your-scope/string-kit",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "type": "commonjs"
}
```

The defaults are a starting point, not a recommendation for a library: we will change the version, the license, the module type and the entry points in Section 7. Next, install TypeScript as a development dependency (`-D`), create the `.gitignore` and organize the folders:

```bash
npm install -D typescript
```

```text
string-kit/
├── src/
│   └── index.ts          the library source
├── test/
│   └── index.test.mjs    tests that run against the built files
├── dist/                 generated by the build (not committed, but published)
├── .gitignore
├── CHANGELOG.md
├── LICENSE
├── package.json
├── README.md
└── tsconfig.json
```

The `.gitignore` keeps generated and private things out of the repository. Notice that `dist/` is in it: this will matter in Section 10.

```text
node_modules/
dist/
*.tgz
.env
```

Ps. Do you really need TypeScript? No: a library written in plain JavaScript can be published exactly as it is, with no build step. TypeScript is used here because most libraries today ship type declarations, and the build step lets us practice a complete workflow.

---

### 6. Writing the library code

The public API of a library is whatever the entry file exports. Everything else is an internal detail you can change freely. Create `src/index.ts`:

```typescript
/** Uppercases the first character of a string. */
export function capitalize(text: string): string {
  return text.charAt(0).toUpperCase() + text.slice(1);
}

/** Turns "Hello, World!" into "hello-world". */
export function slugify(text: string): string {
  return text
    .normalize("NFKD")
    .replace(/[̀-ͯ]/g, "")
    .toLowerCase()
    .trim()
    .replace(/[^a-z0-9]+/g, "-")
    .replace(/^-+|-+$/g, "");
}

/** Cuts a string to `max` characters, adding an ellipsis when it was cut. */
export function truncate(text: string, max: number): string {
  return text.length <= max ? text : text.slice(0, max - 1) + "…";
}
```

The `/** ... */` comments are not decoration: the TypeScript compiler copies them into the generated `.d.ts` file, so people see them in their editors when they hover over your functions.

Node.js has a built-in test runner (`node:test`), so a small library needs no testing framework. Create `test/index.test.mjs`. It imports from `dist/`, that is, it tests the __built__ files, which are the same files your users will receive:

```javascript
import test from "node:test";
import assert from "node:assert/strict";
import { capitalize, slugify, truncate } from "../dist/index.js";

test("capitalize", () => {
  assert.equal(capitalize("hello"), "Hello");
});

test("slugify", () => {
  assert.equal(slugify("  Olá, Mundo! "), "ola-mundo");
});

test("truncate", () => {
  assert.equal(truncate("abcdef", 4), "abc…");
  assert.equal(truncate("abc", 4), "abc");
});
```

The build and the test script are set up in Sections 7 and 9. Once they are, `npm test` builds the library and runs these tests with `node --test`.

---

### 7. Understanding package.json for libraries

The `package.json` is the manifest of your package: npm, Node.js, bundlers, editors and the npmjs.com page all read it. For a library, these are the fields that matter. Here is the complete file for our example:

```json
{
  "name": "@your-scope/string-kit",
  "version": "0.1.0",
  "description": "Tiny helpers for working with strings",
  "keywords": ["string", "slug", "capitalize", "truncate"],
  "license": "MIT",
  "author": "Your Name <you@example.com>",
  "repository": {
    "type": "git",
    "url": "git+https://github.com/your-user/string-kit.git"
  },
  "bugs": "https://github.com/your-user/string-kit/issues",
  "homepage": "https://github.com/your-user/string-kit#readme",
  "type": "module",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "default": "./dist/index.js"
    },
    "./package.json": "./package.json"
  },
  "files": ["dist"],
  "sideEffects": false,
  "engines": { "node": ">=18" },
  "publishConfig": { "access": "public" },
  "scripts": {
    "build": "tsc",
    "test": "npm run build && node --test",
    "prepack": "npm run build",
    "prepublishOnly": "npm test"
  },
  "devDependencies": {
    "typescript": "^7.0.2"
  }
}
```

(The exact TypeScript version in `devDependencies` is whatever `npm install -D typescript` wrote for you.) A field-by-field guide:

| Field | What it does |
|---|---|
| `name` | The package name, including the scope (Section 4). |
| `version` | The current version (Section 13). A new library usually starts at `0.1.0`, or at `1.0.0` once you are ready to promise a stable API. |
| `description`, `keywords` | Shown on the npm page and used by the npm search. |
| `license` | An [SPDX identifier](https://spdx.org/licenses/) such as `MIT`, `Apache-2.0` or `ISC`. Without a license, other people have no legal permission to use your code. |
| `author`, `repository`, `bugs`, `homepage` | Links on your npm page. The `repository.url` must match the real GitHub repository exactly if you use the provenance features of Section 18. |
| `type` | `"module"` makes `.js` files ES modules. The default, `"commonjs"`, is what `npm init` writes. |
| `main`, `types` | The legacy entry points. Older tools and editors still read them, so keep them in sync with `exports`. |
| `exports` | The modern entry points: which file each kind of consumer receives, and which paths are public (Section 8). |
| `files` | The allowlist of what goes into the tarball (Section 10). |
| `sideEffects` | `false` tells bundlers the library has no import-time side effects, so unused exports can be removed (tree-shaking). Use `["**/*.css"]` if only CSS files have side effects. |
| `engines` | The Node.js versions you support. npm only prints a warning on a mismatch, but it documents your intent. |
| `publishConfig` | Settings applied only when publishing, such as `access`, `tag`, `registry` and `provenance`. |
| `scripts` | `build`, `test` and the lifecycle scripts of Section 16. |
| `dependencies`, `devDependencies`, `peerDependencies` | What your library needs (Section 11). |
| `private` | When `true`, npm refuses to publish the package. Great for application repositories and monorepo roots. |
| `bin` | Maps command names to files, for libraries that also ship a command-line tool. |

The `private` flag fails like this, on a real publish:

```text
npm error code EPRIVATE
npm error This package has been marked as private
npm error Remove the 'private' field from the package.json to publish it.
```

Ps. `npm publish --dry-run` does __not__ report `EPRIVATE`. It is one more reason to read the dry-run output with your own eyes instead of trusting the exit code alone.

---

### 8. Module formats and the exports field

JavaScript has two module systems: __ES modules__ (`import` / `export`) and __CommonJS__ (`require` / `module.exports`). If you need a refresher, see [Section 26 of my JavaScript quickstart](https://github.com/renatolinsdigital/javascript-quickstart#26-understanding-javascript-module-systems). A library author must decide which of them the package speaks, and the `exports` field of `package.json` is where that decision is written down.

`exports` does two jobs. First, it maps the package name to a file, with different files for different consumers (these are called __conditions__). Second, it makes the package __encapsulated__: only the paths listed there can be imported. Trying to reach into `dist/` directly fails on purpose, so you remain free to reorganize your internals:

```javascript
import("@your-scope/string-kit/dist/index.js").catch((e) => console.log(e.code));
// ERR_PACKAGE_PATH_NOT_EXPORTED
```

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A["Consumer writes import or require<br/>of the package name"] --> B{"Does package.json have<br/>an exports field?"}
    B -- No --> C["Legacy lookup:<br/>the main field, then index.js"]
    B -- Yes --> D{"Is the requested path<br/>listed in exports?"}
    D -- No --> E["Error:<br/>ERR_PACKAGE_PATH_NOT_EXPORTED"]
    D -- Yes --> F{"First matching condition,<br/>from top to bottom"}
    F -- "types" --> G["TypeScript reads<br/>the .d.ts file"]
    F -- "import" --> H["The ESM file"]
    F -- "require" --> I["The CommonJS file"]
    F -- "default" --> J["The fallback file"]
```

Conditions are matched __in the order they appear__, so `types` must come first, and `default` should come last. The `"./package.json"` entry is a courtesy: many tools read your `package.json`, and once `exports` exists they can only do so if it is listed.

Now the practical question: ESM only, or both formats?

| Option | When to choose it | Cost |
|---|---|---|
| __ESM only__ (what our example does) | The simplest option, and the right default for new libraries aimed at modern tooling. | Consumers need a modern Node.js to `require()` it: Node.js 20.19+, 22.12+ and 24 can load ES modules with `require()`, older ones need a dynamic `import()`. |
| __Dual: ESM and CommonJS__ | Your users include older Node.js versions or CommonJS-only projects. | A bundler step, two outputs and an `exports` map with more conditions. |

We tested the ESM-only package with the two checkers of Section 12. `publint` was happy, and so was Node.js 24 (`require()` worked in a CommonJS file). `attw` ("Are the types wrong?"), however, correctly warned that older CommonJS consumers "will need to use a dynamic import". That is the trade-off in one sentence.

To publish both formats, use a build tool that can emit them. __tsup__ used to be the popular choice, but it announced that it is no longer actively maintained and recommends its successor, __tsdown__. A verified setup looks like this. Install the tools:

```bash
npm install -D tsdown typescript
```

Create `tsdown.config.ts`:

```typescript
import { defineConfig } from "tsdown";

export default defineConfig({
  entry: ["src/index.ts"],
  format: ["esm", "cjs"],
  dts: true,
  clean: true,
});
```

Change these fields in `package.json` (the file extensions match what tsdown emits: `.mjs` and `.d.mts` for ESM, `.cjs` and `.d.cts` for CommonJS):

```json
{
  "type": "module",
  "main": "./dist/index.cjs",
  "module": "./dist/index.mjs",
  "types": "./dist/index.d.cts",
  "exports": {
    ".": {
      "import": {
        "types": "./dist/index.d.mts",
        "default": "./dist/index.mjs"
      },
      "require": {
        "types": "./dist/index.d.cts",
        "default": "./dist/index.cjs"
      }
    },
    "./package.json": "./package.json"
  },
  "scripts": {
    "build": "tsdown"
  }
}
```

After `npm run build`, the `dist/` folder contains `index.mjs`, `index.d.mts`, `index.cjs` and `index.d.cts`, and `attw` reports "No problems found" for all four resolution modes. Note that each format has its own `types` condition: a `.d.ts` that serves both formats is a classic source of subtle typing bugs.

Ps. Whatever format you choose, run `publint` and `attw` before every release (Section 12). They catch `exports` mistakes that no test of your own code can see.

---

### 9. Building the library

Our TypeScript source cannot run on every consumer's machine, so we compile it into plain JavaScript plus declaration files, in the `dist/` folder. Create `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "rootDir": "src",
    "outDir": "dist",
    "declaration": true,
    "strict": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

| Option | Why it is there |
|---|---|
| `target` | The JavaScript version of the output. `ES2022` runs on every supported Node.js version. |
| `module`, `moduleResolution` | `NodeNext` makes TypeScript follow the same rules as Node.js, which matches our `"type": "module"`. |
| `rootDir`, `outDir` | Compile `src/` into `dist/` keeping the structure. |
| `declaration` | Generates the `.d.ts` files, which carry the types to your users. |
| `strict` | The strictest type checking, recommended for any new code. |
| `include` | Only `src/` is compiled, so tests and config files stay out of `dist/`. |

Run the build and look at the result:

```bash
npm run build
```

```text
dist/
├── index.d.ts
└── index.js
```

The generated declaration file is what editors read to autocomplete your library, comments included:

```typescript
/** Uppercases the first character of a string. */
export declare function capitalize(text: string): string;
/** Turns "Hello, World!" into "hello-world". */
export declare function slugify(text: string): string;
/** Cuts a string to `max` characters, adding an ellipsis when it was cut. */
export declare function truncate(text: string, max: number): string;
```

Since the `build` script exists, `npm test` (which builds first and then runs `node --test`) works as well. The right tool depends on the library:

| Tool | Good for |
|---|---|
| `tsc` | Simple TypeScript libraries with one output format (what we use). |
| __tsdown__ | TypeScript libraries that need ESM and CommonJS plus bundled declarations (Section 8). |
| __Vite library mode__ | UI component libraries that also ship CSS and assets (BONUS II). |
| __Rollup__, __esbuild__ | Custom pipelines with full control over the output. |
| No build at all | Plain JavaScript libraries, with types written as JSDoc comments or a hand-written `.d.ts`. |

The `dist/` folder is generated, so it stays out of Git, but it __must__ exist when you publish. That is why Section 16 builds automatically right before the tarball is created.

---

### 10. Choosing what gets published

A package should contain what consumers need and nothing else: no tests, no config files, no secrets. npm decides what to include in the tarball with this logic:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A["npm pack or npm publish"] --> B{"Does package.json have<br/>a files field?"}
    B -- Yes --> C["Only the listed files and folders,<br/>plus the always-included files"]
    B -- No --> D{"Is there an .npmignore?"}
    D -- Yes --> E["Everything except<br/>what .npmignore lists"]
    D -- No --> F{"Is there a .gitignore?"}
    F -- Yes --> G["Everything except what .gitignore lists<br/>(dist/ is usually ignored: empty package!)"]
    F -- No --> H["Everything in the folder"]
```

__The allowlist (`files`) is the safe way.__ Our `"files": ["dist"]` says: publish `dist/` and nothing else. npm always adds, regardless of the list, the `package.json`, the README, the LICENSE and the files named in `main` and `bin`. It never includes things like `.git`, `node_modules`, `.npmrc` or `package-lock.json`. That is why our tarball has just five files:

```bash
npm pack --dry-run
```

```text
npm notice package: @your-scope/string-kit@0.1.0
npm notice Tarball Contents
npm notice 42B LICENSE
npm notice 53B README.md
npm notice 360B dist/index.d.ts
npm notice 611B dist/index.js
npm notice 1.1kB package.json
npm notice Tarball Details
npm notice name: @your-scope/string-kit
npm notice version: 0.1.0
npm notice filename: your-scope-string-kit-0.1.0.tgz
npm notice package size: 1.1 kB
npm notice unpacked size: 2.1 kB
npm notice total files: 5
```

(Your sizes will differ. `--dry-run` lists the files without writing the `.tgz`.) Now see what happens when the `files` field is forgotten. In this experiment `dist/` is listed in `.gitignore` (as it should be) and there is also a `.env` file in the folder that the `.gitignore` of the experiment did not mention:

```text
npm notice 9B .env
npm notice 42B LICENSE
npm notice 53B README.md
npm notice 1.0kB package.json
npm notice 639B src/index.ts
npm notice 423B test/index.test.mjs
npm notice 253B tsconfig.json
```

Two disasters in one list: the built `dist/` folder is __missing__ (npm obeyed the `.gitignore`, so the package would be published empty and useless), and the `.env` file would be published to the whole world. Both are avoided by the allowlist, which takes priority over `.gitignore` for the paths it lists.

__.npmignore:__ This file works like `.gitignore`, but only for the tarball. It is a denylist, so any new file you forget to list is published. Prefer `files`, and make `npm pack --dry-run` a habit.

Ps. Once a version is published, its contents cannot be changed or removed from the registry's history (Section 19). A secret that reaches the registry must be treated as leaked: revoke it, then publish a clean version.

---

### 11. Dependencies in libraries

A library plays two roles at once: it is a project (which has tools to build and test it) and a dependency of other projects. `package.json` has three sections to separate these concerns:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    LIB["Your library<br/>package.json"] --> DEP["dependencies<br/>code your library imports at runtime"]
    LIB --> PEER["peerDependencies<br/>things the consumer must provide,<br/>for example react"]
    LIB --> DEV["devDependencies<br/>build, test and lint tools"]
    DEP -->|"installed for consumers"| C["Consumer node_modules"]
    PEER -->|"uses the consumer's own copy<br/>(npm installs it if missing)"| C
    DEV -.->|"never installed for consumers"| X["Stays on your machine and CI"]
```

| Section | Put here | Example |
|---|---|---|
| `dependencies` | Packages your published code imports and cannot work without. | A date-parsing helper used inside your functions. |
| `devDependencies` | Everything needed only to build, test or lint. | `typescript`, `tsdown`, test tools. |
| `peerDependencies` | Packages that must be __shared__ with the consumer's project, so only one copy exists. Typical for frameworks. | `react` for a React component library. |

We saw this working: our library has TypeScript as a `devDependency`, and when the consumer project installed it (Section 12), npm added just `1 package`: the library itself.

Prefer __zero or few runtime dependencies__. Each dependency you add is installed into all your users' projects, adds to their install time and their security exposure, and can break your package when it changes. If you only need one small function, consider writing it yourself.

For peer dependencies, declare a __range__, not a single version, so the library works with several major versions of the host:

```json
{
  "peerDependencies": {
    "react": ">=18",
    "react-dom": ">=18"
  },
  "peerDependenciesMeta": {
    "react-dom": { "optional": true }
  }
}
```

In this example `react` is required and `react-dom` is optional: marking a peer as `"optional": true` is the way to say "only needed for one optional feature of the library". Do not list the same package in both `dependencies` and `peerDependencies`, and remember to also add each peer to `devDependencies` (with a concrete version) so you can build and test against it.

Ps. A lockfile (`package-lock.json`) is for __applications__: it pins every version for repeatable installs. For a library, commit it for your own CI (Section 16 uses `npm ci`), but know that it is not published and consumers never use it: they resolve your `dependencies` ranges themselves.

---

### 12. Testing the package before publishing

Your unit tests prove that the code works. They cannot prove that the __package__ works: that the right files are in the tarball, that `exports` points to files that exist, that the types resolve. The only reliable test is to install the package the way a consumer would, before publishing.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    A["npm pack"] --> B["Install the .tgz<br/>in a separate project"]
    B --> C["Try import, require<br/>and the types"]
    C --> D["Run publint and attw"]
    D --> E{"Everything fine?"}
    E -- Yes --> F(["Ready to publish"])
    E -- No --> G["Fix package.json or the build"]
    G --> A
```

__Step 1: pack.__ `npm pack` runs the `prepack` script (which builds), creates the tarball in the current folder and prints its content. For a scoped package the file name drops the `@` and turns the `/` into a hyphen:

```bash
npm pack
# your-scope-string-kit-0.1.0.tgz
```

__Step 2: install it in a throwaway project.__ npm can install directly from a `.tgz` file, which is the closest rehearsal of the real installation:

```bash
mkdir ../consumer
cd ../consumer
npm init -y
npm install ../string-kit/your-scope-string-kit-0.1.0.tgz
```

__Step 3: use it in every way a consumer could.__ Create these three files in the consumer folder and run the first two:

```javascript
// esm.mjs
import { slugify, capitalize } from "@your-scope/string-kit";
console.log("ESM :", slugify("Hello, World!"), capitalize("npm"));
```

```javascript
// cjs.cjs
const { truncate } = require("@your-scope/string-kit");
console.log("CJS :", truncate("abcdefghij", 5));
```

```typescript
// check.ts
import { slugify } from "@your-scope/string-kit";
const ok: string = slugify("x");
// @ts-expect-error a number must be rejected by the types
slugify(123);
console.log(ok);
```

```bash
node esm.mjs      # ESM : hello-world Npm
node cjs.cjs      # CJS : abcd…
npm install -D typescript
npx tsc --noEmit --module nodenext --moduleResolution nodenext --strict --skipLibCheck check.ts
```

If `tsc` prints nothing, the types resolve and the `@ts-expect-error` line proved that wrong calls are rejected.

__Step 4: run the package linters__ from the library folder. Both read your `package.json` and the real tarball contents:

```bash
npx publint                         # checks the package.json fields and the exports
npx @arethetypeswrong/cli --pack .  # checks that the types resolve for every kind of consumer
```

`publint` prints "All good!" or a list of errors, warnings and suggestions (it will, for example, remind you to set `engines` and `sideEffects`). `attw` prints a table showing how the package resolves in Node.js (from CommonJS and from ESM) and in bundlers.

__Why not `npm link`?__ `npm link` makes your folder appear inside another project through a symbolic link. It is great for quick experiments, but it hides packaging mistakes: the consumer sees your whole folder, including files that `files` would have left out, and a library that depends on a peer such as React may end up using two copies of it. Installing the tarball shows you exactly what the world will get.

---

### 13. Versioning with SemVer

Semantic Versioning (SemVer) gives meaning to the three numbers of a version, `MAJOR.MINOR.PATCH`. The meaning is a promise to your users: they can read the number and know how risky the upgrade is.

| Kind of change | Bump | Example |
|---|---|---|
| Bug fix or internal change, nothing new for the user | __PATCH__ | `1.2.3` → `1.2.4` |
| New functionality that does not break existing code | __MINOR__ | `1.2.4` → `1.3.0` |
| A change that can break code that worked before | __MAJOR__ | `1.3.0` → `2.0.0` |

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A(["You changed the library"]) --> B{"Could code that already uses<br/>the library stop working?"}
    B -- Yes --> C["MAJOR<br/>1.4.2 to 2.0.0"]
    B -- No --> D{"Did you add<br/>new functionality?"}
    D -- Yes --> E["MINOR<br/>1.4.2 to 1.5.0"]
    D -- No --> F["PATCH<br/>1.4.2 to 1.4.3"]
```

What counts as "breaking" is wider than it looks. Removing or renaming an export is obvious, but so are changing a parameter or return type, changing documented behavior, dropping support for a Node.js version, changing the module format, and removing a path from `exports` (Section 8).

__Changing the version with `npm version`:__ Do not edit the number by hand. The command updates `package.json` and the lockfile together and, inside a Git repository, can also commit and tag:

```bash
npm version patch      # 0.1.0 to 0.1.1
npm version minor      # 0.1.1 to 0.2.0
npm version major      # 0.2.0 to 1.0.0
npm version 1.4.2      # an exact version
```

Inside a Git repository with a clean working tree, each of these also creates a commit named after the version and a tag with a `v` prefix (for example `v0.1.1`). If the working tree has uncommitted changes, npm stops with `Git working directory not clean.` To change only the files and handle Git yourself, which is what the release routine of Section 16 does, add `--no-git-tag-version`:

```bash
npm version minor --no-git-tag-version
```

__Versions are forever.__ A published `name@version` can never be changed or reused, even if you unpublish it (Section 19). If you publish `1.0.0` with a mistake, the fix is `1.0.1`. This is a feature: it guarantees that a lockfile created today installs the very same code next year.

__How consumers receive your versions:__ When someone runs `npm install @your-scope/string-kit`, npm writes a __range__ to their `package.json`. The caret is the default:

| Range | Accepts | Example with `1.2.3` |
|---|---|---|
| `1.2.3` | Exactly this version | only `1.2.3` |
| `~1.2.3` | Patch updates | `1.2.3` up to, but not including, `1.3.0` |
| `^1.2.3` | Minor and patch updates | `1.2.3` up to, but not including, `2.0.0` |

Ps. While the major version is `0`, SemVer says that anything may change at any time, and npm is stricter: `^0.1.0` accepts only `0.1.x`. That is the range npm wrote for our consumer project. The convention is to bump the __minor__ number for breaking changes while in `0.x`, and to publish `1.0.0` when you are ready to promise a stable API.

---

### 14. Documenting and licensing

The package page on npmjs.com is built from your `package.json` and your README, and for most visitors it is the only documentation they will ever read. These are the files a library should have:

__README.md:__ What the library is in one sentence, how to install it, a minimal working example, the API reference (or a link to it), the supported environments and how to contribute. npm shows the README that was in the tarball of that version, so fixing a typo in it requires a new version.

__LICENSE:__ The full text of your license, matching the `license` field of `package.json`. If you are unsure which one to choose, __choosealicense.com__ compares the common ones (MIT is the most popular for small libraries).

__CHANGELOG.md:__ A human-readable list of what changed in each version, so users can decide whether to upgrade. The [Keep a Changelog](https://keepachangelog.com) format is a good default: an `Unreleased` section at the top that you fill while working, and one section per released version.

```markdown
# Changelog

## [Unreleased]

## [0.2.0] - 2026-12-01

### Added
- `truncate()` cuts long strings and adds an ellipsis.

### Fixed
- `slugify()` now removes accents ("Olá" becomes "ola").

## [0.1.0] - 2026-11-20

### Added
- First release: `capitalize()` and `slugify()`.
```

__Maintainer notes (optional but valuable):__ A `RELEASING.md` file with the routine of Section 16, written once, saves you from reconstructing it from memory on a Friday evening. A `docs/` folder can hold longer guides, such as "getting started" and "publishing", that the README links to. Keep them out of the tarball with the `files` allowlist: they live in the repository, not in `node_modules`.

---

### 15. Publishing the first version

You have a name, a build, a clean tarball, a tested install and a README. Before the first `npm publish`, run through this checklist:

- `npm whoami` prints your username (you are logged in, Section 3).
- `npm test` passes.
- `npm pack --dry-run` lists only the files you expect (Section 10).
- The tarball installs and works in a throwaway project, and `publint` and `attw` are happy (Section 12).
- `version`, `license`, `repository` and `publishConfig.access` (for scoped packages) are set in `package.json`.
- The changes are committed and tagged (`git tag -a v0.1.0 -m "0.1.0"`).

Then do a rehearsal and the real thing:

```bash
npm publish --dry-run    # runs the checks and the build, lists the files, publishes nothing
npm publish              # for an unscoped package, or when publishConfig.access is "public"
npm publish --access public    # first publish of a scoped package, if publishConfig.access is not set
```

The output ends with the line that matters, naming the registry, the tag and the visibility:

```text
npm notice Publishing to https://registry.npmjs.org/ with tag latest and public access
+ @your-scope/string-kit@0.1.0
```

Here is what happens behind that one command:

```mermaid
sequenceDiagram
    actor M as Maintainer
    participant CLI as npm CLI
    participant R as npm registry
    M->>CLI: npm publish
    Note over CLI,R: Run prepublishOnly and prepack<br/>(tests and build), then<br/>pack the folder into a tarball
    CLI->>R: Upload the tarball
    R-->>CLI: 2FA is required
    CLI->>M: Ask for the 2FA code
    M->>CLI: Enter the code
    CLI->>R: Upload again with 2FA
    R-->>CLI: Version stored, latest updated
    CLI-->>M: + @your-scope/string-kit@0.1.0
```

Remember that a dry run is a rehearsal for the packing and the checks, not for the whole process: `--dry-run` does run your lifecycle scripts (`prepublishOnly`, `prepack` and so on), so keep them free of side effects such as sending notifications or deploying.

__Verifying the publication.__ Do not stop when the command ends. Check what the registry actually has, and install it in an empty folder, exactly as a stranger would:

```bash
npm view @your-scope/string-kit
```

```text
@your-scope/string-kit@0.1.0 | MIT | deps: none | versions: 1
Tiny helpers for working with strings
https://github.com/your-user/string-kit#readme

dist-tags:
latest: 0.1.0

published just now
```

```bash
mkdir /tmp/fresh-check && cd /tmp/fresh-check    # on Windows, use any empty folder
npm init -y
npm install @your-scope/string-kit               # npm writes "^0.1.0" to package.json
node --input-type=module -e "import { slugify } from '@your-scope/string-kit'; console.log(slugify('It works!'))"
```

The package page at `https://www.npmjs.com/package/@your-scope/string-kit` appears right away, but the search results can take a few minutes to catch up.

Ps. Do not worry if the first publish feels heavy. The routine of the next section makes every later release a matter of minutes, and Section 18 shows how to automate the repetitive parts.

---

### 16. Publishing a new version: the release routine

A release is a sequence of small steps that must happen in order. Doing them from memory is how a wrong build reaches the registry, so write the routine down (this is what a `RELEASING.md` is for) and follow it every time. `X.Y.Z` is the new version.

```bash
# 1. Prepare the release: bump, commit and tag
npm test                                  # never release a red build
npm version X.Y.Z --no-git-tag-version    # sets the version in package.json and the lockfile
# move the CHANGELOG.md entries under "## [X.Y.Z] - <date>", then:
git add package.json package-lock.json CHANGELOG.md
git commit -m "chore(release): X.Y.Z"
git tag -a vX.Y.Z -m "X.Y.Z"
git push origin main
git push origin vX.Y.Z
```

```bash
# 2. Build and publish, from the tagged commit
npm login                           # once per machine
git describe --exact-match --tags   # must print vX.Y.Z
npm ci                              # clean install from the lockfile
npm pack                            # builds dist/ and writes your-scope-string-kit-X.Y.Z.tgz to inspect
npm publish --dry-run               # runs the checks and the build, lists the files, publishes nothing
npm publish                         # asks for your two-factor code
```

Add to the first block any other file that repeats the version, such as a documentation page or a badge. If you do not need to edit the changelog between the bump and the commit, `npm version X.Y.Z` (without `--no-git-tag-version`) does the bump, the commit and the tag in one step, as long as the working tree is clean. On Windows, run the commands from PowerShell.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A["Tests pass on main"] --> B["npm version X.Y.Z --no-git-tag-version"]
    B --> C["Move the changelog entries<br/>under the new version heading"]
    C --> D["Commit: chore(release): X.Y.Z"]
    D --> E["Tag: git tag -a vX.Y.Z"]
    E --> F["Push the branch and the tag"]
    F --> G{"Does git describe --exact-match --tags<br/>print vX.Y.Z?"}
    G -- No --> H["Wrong commit checked out:<br/>git checkout vX.Y.Z"]
    H --> G
    G -- Yes --> I["npm ci"]
    I --> J["npm pack<br/>inspect the file list"]
    J --> K["npm publish --dry-run"]
    K --> L["npm publish<br/>enter the 2FA code"]
```

__What each safety step is for:__

- `git describe --exact-match --tags` prints the tag that points to the current commit. If it fails with `fatal: no tag exactly matches '<commit>'`, your folder is on some other commit (maybe with experimental changes), and publishing now would put the wrong code under the right number.
- `npm ci` deletes `node_modules/` and installs exactly what the lockfile says. It proves the build works from a clean state, not just on your machine's accumulated state.
- `npm pack` builds `dist/` (through the `prepack` script) and writes the tarball so you can look at it. Open the file list, check the size.
- `npm publish --dry-run` repeats everything except the upload.

__What `npm publish` really does.__ It takes the name and the version from the `package.json` of the folder it runs in, packs that folder again, and uploads the result. Run without arguments, it never reads the `.tgz` that `npm pack` wrote, nor that file's name: the name was generated from `package.json` in the first place, and the file is there only for you to inspect. (You can publish a specific tarball by passing its path, as in `npm publish ./your-scope-string-kit-0.3.0.tgz`, and then npm uploads exactly that file.) npm also knows nothing about Git. It will publish whatever is in the folder, including uncommitted edits, which is precisely why the `git describe` check exists.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    PJ["package.json<br/>name and version"] --> PUB["npm publish"]
    DIR["The folder<br/>files and dist/"] --> PUB
    PUB --> REG[("npm registry")]
    PACK["npm pack"] -.-> TGZ["The .tgz file<br/>never read by npm publish"]
    DIR -.-> PACK
```

__Lifecycle scripts.__ npm runs scripts at specific moments of `pack` and `publish`, which is how the build happens automatically. We checked the real order by printing a message from each hook:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A["prepublishOnly<br/>runs only for publish"] --> B["prepack"]
    B --> C["prepare"]
    C --> D["The tarball is created"]
    D --> E["postpack"]
    E --> F["Upload to the registry"]
    F --> G["publish script"]
    G --> H["postpublish"]
```

`npm pack` runs only `prepack`, `prepare` and `postpack`. That is why our `package.json` has `"prepack": "npm run build"` (the build happens for both commands) and `"prepublishOnly": "npm test"` (the tests run only before a real publish, and also during a dry run). `prepublishOnly` is the safety net: if a test fails, the upload never starts.

---

### 17. Prereleases and dist-tags

Sometimes you want people to try a new version without everyone receiving it. SemVer has prerelease versions for that (`0.4.0-beta.0`), and npm has __dist-tags__ for distributing them. A dist-tag is a movable label attached to a version. `npm install your-package` installs whatever the `latest` tag points to, and `npm install your-package@beta` installs whatever `beta` points to.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A["npm version preminor --preid=beta<br/>0.3.0 to 0.4.0-beta.0"] --> B["npm publish --tag beta"]
    B --> C["Testers run<br/>npm install your-package@beta"]
    C --> D{"Is the beta good?"}
    D -- No --> E["npm version prerelease<br/>0.4.0-beta.1, then publish --tag beta again"]
    E --> C
    D -- Yes --> F["npm version 0.4.0<br/>npm publish (tag latest)"]
```

npm protects the `latest` tag from accidents: publishing a prerelease version without choosing a tag is refused.

```bash
npm version preminor --preid=beta --no-git-tag-version    # 0.3.0 to 0.4.0-beta.0
npm publish
# npm error You must specify a tag using --tag when publishing a prerelease version.

npm publish --tag beta
# npm notice Publishing to https://registry.npmjs.org/ with tag beta and public access
# + @your-scope/string-kit@0.4.0-beta.0
```

Managing the tags later is done with `npm dist-tag`:

```bash
npm dist-tag ls @your-scope/string-kit
# beta: 0.4.0-beta.0
# latest: 0.3.0

npm dist-tag add @your-scope/string-kit@0.4.0-beta.0 next    # create or move a tag
npm dist-tag rm @your-scope/string-kit next                  # remove a tag
```

A consumer who installs with `@beta` gets a range that follows the prerelease line (npm wrote `^0.1.2-beta.0` in our test). When the beta is ready, you can either publish the final version normally (`npm version 0.4.0`, then `npm publish`), or point `latest` to an existing version:

```bash
npm dist-tag add @your-scope/string-kit@0.4.0 latest
```

Ps. The `latest` tag is a pointer, so it can also be used to undo a bad release without deleting anything: move it back to the previous good version while you prepare the fix. It does not help people who already installed the bad version, which is the case for `npm deprecate` (Section 19).

---

### 18. Automating releases from CI

The routine of Section 16 is reliable, but it depends on one person's laptop, one person's login and one person's patience. Moving the second half of it (build, check, publish) to a CI server makes releases repeatable, removes publishing credentials from personal machines and lets npm record __where__ a package was built. The tag you push at the end of step 1 becomes the trigger.

__A moving target:__ npm changed its authentication model a lot in a short time, and the old recipe ("store an `NPM_TOKEN` secret in the repository and run `npm publish`") is the part that is disappearing.

```mermaid
timeline
    title npm publishing security, recent milestones
    2025 : July - trusted publishing (OIDC) becomes generally available
         : December - classic tokens are revoked
    2026 : Staged publishing adds a human approval step
         : July - npm v12 becomes the latest release
    2027 : January, expected - tokens that bypass 2FA can no longer publish directly
```

Classic tokens no longer work, tokens with write access are now short-lived (granular tokens expire, with a maximum of 90 days), and npm announced that granular tokens configured to bypass 2FA will lose the ability to publish directly, a change targeted for around January 2027. The replacements are:

| Method | How it works | When to use it |
|---|---|---|
| __Trusted publishing (OIDC)__ | No secret is stored anywhere. The CI job proves its identity (repository and workflow) to npm for a few minutes. | The default choice for GitHub Actions, GitLab CI/CD and CircleCI. |
| __Staged publishing__ | CI uploads the version to a waiting area with `npm stage publish`. It only becomes public after a maintainer approves it with 2FA. | When you want automation __and__ a human decision on every release. Needs npm 11.15 or newer. |
| A token in the repository secrets | A long-lived credential used by the job. | Avoid it. It is the thing the two methods above replace. |

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A["The maintainer pushes the tag vX.Y.Z"] --> B["GitHub Actions runs the workflow<br/>npm ci, then npm publish or npm stage publish"]
    B --> C["The job asks GitHub for a short-lived<br/>OIDC identity (id-token: write)"]
    C --> D{"Does npm have a Trusted Publisher<br/>for this repository and workflow file?"}
    D -- No --> E["Publish rejected"]
    D -- Yes --> F{"Which command ran?"}
    F -- "npm publish" --> G["The version goes public,<br/>with a provenance attestation"]
    F -- "npm stage publish" --> H["The version waits in the staging area"]
    H --> I["The maintainer runs npm stage approve<br/>and confirms with 2FA"]
    I --> G
```

__Setting up trusted publishing for GitHub Actions:__

1. __Publish the first version by hand__ (Section 15). The package must already exist on the registry before you can configure a trusted publisher for it.
2. __Register the trusted publisher.__ On npmjs.com, open the package, go to its settings and find the "Trusted Publisher" section. Choose GitHub Actions and fill in: your GitHub user or organization, the repository name, and the __file name__ of the workflow (with the `.yml` extension, living in `.github/workflows/`). The environment name is optional. The same can be done from the terminal with npm 11.15 or newer and 2FA enabled on your account:

```bash
npm trust github @your-scope/string-kit --file publish.yml --repo your-user/string-kit --allow-publish
```

   (Use `--allow-stage-publish` instead of, or together with, `--allow-publish` to allow staged publishing.)

3. __Check the `repository` field.__ The `repository.url` in `package.json` must exactly match the GitHub repository, or the publish is rejected.
4. __Add the workflow__ `.github/workflows/publish.yml`:

```yaml
name: Publish package

on:
  push:
    tags:
      - "v*"

permissions:
  contents: read
  id-token: write # lets the job ask GitHub for the short-lived identity that npm checks

jobs:
  publish:
    runs-on: ubuntu-latest # trusted publishing needs GitHub-hosted runners
    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v6
        with:
          node-version: "24"
          registry-url: "https://registry.npmjs.org"
          package-manager-cache: false # npm's own example disables the dependency cache here

      - name: Check that the tag matches the version in package.json
        run: test "v$(node -p "require('./package.json').version")" = "$GITHUB_REF_NAME"

      - run: npm ci

      - run: npm publish # runs prepublishOnly (tests) and prepack (build) first
```

The `id-token: write` permission is the critical line. Trusted publishing requires npm CLI 11.5.1 or newer and Node.js 22.14 or newer: the Node.js 24 above satisfies it, but if you need a newer npm (for staged publishing, for example), print `npm --version` in the job and add a step with `npm install -g npm@latest`. The "check the tag" step is our own addition: it fails the job when someone pushes `v1.2.3` while `package.json` still says `1.2.2`, which would otherwise publish the wrong version under the right tag.

With this in place, a release is just step 1 of Section 16: bump, commit, tag and push the tag. The `git describe` check is no longer needed, since the job always checks out exactly the tagged commit.

__Provenance for free.__ When you publish through trusted publishing from a public repository, npm automatically generates a __provenance attestation__: a signed statement, shown on the package page, that this tarball was built from this commit by this workflow. There is no `--provenance` flag to remember. (Provenance is not generated for private repositories.)

__Adding a human gate with staged publishing.__ Replace the last step by `npm stage publish` and the version waits instead of going live. A maintainer with 2FA then reviews and approves it:

```bash
npm stage list @your-scope/string-kit    # versions waiting for approval, with their ids
npm stage view <stage-id>                # details of one of them
npm stage download <stage-id>            # download the staged tarball to inspect it
npm stage approve <stage-id>             # publish it (asks for 2FA)
npm stage reject <stage-id>              # discard it
```

__Limits worth knowing.__ Self-hosted runners are not supported. An existing trusted publisher cannot be edited (delete it and create a new one). npm does not validate the configuration when you save it, so typos in the repository or workflow name only show up when the first publish fails. And a new configuration must complete its first successful publish within 2 days, or it expires.

Ps. Publishing from your own machine, with `npm login` and a 2FA prompt, as in Sections 15 and 16, remains how the first version gets published. Since the rules for tokens that bypass 2FA are in transition, check docs.npmjs.com before building any process around a token.

---

### 19. When something goes wrong

Mistakes in a published package are not rare, and the registry is designed so that history cannot be rewritten: __"once published, a package cannot change"__. So the toolbox is about adding new versions and labeling old ones, with removal available only in narrow cases.

| What you see | Meaning | What to do |
|---|---|---|
| `You cannot publish over the previously published versions: 0.1.0` (error `E403`) | That version already exists, and versions can never be reused. | Bump with `npm version` and publish again. |
| `You must specify a tag using --tag when publishing a prerelease version.` | You tried to publish `1.0.0-beta.0` as `latest`. | `npm publish --tag beta` (Section 17). |
| `E402` `You must sign up for private packages` | A scoped package was published without public access. | `npm publish --access public`, or set `publishConfig.access` (Section 4). |
| `E404` `Scope not found` | The scope is neither your username nor an organization you belong to. | Use your own scope, or create the organization on npmjs.com. |
| `ENEEDAUTH` or `E401` | You are not logged in, or your token is invalid or expired. | `npm login`, then `npm whoami`. |
| `EOTP` | A 2FA code is required, or the one you typed was wrong. | Try again with a fresh code. |
| `E403` `Package name too similar to existing package` | npm's typosquatting protection rejected the name. | Choose another name or move to a scope. |
| `EPRIVATE` | `"private": true` is set in `package.json`. | Remove it (Section 7). |
| The package installs, but `import` fails or files are missing | A packaging mistake: `files`, `exports` or the build. | Sections 8, 10 and 12. Publish a fixed patch version. |

When a bad version is already live, follow this path:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A(["A bad version is live"]) --> B{"Was it published less than 72 hours ago,<br/>and does no other public package depend on it?"}
    B -- Yes --> C["npm unpublish name@version<br/>(that version number is burned forever)"]
    B -- No --> D{"No dependents, fewer than<br/>300 downloads last week and a single owner?"}
    D -- Yes --> C
    D -- No --> E["npm deprecate name@version 'message'"]
    C --> F["Fix the code and publish<br/>a NEW version"]
    E --> F
```

__Deprecating__ keeps the version installable but makes npm print your message to everyone who installs it. It is the right tool for most cases, and it works at any time:

```bash
npm deprecate "@your-scope/string-kit@0.1.2" "Contains a bug, please use 0.1.3 or later"
# anyone who installs it sees:
# npm warn deprecated @your-scope/string-kit@0.1.2: Contains a bug, please use 0.1.3 or later

npm deprecate "@your-scope/string-kit@<0.2.0" "Please upgrade to 0.2.0 or later"    # a range of versions
npm deprecate "@your-scope/string-kit@0.1.2" ""                                      # an empty message removes the deprecation
```

__Unpublishing__ removes versions, and the policy limits it on purpose, because other projects may depend on them:

```bash
npm unpublish @your-scope/string-kit@0.1.2    # one version
npm unpublish @your-scope/string-kit --force  # the whole package
```

- You can unpublish within 72 hours of publishing, if no other public package depends on yours.
- After 72 hours you can only unpublish if no public package depends on it, it had fewer than 300 downloads in the last week and it has a single owner.
- A `name@version` that was used can never be used again, and an unpublish cannot be undone.
- If you remove every version, you must wait 24 hours before publishing any new version of that package.

Ps. If a __secret__ was published (a token, a password, a `.env` file), unpublishing is not a fix. Copies may already exist in caches and mirrors. Revoke the credential first, then publish the cleaned version.

---

### 20. Security checklist

A published package runs on other people's machines and in their CI, so a compromised release is a supply-chain incident. These habits reduce the risk:

- __Protect your account:__ enable 2FA, and keep your recovery options up to date.
- __Publish through an allowlist:__ `"files": ["dist"]`, and read `npm pack --dry-run` before every release (Section 10).
- __Keep credentials out of the repository:__ never commit an `.npmrc` that contains an `_authToken`, and prefer trusted publishing, which has no token to leak (Section 18).
- __Control who can trigger a release:__ in the workflow of Section 18, pushing a tag publishes. Use GitHub's tag and branch protection so that not everyone with write access can push `v*` tags, and consider staged publishing for a human approval.
- __Keep few dependencies:__ each one is a door into your users' projects (Section 11). Review what you add, and run `npm audit` regularly.
- __Do not rely on install scripts or exotic dependencies:__ avoid `postinstall` in libraries, and do not depend on git or URL dependencies. npm's July 2026 announcement lists new install-time defaults in npm 12 (`allowScripts` off, `--allow-git` and `--allow-remote` set to `none`), so scripts may not run, and such dependencies may not install, for your users.
- __Build in CI with `npm ci`:__ the lockfile makes the build repeatable and the provenance attestation makes it verifiable.
- __If a token leaks,__ revoke it immediately in your npm account settings, then publish a clean version if the package was affected.

---

### Proposed exercises and answers

##### 1. Choosing a name

Pick a name for a small library of your own and check three candidates against the registry. Decide whether to publish it unscoped or under your scope, and explain why.

**Tip**: A `404` from `npm view` is the good answer here.

##### 2. Preparing package.json

`npm init -y` generated `"version": "1.0.0"`, `"license": "ISC"`, `"main": "index.js"` and `"type": "commonjs"`. Which fields would you add or change to turn it into a library manifest for an ESM-only TypeScript package?

**Tip**: Review Sections 7 and 8.

##### 3. Build and inspect

Create the `capitalize` function from Section 6, add a `tsconfig.json`, run the build and list the files generated in `dist/`. Which file will editors use to autocomplete your function?

##### 4. The forgotten allowlist

A teammate removed the `files` field from `package.json`, and `dist/` is in `.gitignore`. Predict what `npm pack --dry-run` will list, why it is dangerous, and how to fix it.

**Tip**: Review Section 10.

##### 5. Testing like a consumer

Pack your library, install the tarball in a new folder, and call it from one `.mjs` file and one `.cjs` file. Then run `publint`. What does `attw` tell you if the package is ESM-only?

##### 6. Choosing the bump

Your library is at `1.4.2`. Which version comes next in each case? (a) A typo in an error message is fixed. (b) A new optional parameter with a default value is added to `truncate`. (c) `slugify` is renamed to `toSlug`, with no alias. (d) Support for Node.js 18 is dropped. (e) A development dependency is updated.

##### 7. Publishing to a local registry

Start Verdaccio (BONUS I), create a user, publish your library to it and install it from there in another project. Then try to publish the same version a second time. What happens?

##### 8. A beta release

Publish `0.2.0-beta.0` with the `beta` tag, install it in a project with `@beta`, and then release `0.2.0` as `latest`. Which command does npm refuse if you forget the tag?

##### 9. The release routine

From memory, write the commands for releasing version `0.2.0`: first the preparation, then the publish. Where does the `git describe` check go, and what does it protect you from?

##### 10. Rescue operation

You published `0.3.0` last night and found a bug this morning. Three projects already installed it. What do you do?

**Tip**: Review Section 19. Can you unpublish it?

#### Answers (Try to solve yourself before checking these solutions)

```bash
# 1. Choosing a name
npm view my-awesome-lib version      # 404: probably free
npm view my-awesome-utils version    # prints a version: taken
npm view @your-scope/my-awesome-lib version    # a scope only needs to be unique to you
# A scoped name is the safe choice: no collisions, and it groups your packages.
# Remember publishConfig.access = "public" (or --access public) for the first publish.
```

```text
2. Preparing package.json
- version: "0.1.0" (or keep 1.0.0 if you already promise a stable API)
- license: the one you really chose (for example "MIT"), plus a matching LICENSE file
- type: "module"
- main, types and exports: point to ./dist/index.js and ./dist/index.d.ts, with types first
- files: ["dist"]
- repository, bugs, homepage, description, keywords, author
- sideEffects: false, and engines
- publishConfig: { "access": "public" } for a scoped package
- scripts: build, test, prepack and prepublishOnly
- devDependencies: typescript (installed with npm install -D)
```

```text
3. Build and inspect
dist/index.js      the compiled JavaScript
dist/index.d.ts    the type declarations: this is the file editors use for autocomplete
```

```text
4. The forgotten allowlist
npm obeys .gitignore when there is no "files" field and no .npmignore, so the tarball lists the
sources, the config files and anything unignored (even a .env), but NOT dist/. The package would
be published empty and useless, and could leak private files.
Fix: add "files": ["dist"] to package.json and check npm pack --dry-run again.
```

```bash
# 5. Testing like a consumer
npm pack
mkdir ../consumer && cd ../consumer && npm init -y
npm install ../my-lib/your-scope-my-lib-0.1.0.tgz
node esm.mjs    # import { capitalize } from "@your-scope/my-lib"
node cjs.cjs    # const { capitalize } = require("@your-scope/my-lib")
cd ../my-lib && npx publint
npx @arethetypeswrong/cli --pack .
# For an ESM-only package attw warns that CommonJS consumers on older Node.js versions
# will need a dynamic import(), because require() cannot load an ES module there.
```

```text
6. Choosing the bump (from 1.4.2)
(a) typo in a message               -> PATCH -> 1.4.3
(b) new optional parameter          -> MINOR -> 1.5.0
(c) slugify renamed to toSlug       -> MAJOR -> 2.0.0
    (keeping slugify as a deprecated alias would make it a MINOR: 1.5.0)
(d) dropping Node.js 18             -> MAJOR -> 2.0.0
(e) updating a devDependency        -> no release on its own (users receive nothing different)
```

```bash
# 7. Publishing to a local registry
npx verdaccio --config ./config.yaml --listen 4873    # in one terminal
npm adduser --registry http://localhost:4873 --auth-type=legacy
npm publish --registry http://localhost:4873
npm install @your-scope/my-lib --registry http://localhost:4873    # in another project
npm publish --registry http://localhost:4873
# npm error You cannot publish over the previously published versions: 0.1.0.
# Bump the version first: npm version patch
```

```bash
# 8. A beta release
npm version 0.2.0-beta.0 --no-git-tag-version
npm publish --tag beta
npm install @your-scope/my-lib@beta            # in a test project
npm version 0.2.0 --no-git-tag-version
npm publish                                    # becomes latest
# Forgetting the tag on a prerelease:
# npm error You must specify a tag using --tag when publishing a prerelease version.
```

```bash
# 9. The release routine
# 1. Prepare
npm test
npm version 0.2.0 --no-git-tag-version
# move the CHANGELOG.md entries under "## [0.2.0] - <date>", then:
git add package.json package-lock.json CHANGELOG.md
git commit -m "chore(release): 0.2.0"
git tag -a v0.2.0 -m "0.2.0"
git push origin main
git push origin v0.2.0

# 2. Build and publish
npm login
git describe --exact-match --tags   # must print v0.2.0
npm ci
npm pack
npm publish --dry-run
npm publish
# git describe goes right after the login and before the build: npm knows nothing about Git, so
# without it you could publish another branch, or uncommitted edits, as 0.2.0.
```

```text
10. Rescue operation
- Unpublishing may be allowed by the policy (less than 72 hours, and no public package depends
  on it), but it is the wrong tool: the three projects that already installed 0.3.0 have it in
  their lockfiles, so their clean installs (npm ci) would start failing, and the number 0.3.0
  could never be used again.
- Fix the bug and publish 0.3.1 (it becomes "latest" automatically).
- Deprecate the bad version so everybody who installs it is told what to do:
    npm deprecate "@your-scope/my-lib@0.3.0" "Contains a bug, please use 0.3.1 or later"
- Add a "Fixed" entry to the CHANGELOG, and mention the bad version.
```

---

### BONUS I - Practicing with a local registry (Verdaccio)

The first time you run `npm publish` for real, it is hard to relax: the registry is public and versions are forever. [Verdaccio](https://verdaccio.org) is a lightweight npm registry that runs on your machine. It speaks the same protocol as the real one, so you can practice every command of this tutorial (publish, view, install, tags, deprecation, even the duplicate version error) with zero consequences. Most of the commands in the sections above were rehearsed this way.

Create a folder for the registry and put a minimal `config.yaml` in it:

```yaml
storage: ./storage
auth:
  htpasswd:
    file: ./htpasswd
    max_users: 100
packages:
  "@*/*":
    access: $all
    publish: $authenticated
  "**":
    access: $all
    publish: $authenticated
log: { type: stdout, format: pretty, level: warn }
```

Start it (it keeps running in that terminal, stop it with `Ctrl + C`), and keep the `storage` folder and `htpasswd` file out of Git:

```bash
npx verdaccio --config ./config.yaml --listen 4873
```

In another terminal, create a user on this registry. The default login of npm is the browser flow, which a local registry does not offer, so use the legacy prompt (it asks for a username, password and e-mail):

```bash
npm adduser --registry http://localhost:4873 --auth-type=legacy
npm whoami --registry http://localhost:4873
```

Now publish and consume the library exactly as you would with the real registry, adding `--registry` to each command:

```bash
cd string-kit
npm publish --registry http://localhost:4873
# npm notice Publishing to http://localhost:4873/ with tag latest and public access
# + @your-scope/string-kit@0.1.0

npm view @your-scope/string-kit --registry http://localhost:4873
npm install @your-scope/string-kit --registry http://localhost:4873    # in another project
```

Publishing the same version again gives the error you will meet in real life:

```text
npm error You cannot publish over the previously published versions: 0.1.0.
```

__Two useful tips:__ If the interactive login gives you trouble, the registry also exposes the same API that `npm adduser` uses. A request like `curl -X PUT http://localhost:4873/-/user/org.couchdb.user:maintainer -H "content-type: application/json" -d '{"name":"maintainer","password":"a-password","email":"me@example.com"}'` returns a JSON with a `token`, which you can save in a project `.npmrc` as `//localhost:4873/:_authToken=THE_TOKEN` (and never commit). And to make sure a practice run can never reach the real registry, set `"publishConfig": { "registry": "http://localhost:4873" }` in the `package.json` of your practice copy.

Ps. The minimal configuration above serves only the packages published to it, which is enough for a library with no runtime dependencies. If a consumer project also installs other packages through this registry, add an `uplinks` entry pointing to `https://registry.npmjs.org/` and a `proxy` line in the `packages` rules (see the Verdaccio documentation), so everything else is fetched from the real one.

---

### BONUS II - Notes on publishing React component libraries

Component libraries follow the same process, with a few extra concerns. These notes are `package.json` and configuration patterns: the build setup depends on your tool (Vite library mode is a common choice) and was not exercised in this tutorial.

__React is a peer dependency.__ If your package carried its own copy of React, a project would end up with two Reacts, and hooks fail with the famous "Invalid hook call" error. Declare it as a peer (Section 11), add it to `devDependencies` for your own tests and stories, and tell the bundler to treat `react`, `react-dom` and `react/jsx-runtime` as __external__, so they are never copied into `dist/`.

```json
{
  "peerDependencies": {
    "react": ">=18",
    "react-dom": ">=18"
  },
  "devDependencies": {
    "react": "^19.0.0",
    "react-dom": "^19.0.0"
  }
}
```

__Use the automatic JSX runtime.__ With TypeScript, `"jsx": "react-jsx"` compiles JSX into imports from `react/jsx-runtime`, which consumers already have through their own React.

__Ship the CSS explicitly.__ If your components come with a stylesheet, export it by path and tell bundlers it has side effects, so tree-shaking does not drop it:

```json
{
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "default": "./dist/index.js"
    },
    "./styles.css": "./dist/styles.css"
  },
  "sideEffects": ["**/*.css"],
  "files": ["dist"]
}
```

Consumers then write `import "@your-scope/ui/styles.css"` once, in their application.

__Test in a real application.__ Install the tarball (Section 12) in a small Vite or Next.js app and render every component. Avoid `npm link` here, because a linked library resolves its own `node_modules/react`, which is exactly the duplicate-React problem above.

__Keep the playground out of the package.__ Storybook files, demo apps and docs live in the repository, and the `files` allowlist keeps them out of the tarball.

---

### Quick reference: the commands of this tutorial

| Task | Command |
|---|---|
| Log in, and see who you are | `npm login`, `npm whoami` |
| Check whether a name is taken | `npm view the-name version` (404 means free) |
| Start a package | `npm init --scope=@your-scope` |
| See what would be published | `npm pack --dry-run` |
| Create the tarball to inspect | `npm pack` |
| Install a tarball in a test project | `npm install ../my-lib/your-scope-my-lib-0.1.0.tgz` |
| Check the package quality | `npx publint`, `npx @arethetypeswrong/cli --pack .` |
| Bump the version (files only) | `npm version patch\|minor\|major --no-git-tag-version` |
| Bump, commit and tag | `npm version patch\|minor\|major` |
| Start a prerelease | `npm version preminor --preid=beta` |
| Clean install from the lockfile | `npm ci` |
| Rehearse the publish | `npm publish --dry-run` |
| Publish | `npm publish` (add `--access public` for a new scoped package, `--tag beta` for a prerelease) |
| Inspect the registry's copy | `npm view @your-scope/my-lib` |
| List, add and remove tags | `npm dist-tag ls\|add\|rm` |
| Warn users about a bad version | `npm deprecate "name@version" "message"` |
| Remove a version (when allowed) | `npm unpublish name@version` |
| Link a trusted publisher | `npm trust github name --file publish.yml --repo owner/repo --allow-publish` |
| Stage, review and approve | `npm stage publish`, `npm stage list`, `npm stage approve <stage-id>` |
