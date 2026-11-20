# PATTERN_ADOPTION

Pattern relationships for vat-mtd, declared against the WyattAu
pattern canon per references/adoption-format.md. Rows claim what the
code shows; patterns with no relationship here are omitted.

| Pattern | Status | Evidence |
|---|---|---|
| P11 | partial | src/lib.rs:41 (a value box carrying pence is refused, not truncated; minor-unit to whole-pound policy stated at src/lib.rs:21; no partition operator) |
| P70 | partial | src/lib.rs:259 (HmrcApiError::parse answers a malformed provider envelope with None instead of a panic; documented obligation and receipt envelopes parse at src/lib.rs:276 and src/lib.rs:287) |
| T1 | partial | src/lib.rs:145 (build_submission is the single construction boundary; wrong currency and sub-pound value shapes are refused there, so later stages see only valid returns) |
| X4 | partial | src/lib.rs:465 (test pins the serialised body to HMRC's exact field names; the contract mirrors the published API spec by hand) |
