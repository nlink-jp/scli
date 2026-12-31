# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [Unreleased]

## [1.9.2] - 2026-12-31

### Changed

- `make vuln` — and so `make check` and `make package` — scans each of the
  four release builds, with the environment `build-all` builds it with. It
  scanned the host's build alone, so an advisory in a Linux- or Windows-only
  package could not stop a release.

### Fixed

- Release archives no longer contain the absolute paths of the machine that built
  them (`go build -trimpath`), and `make verify-release` refuses an
  archive that does.
- Linux archives record `root:root` as the owner of every file. They named the
  account that built them.
- Built with Go 1.27.5, which `go.mod` now requires (it was 1.27.4). The
  published binaries were built with Go 1.27.4, whose standard library has
  GO-2026-7038, GO-2026-7049, GO-2026-7051 and GO-2026-7052.

## [1.9.1] - 2026-11-14

### Security

- **Rebuilt with Go 1.27.4, which `go.mod` now requires** (it was `go 1.26.1`).
  No code of the tool changed. v1.9.0 was built with Go 1.27.1; `govulncheck
  -mode binary` finds 11 standard-library advisories in its darwin-arm64
  binary, in `crypto/tls`, `crypto/x509`, `net/http` and `net/textproto`:
  GO-2026-6603, GO-2026-6605, GO-2026-6607, GO-2026-6608, GO-2026-6610,
  GO-2026-6611, GO-2026-6612, GO-2026-6613, GO-2026-6617, GO-2026-6809,
  GO-2026-6859. All are fixed by Go 1.27.4. Binary mode shows that an affected
  function is linked into the binary, not that the tool calls it; each advisory
  is described at `https://pkg.go.dev/vuln/<ID>`.
- `golang.org/x/sys` is updated from v0.42.0 to v0.49.0 for GO-2026-5024, an
  integer overflow in `golang.org/x/sys/windows` (fixed in v0.44.0). It can
  concern only the Windows build.

### Changed

- `make package` runs `govulncheck ./...` first (`make vuln`) and stops on a
  finding, so a release cannot be built past one. `make check` runs it too, as
  this repository's rules already said it should.

### Fixed

- **The Linux archives no longer carry macOS file metadata.** macOS `tar` wrote
  each bundled file's extended attributes (`com.apple.provenance`, and a Dropbox
  attribute where the tree is synced) into the `.tar.gz` twice: as AppleDouble
  `._` members, which GNU tar extracts as stray `._<name>` files beside the real
  ones, and as `LIBARCHIVE.xattr.*` / `SCHILY.xattr.*` pax headers, which it
  reports as unknown keywords. `make package` now archives with
  `COPYFILE_DISABLE=1 tar --no-xattrs`; each setting stops one of the two.
  Archives already published still carry them; the files themselves are
  unaffected.

### Docs

- State, per field, which tool writes what in the shared export schema. scat v2
  aligned its export with scli, so the page now names scat's behaviour too, and
  records that `local_path` is always written and empty when nothing was saved —
  the code never omitted it. Drop the reference to `--output-files`, a scat v1
  flag that no longer exists.

### Internal

- `make verify-release` also judges each Linux archive: no AppleDouble or other
  macOS metadata members — listed with `--options 'tar:!mac-ext'`, because a
  plain macOS listing folds `._` members away — no extended attributes as pax
  headers, and exactly the canonical binary, `README.md` and `LICENSE`, compared
  in the C locale.
- The Linux-archive check in `make verify-release` reads each archive's pax
  headers with Python's `tarfile` instead of grepping the decompressed stream,
  which also matched file text that names the keywords (a bundled CHANGELOG,
  for one).

## [1.9.0] - 2026-09-21

### Fixed

