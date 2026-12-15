# Changelog

## 4.0.0 - 2026-12-15

Moves to `quonfig` (sdk-python) 4.0.0, the parent SDK's new major
(qfg-8seuf.29.14). The runtime floor moves from `>=3.2.0` to `>=4.0.0`. It
stays a bare `>=` floor, as in every earlier release, because `release.yaml`
reads it to wait for that version on PyPI.

- **The client type the provider exposes changes.** `QuonfigProvider.get_client()`
  now returns a sdk-python 4.x `Quonfig`. Code that uses that escape hatch gets
  the 4.0.0 behaviour: `quonfig.crypto` (`encrypt`, `decrypt`, the key
  generators) and `Value.decrypt_with` are gone, and a value still carrying the
  old `decryptWith` field is served as stored instead of failing. See the
  sdk-python 4.0.0 changelog.
- Through the provider, a value still in the old `decryptWith` format now
  returns its stored value with a success reason, where 3.2.0 returned your
  default with `GENERAL`. Move such values to `secrets/` with `qfg secret
  migrate`.
- No provider code changed; the unit, integration and conformance suites pass
  unchanged against `quonfig` 4.0.0.

## 3.2.0 - 2026-12-02

Require `quonfig` (sdk-python) `>=3.2.0` (floor raised from `>=3.1.0`).

- The provider can now serve values stored in your workspace's `secrets/`
  directory in the qf1 format (the format the `qfg secret` commands write).
  sdk-python 3.2.0 decrypts them on each read with the private keys in your
  environment (`QUONFIG_KEYSET`, ...); read them with the usual getters, for
  example `get_string_value("stripe.webhook.secret", "")` (qfg-8seuf.24). A
  secret that cannot be decrypted returns your default with `GENERAL`, like
  any other decryption failure.
- Values that relied on the old `decryptWith` no longer decrypt, same as in
  sdk-python 3.2.0: they return your default with `GENERAL`. Move them to
  `secrets/` with `qfg secret`.

### Fixed

- `get_string_value()` on a config that is not a string (for example a bool)
  returns your default with `TYPE_MISMATCH` again. With quonfig 3.2.0 the
  provider's call to the SDK's once-per-key read-failure warning was missing
  an argument the SDK now requires, so the read raised and OpenFeature
  reported `GENERAL` instead.

## 3.1.0 - 2026-10-29

Require `quonfig` (sdk-python) `>=3.1.0` (floor raised from `>=3.0.0`).

- A malformed value now returns your default with error code `PARSE_ERROR`
  (3.0.0 reported `GENERAL`): a malformed stored int or double (for example
  `"twelve"`), a malformed ENV_VAR value, and a malformed stored duration.
  sdk-python 3.1.0 reports `PARSE_ERROR` and the provider passes it straight
  through (qfg-wg1n, qfg-9xsl). A wrong-type read is still `TYPE_MISMATCH`, and
  an unset ENV_VAR or a decryption failure is still `GENERAL`.
- `get_string_value()` on a `duration` config returns its stored ISO 8601 text
  unchanged (`"PT90S"` stays `"PT90S"`) with the evaluation's reason, variant
  and flag metadata. 3.0.0 returned your default with `TYPE_MISMATCH`. A
  malformed stored duration returns your default with `PARSE_ERROR`. String
  reads go through sdk-python's `evaluate_details`, one evaluation per read
  (qfg-pwrv, qfg-177f). `get_float_value()` on a duration is still
  `TYPE_MISMATCH`.
- `poetry.lock` is now committed so the SSDLC dependency scan can see this
  repo's resolved dependencies (qfg-66ko.19). It affects only this repo's
  development and CI installs, not what users of the package resolve.

### Tests

- Conformance tests mirror integration-test-data `tests/openfeature` Case 2
  (duration via `resolve_string_details`, including the malformed-duration
  `PARSE_ERROR`) and Case 6 (malformed stored int/double and malformed ENV_VAR
  int are `PARSE_ERROR`; a wrong-type read is `TYPE_MISMATCH`).

## 3.0.0 - 2026-10-27

**BREAKING / UPGRADE (major, qfg-zvyy.5).** This release tracks sdk-python
3.0.0, the cross-SDK typed-getter contract. Require `quonfig` (sdk-python)
`>=3.0.0` (floor raised from `>=2.1.0`). No change to this provider's code: it
passes through the SDK's `*_details` results, so provider users inherit the
contract below.

