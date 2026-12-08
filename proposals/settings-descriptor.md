# PROPOSAL P-SETTINGS-DESCRIPTOR: the server describes settings content; clients render known field kinds

**Status:** accepted as **amendment 109** (accreleus/quasar-protocol#89, owner sign-off given
2026-12-08). The normative text is in `control-api.md` §Settings descriptor and `openapi.yaml`
(`GET /v1/settings/descriptor`, `SettingsDescriptor`). This file keeps the reasoning; where it and
the contract files differ, the contract files win.

## Goal

The server can add or change a group of user settings, and clients render it without a release,
as long as the group is built from field kinds the client already draws. The server describes
**content**, never layout.

**Rule of thumb:** a descriptor field may say what the value is and which values are valid. It may
not say where it goes on screen, what it looks like, or how to call the API.

## Shape

`GET /v1/settings/descriptor`, authenticated, per user (so it can follow role and server support):

- `revision`: opaque, changes when the descriptor changes.
- `groups[]`: `{id, title, description?, fields[]}`, in suggested reading order. The client owns
  placement, navigation and which screen a group appears on. An unknown group id goes to the
  client's generic settings host, or is skipped.
- `fields[]`: `{id, resource, kind, label, help?, constraints?, options?, read_only?}`.
  - `kind`, a closed set: `toggle`, `choice`, `text`, `number`, `timezone`. Unknown kind: skipped.
  - `resource`: a stable resource id (`region_input`) that the client binds to a typed operation it
    already has. No HTTP method, path or JSON pointer. Unknown resource: read-only or skipped.
  - `options` (`choice`, `timezone`): `[{value, label}]`, only where the server has a real source
    of valid values. Otherwise `constraints` (`pattern`, `min`, `max`, `max_length`), and the
    client keeps its own list.
  - `read_only: true` when the user may see but not change the value.
- Values stay on the typed resources; writes go through the existing typed routes, which validate
  as today.
- `options` are suggestions for pickers, not the validation rule: a client preserves and
  round-trips a saved value outside them (owner, on #89).

## Decisions taken while writing the contract

1. **Field ids are per-resource names, listed in the contract.** A field's `id` names the value
   within its resource (`region.timezone`), from a table in `control-api.md`. That table is how a
   client maps a field to its typed model without a pointer in the descriptor. New resources and
   ids come by amendment, like new kinds.
2. **One resource today: `region_input`** (`GET`/`PATCH /v1/me/region-input`, amendment 49). It
   is the resource #89 names, and all its fields but the keyboard fit the kinds. `input.keyboard` is left out: it is a
   layout and variant written together, which no kind describes. Profile preferences and UI
   preferences are left for a later amendment: `default_profile_id`'s `null` and its admin pin need
   more than these kinds say, and UI preferences are client presentation.
3. **`choice` without `options`** (language, region format): the client uses its own list for that
   field, or a text input checked against `constraints.pattern`. This is #89's "the client keeps
   its own list".
4. **Bounded:** 32 groups, 64 fields a group, 1000 options a field, short texts. `revision` is an
   opaque string so a server can hash the per-user descriptor.
5. **No storage.** The descriptor is built by the server from what it serves; no migration.
6. **Admin settings are out**, as #89 says. The host knob catalog (`GET /v1/admin/config/catalog`)
   stays separate; it is the precedent for typed rendering, but it carries defaults and env names,
   which a user descriptor must not.

## Precedents kept

- Home layout (amendment 101): the server owns structure, existing reads own content; clients skip
  unknown kinds, ignore unknown keys, and fall back to built-in screens on `404`.
- Config knob catalog: typed entries rendered generically (bool → toggle, enum → select,
  int → number).

## Not in this contract

New field kinds, layout hints, actions, conditional visibility, effects, admin settings, bespoke
screens.

## Order

Contract here first; then the control plane serves it for `region_input` (the quasar change that
bumps the protocol pin must list the new route in the drift test's `pendingImplementation` until
it registers it, or that test fails); then the native client and the web render groups of known
kinds in their settings screens.

## Review (DeepSeek V4.1 Flash, round 1)

Applied: `null` resolves as §Region and Input settings says, not to `defaults` alone; the
descriptor's controls replace the built-in ones for the values it lists; `read_only` is advisory
and never set on `region_input`; `pattern` uses the ECMAScript/RE2 common subset; the reach of a
server-only change is stated (known ids only); display strings are plain text; `choice` shows a
saved value outside `options`; writes send only changed fields; constraint presence per kind;
stable option order and unique values; an authorization row.
