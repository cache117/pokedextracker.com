# Personal Windows fork

GitHub: https://github.com/cache117/pokedextracker.com (`origin`).
Original project: https://github.com/pokedextracker/pokedextracker.com (`upstream`).
The default `personal` branch contains our customizations. `master` is a clean
upstream branch. Keep personal database contents and credentials outside Git.

## Upstream baseline

Merged through `0568446` (2026-11-05 review).
This includes phone layout and text-size improvements, keyboard focus rings,
Go 1.27.0, Echo v5, generated API types with tygo 0.2.21, startup configuration
validation, and proxy/header fixes. Earlier changes include print-friendly dexes,
the unified hue palette, Tailwind CSS 4, device-default night mode, the unified
Go server, Vite 8, React 19, Router 8, Query 5, TypeScript 6, ESLint 9,
upstream browser tests, Node 26.12.0 and pnpm 12.14.0.
Upstream's structure, production seed CSVs, dependency lockfile,
licenses and normal development/deployment code are retained.

## Personal changes

- Native Windows launch/stop scripts in `personal/`, using the surrounding
  installation's portable PostgreSQL and compiled application. The server binds
  only to 127.0.0.1 and serves both the website and `/api` on port 9898, following
  upstream's unified executable. There is no separate Node web/proxy server.
- Local database/session credentials come from `../private.local.json`.
  Analytics and error reporting stay disabled locally, including the frontend
  configuration injected by the unified server.
- Owner-editable source catalogue, styled with native CSS nesting and the upstream `dark` theme selector, platform/group labels, HOME/Bank routes,
  ownership, HOME encounter filtering and personal encounter overrides. Only
  the first local account can change the catalogue; other accounts can browse.
- A transactional `cmd/personal-seed-import` updates reference data without
  replacing users, dexes, captures, personal sources or encounter overrides.
  Upstream's replacement seeder does not know about personal source games.
- The historical 10-record importer and public-profile bootstrap importer are
  retained for provenance/recovery. Reference refreshes now use `seeds/`.

## Running

Use the surrounding `Open Pokedextracker.cmd` and `Stop Pokedextracker.cmd`.
Site: http://localhost:9898/u/cache117. Source editor: http://localhost:9898/manage.
Login details remain in `../Login details.txt`. Progress is in `../data/postgres`.
The compiled app does not require Node to run. Node/pnpm are build tools only.
No Windows service, startup task or public network listener is installed.

Upstream's `cmd/dev` launcher still uses Unix file locks/process groups and does
not compile on Windows. Keep it unchanged for Linux/macOS; use `personal/` on
Windows. GitHub CI runs upstream's Linux checks, including its browser tests.

## Build

Use the tools pinned in `mise.toml`. With Go, Node 26 and pnpm available, install
with `pnpm install --frozen-lockfile`, then run `personal/Build-Local.ps1`.
The script generates API types from the Go models using upstream's pinned tygo,
including personal reference-import fields, type-checks all three upstream
TypeScript projects, builds with Vite into
upstream's `internal/webapp/dist`, lets Vite copy public assets, and then builds the Go
binary that embeds it. It also builds the data importer and migrations.
Optional `-GoExe`, `-NodeExe` and `-PnpmScript` parameters support portable tools.

Stop the tracker, replace `../runtime/api.exe` with the generated
`../runtime/api-next.exe`, and start again. Runtime files, build assets, database
contents and credentials are not source files to commit or push.

## Updating

Fetch `upstream`, review its changes, merge `upstream/master` into `personal`,
resolve conflicts and run the checks before updating the live installation.
Push the verified personal branch to `origin`. The clean GitHub `master` branch
can independently be fast-forwarded from `upstream/master`. Syncing `master`
alone does not rebuild or upgrade the personal app; never force-push over the
personal commits to synchronize a fork.

The `frlg-dex-proposal` branch is intentionally left at its submitted commit
`6ca7e35`; routine personal/upstream updates must not move it. The November
update contains no database migrations or production seed changes.

