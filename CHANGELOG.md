# Changelog

All notable changes to `coho-management-sdk`. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project uses
[semantic versioning](https://semver.org/).

## [Unreleased]

## [2026.3.1] — 2026-12-04

### Added

- `AssetsApi.references(asset_id)`: what links an asset on a ref, entry by entry and the field each
  one links it from. A link inside a repeater item is named by its pointer, such as
  `sections/0/image`.

## [2026.2.10] — 2026-11-27

### Fixed

- Deleting a type. Coho takes a type delete only with `If-Match`, and `TypesApi.delete` sent
  none, so every delete failed with `PreconditionRequired`, and `coho type delete` with it. It
  now takes `if_match`, and when none is given reads the type first and sends its current
  ETag, as `TraitsApi.delete` does. The fake server in `coho_management_sdk.testing` answers
  a type delete as Coho does: 428 without `If-Match`, 412 for a stale one, and `TypeInUse`
  unless the delete is confirmed.

## [2026.2.7] — 2026-11-23

### Fixed

- Signing in on Windows. Credential Manager holds at most 2560 bytes a credential, which
  keyring writes as UTF-16, so 1280 characters, and a profile's tokens are several times
  that: `CredWrite` failed with error 1783, "The stub received bad data", and the error,
  not a `KeyringError`, escaped as a traceback. `KeyringTokenStore` now writes the tokens in
  pieces of 1000 characters, `<profile>#1` to `#n`, with `<profile>` holding an index, on
  every platform. Entries written whole by an earlier version still load, and are rewritten
  in pieces at the next save. Any failure of the keyring backend is now an `AuthError`.

## [2026.2.4] — 2026-11-10

### Added

- Webhooks that start a GitHub Actions workflow (coho-data doc 70 WH-17):
  `webhooks.create(repository="owner/name", token=…, events=…)` makes a `github_dispatch`
  webhook, which calls GitHub's `repository_dispatch` API with each event as its
  `client_payload`. `kind=` can be given explicitly. `webhooks.update` takes `repository` and
  `token`, which is how such a webhook's credential is rotated. `Webhook.kind` and
  `Webhook.repository` say which a webhook is; `models.WEBHOOK_KINDS` lists the kinds.
  `FakeBff` keeps them, with the server's refusals.
- `entries.put(…, slug=…)` renames an entry in the same version as the save, with
  `SlugConflict` when another entry on the ref holds the slug. `FakeBff` keeps the new slug.
- `environments.delete(name, reason=…)`: the reason is recorded in the environment's
  history after the word `deleted`. `FakeBff` answers environment deletes, and keeps them in
  `bff.deleted_environments`.

### Changed

- `CreatedWebhook.secret` is `str | None`: `None` for a `github_dispatch` webhook, which
  signs nothing. It was `""` whenever the server sent none.
- `webhooks.create`'s `url` is optional, since a `github_dispatch` webhook has none. It is
  still keyword-only, so existing calls are unchanged.

## [2026.2.3] — 2026-11-09

The first dated section since 0.1.0, so everything below includes what shipped across the
2026.1.0 alphas and 2026.2.1.

### Added

- `branches.delete` and `tags.delete` (coho-data doc 76), with `BranchInUse`,
  `BranchNotMerged`, `TagInUse`, and `TagStillBuilding`. A deleted branch's name is free again;
  a deleted tag's never is. `Branch.changed_since_merge` tells a branch merged and then written
  to from one never merged, which `status` alone cannot.
- `refs.deleted`, `refs.restore_branch`, and `refs.restore_tag` (coho-data doc 77), with
  `DeletedRef` and `RestoreBlocked`. Deleted branches and tags can be brought back by an owner.

- `Coho.describe_token()`: the project token in use describing itself (`GET /api/v1/token`,
  coho-data doc 29 PT-12), as a `TokenDescription` with its account, project, label, role,
  and expiry. A person is refused with `Unauthenticated`. `FakeBff` answers it for
  `testing.PROJECT_TOKEN`, and `bff.project_tokens` holds what it knows.
- `permissions_for(role)` and `models.ROLE_PERMISSIONS`: each project role's permissions,
  as the server seeds them; `("*",)` (`models.ALL_PERMISSIONS`) for `owner`.
- `Coho.credential_source` and `TokenProvider.source()`: where the token comes from,
  `COHO_TOKEN`, `COHO_ACCESS_TOKEN`, `token` (given in code), `login` (stored by `coho
  login`, refreshed), or `stored` (stored by `coho login --token`); `None` with none.
- `auth.login(profile, mode="paste", read_code=…)`, for a machine with no browser (coho-data
  doc 73): the sign-in ends on the sign-in service's `/cli/code` page, which shows a code,
  and `read_code` returns what the person pasted. No listener, and no browser opened. The
  code is exchanged as the loopback flow's is, bound to this call's PKCE verifier; a refusal
  says a code works once, within five minutes. `auth.PASTE_PATH` is the page's path and
  `auth.LoginMode` the two modes. `"loopback"` stays the default, unchanged. Needs a sign-in
  service with `/cli/code`, and `coho-cli` registered for it.
- Webhooks (coho-data doc 70): `project.webhooks` lists, reads, makes, changes, and deletes
  a project's webhooks, the endpoints Coho calls when something happens in it; `events()`
  lists what they can subscribe to. `create` answers the signing secret once
  (`CreatedWebhook.secret`), and `rotate_secret` a new one, with when the previous one
  stops signing. `test` queues a `ping`; `deliveries` reads the log, filtered by state,
  event type, and time; `delivery` one delivery with the body that was signed and every
  attempt; `redeliver` sends one again and `redeliver_failed(since)` every failure since a
  time. Owners only. `WebhookInvalid` and its four particular cases, `WebhookLimitReached`,
  and `WebhooksUnconfigured` are the refusals. `FakeBff` keeps webhooks in memory, and
  `add_delivery` writes their log. Needs a server with doc 70's routes.
- `project.ref(name, at=seq)`: the ref read as it was at that seq (coho-data doc 59 HI-4),
  for every read through it: types, traits, entries, their history and references, and
  assets. `Ref.at` says which. Writes through it carry `at` too, for the server to refuse,
  so none lands on the tip by mistake; `export` and `preview` raise `ValueError`, since
  neither reads at a point yet. `AtOutOfRange` is the refusal, with `.at` and
  `.high_water_mark`. Needs a server with `at` on reads.
- `Transport.with_params(**params)`: the same transport, sending those parameters on every
  request too.
- `Project.rename(name)`: renames a project, returning the name as stored (coho-data doc 39
  §11.1). An account admin's, and allowed while the project is archived. Nothing else about the
  project changes, so held ids, delivery paths and keys stay valid. ⚠️ A name the CLI remembered
  with `Profile.remember_project` is stale afterwards; the registry is keyed by name and this does
  not reach it. Needs a server with `PATCH …/projects/{project}`.
- `tiers.move(tier_id, ord)`: moves a tier in the pipeline, shifting the tiers it passes by
  one (coho-data doc 11, M6-15). Needs a server with `PATCH …/tiers/{id}`.
- `ContentType.kind`: `content`, or `component` for a type whose documents are repeater
  items (coho-data doc 40 §14.10). A type from a server without component types reads as
  `content`.
- Traits (coho-data doc 05 §10): `ref.traits` lists, reads, writes and deletes them, and
  `Trait` is one, a named group of fields types take. A trait's `put` is refused as
  `DestructiveSchemaChange` when it would cost a type that takes it content, unless
  `confirm_destructive`; its delete is refused as `TraitInUse` while any type takes it.
- Type inheritance on `ContentType`: `extends`, `abstract`, and `traits`, the traits it
  takes itself. `types.get` and `types.list` take `effective=True` for every field a type
  has, inherited and from traits, each with `from`.
- `FieldInherited`, `FieldConflict`, `TypeAbstract` and `TraitInUse` for those refusals, and
  `affectedTypes` in an error's `context`: the types a refused change reaches.

### Changed

- `Profile.project_name` reports the **newest** name a project was remembered under, where
  before it was the one remembered first. Several names may point at one project on purpose
  (`remember_project` leaves the others alone), but a project renamed anywhere would
  otherwise keep being reported under a name it no longer has.
- `tiers.create` inserts: an `ord` another tier holds moves that tier and the ones after it
  along, where it was refused with `TIER_ORDER_TAKEN`, and one past the end is the end
  (coho-data doc 11, M6-15). Positions always run 0 to n-1.
- After a browser sign-in, the loopback listener sends the browser on to the sign-in
  service's own "Signed in" page (`/cli/signed-in`, or `/cli/sign-in-failed`) instead of
  drawing an unstyled page itself, so the last page matches the rest. The code stays with
  the listener. Needs a sign-in service that serves those pages.

### Fixed

- Depend on `httpx<1`. Nothing kept out httpx 1.0's pre-releases, whose `Client` takes no
  `timeout`, so an install that allowed pre-releases, as `uv` asks for with an alpha of
  `coho-cli`, failed with a `TypeError` on every call.

### Added

- Usage reports (coho-data doc 41): `Project.usage()` for anyone who can read the
  project, project tokens included, and `Account.usage()` for the account's admins,
  every project summed with each project's totals. Both take `grain`, `start`, `end`
  and `meters`. `UsageReport` totals a meter the way its kind says (`total`,
  `per_bucket`, `totals_by`), and `delivery_by_key()` gives each key's requests, 304s,
  refusals, bytes and requests per distinct URL: the client that is not caching. Models
  `UsageReport`, `AccountUsageReport`, `UsageMeter`, `UsageSeries`,
  `ProjectUsageTotals`, `KeyUsage`. `FakeBff` answers both routes from
  `testing.usage_report()`. Needs a server with the usage routes (coho-data 70ae1a4).
- Assets: `ref.assets` (`AssetsApi`). `upload(path, slug=…)` hashes a file, starts an
  upload, PUTs the bytes straight to object storage on the presigned URL (skipped when
  the project already holds them) and completes it. Also `list`, `iterate`, `get`,
  `put` (metadata, with `If-Match`), `delete`, and the three upload steps on their own.
  Models `Asset`, `AssetFile`, `AssetPage`, `AssetUpload`, `PresignedPut`, `FocalPoint`;
  `sha256_of`. Errors `UploadRejected` (the store's refusal, with `storage_code`),
  `AssetsUnavailable`, `AssetTooLarge`, `AssetTypeNotAllowed`, `AssetUploadIncomplete`
  and `AssetUploadExpired`. `FakeBff` encodes the routes and a fake object store. Needs
  a server with the asset routes (coho-data doc 40). ⚠️ Asset URLs are public to anyone
  holding them: see `docs/assets.md`.
- On PyPI: `pip install coho-management-sdk`.
- `Coho.login_url()`: the BFF's sign-in page, for a person to open in a browser, as
  `signup_url()` is for sign-up. Makes no request.
- `FakeBff.tokens`: the bearer tokens its `/me` answers for, so a test can stand for an
  identity that finishes setting up mid-test.
- `AccountNotFound`, a `NotFound` for the BFF's `ACCOUNT_NOT_FOUND`: an account that does not
  exist, or one the caller is not in. `FakeBff` answers it for everything under
  `testing.GONE_ACCOUNT`.
- `tags.create(..., validate=True)` asks the server to check every entry at the tag point
  before cutting the tag, and sends `validate` only then. A failure raises
  `TagContentInvalid` (`TAG_CONTENT_INVALID`): `entry_count` is how many entries fail,
  `invalid_entries` the first 100 by slug with their errors, and nothing is tagged.
  Needs a server that accepts `validate`.
- `FakeBff.invalid_entries`: what a tag cut with `validate` finds wrong. Empty, the
  default, means valid content.

### Changed

- The version comes from git tags at build time, through `hatch-vcs`, instead of a
  hand-edited `_version.py`. Tag `v0.2.0` builds 0.2.0; commits after it build dev
  versions such as `0.2.1.dev3`. CI refuses dev-version tags, marks alpha, beta and
  release-candidate tags as GitHub pre-releases, and fetches full history so tags are
  visible.

- `Coho.signup_url()` replaces `signup_start()`. Sign-up is now a page to open in a
  browser, `GET /auth/signup` on the BFF, and the SDK makes no request for it: it
  must stay an interactive session, where a captcha will be verified before release.
- `login()` sends `redirect_uri=http://localhost:<port>/callback` instead of
  `127.0.0.1`, since Cognito allows plain http for `localhost` alone. The listener
  answers on `127.0.0.1` and, where the machine has it, `::1`, since browsers
  resolve `localhost` to either.

### Added

- `Transport.request(..., auth=False)` for calls that must not carry a login.
- `coho_management_sdk.testing` fakes the invitation lookup and acceptance routes,
  with `INVITATION_TOKEN` as the one token they recognize.

### Fixed

- Invitation lookup and acceptance failed with `NOT_LOGGED_IN` for anyone without a
  stored login, who are exactly the people they exist for. Every request asked the
  token provider first; these now send no credential at all.
- The Windows type check failed on `os.fchmod`, which kept CI red and meant no
  build artifact was ever produced. `restrict_to_owner` now uses a `sys.platform`
  check that type checkers understand.
- The fake BFF's `preview/dev/entries` answered with authoring's list shape
  (`entries` as a list, plus `page`). It now answers with delivery's `EntryGraph`
  (`roots`, `entries` keyed by id, `unresolved`, `hasMore`), as the real endpoint does.

## [0.1.0] — unreleased

Extracted from `coho-cli`, where it began life as a workspace package, into its own
repository and distribution.

Published as **`coho-management-sdk`**, importable as `coho_management_sdk`. The name
says which half of Coho it speaks to: a separate `coho-delivery-sdk` will carry the
read-only client that a customer's website installs with a project key.

### Added

- `Coho` → `Account` → `Project` → `Ref` object model over Coho's BFF: accounts,
  members, invitations, entitlements, projects, roles, refs, branches, tags, content
  types, entries, diff, merge, environments, tiers, delivery keys, export and preview.
- Problem documents mapped to `CohoError` subclasses by `code`, covering both the RFC
  9457 shape from the authoring tier and the bare `{code, detail}` from the auth tier.
- ETags carried by `Entry` and `ContentType`, so a `put` sends `If-Match`; a write with
  neither an ETag nor `force=True` is refused locally.
- Browser PKCE login with keyring and file token stores, silent refresh, and a
  `COHO_ACCESS_TOKEN` override.
- Profiles and sticky context in `~/.config/coho/config.toml`.
- `coho_management_sdk.testing.FakeBff`, a contract-shaped fake server, published under the
  `testing` extra so downstream projects can test against it.

### Fixed

- The file token store no longer calls `os.fchmod`, which does not exist on Windows.
  Owner-only permissions are applied where the platform has them and skipped where it
  does not.

[Unreleased]: https://github.com/coho-cms/coho-management-sdk-python/compare/release-v2026.3.1...HEAD
[2026.3.1]: https://github.com/coho-cms/coho-management-sdk-python/releases/tag/release-v2026.3.1
[2026.2.10]: https://github.com/coho-cms/coho-management-sdk-python/releases/tag/release-v2026.2.10
[2026.2.7]: https://github.com/coho-cms/coho-management-sdk-python/releases/tag/release-v2026.2.7
[2026.2.4]: https://github.com/coho-cms/coho-management-sdk-python/releases/tag/release-v2026.2.4
[2026.2.3]: https://github.com/coho-cms/coho-management-sdk-python/releases/tag/release-v2026.2.3
[0.1.0]: https://github.com/coho-cms/coho-management-sdk-python/releases/tag/v0.1.0