- **`make verify-release` now fails closed.** Its last block chained unzip, the
  packaged binary's `--version` and `spctl` with `&&` and ended the whole chain
  in `|| true`, so a zip that did not unpack or a binary that did not run exited
  0 and the upload proceeded. Each step is now judged on its own and sets a
  return code, the packaged binary's `--version` must contain the tag being
  released (a zip left over from another tag passes the notarization gates and
  fails here), and only the informational `spctl` line may be ignored. Matches
  the org template (CONVENTIONS.md §Code Signing → Verifying a release).

### Security

- **The Slack token now follows a file-download redirect only within the
  domain the download started in.** `url_private_download` answers with a
  redirect, and Go re-sends `Authorization` to the same host or a subdomain but
  **not to a sibling host** — so 1.7.1 re-attached it in `CheckRedirect`. It
  re-attached the token to *whatever host the redirect named*, for up to ten
  hops, and a redirect target is chosen by the server: that handed the
  workspace token to any host Slack, or anything answering for Slack, pointed
  at. It now travels only inside the registrable domain of the URL the download
  started at, judged against that URL rather than the previous hop, and never
  onto plain http. Downloads from Slack are unaffected — they stay within
  `slack.com`.

  The re-attachment itself is kept rather than removed. 1.7.1 added it against
  an HTML sign-in page served to an unauthenticated request; 1.7.2 then found
  the missing `files:read` scope was also producing that page, so whether the
  target still requires the token has not been re-measured here. Keeping it
  costs nothing when it is unnecessary, and its scope is now the part that is
  argued rather than assumed.

  Where the token is held back the download fails instead of appearing to
  succeed: status alone cannot tell a file from a sign-in page, so a withheld
  hop answered with `text/html` is reported as a failure naming the host.

## [1.8.0] - 2026-07-12

### Removed

- **darwin/amd64 (Intel) pre-built binary.** macOS releases now ship
  **arm64 only**, per the org-wide policy (darwin is Apple-Silicon only; no
  universal binaries). Intel Mac users can build from source (the darwin
  build still uses `CGO_ENABLED=1` for OS Keychain access).

### Changed

- **Linux release archives are now `.tar.gz`** (darwin/windows remain `.zip`),
  per `nlink-jp/.github` CONVENTIONS.md §Release Archive Standard. Archives
  still bundle `LICENSE` + `README.md` alongside the canonical binary.
- **darwin code-signature identifier** is now the canonical `scli`
  (was `scli-darwin-arm64`), set via `codesign -i` so it stays stable after
  the archived binary is renamed to its canonical name.

No change to the binary's behaviour — a packaging / build-config release.

## [1.7.3] - 2026-05-22

### Changed

- **Darwin releases are now Developer ID signed and Apple-notarized.**
  `scli-v1.7.3-darwin-{amd64,arm64}.zip` carry full Apple Developer
  ID Application signatures and notarization tickets from Apple. End
  users on macOS no longer need to bypass Gatekeeper with right-click
  → Open or `xattr -d com.apple.quarantine` on first launch; local
  users who place `scli` under Dropbox-synced (or any other
  FileProvider-managed) paths are no longer killed by macOS's
  ad-hoc + provenance distrust policy. Pipeline:
  `scripts/codesign-darwin.sh` + `scripts/notarize-darwin.sh`, driven
  by `make package`. Adopts the org-wide convention in
  `nlink-jp/.github` CONVENTIONS.md §Code Signing.

No behaviour change to the binary itself — feature-wise this is
identical to v1.7.2.


## [1.7.2] - 2026-04-24

### Fixed

- **File download in channel export** — Downloaded files contained HTML ("This browser is no longer supported") instead of actual content. Root cause: the `files:read` OAuth scope was missing from the token request, so Slack rejected Bearer tokens for `url_private_download` and redirected to a login page. Users must re-authenticate (`scli auth login`) after upgrading.

---

## [1.7.1] - 2026-04-24

### Fixed

- **File download redirect handling** — Preserve `Authorization` header across cross-domain redirects when downloading attached files. Go's default `http.Client` strips the header on cross-origin redirects, which could cause authentication failures with CDN-hosted files.