For data refreshes, run `personal/Import-UpstreamData.ps1` only after checking a
copy of the database. It pins imports to the merged upstream revision, verifies
that the seed files match that revision, saves a database backup, and imports
all eight reference tables in one transaction. It refuses identity conflicts or
changes that would hide caught Pokémon from upstream templates. The source CSVs
stay exactly as upstream published them; personal encounter edits belong in the
manager's override layer. Do not run `mise db:reset` on the personal database.

## Verification

The fork's CI workflow runs on pushes to `personal` as well as `master`.
It retains upstream's frontend/backend, browser, seed-data and image checks.
Local regression checks include configuration/telemetry isolation and catalogue
routes under `/api` with authentication required.

`personal/Test-Local.ps1 -ApiUrl http://127.0.0.1:9899 -DatabaseName
pokedex_tracker_unified_trial` verifies owner/non-owner/anonymous permissions,
invalid and stale edits, HOME vs regional filtering, encounter overrides,
repeat imports, branched evolutions, Z-A templates and saved progress. Run it
only against a copied trial/test database and a separately launched server; it
refuses the normal personal database/port. Test edits are restored afterward.

The complete upstream snapshot has 1,454 Pokémon records, 25 dex types,
13,424 memberships, 684 box labels, 17,514 locations and 716 evolutions.
Z-A regional has 237 entries, Full Lumiose 380, and Hyperspace 148 (forms included).
Existing personal progress is verified against the pre-upgrade backup.
New templates do not create collections automatically; use Create a New Dex.

## Choosing HOME encounter sources

Open `/manage` and use **Focus on Switch / HOME** to select current HOME
routes, hide older platforms and hide the Bank transfer route. Review the
per-game **HOME suggestions** statuses, then save. The shortcut preserves
individual Include/ownership choices, encounter edits and existing hidden
groups. Switch sources with an unknown or disabled route remain unavailable
until their route is configured. A source must also have encounter data for
the selected Pokémon before it appears in the tracker.

You can separately hide platforms, transfer routes or groups, including any
custom routes you add later. Hidden platforms/routes apply in historical mode
too; untick their checkboxes to restore them. Current/owned modes also check
route availability dates. These rules affect HOME suggestions only, preserving
other game dexes and all caught status. Configuration exports retain the new
filters; older exports without them still work. Reference imports preserve the
saved rules.

## FireRed and LeafGreen (Generation III)

### LeafGreen available-only boxes

The owner's LeafGreen Full National collection has a **Hide Pokémon unobtainable
in Switch FR/LG** toggle and **Edit unavailable list** panel. The initial 171
excluded species come from the reviewed Switch-unavailable location entries
(2026-10-25 review), leaving 215 species across FR/LG play and local trading.
Breeding/evolution and Switch ticket species remain included. This is an editable
reviewed list, not an automatically updated claim about future compatibility.

Remaining Pokémon pack in order into boxes of 30 (seven full boxes and five in
the eighth with the starting list). Progress counts only available Pokémon when
the filter is enabled, while the full 386-entry caught total is shown separately.
Box Mark All actions affect only that visible box. Switching the filter off
restores the complete list and normal full-dex progress; no captures or template
memberships are removed. Search/Hide Caught remain separate viewing filters.

The owner can search species, mark/unmark unavailability, save/discard edits or
restore the reviewed starting list. Settings persist per collection in the
catalogue's `leaf_green_filters` JSON field, participate in configuration exports,
and survive reference imports. Saves enforce owner access, collection/membership
scope and catalogue revision checks. Only LeafGreen Full National collections
are supported by this personal feature. No upstream seed files are changed.

Run `personal/Test-LeafGreenAvailability.ps1` against a copied trial database and
server to check the starting list, list edits, empty lists, invalid/stale saves,
configuration import, reference-refresh preservation and unchanged progress.

### Imported reference data

