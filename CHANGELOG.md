# Changelog

Versions follow [Semantic Versioning](https://semver.org). MAJOR.MINOR follows the [Python SDK](https://github.com/typesafe-ai/typesafe-sdk-python) release it implements. PATCH is owned by this package, so it can differ from the Python patch number. See [Versioning](README.md#versioning).
Each entry names the Python release it implements. Upstream minor releases can include breaking changes while the SDK is 0.x.

## 0.7.6 - 2026-11-28

Implements Python SDK 0.7.6.

### Changed

- Sync the Python SDK 0.7.6 reference and add regression coverage for non-finite numbers in Noul, Choice, Score, and Box questions. Python now serializes these numbers as strings instead of `null`; Swift already did so, with no runtime behavior change. [#12](https://github.com/ainame/swift-typesafe/pull/12)

## 0.7.5 - 2026-10-16

Implements Python SDK 0.7.5. [#10](https://github.com/ainame/swift-typesafe/pull/10)

### Added

- Image uploads across dynamic, macro, builder, and custom-response APIs. Pass `Image` directly as state for bytes, files, or base64; use it in structured content, named references, and scoped attachments. Multipart uploads share image storage and send bounded chunks. [#10](https://github.com/ainame/swift-typesafe/pull/10)
- Box questions and answers through `Box`, `@Box`, and dynamic `.box`/`.boxes` APIs. [#10](https://github.com/ainame/swift-typesafe/pull/10)
- Default zstd compression for request bodies of at least 1 KiB, including image uploads. Use `compression: .disabled` for gateways that do not support it. Custom transports can read `bodySegments` to avoid combining the body into one buffer; `body` remains available. [#10](https://github.com/ainame/swift-typesafe/pull/10)
- Runnable image examples with loaded Data, file-backed Images, and scoped references. Use `Example --images` to run six live scenarios pinned to `jev-1.14.0`, with compression enabled and disabled. [#11](https://github.com/ainame/swift-typesafe/pull/11)

### Changed

- Choice criteria must be nonempty, and Noul questions require instructions or at least one non-null outcome description. [#10](https://github.com/ainame/swift-typesafe/pull/10)
- Non-finite content numbers serialize as strings. Debug body logs are limited to 4096 bytes. [#10](https://github.com/ainame/swift-typesafe/pull/10)
- `Image` is an immutable Sendable value. File-backed images read the file for each new request; aliases resolve once within a request, and retries reuse the prepared bytes. Use `Image(data:)` to reuse fixed bytes across requests. [#10](https://github.com/ainame/swift-typesafe/pull/10)

### Migration

- Update exhaustive switches to handle `JSONValue.image`, `Question.box`, and `Answer.box`. [#10](https://github.com/ainame/swift-typesafe/pull/10)
- In files importing both SwiftUI and TypeSafe, qualify image types as `SwiftUI.Image` or `TypeSafe.Image`. [#10](https://github.com/ainame/swift-typesafe/pull/10)

## 0.7.4 - 2026-10-08

Implements Python SDK 0.7.2. This is a Swift-only patch release.

### Added

- Add `Criteria` for runtime ordered Choice and Noul options, with initializers for key-value pairs and arrays of pairs. Repeated keys retain their first position and final description. [#9](https://github.com/ainame/swift-typesafe/pull/9)

### Fixed

- Preserve Choice and Noul `criteria:` literals in their written order across dynamic, macro, builder, and custom response-model requests. Omitted enum-backed Choice criteria follow `allCases`; existing dictionary variables use deterministic ordering. [#9](https://github.com/ainame/swift-typesafe/pull/9)

### Changed

- `Question.choice` and `.noul` now store `Criteria` rather than dictionaries. Existing dictionary constructor calls remain supported, but code extracting their associated values as dictionaries requires adaptation. The ordering guarantee applies to client requests; direct Foundation Codable encoding and raw or extra-body JSON objects remain outside it. [#9](https://github.com/ainame/swift-typesafe/pull/9)

## 0.7.3 - 2026-09-30

Implements Python SDK 0.7.2. Its upstream patch adds an optional HTTP/2 package extra and documentation, with no runtime or schema changes.

### Changed

- Sync the reviewed Python SDK to `v0.7.2` and record its packaging-only change. Swift continues to configure HTTP backends through package traits and injected clients. [#7](https://github.com/ainame/swift-typesafe/pull/7)

### Documentation

- Reorganize the README around installation, question APIs, and common client configuration. [#5](https://github.com/ainame/swift-typesafe/pull/5)
- Explain how to share a server-owned AsyncHTTPClient instance and connection pool with the SDK. [#6](https://github.com/ainame/swift-typesafe/pull/6)

## 0.7.2 - 2026-09-23

Implements Python SDK 0.7.1. This is a Swift-only patch release.

### Changed

- Adopt the versioning policy described in [Versioning](README.md#versioning): MAJOR.MINOR follows the Python SDK; PATCH is owned by this package. Existing tags are unchanged; 0.6.0, 0.7.0, and 0.7.1 each match the same Python version. [#4](https://github.com/ainame/swift-typesafe/pull/4)

### Added

- Add `URLSession` (default) and `AsyncHTTPClient` package traits that select the default transport's HTTP backend. Only the selected backend is compiled, rather than both through the proposal's `HTTPClient` product. Linux uses AsyncHTTPClient under the default trait. [#4](https://github.com/ainame/swift-typesafe/pull/4)

## 0.7.1 - 2026-09-23

### Added

- Add a `QuestionBuilder` overload of `systemOne` for typed ad-hoc questions using `Choice<Label>`, `Noul`, and `Score`. It returns `TypedSystemOneResponse`, preserving response metadata and the original dynamic response. Variadic generics produce a flat tuple in `.answers` in declaration order without a fixed arity limit, or a single answer for one question.
- Add the `TypedQuestion` customization protocol, sharing dynamic request handling and existing typed response validation with the macro API.

### Fixed

- Trim and validate API keys during client initialization. Swift 0.7.0 shared the upstream validation gap and could pass malformed keys to the HTTP transport.
- Redact credentials from transport connection error messages. Swift 0.7.0 included raw transport error text, so a transport that echoed a credential could expose it in a `TypeSafeError.connection` message. Python also exposed the original error through its exception chain; Swift did not retain that chain.

### Changed

- Sync the reviewed Python SDK submodule to `v0.7.1` (`0ffd094c72ed9445223060b24ffd7a56aa781fb4`).

## 0.7.0 — 2026-09-20

### Added

- Add `systemOne(..., responseModel:)` for caller-defined `Decodable & Sendable` response models, preserving validation paths and HTTP metadata for an explicit `SystemOneResponse` model. [#1](https://github.com/ainame/swift-typesafe/pull/1)

### Changed

- Sync the reviewed Python SDK submodule to `v0.7.0` (`2ce5c65f13646cab6e6f782328194c9d85f3300a`) and document the Pydantic-to-Codable adaptation. [#1](https://github.com/ainame/swift-typesafe/pull/1)
- Update the repository-local upstream-sync skill to use host-network `gh` for GitHub release and PR operations. [#1](https://github.com/ainame/swift-typesafe/pull/1)

## 0.6.0 — 2026-09-18

Initial Swift port of TypeSafe AI's Python SDK 0.6.0, with the JS SDK reviewed as a secondary reference.

- Add async System One inference and model listing, Noul/Choice/Score questions, response validation, usage metadata, and raw HTTP response access.
- Add `@QuestionSet`, `@Choice`, `@Noul`, and `@Score` macros that generate concrete typed answers, including enum-valued choices.
- Add dynamic JSON questions, model and request overrides, retries and budgets, cancellation, structured API errors, and credential-redacted logging.
- Use Apple's HTTPClient proposal 0.2.1 with Swift 6.4, Apple OS 26+ deployment targets, and Linux support.
- Add fixture and native HTTP tests, an external example package, CI configuration, pinned upstream metadata, and a repository-local sync skill.

See [the parity record](docs/parity.md) for Swift-specific adaptations and verification boundaries. This repository's initial release has no preceding release or merged PR history.
