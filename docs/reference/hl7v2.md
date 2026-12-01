# `/hl7v2`

```ts
import {
  parseHl7v2,
  findSegment,
  getComponent,
} from "@health-samurai/interbox/hl7v2";
import type {
  HL7v2Message,
  HL7v2Segment,
  FieldValue,
} from "@health-samurai/interbox/hl7v2";
```

This subpath is generated (from the HL7v2 message types listed in
`scripts/regen-hl7v2.ts`) plus the hand-written `types`, `parse` and `steps` modules. It has a
large number of symbols, so this page maps them instead of listing every field. Your editor's
autocomplete over the generated types is the day-to-day reference.

## What's exported

- `types`: the core shape. `FieldValue` is a field's value: a string, a
  repeating `FieldValue[]`, or a component record `{ [n]: FieldValue }`.
  The module also has `HL7v2Segment { segment: string; fields: Record<number, FieldValue> }`,
  `HL7v2Message = HL7v2Segment[]`, and `getComponent(field, ...path)` for
  walking into a field's components. A field with no component separator is a
  plain string and is its own first component: `getComponent("ADT", 1)` and
  `getComponent("ADT", 1, 1)` give `"ADT"`, `getComponent("ADT", 2)` gives
  `undefined`.
- `fields`: generated per-segment field accessors (e.g. `fromPID`,
  `fromMSH`) and datatype interfaces, so a step reads a segment's fields by
  name instead of numeric index.
- `tables`: generated HL7v2 coded-value tables (HL7 table 0001, 0004,
  …), importable as typed constants.
- `messages`: generated per-message-type builders and shapes (`BAR_P01`,
  `ORM_O01`, `ORU_R01`, `VXU_V04`, `SIU_S12` as of this writing).
- `parse`: `parseHl7v2(message: string): HL7v2Message` (throws on
  malformed input) and the re-exported `findSegment` helper. This is the
  parser `hl7v2Parser` binds to (see [1.x API](legacy-1x.md#stage-descriptors)). It is the
  package's only HL7v2 parsing entry point, and everything else goes through it
  instead of calling the underlying `@atomic-ehr/hl7v2` dependency.
- `steps`: the `hl7v2Parser()` step and `fromMsh7`, see
  [Built-in sources, steps and senders](built-in-stages.md#hl7v2-hl7v2parser-and-frommsh7).

## Adding a message type

The generated surface covers the segments, datatypes and tables reachable from
the message types it was generated for, and nothing else. A segment outside that
set has no accessor at all, so supporting a new message means regenerating
types. Add it to `MESSAGE_TYPES` in
`scripts/regen-hl7v2.ts` and run

```sh
bun scripts/regen-hl7v2.ts
```

The script rewrites the three generated files (`fields.ts`, `tables.ts` and `messages.ts`) in place. It pins the codegen
version and explains the two post-processing steps it applies. The pin is
deliberately independent of this package's own `@atomic-ehr/hl7v2` dependency,
so regenerating types never changes how messages are parsed at runtime.

## The spec itself

The types cover names and shapes. For optionality, repetition, table
bindings, and message structure, consult the HL7v2 standard for the version
your channel speaks. The package ships the spec data (v2.4/v2.5/v2.8.2) in
`hl7v2-reference/` as gzipped JSON. It also powers the bundled AI-assistant skills,
so an assistant working in your workspace answers spec questions from the
same source.