### UPGRADE to 3.0

A value the getter cannot read as its type now returns your default with
reason `ERROR` and error code `TYPE_MISMATCH`. Strings are never coerced, and
the only number conversions are exact ones. What changes for provider users:

- `get_boolean_value()` on a stored string `"true"` or `"false"` returns your
  default. 2.x parsed it (`"true"` resolved to `True` with reason `STATIC`).
  Store flags as bool configs.
- `get_integer_value()` / `get_float_value()` on a stored string such as `"3"`
  return your default. 2.x parsed it.
- `get_string_value()` reads only string and log_level configs. On an int or
  bool config it returns your default; 2.x returned the value's text (`"30"`,
  `"True"`).
- `get_integer_value()` on a double config returns the value only when it is
  whole and within +/-(2^53-1) (`3.0` -> `3`). 2.x truncated (`3.9` -> `3`) and
  passed through unsafe and huge values; those now return your default with
  `TYPE_MISMATCH`. `get_float_value()` on an int config still works
  (`30` -> `30.0`).
- `get_float_value()` on a `duration` config returns your default with
  `TYPE_MISMATCH`. 2.x returned the duration in seconds. Durations are now
  native-only: use `get_client().get_duration()`.
- A malformed stored int or double (for example `"twelve"`) returns your
  default with error code `GENERAL`, the same as a malformed ENV_VAR value.
  2.x reported `TYPE_MISMATCH` for it. An unset ENV_VAR also returns your
  default with `GENERAL`, as before.
- sdk-python logs one WARN per key per client when a read returns your
  default because of a type mismatch, a malformed value, an unset ENV_VAR or a
  decryption failure. The line names the key and types, never the value.
- A wrong decryption key now degrades to your defaults (with those WARNs)
  instead of failing reads. If you call the native client via `get_client()`,
  see the sdk-python CHANGELOG "UPGRADE to 3.0": `get_*` with a default never
  raises, `is_feature_enabled` never raises, and `QuonfigTypeMismatchError` is
  new.

### Tests

- New `tests/integration/test_typed_getter_contract.py` (26 tests) drives the
  real provider through the OpenFeature client against the
  integration-test-data `getter.contract.*` fixtures: wrong-type and duration
  reads return the caller default with `TYPE_MISMATCH`; matching and exact
  int/float reads resolve; malformed values and an unset ENV_VAR return the
  default with `GENERAL`. 12 of the 26 fail on sdk-python 2.1.0.

## 2.1.0 - 2026-10-23

- Require `quonfig` (sdk-python) `>=2.1.0` so provider users inherit sdk-python
  2.1.0: size caps on delivery payloads (4 MiB per SSE event, 16 MiB per
  `/api/v2/configs` body; qfg-6vno.20.4), `quonfig_sdk_callback_errors_total`
  so a raising user callback counts as a callback error rather than a worker
  restart (qfg-6vno.29), linear-time SSE parsing of large events, and getters
  that return the default on malformed input instead of raising (qfg-6vno.14).
  No code change in this provider.
- **UPGRADE (inherited from sdk-python 2.1.0, qfg-6vno.23).** Under the default
  `on_init_failure="fail"`, a forked child whose lazy re-initialization cannot
  load a config now raises `QuonfigInitError` from the SDK's content getters,
  matching a fresh boot. Through this provider, evaluations in that child
  resolve to the default with error code `PROVIDER_NOT_READY`. Approved as a
  minor under Decision 1 (qfg-6vno.16, 2026-10-22; prod corpus scan: n/a, this
  changes init-failure handling, not who matches a rule).

## 2.0.0 - 2026-10-22

**BREAKING / UPGRADE (major, qfg-9p4i.12).** This release tracks sdk-python
2.0.0. With the default `on_init_failure="fail"`, a provider that cannot load
config now ends in OpenFeature status ERROR instead of READY, and
`api.set_provider_and_wait()` raises `ProviderNotReadyError` at startup. If you
relied on startup never raising, catch `ProviderNotReadyError` or pass
`on_init_failure="continue"` to the provider. Evaluations made before any
config loads now report error code `PROVIDER_NOT_READY` instead of `GENERAL`.

