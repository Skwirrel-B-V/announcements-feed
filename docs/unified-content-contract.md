# Shared content contract for Skwirrel announcements

## Existing release notes compatibility

Skwirrel 2.0 currently reads version-specific files in `dist/app/release-notes/<version>.json`. The format has `version`, `status` (`upcoming` or `released`), optional `released_on`, `icon`, and `locales` with `en-GB`, `nl-NL`, `de-DE`, `fr-FR`. Each locale has `title`, `intro`, `sections`. Sections support `action`, `new`, `fixed`, `integrators`, with items, groups, and tables.

The existing feed instead uses `en`, `nl`, `de`, `fr` and a single Markdown `body`. These formats are **not** identical. Do not silently treat one as the other.

## Proposed unified v2 format

The key words MUST, MUST NOT, SHOULD and MAY are normative. Each rule names who it binds:

- **Producer** rules apply to the feed content. `scripts/validate-v2.mjs` enforces them on every PR and on every push to `main`; `scripts/validate.mjs` keeps checking the v1 `feed.json`.
- **Reader** rules apply to the Skwirrel app that consumes the feed. The validator cannot see them; the reader's own tests cover them.
- **Reviewer** rules need history or judgement the validator does not have. The PR reviewer checks them.

In the format sections below, a rule without a label is a producer rule: it describes valid content, and the validator enforces it.

**Timestamps.** Every timestamp (`updatedAt`, `publishedAt`, `expiresAt`) MUST match `^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z$`, for example `2026-10-12T10:00:00Z`, and MUST be a real calendar date and time (`2026-02-30T10:00:00Z` is rejected). The validator checks the pattern and the calendar itself instead of relying on a lenient date parser.

*Release items* means items of type `release` or `upcoming`. *Other announcements* means items of type `2ba`, `etim` or `general`.

### Feed document

`feed-v2.json` is one JSON object, never a bare array:

```json
{
  "schemaVersion": 2,
  "updatedAt": "2026-10-12T10:00:00Z",
  "announcements": []
}
```

| Field | Required | Rule |
|---|---|---|
| `schemaVersion` | yes | The integer `2`. Reader: MUST ignore a feed with any other value and keep its last-known-good data. |
| `updatedAt` | yes | Timestamp, at most 24 hours later than the validator's clock, so a typo far in the future cannot lock the feed. Producer: MUST be later than `updatedAt` on `main` whenever the feed changes. |
| `announcements` | yes | Array of announcement items. May be empty. IDs MUST be unique within the array. |