The personal seed importer applies `cmd/personal-seed-import/fire_red_leaf_green.sql`
after the unmodified upstream CSVs, within the same protected transaction. It
publishes upstream's existing `fire_red` and `leaf_green` games and adds normal
`dex_types` / `dex_types_pokemon` rows: Regional (151) and Full National (386).
The website and API use their normal create/edit/track flows without a parallel
custom dex implementation. Serebii links use the Generation III Pokédex.

Membership follows upstream's X/Y and OR/AS base-species policy: `form IS NULL`,
`national_order >= 0`, and original Generation I-III identities. Both lists
include Mythical Pokémon; National also includes species requiring other games
or events. Unown and Deoxys each occupy one species entry. Later evolutions,
regional forms and duplicate encounter identities are excluded. Sources:
https://www.serebii.net/fireredleafgreen/kantopokedex.shtml and
https://www.serebii.net/pokedex-rs/386.shtml.

Personal template IDs 1000001 and 1000002 avoid upstream's generated IDs; the
import refuses collisions or identity changes requiring review. Refreshes
reapply publication and memberships, preserving collections and captures.
If upstream adds official FR/LG templates, review a deliberate migration of
personal collections to those IDs instead of deleting or replacing templates.
No production seed CSVs are edited and no upstream schema changes are needed.

The personal importer also loads `cmd/personal-seed-import/fire_red_leaf_green_locations.json`:
386 species with separate FireRed/LeafGreen acquisition lists (772 game entries).
Each record includes a source URL, retrieval time and raw-source SHA-256; curated
prerequisites include additional references. The dataset was collected from
Serebii's Generation III location tables, with reviewed corrections for event
tickets, trade evolutions and unreleased Altering Cave encounters. See
`personal/FRLG-LOCATIONS.md` for scope, sources, editing and verification.

This data uses a Generation III baseline, with explicit Nintendo Switch
post-game ticket guidance for Lugia, Ho-Oh and Deoxys and separately labelled
original GBA event requirements. Other cross-game trade routes describe the GBA
ecosystem. The separate personal Switch source records are unchanged.
Evolution panels still use upstream's shared
data, filtered to the selected dex; acquisition entries explicitly identify
trade-evolution items and National Dex restrictions where applicable.

Run `personal/Test-FireRedLeafGreen.ps1` with the same trial-server/database
parameters as `Test-Local.ps1` to check both games, both lists, evolution scope,
capturing and repeat-import preservation. Tests create disposable trial users.

Pre-unified-server backups: `../backups/before-unified-upstream.dump` and
`../backups/before-unified-api.exe`. Earlier source checkouts are retained in
`../backups/legacy-api` and `../backups/legacy-web`. `source/` is the active repo.

The Windows builder explicitly keeps the plain login token namespace so the normal
installation retains its existing login. Local Go config clears both Umami settings
even when inherited from the shell; local configuration clears both Sentry DSNs, and the frontend honors a blank DSN.
The management screen uses Router 8 and React 19-compatible derived editor state.

Switch compatibility audit (2026-10-25): all 772 entries were reviewed. Unsupported external-game/event routes now have explicit Switch-unavailable notices; original GBA methods are labelled separately. Local Switch FR/LG trades, in-game breeding/evolutions and post-game ticket rewards remain available. See `personal/FRLG-SWITCH-AUDIT.md` for findings, sources, the current unavailable set, and the limitations of this review.

## December 18, 2026 upstream refresh

Merged upstream through 3f05678 (21 commits after 0568446): smaller JavaScript and WebP sprite downloads, catch-save rollback/banner behavior, cross-tab sessions, version refreshes, account deletion, search metadata and Sentry reporting. Preserved personal source management, FR/LG templates/locations, LeafGreen availability and loopback-only operation. Local reporting remains disabled through blank client/server Sentry DSNs; the management page participates in upstream's server-rendered route metadata. No upstream seeds or schema migrations changed. The proposal branch is maintained separately and was not changed by this refresh.