- Require `quonfig` (sdk-python) `>=2.0.0` (qfg-9p4i.12). The SDK's 2.0 init
  behavior now flows through the provider: `initialize()` blocks until the
  first config loads, and by default (`on_init_failure="fail"`) fails when none
  loads within `init_timeout_ms`. Both options pass through as provider kwargs.
- Init failure now maps to OpenFeature status ERROR instead of READY (design
  B.5). `initialize()` raises a non-fatal `ProviderNotReadyError` (cause: the
  `QuonfigInitError`) under `"fail"`; `api.set_provider_and_wait()` re-raises
  it. Under `"continue"` with no config (or with no data source at all),
  `initialize()` returns, OpenFeature records READY, and the provider then
  emits a non-fatal `PROVIDER_ERROR`, so the status ends ERROR without
  raising. The client is kept and keeps retrying; when it loads config the
  provider emits `PROVIDER_READY`, and the status ends READY even if the heal
  races the init ERROR.
- The provider now emits events: `PROVIDER_READY` on heal and
  `PROVIDER_CONFIGURATION_CHANGED` on every later config install. A
  user-supplied `on_config_update` callback still fires.
- The SDK's `PROVIDER_NOT_READY` error code (evaluations before any config
  loads) now maps to OpenFeature `PROVIDER_NOT_READY` instead of `GENERAL`, and
  an SDK `STALE` reason maps to OpenFeature `STALE`. `to_error_code()` maps any
  `QuonfigInitError` to `PROVIDER_NOT_READY`.

## 1.0.2 - 2026-10-09

- Raise the `quonfig` dependency floor from `>=1.4.1` to `>=1.7.1` so provider
  users inherit sdk-python 1.7.1: no SSE clean-EOF reconnect storm, mid-body
  fetch errors fail over, `scoped_context` per asyncio task, weighted-variant
  redaction and `close()` dropping the SSE stream (qfg-goi1.2.12, qfg-goi1.2.13,
  qfg-goi1.2.22, qfg-goi1.2.45). No change to this provider's behavior.

## 1.0.1 - 2026-09-11

- Raise the `quonfig` dependency floor from `>=1.0.0` to `>=1.4.1` so provider
  users inherit the SDK's fork-safety fix (a forked worker rebuilds its own
  config stream instead of going silently stale; sdk-python 1.4.0, epic
  qfg-lv4n) and the 1.4.1 follow-ups (a real per-instance `instanceHash`,
  strictly-older `guardRejected`). No change to this provider's behavior.
  Parity with `quonfig-openfeature` (Ruby) 1.0.1, which floors at sdk-ruby
  >= 1.4.0.

## 1.0.0 - 2026-06-06

- **Stable 1.0.0 release.** The Quonfig OpenFeature provider for Python is now declared
  stable and depends on the `quonfig` SDK >= 1.0.0. No API or behavior changes from
  0.0.10 — this is a coordinated 1.0.0 version stamp across the entire Quonfig SDK
  family.

## 0.0.10 - 2026-06-02

- Raise the `quonfig` dependency floor from `>=0.0.18` to `>=0.0.21` to inherit dev-context injection default-on (qfg-bw7g.9, via qfg-bw7g.4). No change to this provider's behavior — dev-context lives below the OpenFeature layer, so OpenFeature users now get `quonfig-user.email` injection by default in local dev (gated on the `qfg login` token file; inert in production).

## 0.0.9 - 2026-05-28

- Bump `quonfig` runtime floor to `>=0.0.18`, tracking the latest published
  Python SDK release on PyPI (sdk-1.0-unification).

## 0.0.8 - 2026-05-21

- Bump `quonfig` runtime floor to `>=0.0.17`, tracking the latest published
  Python SDK release on PyPI.

## 0.0.7 - 2026-05-14

- Forward `variant` and `flag_metadata` from the Quonfig SDK through to
  `FlagResolutionDetails`. (qfg-9dbl)
- Bump `quonfig` runtime floor to `>=0.0.15`, resolved from the published
  PyPI distribution. The previous local `path` override on the sibling
  `sdk-python` checkout has been removed.
- Raise the minimum supported Python to `3.10`, tracking `quonfig` 0.0.15,
  which dropped Python 3.9 support.

## 0.0.6 - 2026-05-07

- Bump `quonfig` runtime floor to `>=0.0.13` to ensure providers resolve a
  Python SDK version that supports the `IS_PRESENT` / `IS_NOT_PRESENT`
  targeting operators. (qfg-7jnb.11)
