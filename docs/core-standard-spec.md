---
pdm_version: "0.1"
id: core-standard-spec
name: Core Standard Specification
slug: core-standard-spec
type: specification.core
status: draft
created_at: 2026-12-24
updated_at: 2026-12-25
owners:
  - period-labs
relations: []
---

# Core Standard Specification

## Purpose

State what every Core has in common, so that a Core can be designed, judged and replaced by the same reasoning.

A model expresses meaning and relations. A Core turns them into a contract that software can execute. A Core is an abstraction that touches reality; it holds no values of its own.

## Scope

Applies to Cores: domain or technical abstractions with a logical specification and at least one intended implementation.

Out of scope: the content of any individual Core, documentation rules (owned by PDM), and general coding norms (owned by Codes). This draft does not oblige existing Cores to change.

## Requirements

Every Core meets the nine requirements below.

### CS-01 Reason decides

The deciding principle is the reason. A design decision MUST be traceable to a reason. An unknown reason MUST be recorded as unknown, and MUST NOT be invented.

### CS-02 Names express reasons

A name MUST express why the thing exists, not its current value or appearance.

A name MUST pass both tests:

1. Change the value. The name must still be true. `red` fails; `primary` passes.
2. Point at the thing that carries the name and say "this is X". The sentence must be true. For a delete button, `danger` fails, because the danger lies in what follows, not in the button; `primary` passes when the button is the primary one.

### CS-03 A Core makes a model executable

A model owns meaning and relations. A Core owns the executable contract. A Core MUST NOT redefine the meaning of a model it realizes. A separate model repository is not required; the model may be part of the Core's logical specification.

### CS-04 A Core holds no values

Wherever a value judgment is needed, a Core MUST expose it as an explicit external input, and MUST NOT decide it silently. The contract MUST state what happens when the input is absent.

### CS-05 The logical specification is authoritative

The specification is the source of truth. An implementation is a replaceable reference, and MUST NOT be used to derive the specification after the fact.

### CS-06 Conformance is to the specification

Conformance MUST be checked against the specification, not against the behavior of a particular implementation. Where behavior is portable, checks SHOULD be shared by all implementations.

### CS-07 Cores do not know each other

A Core SHOULD NOT depend on another Core. The consumer combines them. An exception MUST state its reason.

A Core and its reference implementation MUST NOT require a Kit. An example, which plays the part of a consumer, MAY use one. An example that has no need for a Kit SHOULD NOT include it.

### CS-08 No Core without need

If existing standards are sufficient, a Core MUST NOT be created. The same applies to every concept inside a Core.

Test: if one party did this differently, would the parties disagree about the result? If so, they need a shared contract, and a Core may be justified. If not, it is a tool. A tool may be useful to many and still need no Core; a library or a Kit is enough.

### CS-09 Versions are separate

The specification and each implementation MUST be versioned separately. An implementation MUST state the specification version it conforms to.

## Open questions

- Compatibility rules between specification versions.
- Whether distribution, independent audit and license requirements belong here or in Codes.