---

## [1.7.0] - 2026-04-07

### Added

- **`channel joined`** — New command that lists only the channels the authenticated user is a member of. Uses `users.conversations` instead of `conversations.list`, so the full workspace channel list is never fetched (more efficient). Results are cached separately under `joined_channels.json`.

### Fixed

- **`channel list`** — Now returns all visible channels regardless of membership, as originally intended. Previously the `IsMember` filter incorrectly excluded channels the user had not joined.

---

## [1.6.0] - 2026-04-06

### Added

- **Attachments in channel export** — Legacy rich attachments (URL unfurls, bot cards) are now included in the export JSON as `attachments` array with `fallback`, `color`, `title`, `text`, `fields`, `footer`, and `image_url`.
- **Blocks in channel export** — Block Kit payloads are preserved as raw JSON in the `blocks` field.
- **`docs/EXPORT_FORMAT.md`** — Shared export schema specification covering scat, stail, and scli.

### Fixed

- **`thread_timestamp_unix`** — Now set directly from Slack API's `thread_ts` field, matching stail's behavior. Thread parents include the field (previously omitted).
- **File download error handling** — Download failures during export now log a warning and continue instead of aborting the entire export.

## [1.5.4] - 2026-03-31

### Fixed
- `post --file --blocks` now returns error (mutually exclusive)
- `unwrapBlocksObject` correctly handles `{"blocks": null}` (returns input unchanged)
- PostResult JSON parse edge case with null blocks

### Added
- Tests for PostResult (JSON and text output)
- Tests for unwrapBlocksObject edge cases (null, empty array)

## [1.5.3] - 2026-03-31

### Added
- `post --file` now supports `--thread` for uploading files as thread replies
- `post --file` no longer requires message argument (file-only upload)
- `UploadFile` passes `thread_ts` to `files.completeUploadExternal`

## [1.5.2] - 2026-03-31

### Added
- `post` and `dm send` output `{"ts":"...","channel":"..."}` with `--json` flag
- In text mode, prints `Message posted (ts: ...)` as before
- Enables pipeline capture of ts for thread replies and file attachments

## [1.5.1] - 2026-03-31

### Fixed
- Accept `{"blocks": [...]}` wrapper format (e.g. md-to-slack output) in addition to bare JSON arrays
- Auto-unwrap to extract the blocks array before sending to Slack API

### Changed
- Refactor blocks JSON resolution into shared `loadBlocksJSON()` helper (used by both `post` and `dm send`)

## [1.5.0] - 2026-03-31

### Added
- `dm send` now supports `--blocks` and `--blocks-file` flags for Block Kit messages
- Message argument is optional when blocks are provided (same behavior as `post`)

## [1.4.0] - 2026-03-30

### Added

- **`scli workspace rename <old> <new>`** — Rename a workspace, atomically updating config.json, OS keychain token, cache directory, and default workspace pointer. Prevents keychain data orphaning from manual config edits.
- **Japanese README** (`README.ja.md`) — Full Japanese translation of README.md.


## [1.3.2] - 2026-03-30

### Fixed

- **Version display** — `scli --version` now shows the correct version instead of `dev`. Makefile LDFLAGS module path was still referencing the pre-migration path (`magifd2`).

## [1.3.1] - 2026-03-28

### Internal

- Updated Go module path and repository URLs to `github.com/nlink-jp/scli`.
- Added macOS-specific entries to `.gitignore`.

## [1.3.0] - 2026-03-27

### Added

- **`scli channel export <channel>`**: Export full channel message history as JSON,
  compatible with scat and stail export format.
  - Threads are fully expanded: each reply appears immediately after its parent
    with `is_reply=true` and `thread_timestamp_unix` set.
  - `--output <path>` — write to file (`-` or omit for stdout)
  - `--start <RFC3339>` / `--end <RFC3339>` — time range filtering
  - `--save-dir <path>` — download attached files; `local_path` is set in output JSON
  - New OAuth scope required: `files:read` (for file downloads)

