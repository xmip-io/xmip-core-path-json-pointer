# xmip-core-path-json-pointer

The `json-pointer` path technology, a technology of
[xmip-core-path](https://github.com/xmip-io/xmip-core-path). It carries
`JsonPointerLanguage`, the `PathLanguage` for the language `json-pointer`. A
pointer is RFC 6901's, `/lines/0/qty`, `~1` for `/` and `~0` for `~`; a read
is one scalar, and an object or array at the pointer is refused. A write
replaces the value at the pointer, or adds it where its parent is an object.
A pointer compiles once, and the JSON (JavaScript Object Notation) a Message
carries is parsed once for every JSON path reading it. Promote reads through
it, demote writes through it to produce a new Stream (ADR-0013), route and
process read.

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
