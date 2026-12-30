# Rich Text contract

> **Summary:** `@nuxt-layers/rich-text` provides a bounded, safe rich-text format, field validation, schema discovery and a safe content tree through synchronous, framework-independent public functions.

## Status

| | |
|---|---|
| **Artefact** | `rich-text`: stateless technical library, framework-independent |
| **Contract** | `RichText`, version `1` |
| **Package** | `@nuxt-layers/rich-text`, version `0.0.0` |
| **Lifecycle** | G3 independently accepted for contract version 1; eligible for consuming-application integration (G4 pending) |
| **Implemented** | Version-1 operations, compatible adapters, declarations and generated distribution |
| **Released** | No |
| **Verified** | G3 passed on 28 December 2026 for implementation revision `18737868710b0ebfb7e331452d4c4f58fe97028b`: all seven acceptance stages, 131 regression tests, independent Node and Chromium consumption, operational budgets and legacy compatibility |

Words follow their RFC 2119 meaning: **must** is mandatory, **should** recommended, **may** optional.

## 1. Install

Install in a development consumer using the following command. The example uses Zod 4.6.7, the version selected for the acceptance consumer; the public peer requirement is Zod 4.

```powershell
pnpm add "github:nuxt-layers/rich-text#master" "zod@4.6.7"
```

Equivalent package dependency declaration:

```json
{
  "dependencies": {
    "@nuxt-layers/rich-text": "github:nuxt-layers/rich-text#master",
    "zod": "4.6.7"
  }
}
```

- The package root `@nuxt-layers/rich-text` is the only public import path.
- Native ECMAScript modules with TypeScript declarations; no CommonJS build. Compiled output is committed, so there is no install script or consumer compilation.
- Not a Nuxt layer: never in `extends`. No plugin, composition call, initialisation, readiness or shutdown.
- A consumer's lockfile must record the package as its `codeload.github.com` tarball, never `git@github.com`. Resolve the exact compatible revision in the consumer lockfile; the branch reference is not an accepted release.
- If the package or compatible Zod peer is missing or incompatible, consumption fails. No alternative dialect is substituted.

### 1.1 Responsibilities and exclusions

| Rich Text owns | Rich Text never does |
|---|---|
| The format, profiles and limits | Store content, or hold state, settings, ports or provider lifecycles |
| Normalisation, source checks and field declarations | Render HTML, edit, translate or convert documents |
| Finding formatted fields in a schema | Authorise, publish, or decide disclosure |
| Conversion to the safe tree, and checking supplied trees | Fetch or resolve any link, document or asset, or check its reputation or existence |
| Its error codes and catalogue | Log, audit, emit events or certify content as safe beyond this format |

A label, name, title or setting is a plain bounded string, not rich text.

| Who | Owns |
|---|---|
| The source owner (the artefact that stores a field) | Field declarations, content, access, tenancy, revisions, storage, publication, disclosure, retention and evidence |
| The owner of a referenced document or asset | Resolving `doc:` and `asset:` identifiers for an authorised reader |
| The renderer or exporter | Markup or output, escaping, accessibility and safe link handling |

### 1.2 Direct usage

The same package root and functions apply in Node, browser and build-time consumers. There is no setup or runtime-specific composition; ordinary public function calls are consumption, not capability wiring. The source owner must perform its own authorisation before passing protected input.

```ts
import {
  createRichTextFieldValidator,
  readRichText,
  validateRichTextTree,
} from '@nuxt-layers/rich-text'

// Illustrative consumer error handling; Rich Text itself returns results.
function prepareSource(candidate: unknown) {
  const field = { profile: 'block', max: 500 } as const
  const validator = createRichTextFieldValidator(1, field)
  if (validator.status === 'failure') throw new Error(validator.failure.code)

  const checked = validator.value(candidate)
  if (checked.status === 'failed') throw new Error(checked.failure.code)
  if (checked.status === 'rejected') throw new Error('Rich text rejected')

  const read = readRichText(1, checked.source, field.profile)
  if (read.status === 'failed') throw new Error(read.failure.code)

  return {
    source: checked.source,
    tree: read.value.tree,
    degradation: read.value.degradation,
  }
}

const prepared = prepareSource('A **strong** claim')
// The source owner may save prepared.source only after its own policy checks.
// Pass prepared.tree to the authorised renderer with prepared.degradation.
// When a tree comes from elsewhere, validate it before drawing:
const received = validateRichTextTree(1, prepared.tree, 'block')
if (received.status === 'failure') throw new Error(received.failure.code)
```

For a schema-based consumer, the library provides the compatible Zod 4 field schema and discovers formatted fields without a callback or external lookup:

```ts
import { z } from 'zod'
import { richTextSchema, discoverRichTextFields } from '@nuxt-layers/rich-text'

const schema = z.object({
  title: z.string(),
  body: richTextSchema({ profile: 'document', max: 2000 }),
})

const fields = discoverRichTextFields(1, schema)
// success: fields.value.fields includes { path: 'body', profile: 'document', max: 2000 }
// failure: do not infer a partial field inventory.

const checked = schema.safeParse({ title: 'Title', body: '# Heading' })
// Persist checked.data only on success and after source-owner authorisation.
```

Build-time and browser use does not replace the source owner's server-side checks on every save. The legacy exports in §5.6 remain available from the same package root.

## 2. Operational requirements

Node.js 22 or later and browsers supporting ECMAScript 2023; server, browser and build-time use. Zod 4 is a compatible peer dependency. The private Markdown parser packages are installed transitively; see §13.

**Infrastructure, persistence, technical readiness, lifecycle and maintenance:** Not applicable — the library is synchronous and stateless. It creates no connections, stores, threads, tasks, infrastructure or lifecycle-managed resources. No initialisation, shutdown or recovery action is required. An unavailable or incompatible mandatory package prevents consumption; the consumer does not substitute an alternative dialect.

### 2.1 Capacity and processing limits

| Limit (`RichTextLimits` member) | Value |
|---|---|
| `maxSourceLength`, `maxFieldLength` | 1 000 000 UTF-16 code units, raw and normalised |
| `minFieldLength` | 1 |
| `maxDepth` | 64 |
| `maxCollectionEntries` | 10 000 per array or object, references and field paths included |
| `maxTableColumns`, `maxTableRows` | 100 and 10 000 |
| `maxEntries` | 100 000 nodes or entries visited or produced per operation |
| `maxAggregateStringLength` | 1 000 000 code units of strings per input or output representation |
| `maxWork` | 10 000 000 logical work units per operation |
| `maxDestinationLength`, `maxAltLength`, `maxPathLength` | 2 048, 2 000, 2 048 |
| `maxMemoryBytes` | 134 217 728 incremental peak per call |
| `maxConcurrentCallsForAcceptance`, `maxConcurrentMemoryBytes` | 4 and 536 870 912 |