Producer: member names MUST be unique within every JSON object, and the validator checks this on the raw text, before parsing would silently drop a duplicate. The validator also rejects unknown fields at every level (feed, item, `releaseNotes`, locale, section, group, item, table), so a typo such as `prority` fails in CI. Within v2, only optional fields and new section kinds (see [Sections](#sections)) may be added, and they are added to this document in the same PR that first uses them. Anything else needs `schemaVersion: 3`.

Reader: MUST ignore unknown fields, so apps already in the field keep working when an optional field is added.

### Announcement item

| Field | Required | Rule |
|---|---|---|
| `id` | yes | Non-empty string, unique within the feed. Reviewer: never reuse or change an id, also not one from a removed item. |
| `type` | yes | `release`, `upcoming`, `2ba`, `etim` or `general`. |
| `publishedAt` | yes | Timestamp. |
| `revision` | yes | Integer from `1` to `9007199254740991` (the largest integer JavaScript and JSON parsers keep exact), see [Revision](#revision). |
| `releaseNotes` | Required for release items | See [Release items](#release-items). MUST be absent for other announcements. |
| `locales` | Required for other announcements | See [Locales](#locales). MUST be absent for release items. |
| `priority` | no | `normal` (default when absent) or `important`. |
| `url` | no | HTTPS only. |
| `expiresAt` | no | Timestamp, later than `publishedAt`. |

So the release example below is valid without `priority` and `url`, and the non-release example is valid without `url`.

### Locales

Both `locales` and `releaseNotes.locales` are maps from a locale key to `{title, intro, sections}`:

- The map MUST contain at least `en-GB`, `nl-NL`, `de-DE` and `fr-FR`. Extra locale keys (for a language the app adds later) MAY appear and get the same checks, including [locale parity](#sections).
- `title` MUST be a non-empty string. It is plain text, see [Text and markup](#text-and-markup).
- `intro` MUST be a string and MAY be empty.
- `sections` MUST be an array, see [Sections](#sections).

Reader: pick the key that equals the user's locale exactly (a literal, case-sensitive match, as keys are written `en-GB`); when there is none, fall back to the first key with the same language in the order the keys appear in the JSON (`nl-BE` to `nl-NL`), then to `en-GB`. The language is the part before the first `-` or `_`, compared case-insensitively, so `NL_be` also falls back to `nl-NL`. Producers who add two locales of one language put the preferred fallback first.

### Release items

`releaseNotes` preserves the existing Skwirrel release-note file verbatim: `version` and `status` (required), `released_on` (see below), `icon` (optional; readers fall back to a default icon) and `locales` (required, see [Locales](#locales)).

- `version` MUST be a string matching `^(0|[1-9][0-9]*)\.(0|[1-9][0-9]*)\.(0|[1-9][0-9]*)$` (for example `2.3.0` or `2.1.10`, never `02.3.0`), unique across release items. The item's `id` MUST be `release-<version>`. The reader keys releases by version, and the fixed id lets it match a feed item to the bundled file it falls back to.
- `version` MUST NOT change, because the `id` is derived from it and an id never changes. To renumber a release, remove the old item and add a new one at revision 1.
- `status` MUST be `upcoming` or `released`, also in a bare file.
- `icon`, when present, MUST match `^ph-[a-z0-9-]+$` (a Phosphor icon class). This catches a malformed value, not a misspelled icon name; the reviewer checks the name.

**Bundled release-note files.** The same rules apply to the release-note files bundled with Skwirrel. A bundled file is a bare `releaseNotes` object: it has no `id`, `type` or `revision`, so those rules are skipped and the `released_on` rule below is applied by `status` alone. The v2 validator offers a mode that checks a single bare file or a directory of them, and Skwirrel CI runs it on its bundled files. In that mode the file name MUST be `<version>.json`, matching the file's own `version`, because Skwirrel finds bundled notes by file name. Every release-note file that Skwirrel ships today MUST pass that mode unchanged.

For feed items, `type` and `releaseNotes.status` MUST agree. The validator rejects any other pairing:

| `type` | `releaseNotes.status` | `releaseNotes.released_on` |
|---|---|---|
| `upcoming` | `upcoming` | SHOULD be absent. Readers ignore it. |
| `release` | `released` | Required, `YYYY-MM-DD`, and a real calendar date (`2026-02-30` is rejected) |

When a release ships, `type`, `status` and `released_on` change in the same commit, and `revision` is bumped.

### Revision

`revision` drives the unread indicator, so producers MUST manage it as follows:

- A new item starts at `1`.
- Any change to content a reader sees MUST make it greater than the value on `main`: text in any locale (`title`, `intro`, `sections`), `type`, `releaseNotes.status`, `releaseNotes.released_on` when the status is `released` (readers ignore it on an upcoming release), `releaseNotes.icon`, `priority` or `url`. Compare effective values: an absent `priority` equals `"normal"`, so adding or removing an explicit `"normal"` is no change. This includes correcting a typo, so readers see corrections. Bumping by 1 per PR is the convention, however many edits the PR holds.
- `publishedAt` and `expiresAt` change when an item is shown, not what it says, so they MAY keep the revision: moving an item's start or end does not mark it unread again.
- JSON formatting MAY keep it: whitespace between tokens (not inside a string) and the order of keys other than locale keys. The order of locale keys is content, because it decides the same-language fallback (see [Locales](#locales)): reordering them MUST bump the revision.
- It MUST never decrease and MUST never be reset.

The v2 validator compares each item against the same `id` on `main`: if a content field above changed and `revision` is not greater, the check fails. An item that is new on the branch MUST start at `1`. Removing an item needs no revision. Reader: treat a visible item as unread when the pair (`id`, `revision`) has not been seen. Items hidden by `publishedAt` or `expiresAt` never count toward the unread indicator.

For that comparison to hold, the repo MUST be set up so that:

- The CI workflow fetches what it compares against explicitly, because the default checkout has depth 1. On a pull request it fetches and compares against `origin/main`. On a push to `main` it fetches `github.event.before` by SHA and compares against that, the state of `main` before the push, so a rebase-merge of several commits is checked as one change.
- Branch protection on `main` requires a pull request to be up to date with `main` before it merges. Otherwise two PRs can both bump an item from 1 to 2 and both pass, and readers who already saw (`id`, 2) never see the second change as unread.

The validator PR sets up both.

### Sections

Both `releaseNotes.locales.*.sections` and `locales.*.sections` are arrays of section objects. An empty array is allowed.

**This section is the single source of truth for section shapes**, for the feed and for the release-note files bundled with Skwirrel. It describes the shape those files already have, plus the `general` kind for other announcements and the `changed` kind for something that was changed or removed. The Skwirrel documentation links here instead of keeping its own copy. A change to these shapes is a change to this contract: additive within `schemaVersion: 2`, otherwise a new schema version.

Every section has `kind` and `heading` (a non-empty string in the locale's language). The other fields depend on `kind`:

| `kind` | Used in | Fields |
|---|---|---|
| `action` | release items | `items` (required) |
| `new` | release items | `groups` (required) |
| `changed` | release items | `items` (required) |
| `fixed` | release items | exactly one of `items` or `groups` |
| `integrators` | release items | `text` (required), `table` (required) |
| `general` | other announcements | `text` and/or `items`, at least one |

Producer: a section's `kind` MUST be allowed for its item, per the *Used in* column, so a `general` section in a release item fails. Release items SHOULD use the kinds in the order listed, each at most once; the validator warns but does not fail. Other announcements normally have one `general` section. `changed` is for something that was changed or removed and that readers may notice, such as a menu entry that is gone; it sits after `new` and before `fixed`, and carries its content in `items` like `action`, so a reader that does not know the kind renders it generically.

Unknown kinds and fields:

- Producer: the validator rejects a `kind` not in this table, and a field not listed for its kind. A kind added within v2 MUST carry its full content in the generic fields (`heading`, `text`, `items`, `groups`, `table`), so a reader that renders it generically shows everything. New fields on such a kind may only add to that, never replace it.
- Reader: MUST render a section with an unknown `kind` generically (its `heading`, `text`, `items`, `groups` and `table`, where present) instead of dropping it, and ignore unknown fields. That keeps adding a kind non-breaking for apps already in the field.

Building blocks:

- **item**: a non-empty string, or `{"title": "Bold lead.", "text": "The rest."}`. In the object form both keys MUST be present; either string may be empty (a lead-only or text-only item), but not both.
- **group**: `{"title": string, "text"?: string, "items"?: item[]}`. At least one of `text` or `items`.
- **table**: `{"columns": string[], "rows": string[][]}`. Every row has exactly as many cells as `columns`.
- `items`, `groups`, `columns` and `rows` MUST be non-empty arrays when present.
- Section `text` and group `text` MUST be non-empty strings when present.

Locale parity: every locale MUST have the same sections in the same order, with the same `kind`s, the same number of groups, items, columns and rows as `en-GB`. This matches the parity check Skwirrel already runs on its bundled files, plus columns.

Example `new` section:

```json
{
  "kind": "new",
  "heading": "New",
  "groups": [
    {
      "title": "Example feature",
      "text": "One sentence on what customers can now do.",
      "items": ["A short item.", {"title": "A bold lead.", "text": "The rest of the item."}]
    }
  ]
}
```

### Text and markup

Text fields come in two kinds:

| Kind | Fields | Rendering |
|---|---|---|
| Plain text | locale `title`, section `heading`, group `title`, table `columns` | Shown as typed. No markup. |
| Inline markup | locale `intro`, section `text`, group `text`, item strings and item `title`/`text`, table cells | `` `code` ``, `**bold**` and `*italic*` only |

Definitions, so every implementation agrees:

- A **code span** is a match of `` `[^`]+` ``. Its content is shown literally, without bold or italic.
- An **HTML tag** is a match of `<\/?[a-zA-Z!]` outside a code span. That is the v1 pattern, with code spans exempt.
- **Bold** and **italic**: split the text on code spans, then apply bold and then italic to each remaining piece separately, with `.` matching newlines. Markup never spans a code span. The patterns are exactly: bold `\*\*(.+?)\*\*`, then italic `(?<![\w*])\*(?!\s)(.+?)(?<!\s)\*(?![\w*])`. Any `*` left over is shown as typed. These are the patterns Skwirrel's reader uses today; a reader in another language MUST produce the same result.
- A **link** is a match of `](` outside a code span. v2 has no inline links, unlike the v1 `body`: an item links out through its `url` field.

Producer: the validator rejects HTML tags and links in every text field. It also rejects control, zero-width and bidi characters there (U+0000–U+0009, U+000B–U+001F, U+007F, U+061C, U+180E, U+200B–U+200F, U+2028–U+2029, U+202A–U+202E, U+2060, U+2066–U+2069, U+FEFF), because they make text read differently than it is; a newline (U+000A) is allowed. It warns on `` ` `` or `*` in a plain-text field. Reader: MUST escape everything it does not render as markup, so HTML is shown as typed. These markup rules are producer-only: a reader never skips an item for its markup, it escapes it.

### Examples

Example release item:

```json
{
  "id": "release-9.9.0",
  "type": "upcoming",
  "publishedAt": "2026-10-12T10:00:00Z",
  "revision": 1,
  "releaseNotes": {
    "version": "9.9.0",
    "status": "upcoming",
    "icon": "ph-sparkle",
    "locales": {
      "en-GB": {"title": "Coming soon", "intro": "Preview of the next release.", "sections": []},
      "nl-NL": {"title": "Binnenkort", "intro": "Vooruitblik op de volgende release.", "sections": []},
      "de-DE": {"title": "Demnächst", "intro": "Vorschau auf das nächste Release.", "sections": []},
      "fr-FR": {"title": "Bientôt", "intro": "Aperçu de la prochaine version.", "sections": []}
    }
  }
}
```

Example non-release announcement:

```json
{
  "id": "etim-notice-example",
  "type": "etim",
  "publishedAt": "2026-10-12T10:00:00Z",
  "revision": 1,
  "priority": "normal",
  "locales": {
    "en-GB": {"title": "ETIM update", "intro": "An important ETIM change.", "sections": [{"kind": "general", "heading": "What changes", "text": "Example text."}]},
    "nl-NL": {"title": "ETIM-update", "intro": "Een belangrijke ETIM-wijziging.", "sections": [{"kind": "general", "heading": "Wat verandert er", "text": "Voorbeeldtekst."}]},
    "de-DE": {"title": "ETIM-Update", "intro": "Eine wichtige ETIM-Änderung.", "sections": [{"kind": "general", "heading": "Was sich ändert", "text": "Beispieltext."}]},
    "fr-FR": {"title": "Mise à jour ETIM", "intro": "Un changement ETIM important.", "sections": [{"kind": "general", "heading": "Ce qui change", "text": "Texte d'exemple."}]}
  }
}
```

These are illustrative only. Do not publish examples as customer news.

## Migration and application integration

These steps are a plan, not feed rules. Where a step states a rule, it is labelled; steps 4 to 6 bind the reader.

Status: steps 1 and 3 are done in this repo. Step 2 is done except two points: the branch protection on `main` (a repository setting), and running the bare-file mode in Skwirrel CI. Steps 4 to 6 ship with Skwirrel 2.4.0, once its reader PRs are merged. Step 7 is open: Skwirrel still bundles `2.2.0.json` and `2.3.0.json` as its offline fallback.

1. Keep the published `feed.json` v1 contract working until the v2 validator and reader are ready. Never break existing clients by replacing it without a coordinated release.
2. Add the v2 validator for every producer rule above, including the bare-file mode for bundled release notes, the `origin/main` fetch in CI and branch protection on `main`. Run the bare-file mode in Skwirrel CI.
3. Publish the v2 feed document from GitHub Pages as `feed-v2.json`, next to the v1 `feed.json`. Make the URL configurable.
4. Reader: the Skwirrel backend MUST fetch with a short timeout, cache the last-known-good feed, render inline markup only as described in [Text and markup](#text-and-markup), and fall back to bundled release notes when there is no usable feed. Reader rules:
   - Reader: MUST keep its cached feed when a fetched feed's `updatedAt` is older than the cached one's, so a stale CDN copy never rolls the feed back. An equal `updatedAt` means the same feed; keep the cache. A cached feed whose `updatedAt` is more than 24 hours in the future never blocks a newer fetch.
   - Reader: a feed that is not valid JSON, has another `schemaVersion`, or has a missing or invalid `updatedAt` or `announcements`, MUST be ignored as a whole; keep last-known-good.
   - Reader: an item missing a required field, with a field of the wrong type or outside its allowed values, or with a `type`/`status` mismatch, MUST be skipped on its own; the rest of the feed is shown. Unknown fields and unknown section kinds are not errors (see above). The reader does check `revision` itself (present, an integer, in range), but not markup rules, reviewer rules, or whether a revision was bumped.
   - Reader: when two items that pass the rule above share an `id`, or two such release items share a `version`, MUST keep the first in the `announcements` array and skip the later ones. A skipped invalid item does not reserve its `id` or `version`.
   - Reader: MUST show visible items newest first by `publishedAt`; items with the same `publishedAt` keep their order in the `announcements` array.
   - Reader: MUST hide an item before its `publishedAt` and after its `expiresAt`. This controls the flyout and the announcements view only. Bundled release notes always stay on the release tabs, so a tenant never loses the notes for the version it runs.
5. Reader: the flyout shows the latest announcements alongside upcoming and recent releases, with a single unread indicator based on announcement IDs and revisions. Page: retain existing release tabs and add an announcements view.
6. Reader: keep version-specific release notes accurate for the installed tenant. Filter releases newer than the tenant version or clearly label them as upcoming. Do not imply an unreleased feature is already available.
7. Once integration is verified, migrate historical release JSON files and retire the duplicated source in a separate PR.

Tenant-specific announcements, personalized targeting and administration UI are phase two.
