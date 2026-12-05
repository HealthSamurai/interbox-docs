---
description: 'The /fhir subpath of @health-samurai/interbox: generated FHIR R4 resource and datatype interfaces, profile classes and the runtime helpers those classes use.'
---

# `/fhir`

```ts
import type {
  Patient,
  Observation,
  /* ... */
} from "@health-samurai/interbox/fhir";
import {
  isRecord,
  /* ... */
} from "@health-samurai/interbox/fhir/4.0.1/profile-helpers";
```

| import | contents |
|---|---|
| `@health-samurai/interbox/fhir` | re-exports `4.0.1` (which includes the profile classes) and `profile-helpers`: the convenience default |
| `@health-samurai/interbox/fhir/4.0.1` | generated FHIR R4 core resource/datatype interfaces (`Patient`, `Observation`, `HumanName`, …) |
| `@health-samurai/interbox/fhir/4.0.1/profiles` | generated profile classes built on the core types |
| `@health-samurai/interbox/fhir/4.0.1/profile-helpers` | hand-written runtime helpers profile classes call: slice match/get/set/default-fill, complex-extension read, choice-type (`value[x]`) wrap/unwrap, structural validation, deep-match/deep-merge/path utilities |

This subpath is generated and spec-sized: hundreds of R4 resource and
datatype interfaces, so this page does not list them field by field. Your
editor's autocomplete over the interfaces covers field names and shapes.
For cardinality, code bindings, and reference-target semantics, the
[FHIR R4 specification](https://hl7.org/fhir/R4/) is the authoritative
source. A `1..1` field is required, and a bound coded field expects one of its
value set's codes.

These are the R4 core types only. Profile and US Core constraints
(must-support, slicing, ValueSet URLs) live in the relevant implementation
guide. For writing steps, see [Steps and batches](steps.md). For `fhirItems()` and the
`aidbox()` sender, see
[Built-in sources, steps and senders](built-in-stages.md#aidbox-fhiritems-skipunchanged-and-aidbox).