- Depth: a root-level node is 1 and each child 1 more; table rows and cells add nothing; schema and syntax traversal count each nesting edge.
- A work unit is one source code unit consumed, one entry visited or produced, one reference expansion or one equivalent bounded step; repeated work counts again. A shared reference counts at each expansion.
- The memory and concurrency rows are acceptance budgets, not caller options.
- Preflight input/container shape, depth and budget before parser or schema conversion and recursive validation. Enforce bounds throughout parsing, traversal, reference expansion, conversion and fallback on both inputs and outputs. Reject cycles and excessive work without a partial inventory or tree. Raw length is checked before normalisation; the field maximum applies to saves, not independent reads.
- Budgets are logical, never wall-clock, so results are deterministic. Nothing is silently truncated.

### 2.2 Performance and failure conditions

The operational acceptance budgets on documented Node and browser environments, measured over 30 warmed calls, are representative p95 latency ≤100 ms for supported 10 000-code-unit or entry workloads and maximum p95 ≤5 s, or a defined deterministic budget failure for over-budget work. Peak memory and four independent concurrent-call budgets are specified in §2.1. These are measured acceptance bounds, not wall-clock timeouts or universal timing guarantees.

Read may be degraded for disallowed constructs, invalid destinations, invalid images, replacement characters or excess nesting (§5.5.2); exhausted processing budgets and faults fail without partial output. A failed validation or read is not approval. Correct the input or investigate the fault before retrying (§7).

## 3. Settings

**Not applicable —** there are no public settings, environment variables, files, registry, configuration scope, policy settings or ambient state that affect a result. Field declarations, profiles and versions are explicit call arguments (§5), not mutable settings.

## 4. Host passes

**Not applicable —** the library accepts no host-supplied resources, provider ports, caller context, lifecycle hooks, composition operation or contributions. Every input is an explicit argument. Consumers install the compatible Zod peer (§1, §13); it is a package dependency, not a host binding or composition service.

## 5. Client and server functions

All public functions, constants, schemas and types are imported from the package root. The same signatures apply in every supported runtime (§2). No operation has a Rich Text permission identifier (§8). The caller owns the surrounding access decision. Error definitions, shared precedence, outcome and disclosure are in §7. The Zod types named below use `import type { z } from 'zod'`.

### 5.1 Public types

```ts
export type RichTextVersion = 1
export declare const RICH_TEXT_VERSIONS: readonly [1]

export type RichTextProfile = 'inline' | 'block' | 'document'
export type RichTextConstruct =
  'paragraph' | 'emphasis' | 'strong' | 'link' | 'break' | 'heading' | 'list' | 'blockquote'
  | 'delete' | 'code' | 'document-link' | 'image' | 'table' | 'rule'

export interface RichTextField { profile: RichTextProfile, max: number }   // closed; max: integer 1..1_000_000
export interface RichTextFieldPath { path: string, profile: RichTextProfile, max: number }

export type RichTextProblem =
  'too-long' | 'unsafe-characters' | 'not-in-profile'
  | 'more-than-one-paragraph' | 'image-without-alt' | 'image-not-asset'
export type RichTextProblemCode = RichTextProblem
  | 'invalid-declaration' | 'invalid-input' | 'invalid-tree' | 'unsupported-schema'
  | 'ambiguous-field' | 'unsupported-version' | 'limit-exceeded' | 'processing-failed'

export interface RichTextCheck {
  problems: RichTextProblem[]          // unique, in the order of the union above; empty: may be saved
  outside: RichTextConstruct[]         // unique, in the order of RICH_TEXT_CONSTRUCTS
  documentIds: string[]                // unique, first occurrence first
  assetIds: string[]                   // unique, first occurrence first
}

export type RichTextDegradation = 'profile' | 'destination' | 'image' | 'character' | 'depth'
```

### 5.2 The safe tree

```ts
export type RichTextNode =
  | { kind: 'text', value: string }
  | { kind: 'paragraph' | 'emphasis' | 'strong' | 'delete' | 'blockquote' | 'list-item', children: RichTextNode[] }
  | { kind: 'heading', depth: 1 | 2 | 3 | 4 | 5 | 6, children: RichTextNode[] }
  | { kind: 'list', ordered: boolean, start: number | null, children: RichTextNode[] }
  | { kind: 'code', value: string, inline: boolean }
  | { kind: 'link', href: string, children: RichTextNode[] }
  | { kind: 'document-link', documentId: string, children: RichTextNode[] }
  | { kind: 'image', assetId: string, alt: string }
  | { kind: 'table', align: ('left' | 'right' | 'center' | null)[], rows: RichTextNode[][][] }
  | { kind: 'break' }
  | { kind: 'rule' }
```

Objects are closed, arrays dense, all listed fields required. Nodes carry no markup or executable instructions. Apply §11.3's forbidden-character checks and §2.1's bounds to tree strings, arrays and nodes. Empty child sequences are valid except where a non-empty sequence is required below.