## [1.2.0] - 2026-03-27

### Added

- **HTTP 429 retry**: The Slack API client now automatically retries rate-limited requests,
  honouring the `Retry-After` header (+1 s buffer) with up to 3 attempts before returning an error.
- **Disk cache for channels and users**: `channel list` and `user list` API calls are cached to disk
  with a 1-hour TTL at `~/.config/scli/cache/<workspace>/`. Eliminates repeated full-list fetches
  in large workspaces. Cache is workspace-specific to prevent cross-workspace contamination.
- **In-memory user cache**: `GetUser` additionally caches results in-memory for the duration of
  a single process, avoiding redundant API calls during username resolution.
- **`scli channel info <channel>`**: Shows detailed channel information (topic, purpose, member count,
  creator, creation date, visibility flags).
- **`scli channel search <query>`**: Searches joined channels by name or purpose (uses disk cache).
- **`scli user info <user>`**: Shows detailed user profile (display name, real name, title, email,
  phone, status, timezone, user ID).
- **`scli user search <query>`**: Searches workspace members by name or display name (uses disk cache).
- **`scli cache clear`**: Removes cached channel and user data for the current workspace.

## [1.1.0] - 2026-03-23

### Added

- **Block Kit support for `post` command**: Post rich messages using Slack's Block Kit JSON format.
  - `--blocks <json>` — inline JSON array string
  - `--blocks-file <path>` — read JSON from a file (`-` reads from stdin)
  - `[message]` argument is now optional when blocks are provided (used as notification fallback text)
  - Designed for use with tools like [md-to-slack](https://github.com/magifd2/md-to-slack)

## [1.0.1] - 2026-03-20

### Fixed

- **`.env` priority order**: Current directory `.env` now correctly takes precedence over `~/.config/scli/.env`, matching the documented token resolution chain.
- **No-op parameter assignment**: Removed redundant `params.Set("limit", params.Get("limit"))` in the Slack API client.

## [1.0.0] - 2026-03-20

### Added

**Authentication**
- OAuth 2.0 PKCE flow with local HTTPS callback server (self-signed certificate)
- `--manual` flag for headless environments (prints auth URL, reads redirect URL from stdin)
- Token storage: OS keychain → environment variables → `.env` files → `config.json`
- Multiple workspace support (`--workspace` flag, `scli workspace use`)

**Channel commands**
- `scli channel list` — list channels you are a member of
- `scli channel read <channel>` — read messages with thread expansion
  - `--limit`, `--unread`, `--thread` flags
  - Thread replies automatically nested under parent messages

**Direct message commands**
- `scli dm list` — list open DM conversations (includes bots/apps)
- `scli dm read <user>` — read DM messages
- `scli dm send <user> <message>` — send a DM

**Post command**
- `scli post <channel> <message>` — post a message
  - `--thread` flag for thread replies
  - `--file` flag for file attachments (uses `files.getUploadURLExternal` API)
  - `\n` and `\t` escape sequences in message text

**Search command**
- `scli search <query>` — search messages across the workspace
  - `--limit` and `--asc` flags

**Unread summary**
- `scli unread` — show channels and DMs with unread messages
  - Falls back to `conversations.history` for channels where `unread_count` is inaccurate (bot/webhook-only channels)

**User command**
- `scli user list` — list workspace members

**Output**
- Color-formatted text output with auto TTY detection
- `--json` flag for machine-readable output
- `--no-color` flag

**Infrastructure**
- Cross-compilation for `linux/amd64`, `linux/arm64`, `darwin/amd64`, `darwin/arm64`, `windows/amd64`
- `make check`: lint (`golangci-lint`), test, build-all, security scan (`govulncheck`)
- Git pre-commit and pre-push hooks
- Design documents and setup guide in English and Japanese

[1.0.0]: https://github.com/nlink-jp/scli/releases/tag/v1.0.0