| Rule | |
|---|---|
| Phrasing | `text`, `emphasis`, `strong`, `delete`, inline `code`, `link`, `document-link`, `image`, `break`, within the profile |
| Blocks | `paragraph`, `heading`, `list`, `blockquote`, block `code`, `table`, `rule` |
| Roots | `inline`: phrasing only. `block`, `document`: blocks, and `text` left as literal fallback |
| Children | `paragraph`, `heading`, `emphasis`, `strong`, `delete`, links: phrasing. `blockquote`: blocks or fallback text. `list-item`: blocks or phrasing (a tight list's items hold phrasing directly). `list`: `list-item` only, at least one |
| Links | No link of either kind anywhere inside a link |
| `list-item` | Only directly inside a list |
| `list.start` | Integer 0..999 999 999 when ordered, otherwise `null` |
| `table` | `align` non-empty; at least one row, the first being the header; every row exactly `align.length` cells; a cell is phrasing and may be empty |
| `link.href` | An ordinary destination (§11.4) |
| `image` | Valid asset id; non-blank `alt` |

A link whose `href` starts `asset:` is a `link` node; the consumer must recognise it **before** ordinary URL handling. How text is split across adjacent `text` nodes is not significant.

### 5.3 Results

```ts
export interface RichTextFailureFact {
  readonly schemaVersion: 1
  readonly source: 'rich-text'
  readonly revision: '1'
  readonly inputCode: RichTextProblemCode
  readonly code: `rich-text.${RichTextProblemCode}`
  readonly category: 'invalid' | 'internal'
  readonly messageKey: `rich-text.${RichTextProblemCode}`
  readonly retry: 'no' | 'unknown'
  readonly outcome: 'rejected' | 'failed'
  readonly parameters?: readonly RichTextFailureParameter[]
}
export type RichTextFailureParameter =
  | { name: 'max', value: number }
  | { name: 'profile', value: RichTextProfile }
  | { name: 'construct', value: RichTextConstruct }

export type RichTextResult<V> =
  | { version: 1, status: 'success', value: V }
  | { version: 1, status: 'failure', failure: RichTextFailureFact }

export type RichTextCheckResult =
  | { version: 1, status: 'accepted', value: RichTextCheck }
  | { version: 1, status: 'rejected', value: RichTextCheck, failures: RichTextFailureFact[] }  // one per problem, same order
  | { version: 1, status: 'failed', failure: RichTextFailureFact }

export type RichTextReadResult =
  | { version: 1, status: 'complete' | 'degraded', value: { tree: RichTextNode[], degradation: RichTextDegradation[] } }
  | { version: 1, status: 'failed', failure: RichTextFailureFact }

export type RichTextFieldValidationResult =
  | { version: 1, status: 'accepted', source: string }                                         // normalised
  | { version: 1, status: 'rejected', problems: RichTextProblem[], failures: RichTextFailureFact[] }
  | { version: 1, status: 'failed', failure: RichTextFailureFact }
export type RichTextFieldValidator = (value: unknown) => RichTextFieldValidationResult
```

### 5.4 Rules, exchange and catalogue

```ts
export interface RichTextLimits {                    // members and values: §2.1
  readonly maxSourceLength: number; readonly minFieldLength: number; readonly maxFieldLength: number
  readonly maxDepth: number; readonly maxCollectionEntries: number
  readonly maxTableColumns: number; readonly maxTableRows: number
  readonly maxEntries: number; readonly maxAggregateStringLength: number; readonly maxWork: number
  readonly maxDestinationLength: number; readonly maxAltLength: number; readonly maxPathLength: number
  readonly maxMemoryBytes: number; readonly maxConcurrentCallsForAcceptance: number
  readonly maxConcurrentMemoryBytes: number
}
export interface RichTextRules {                     // deeply frozen
  readonly supportedVersions: readonly RichTextVersion[]
  readonly profiles: readonly RichTextProfile[]
  readonly constructs: readonly RichTextConstruct[]
  readonly profileConstructs: Readonly<Record<RichTextProfile, readonly RichTextConstruct[]>>
  readonly extensions: readonly ['gfm-table', 'gfm-strikethrough']
  readonly schemes: readonly ['https:', 'mailto:', 'doc:', 'asset:']
  readonly relativePathAllowed: true
  readonly destinationRules: Readonly<{
    documentPattern: string; assetPattern: string; sitePathPattern: string   // RegExp sources; §11.4 is authoritative
    maxLength: number
  }>
  readonly characterRules: Readonly<{
    normalisationForm: 'NFC'; lineEnd: '\n'
    allowedControls: readonly ['\t', '\n']; forbiddenCategories: readonly ['Cc', 'Co', 'Cs']
  }>
  readonly limits: RichTextLimits
}

export interface RichTextSourceExchange { version: RichTextVersion, profile: RichTextProfile, source: string }
export interface RichTextTreeExchange { version: RichTextVersion, profile: RichTextProfile, nodes: RichTextNode[] }
export type RichTextExchange = RichTextSourceExchange | RichTextTreeExchange

export interface RichTextCatalogueDefinition {
  readonly inputCode: RichTextProblemCode
  readonly code: `rich-text.${RichTextProblemCode}`
  readonly category: 'invalid' | 'internal'
  readonly messageKey: `rich-text.${RichTextProblemCode}`
  readonly retry: 'no' | 'unknown'
}
export interface RichTextErrorCatalogue {            // deeply frozen
  readonly schemaVersion: 1
  readonly source: 'rich-text'
  readonly revision: '1'
  readonly definitions: readonly RichTextCatalogueDefinition[]   // order of RichTextProblemCode
}
```

The catalogue conforms structurally to Error Normalisation catalogue schema 1. Pass the entire catalogue unchanged to `resolveDefinition(inputCode, catalogue)` from Error Normalisation. Consumers use `normaliseError` with the source-owned catalogue, explicit input code, attested outcome and approved parameters, and explicit disclosure choices. A failure fact is not itself an external error response. On mapping failure use the consumer's generic safe fallback; never disclose source content or recursively normalise a diagnostic failure. Rich Text has no runtime dependency on that package.

### 5.5 Versioned operations

The public operation catalogue maps stable interface identifiers to package-root exports, their detailed behaviour and operation-specific failure conditions. Shared failure codes and precedence are defined in §7; no Rich Text permissions apply to any operation.

| Interface ID | Export | Behaviour and failure references |
|---|---|---|
| format-definitions | `getRichTextRules` | §§2.1, 5.4, 7, 11 |
| normalise-rich-text | `normaliseRichTextSource` | §§5.5, 7, 11.3 |
| validate-field-declaration | `validateRichTextField` | §§2.1, 5.5, 7 |
| field-validator | `createRichTextFieldValidator` | §§5.5, 5.5.1, 7 |
| validate-rich-text | `validateRichText` | §§5.5.1, 7 |
| safe-content-tree | `readRichText` | §§5.5.2, 7 |
| validate-content-tree | `validateRichTextTree` | §§5.2, 5.5, 7 |
| validate-content-node | `validateRichTextNode` | §§5.2, 5.5, 7 |
| discover-rich-text-fields | `discoverRichTextFields` | §§5.5.3, 7 |
| validate-link-destination | `validateRichTextDestination` | §§5.5, 7, 11.4 |
| rich-text-exchange | `validateRichTextExchange` | §§5.5.4, 7 |
| rich-text-errors | `getRichTextErrorCatalogue` | §§5.4, 7 |

```ts
export declare function getRichTextRules(): RichTextResult<RichTextRules>
export declare function getRichTextErrorCatalogue(): RichTextResult<RichTextErrorCatalogue>
export declare function normaliseRichTextSource(version: RichTextVersion, source: string): RichTextResult<string>
export declare function validateRichTextField(version: RichTextVersion, field: RichTextField): RichTextResult<RichTextField>
export declare function createRichTextFieldValidator(version: RichTextVersion, field: RichTextField): RichTextResult<RichTextFieldValidator>
export declare function validateRichText(version: RichTextVersion, source: string, field: RichTextField): RichTextCheckResult
export declare function readRichText(version: RichTextVersion, source: string, profile: RichTextProfile): RichTextReadResult
export declare function validateRichTextTree(version: RichTextVersion, tree: unknown, profile: RichTextProfile): RichTextResult<RichTextNode[]>
export declare function validateRichTextNode(version: RichTextVersion, node: unknown, profile: RichTextProfile,
  context: 'root' | 'phrasing' | 'block' | 'list' | 'table-cell'): RichTextResult<RichTextNode>
export declare function discoverRichTextFields(version: RichTextVersion, schema: unknown): RichTextResult<{ fields: RichTextFieldPath[] }>
export declare function validateRichTextDestination(version: RichTextVersion, candidate: string): RichTextResult<boolean>
export declare function validateRichTextExchange(exchange: unknown): RichTextResult<RichTextExchange>
```

Every operation is synchronous, never throws, and validates its arguments at run time whatever their static types. A `version` that is not a positive safe integer is `invalid-input`; another positive safe integer is `unsupported-version`; both answer in result version 1.

| Operation | Behaviour |
|---|---|
| `getRichTextRules`, `getRichTextErrorCatalogue` | The immutable definitions of §§2.1, 7 and 11 |
| `normaliseRichTextSource` | §11.3. `too-long` if the raw or normalised source exceeds the ceiling. Not a character check; non-string input is `invalid-input` |
| `validateRichTextField` | A copy of a valid field, else `invalid-declaration` |
| `createRichTextFieldValidator` | An immutable validator bound to an independent copy of that version and field. Invalid declarations fail at construction. A non-string value fails with `invalid-input`; a string is bounded and normalised, then checked. A completed rejection retains every ordered problem and its failure fact, without source; only acceptance returns normalised source |
| `validateRichText` | The **save check**, below |
| `readRichText` | The **read**, below |
| `validateRichTextTree`, `validateRichTextNode` | Rejects, never repairs: unknown kinds or properties, bad shape or nesting, cycles, unsafe strings or destinations, limits. `invalid-tree`, `unsafe-characters` or `limit-exceeded`. Success answers an independent copy and asserts format safety only. A `list-item` is valid alone only in context `list`; context `list` accepts only a `list-item`. `root` follows the profile root rule; `phrasing` and `table-cell` accept permitted phrasing; `block` accepts permitted blocks or literal fallback text. A malformed context is `invalid-input`; an invalid profile is `invalid-declaration`. Validate the full tree when ancestor constraints (including nested links) matter |
| `discoverRichTextFields` | §5.5.3; fields unique and sorted by path |
| `validateRichTextDestination` | `true` for an ordinary destination (§11.4). `false` is a complete answer, not a failure; a non-string is `invalid-input`. `true` for `asset:` never permits navigating to it |
| `validateRichTextExchange` | §5.5.4 |

#### 5.5.1 Save check

1. Validate the version, input shape and field declaration first. A source over the raw ceiling or field `max` fails early as `too-long`, before syntax processing. Check the normalised length against the same limits.
2. The direct check requires an already normalised source. A carriage return fails as `unsafe-characters`; any other non-normalised source fails as `invalid-input`. Early failures have status `failed`, outcome `rejected`, and no inventory.
3. Violations come from the source syntax, before any tolerant conversion, nested and reference forms included. Raw HTML is text, not a violation.
4. Problems accumulate: `unsafe-characters`, `not-in-profile`, `more-than-one-paragraph` (inline: more than one paragraph or block), `image-without-alt`, `image-not-asset`. Image problems apply only in `document`, where an invalid target takes precedence over missing alternative text for one image; elsewhere an image is `not-in-profile`.
5. `documentIds` and `assetIds` list valid references permitted by the profile, in first-occurrence order; `assetIds` includes ordinary `asset:` links and valid images. Unused definitions and disallowed constructs are excluded. Identifiers from a rejected check are only for showing the authorised source owner what to correct.
6. A check that cannot finish is `failed` and lists nothing. It must never be treated as accepted.
7. A source that passes must read as `complete` at the same version and profile, apart from inert destinations (`destination`). If no valid tree can be built within limits, the check fails.

#### 5.5.2 Read

The source is normalised, bounded and converted to a tree that satisfies §5.2 for the profile. A tree from a read always passes `validateRichTextTree`.

| Source holds | In the tree | Reason |
|---|---|---|
| A disallowed wrapper (heading, list, quote, strikethrough, …) | Its visible children | `profile` |
| Disallowed code | Its literal value as text (block code becomes a paragraph outside `inline`) | `profile` |
| A disallowed image | Its alternative text | `profile` |
| A disallowed table | Each row's text, cells separated by spaces, rows by line breaks | `profile` |
| A disallowed rule | Nothing | `profile` |
| An unsupported destination, or malformed `doc:` | The label | `destination` |
| In `document`, an image without an `asset:` target or alternative text | Its alternative text, if any | `image` |
| An unsafe character | U+FFFD; a destination altered this way is never activated | `character` |
| Nesting beyond the limit | Visible text, if it can be extracted within limits, else failure | `depth` |

`status` is `complete` when `degradation` is empty, otherwise `degraded`; reasons are unique and in the order of the union. An inline tree is phrasing only, successive non-empty blocks separated by a `break`. An empty or whitespace-only source with no visible content gives an empty tree. An invalid profile, a source over the ceiling, exhausted work or a parser fault is `failed`: never an apparently complete fallback. A read is **not** save approval.

#### 5.5.3 Finding formatted fields

`schema` is a zod 4 schema or the equivalent input JSON Schema as plain data. A formatted field is a string schema carrying both `x-rich-text` (the profile) and `maxLength`; `maxLength` alone is an ordinary constraint. Formatted-field `maxLength` counts UTF-16 code units, so a generic JSON Schema validator's code-point count does not enforce it.

- Traverses named object properties, homogeneous array items, local root and definition references (JSON Pointer escaping) and `anyOf`, `oneOf`, `allOf`.
- Optional and nullable wrappers keep the declaration. Identical declarations at one path merge. A property absent from an alternative, or a null-only branch, is not a conflict. In `allOf`, constraints combine and an ordinary constraint does not erase a declaration.
- Paths: a root formatted string is `''`; properties join with `.`; array items add `[]`, for example `blocks[].body`.
- `invalid-declaration`: `x-rich-text` without a valid `maxLength`, or on a non-string.
- `ambiguous-field`: different profiles or maxima, or formatted and plain strings, at one path.
- `unsupported-schema`: remote or unresolved reference, recursion, tuple, pattern or dynamic properties, a property name that is empty or holds `.`, `[` or `]`, contradictory types, or composition whose effective declaration cannot be determined.
- Any failure answers no fields. Paths are ordered lexically, without locale-dependent collation. No callback from the schema is invoked and nothing is fetched. Only trusted compatible schema instances may be passed; bound schema conversion before and during traversal.

Discovery is not authority to save.

#### 5.5.4 Exchange

A value with `source` is a source exchange, one with `nodes` a tree exchange; both, neither, missing required fields or unknown properties are `invalid-input`. Validate the version as in §5.5; a missing version is `invalid-input`. A source exchange runs the save check with the profile and `max` 1 000 000; a failure carries the first problem, and the recipient applies its own field maximum separately. A tree exchange runs tree validation. Producer and recipient must agree a version first; nothing is downgraded or reinterpreted, and no partial value is answered.

### 5.6 Unversioned exports

These compatible exports retain their names and signatures. Each is bound to version 1 and adapts the versioned rules to its legacy shape. Failure behaviour below and the error catalogue (§7) apply; no Rich Text permissions are required.

```ts
export declare function normaliseRichText(source: string): string
export declare function checkRichText(source: string, field: RichTextField): RichTextCheck
export declare function parseRichText(source: string, profile: RichTextProfile): RichTextNode[]
export declare function safeHref(href: string): boolean
export declare const richTextFieldSchema: z.ZodType<RichTextField>
export declare function richTextSchema(field: RichTextField): z.ZodString
export declare function richTextFields(schema: z.ZodType): RichTextFieldPath[]
export declare const richTextNodeSchema: z.ZodType<RichTextNode>
export declare const richTextTreeSchema: z.ZodType<RichTextNode[]>
export declare class RichTextError extends Error { readonly failure: RichTextFailureFact }  // message: failure.code
```

| Export | Behaviour |
|---|---|
| `normaliseRichText` | §11.3. Throws `RichTextError` carrying the corresponding failure fact when normalisation fails, including `too-long` past the ceiling |
| `checkRichText` | §5.5.1 as a `RichTextCheck`, never throwing and never empty when the check did not finish (table below) |
| `parseRichText` | §5.5.2's tree alone; `[]` on failure. For display only, never evidence that the source is complete or valid |
| `safeHref` | §11.4; `false` for anything else, non-strings included |
| `richTextFieldSchema` | Checks a `{ profile, max }` declaration |
| `richTextSchema` | A string that normalises, then refuses what the save check refuses. Failures are reported through Zod's validation channel: `safeParse` returns a failure and `parse` throws a Zod error; internal processing faults must not escape as arbitrary exceptions. Length beyond `max` is Zod's `too_big` issue; every other problem is a custom issue whose `message` and `params.richText` are the code, with `params.outside`. Metadata: `x-rich-text` (under `RICH_TEXT_META_KEY`) and `maxLength`. An invalid field throws zod's error when the schema is built |
| `richTextFields` | §5.5.3, but in **declaration order**. Throws `RichTextError` instead of answering a partial list |
| `richTextNodeSchema`, `richTextTreeSchema` | §5.2 checks with no profile: a tree is accepted when it is a valid `document` tree or a valid `inline` phrasing sequence; a node, including a `list-item`, when it may occur in either |

`checkRichText` when the check did not finish:

| Cause | `problems` | Other members |
|---|---|---|
| Source not normalised | `['unsafe-characters']` | Empty |
| `too-long` or `limit-exceeded` | `['too-long']` | Empty |
| Anything else (invalid field, parser fault) | `['not-in-profile']` | Empty, `outside` included: this pairing marks a failed check |

Constants (frozen values, including nested arrays and mappings): `RICH_TEXT_PROFILES`, `RICH_TEXT_CONSTRUCTS`, `RICH_TEXT_PROFILE_CONSTRUCTS`, `RICH_TEXT_EXTENSIONS` (`gfm-table`, `gfm-strikethrough`), `RICH_TEXT_LINK_SCHEMES` (`https:`, `mailto:`, `doc:`, `asset:`), `RICH_TEXT_VERSIONS`, `RICH_TEXT_META_KEY` (`x-rich-text`), `RICH_TEXT_MAX_DEPTH` (64), `RICH_TEXT_MAX_LENGTH` (1 000 000), `DOC_LINK_PATTERN`, `ASSET_LINK_PATTERN`, `SITE_LINK_PATTERN`, `UNSAFE_CHARACTER_PATTERN`. The profiles follow §11.2 order, constructs follow the union order in §5.1, extensions and schemes follow §5.4 order; `RICH_TEXT_PROFILE_CONSTRUCTS` contains only the constructs permitted by each profile in `RICH_TEXT_CONSTRUCTS` order. The patterns are first filters; `safeHref` and §11.4 are stricter and authoritative.

**Events, scheduled work, diagnostics and health interfaces:** Not applicable — operations return their own explicit results and error facts. The library emits no events, logs or scheduled contributions and has no resource health or lifecycle status.

## 6. API endpoints and typed operations

**Remote API endpoints, protocols and CLI:** Not applicable — the package exposes no HTTP, RPC, transport or command-line interface. All typed operations, signatures, inputs, results and errors are specified in §5 and §7. Calling the library does not perform I/O. Any consumer transport is owned by that consumer.

## 7. Error codes

| Input code | Category | Retry | Means | Parameters |
|---|---|---|---|---|
| `too-long` | `invalid` | `no` | Source or field maximum exceeded | `max` |
| `unsafe-characters` | `invalid` | `no` | Forbidden source or derived characters | |
| `not-in-profile` | `invalid` | `no` | Disallowed construct; `outside` names it | `profile`, `construct` (the first of `outside`) |
| `more-than-one-paragraph` | `invalid` | `no` | Inline source with several paragraphs or blocks | `profile` |
| `image-without-alt` | `invalid` | `no` | Alternative text missing or blank | |
| `image-not-asset` | `invalid` | `no` | Image target is not a valid asset | |
| `invalid-declaration` | `invalid` | `no` | Invalid profile, maximum or metadata | |
| `invalid-input` | `invalid` | `no` | Wrong type, non-normalised direct check, malformed exchange or context | |
| `invalid-tree` | `invalid` | `no` | Invalid node, field, placement, profile or destination | |
| `unsupported-schema` | `invalid` | `no` | The schema cannot be completely enumerated | |
| `ambiguous-field` | `invalid` | `no` | Conflicting declarations or ambiguous path | |
| `unsupported-version` | `invalid` | `no` | Well-formed but unsupported version | |
| `limit-exceeded` | `invalid` | `no` | Structural, aggregate or work limit exceeded | |
| `processing-failed` | `internal` | `unknown` | Unexpected fault or broken invariant | |

- `code` and `messageKey` are both `rich-text.<inputCode>`.
- `outcome` is `rejected` for a validation refusal (including an early size rejection) and `failed` for an unexpected fault or a budget exhausted during processing. A result status of `failed` may therefore carry either outcome; no partial inventory is returned. Completed rejected checks and field validations carry one `rejected` fact per problem in problem order.
- Precedence: version; input shape; declaration or profile; size and processing bounds; content. The first terminal failure wins. A malformed node context or non-string source exchange payload therefore returns `invalid-input` before an invalid profile returns `invalid-declaration`; an invalid version takes precedence over both.
- No source text, reference, path, destination, correlation, raw exception or raw exception stack appears in any failure fact, message or log. Only approved token or safe-integer parameters, at most three distinct names; omit `parameters` when empty. The catalogue is trusted package data, never taken from source content.
- No automatic retry. Correct the input or version and call again; a `processing-failed` needs independent resolution.
- Degradation reasons are read metadata, not errors.

Presenters own wording and translation and must cover every catalogue key and degradation reason, without putting source content into a message.

## 8. Permissions

**Library permissions:** Not applicable — Rich Text has no account, tenant, organisation, group, role, permission or assurance identifiers. None of its operations grants or implies access.

The caller selects and authorises the resource and active context **before** passing protected values, including for preview, validation and export. The source owner applies its own access, tenancy, revision and policy rules on every save and disclosure. Reference resolution is performed by the document or asset owner for the authorised reader and context, not by Rich Text (§10, §12).

## 9. Screens

**Not applicable —** Rich Text is a headless technical library. It provides no routes, pages, components, slots, UI events, presentation settings, help or localisation resources. A consuming screen or export uses the headless surface (§10) and owns accessible rendering and wording.

## 10. Headless surface

All package-root operations in §5 are directly consumable without a presentation layer. Their format, limits, failure behaviour and caller-owned obligations apply equally to a web editor, API, build-time processor or export. A read is not save approval; headless operation does not waive authorisation or validation.

**The source owner must:**

1. Check on the server on **every** save, whatever screen or channel sent it, and store the normalised source.
2. Authorise the actor and apply its own reference, revision and policy rules; a passing check grants nothing.
3. Answer readers a safe tree, never HTML.
4. Treat a failed check or read as failure: save nothing, and show a safe fallback.
5. Revalidate stored content with its owner before adopting tighter rules (§14).

**Whoever draws or converts a tree must:**

1. Validate a tree received from elsewhere.
2. Treat every string as text and escape it for the output context.
3. Recognise `asset:` links, images and `document-link` before URL handling; resolve them through their owner for the current reader and context, and never reuse a resolution across readers or scopes.
4. Show an unresolved, revoked or denied reference as its label or alternative text, indistinguishably, without saying whether it exists.
5. Resolve site-relative links against a trusted origin only.
6. Keep headings, lists, tables, links and alternative text accessible (WCAG 2.2 AA).

## 11. Behaviour

**Guaranteed:** every operation is synchronous, deterministic and pure: no I/O, clock, randomness, network, shared mutable state, cache or caller code; no input is changed and results share nothing with inputs. Calls are safe to repeat and to run concurrently, and cannot affect one another. There are no timeouts, cancellation, transactions, persistence, events, degraded operating modes or recovery: a call completes when it returns.

### 11.1 Dialect

CommonMark 0.31.2 with the GFM 0.29 table and double-tilde strikethrough extensions only. The rules here take precedence over both specifications.

- Raw HTML is literal text, never markup.
- No task lists, extended autolinks, front matter, custom directives or executable components. Unrecognised syntax stays ordinary text.
- Reference definitions follow CommonMark, label normalisation included; the first definition wins; unused definitions produce nothing. Unmatched reference syntax stays literal.
- A soft break stays `\n` inside text; a hard break is a `break` node.
- Code keeps its literal content; its language and info string are dropped. Link and image titles have no meaning.
- A table has the header's column count: missing cells are empty, surplus cells dropped.

### 11.2 Profiles

Every formatted field declares one profile and a maximum source length.

| Profile | Allows |
|---|---|
| `inline` | At most one paragraph: emphasis, strong, ordinary links, line breaks |
| `block` | Inline, plus paragraphs, headings, lists, block quotes |
| `document` | Block, plus strikethrough, inline and block code, tables, rules, document links, asset images |

Text is always allowed. Empty source is valid in every profile and gives an empty tree; whether a field is required is the owner's rule.

### 11.3 Normalisation and characters

Normalisation is Unicode NFC with CRLF and CR turned into `\n`. Nothing is trimmed, translated or otherwise changed.

Control characters other than tab and `\n`, private-use code points and unpaired surrogates are unsafe, in the normalised source and in every derived value, including characters decoded from escapes and entities.

### 11.4 Destinations

An **ordinary destination** is one of these, at most 2 048 UTF-16 code units, with no control character, whitespace, backslash or malformed percent escape. Reject disguised schemes or authorities and encodings that become forbidden controls or an authority in the receiving URL context. Never decode a destination into a new active scheme or repair an incomplete URL:

| Form | Rule |
|---|---|
| `https://…` | Scheme matched without regard to ASCII case; `//` required (incomplete URLs are never repaired); non-empty host; no user information, not even an empty `@` |
| `mailto:…` | Scheme matched without regard to ASCII case; exactly one address with one `@` and non-empty local and domain parts; no `,`, `?`, `#`, `<`, `>` or quote, and no percent-encoding of `,` `;` `?` `#` `&` `@` or of a control character |
| `/…` | A site-relative path starting with exactly one `/`; the path must remain same-origin against a trusted origin, including after decoding separators and removing dot segments (`%2e` counts as `.`); refuse a path that becomes an authority or contains a backslash or control character |
| `asset:<id>` | `<id>`: 1 to 200 ASCII letters, digits, `.`, `_`, `-`, starting with a letter or digit; the `asset:` prefix is exact lower case |

A **document link** is `doc:` followed by a lower-case UUIDv7 (RFC 9562, version and variant bits included), allowed in the `document` profile only. The prefix is exact.

An **image** needs an `asset:` destination and non-blank alternative text, bounded by `maxAltLength`, and is allowed in the `document` profile only. An ordinary link to `asset:` is allowed in every profile.

Any other destination (`http:`, `//host`, `data:`, `javascript:`, unknown schemes) is inert: the link reads as its label. It is **not** a save error. A malformed `doc:` destination is likewise inert; a well-formed `doc:` link outside `document` is `not-in-profile`.

`asset:` and `doc:` values are opaque identifiers, **never navigation URLs**.

## 12. Security and privacy

Rich Text is not an authentication, access-control, retention, publication or privacy authority. It holds no credentials, persisted data, ambient context or retrieval capability. The source owner owns access, tenant isolation, retention, rights, evidence and safe disclosure (§1.1, §8). Every value derived from a source (text, alternative text, links, identifiers, field paths) is as sensitive as that source and confers no access.

Inputs are strings, plain data, dense arrays and trusted schema instances. No value is coerced and no accessor invoked. Refuse malformed containers, enumerable or hidden accessors, cycles and executable values without invoking them; deserialise untrusted input before passing it and never pass live proxies or executable objects. Preserve legitimate language, script, combining characters and bidirectional text; presentation applies direction isolation. No locale-dependent processing.

Failures must not disclose source content, raw exceptions, paths or destinations (§7). Treat opaque references as identifiers, never native URLs; resolve them through their owner only under current authorisation and keep denied, missing and revoked references indistinguishable (§10). No source is a trusted executable value, and a tree is not an HTML fragment or proof of safety of another output context.

**Persistence, credentials and retention operations:** Not applicable — no stored records or secrets are managed by the library.

## 13. Contracts consumed and provided

| Contract or dependency | Direction | Interface and mode | Required behaviour |
|---|---|---|---|
| Rich Text (`RichText`, version `1`) | Provided | All package-root interfaces in §5; all supported direct-use modes | Import through the declared package root; respect version and error rules |
| Zod 4 | Consumed, peer | Compatible trusted Zod schemas and schema validation; every mode | Required compatible package; absence or incompatibility prevents consumption |
| Markdown parser packages | Consumed, private runtime dependencies | Implement CommonMark 0.31.2 and selected GFM 0.29; every mode | Installed transitively; the public rules in §11 take precedence; no substitute dialect |
| Error Normalisation catalogue schema `1` | Structural conformance; facts provided | `RichTextErrorCatalogue` and failure facts; consumers may normalise them through Error Normalisation | Optional consumer-owned projection; mapping failure uses the consumer's safe generic fallback (§5.4). Not a Rich Text runtime dependency |

No platform artefact, provider port or infrastructure resource is consumed in any mode. No optional host registration, event contribution or scheduled task is supplied.

Consumers depend on Rich Text where a selected feature needs formatted content, never the reverse. Source owners retain content, permissions and reference resolution. If the compatible library is absent, consumers must fail or disable the affected feature.

| Consumer | Public cooperation |
|---|---|
| Publisher | Field schema and discovery, save check, read, tree validation; source and reference inventories |
| Help | Source validation and safe read of build-time help and contextual instructions |
| UI | Profile-aware tree validation, destination rules and accessible rendering; caller-authorised references |
| Content Editor | Format definitions, field declaration, source validation and safe preview |
| Export | Versioned tree exchange, tree validation and conversion by Export |
| Page Builder | Field context, save check, read and ordinary destination validation |
| Media | Asset resolution by its owning interface, not by Rich Text |
| Template Engine, Profile, Configuration and other source owners | Field declarations, validation and read when adopting formatted fields |
| Error Normalisation | Catalogue compatibility only; consumers may project approved source facts through it (§5.4) |

The Publisher, Help, UI, Content Editor, Export, Page Builder and Media repositories publish contracts. Their presence does not establish implemented or accepted integration. Each consumer owner must reconcile its selected mode and exact dependency revision before G4; no consumer integration is required for independent Rich Text acceptance.

## 14. Compatibility and versioning

The supported runtime and package entry point are in §§1–2. All public behaviour is independent of Nuxt, Vue or any host framework. The currently supported contract version is `1`; no automatic downgrade or reinterpretation is allowed (§5.5.4).

- The contract version identifies the dialect, profiles, tree, declarations and diagnostics, independently of the package version. Hosts follow `master` during development.
- Loosening a profile, or widening what the format or its links allow, needs a new architecture decision. Tightening is breaking and is stated in `CHANGELOG.md`.
- Additions that keep existing calls, results and types valid are compatible.

Migrating from the preceding legacy package behaviour to version 1 removes and renames no legacy exports. It does tighten behaviour, so each source owner must review these before adopting it:

| Change | Effect on a consumer |
|---|---|
| Stricter destinations (§11.4) | Some stored links read as their label |
| Limits (§2.1) | Very large or complex content is refused on save and unreadable until shortened |
| Unsafe characters become U+FFFD on read | Only content that never passed a check |
| `checkRichText` lists ordinary `asset:` links in `assetIds` | A consumer refusing content with assets when it has no asset store now also refuses such links |
| `checkRichText` and `normaliseRichText` bounds | Non-NFC input to the check is refused; over-long input to normalise throws |
| `richTextFields` fails on unsupported schemas and lists a formatted root | A schema once silently half-read now throws |
| Tree schemas enforce structure | Hand-built trees that break §5.2 are refused |

## 15. Test doubles

**Owner-supplied operational substitute:** Not applicable — the library has no provider or port to replace. No public fixture package or substitute is shipped. A consumer may use the actual package or explicitly select a contract-conformant test substitute using the examples below. A substitute must:

- implement these signatures and result shapes, with the same codes, orders and statuses;
- answer prepared fixtures (§15.1 at least) and answer everything else as `failed` with `processing-failed`, or `false`, `[]` or a throw as §5.6 gives for failure;
- never accept a save it has no fixture for, and never produce a node outside §5.2;
- allow failures and degradations to be forced, to exercise the consumer's handling;
- never be selected in production.

A double establishes nothing about this format; only the implementation's conformance does.

### 15.1 Conformance examples for substitutes

`U` is `01928c4e-0000-7000-8000-000000000042`; `F(p, m)` is `{ profile: p, max: m }`. Version is 1 unless shown.

| Ref | Call | Answer |
|---|---|---|
| V01 | `normaliseRichTextSource(1, 'Cafe\u0301\r\n')` | success `'Caf\u00e9\n'` |
| V02 | `normaliseRichTextSource(2, 'a')` | failure `unsupported-version`, `rejected` |
| V03 | `validateRichText(1, '', F('inline', 10))` | accepted, every list empty |
| V04 | `validateRichText(1, 'One.\n\nTwo.', F('inline', 100))` | rejected `['more-than-one-paragraph']` |
| V05 | `validateRichText(1, '## H', F('inline', 100))` | rejected `['not-in-profile']`, `outside` `['heading']` |
| V06 | `validateRichText(1, 'a\r\nb', F('block', 100))` | failed `unsafe-characters`, `rejected` |
| V07 | `validateRichText(1, 'e\u0301', F('block', 100))` | failed `invalid-input` |
| V08 | `validateRichText(1, 'xxxxxxxxxxx', F('block', 10))` | failed `too-long`, `rejected`, `max` 10 |
| V09 | `validateRichText(1, '![](asset:a1)', F('document', 100))` | rejected `['image-without-alt']` |
| V10 | `validateRichText(1, '![x](data:x)', F('block', 100))` | rejected `['not-in-profile']`, `outside` `['image']` |
| V11 | `validateRichText(1, '[x](asset:a1) [y](doc:U)', F('document', 100))` | accepted, `assetIds` `['a1']`, `documentIds` `[U]` |
| V12 | `validateRichText(1, '[a](javascript:alert(1))', F('inline', 100))` | accepted |
| V13 | `readRichText(1, '[a](javascript:alert(1))', 'inline')` | degraded `['destination']`, text `a` |
| V14 | `readRichText(1, '<b>hi</b>', 'inline')` | complete, text `<b>hi</b>` |
| V15 | `readRichText(1, '## H', 'inline')` | degraded `['profile']`, text `H` |
| V16 | `validateRichTextDestination` of `https://example.org/a`, `HTTPS://example.org`, `mailto:a@example.org`, `/about#x`, `asset:a1` | `true` each |
| V17 | The same of `https:example.org`, `http://example.org`, `//example.org`, `/..//example.org`, `/a%zz`, `mailto:a@example.org?subject=x`, `https://u@example.org`, `doc:U` | `false` each |
| V18 | `validateRichTextTree(1, [{ kind: 'link', href: 'javascript:x', children: [] }], 'inline')` | failure `invalid-tree` |
| V19 | `[{ kind: 'strong', children: [{ kind: 'text', value: 'a' }] }]` in `validateRichTextTree` with `inline`, with `document`, and in `richTextTreeSchema` | success; `invalid-tree`; success |
| V20 | Formatted fields declared in the order `b`, `a` | `discoverRichTextFields` answers `a`, `b`; `richTextFields` answers `b`, `a` |
| V21 | `parseRichText` and `checkRichText` on 1 000 001 characters in `block` | `[]`; `['too-long']` |
| V22 | `validateRichText(1, 'a', { profile: 'label', max: 1 })` | failed `invalid-declaration` |
| V23 | A validator for `F('block', 100)` given `'Cafe\u0301'`, then `42` | accepted `'Caf\u00e9'`; failed `invalid-input` |
| V24 | `validateRichTextDestination(1, '/%2fexample.org')` | success `false` |
| V25 | `validateRichTextDestination(1, 'mailto:a%0d%0a@example.org')` | success `false` |
| V26 | `validateRichTextDestination(1, 42)` (runtime input) | failure `invalid-input` |
| V27 | `validateRichTextTree(1, [{ kind: 'text', value: '\\u0000' }], 'inline')` | failure `unsafe-characters` |
| V28 | `validateRichTextNode(1, { kind: 'list-item', children: [] }, 'block', 'list')`; same node with context `root` | success; failure `invalid-tree` |
| V29 | `validateRichTextExchange({ profile: 'inline', source: 'a' })` | failure `invalid-input` (missing version) |
| V30 | `validateRichTextExchange({ version: 1, profile: 'inline', source: 'a', nodes: [] })` | failure `invalid-input` |
| V31 | `discoverRichTextFields(1, { type: 'string', maxLength: 5 })` | success with no fields |
| V32 | `discoverRichTextFields(1, { type: 'string', 'x-rich-text': 'inline', maxLength: 5 })` | success, one field with path `''`, profile `inline`, max 5 |
| V33 | `validateRichText(1, '[x](asset:a1)', F('inline', 100))` | accepted, `assetIds: ['a1']`, no document IDs |

## 16. Important considerations

- The library does not authorise, persist, edit, render, translate or resolve references. A source owner validates authorised content on every server-side save, even if the editor already validated it.
- Prefer the versioned operations for new consumption. Legacy `parseRichText` returns an empty tree on failure, so it is not evidence of a complete read. A successful save check is not proof that an ordinary link can be activated; read degradation and consumer resolution rules still apply.
- Use the declared source maximum and profile, and distinguish rejection, processing failure and tolerant read degradation. Never silently truncate or reinterpret a value. Revalidate stored content with its owner before adopting tightened rules (§14).
- A generic Zod or JSON Schema length check is not a substitute for Rich Text validation; formatted-field discovery and validation have the UTF-16 and bounded-schema rules in §5.5.3.

Help's contract requires raw HTML and unsafe links to fail its build. Raw HTML is literal text here and no operation reports it; Help must enforce its additional raw-HTML policy itself or reconcile its requirement with the accepted format. Help can refuse a read with `destination` degradation for its unsafe-link rule; a save check alone is insufficient. These are consumer-owned concerns, not changes to the Rich Text dialect.
