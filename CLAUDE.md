# Cloudflare GUI

Native macOS console for Cloudflare D1, KV, R2 and live Worker logs. Rust + GPUI + gpui-component.

## Build and run

```sh
cargo run              # debug (GPUI and text crates are built with opt-level 3 anyway)
cargo run --release
./script/check         # cargo fmt --check && cargo clippy --all-targets -- -D warnings && cargo test
./script/test          # just the tests; args go to cargo test (`script/test -- --ignored` runs known-bug tests)
RUST_LOG=cloudflare_gui=debug cargo run   # verbose logging (never logs the token)
```

If `cargo` isn't on PATH, it's at `~/.cargo/bin`. CI runs `script/check` on `macos-latest`
(`.github/workflows/check.yml`).

## Pinned GPUI versions

| Crate             | Version  | Notes                                                    |
| ----------------- | -------- | -------------------------------------------------------- |
| gpui-pre          | =0.3.8   | renamed to `gpui`; the macros emit `gpui::` paths, so keep the name |
| gpui-pre-platform | =0.3.8   | renamed to `gpui_platform`, features `font-kit`, `runtime_shaders` |
| gpui-component    | =0.7.1   | features `tree-sitter`, `tree-sitter-sql`                |
| gpui-kit-assets   | =0.7.1   | icon assets                                              |

`runtime_shaders` compiles the Metal shaders at launch. That way the build doesn't need Xcode's
Metal toolchain, either locally or on CI.

### Upgrading GPUI

gpui-component pins one exact gpui-pre snapshot, and gpui-pre's API changes between snapshots.
Always bump them together:

1. Pick the gpui-component release. Its exact requirement on `gpui-pre` comes from
   `https://crates.io/api/v1/crates/gpui-component/<ver>/dependencies`.
2. Set `gpui`, `gpui_platform`, `gpui-component` and `gpui-kit-assets` to those exact `=` versions.
3. Clone the matching gpui-kit tag into `~/dev/vendor/gpui-kit-<ver>`
   (`git clone --depth 1 --branch v<ver> https://github.com/longbridge/gpui-kit`) and read the
   changelog, the examples and the story app before fixing compile errors.
4. `./script/check`, then run the app and click through every view.

## Reference material

- gpui-kit source, examples and the story/gallery app: `~/dev/vendor/gpui-kit-0.7.1`
  (`examples/dock`, `crates/story/src/stories/*`, `crates/component/src/*`, `crates/base/src/dock`).
- gpui-pre source: `~/.cargo/registry/src/*/gpui-pre-0.3.8`.
- API cheat sheets written while building this: `~/dev/vendor/notes/*.md`.
- Cloudflare OpenAPI spec: `~/dev/vendor/cloudflare-api/openapi.json`, from
  `github.com/cloudflare/api-schemas`. Check endpoints against it before adding them.
- The Worker tail WebSocket protocol isn't in the spec. It follows Wrangler's
  `packages/wrangler/src/tail/` (subprotocol `trace-v1`, `{"debug":false}` on open, 10s pings).

## Rules

- **Read-only by default.** Any SQL that isn't a plain SELECT, PRAGMA getter or EXPLAIN goes through
  `sql::classify`, and must have write mode switched on for that tab and a confirmation dialog
  showing the exact statement and target database. `Client::d1_query` checks the classification again,
  so `QueryIntent::Read` can never send a write. The same rule applies to KV writes and R2 deletes.
- Tails are real resources. Only create one when the user presses Start. Register it in
  `state::tails` so it is deleted on stop, tab close or quit.
- Never retry anything that might write. Only `Retry::Idempotent` requests retry on 5xx or network errors.
- Be polite to the API: resource lists are cached in `state::Session` and refetched only on explicit refresh.
- Secrets live only in the Keychain (`keychain.rs`). `cloudflare::Token` redacts itself in Debug output.
  Never log tokens, put them in fixtures, or show them in screenshots.
- Test fixtures in `tests/fixtures/` must not contain real account IDs, emails or tokens.
- Comments explain why, not what. Plain-English, outcome-focused commit messages.

## Module layout

```
src/
  main.rs            app bootstrap: tokio runtime, assets, theme, window
  actions.rs         every GPUI action, keybindings and the menu bar
  keychain.rs        API token storage in the login Keychain
  runtime.rs         tokio runtime that runs network futures for GPUI (see the module docs)
  sql.rs             read/write classification of SQL (the safety gate), heavily tested
  cloudflare/        typed REST client, one file per product
    mod.rs           Client, envelope parsing, retries and backoff, errors
    accounts.rs d1.rs kv.rs r2.rs workers.rs (incl. the tail WebSocket)
    testing.rs       scripted local HTTP server for tests
  state/             GPUI entities and persisted state
    session.rs       client + account + cached resource lists
    history.rs       per-database query history
    settings.rs      non-secret preferences
    tails.rs         tail sessions that are open, so quitting can delete them
  devtools/          feature `devtools` only
    mod.rs           scripted UI driving, screenshots, fake tail server
    demo.rs          offline demo account: fake REST API, D1 backed by in-memory SQLite
  views/             one file per view
    app.rs           setup flow or workspace, title bar
    setup.rs         token entry, verification, account picker
    workspace.rs     dock layout, opens a tab per resource
    sidebar.rs       resource tree
    palette.rs       cmd-K command palette
    sql_editor.rs d1_table.rs results_table.rs     D1
    kv_browser.rs value_viewer.rs                  KV (the viewer is shared with R2)
    r2_browser.rs worker_tail.rs welcome.rs
tests/fixtures/      recorded API responses (sanitized)
```

## Driving the UI in development

`cargo build --features devtools` adds a script runner. `CFGUI_SCRIPT` is a `;`-separated list
of `wait <secs>`, `key <keystroke>`, `type <text>`, `click <x> <y>` (logical pixels),
`paste <text>` (`\n` for newlines; puts the previous clipboard back), `shot <file.png>` and
`quit`. Steps are split on `;`, so pasted SQL can't contain one. Screenshots are rendered by the app itself, so they don't need
screen-recording permission. Keep them in `screenshots/`, which is gitignored because the
account name contains an email address.

`CFGUI_FAKE_TAIL=1` points Worker tail tabs at a local WebSocket that sends synthetic events,
so the tail view can be exercised without creating a tail session on the account.

`CFGUI_DEMO=1` signs in to an invented "Acme Inc" account served from localhost, with D1 backed
by in-memory SQLite. Demo mode never touches the Keychain, and it keeps settings and history in a
temp directory. **Use it for every screenshot that leaves this machine**, including
`docs/screenshots/` in the README. Real-account screenshots stay in the gitignored `screenshots/`.
The README shots come from scripts like this (window coordinates are half the PNG's pixels):

```sh
CFGUI_DEMO=1 CFGUI_SCRIPT="wait 3; click 74 268; key enter; wait 2; key down; wait 2; shot docs/screenshots/kv.png; quit" \
  script/run target/debug/cloudflare-gui
sips -Z 1600 docs/screenshots/kv.png
```

### Keychain prompts

Always launch through cargo (or `script/run`), never `target/debug/cloudflare-gui` directly.


The linker signs debug builds ad hoc, and macOS ties "Always Allow" to that exact build, so every
rebuild used to prompt again. `.cargo/config.toml` makes `script/run` the cargo runner. It
re-signs the app with the local self-signed identity `cloudflare-gui (self-signed)` (override
with `CFGUI_SIGN_IDENTITY`) and a fixed identifier, `dev.cloudflare-gui`, so the trust survives
rebuilds. Launch with `cargo run` or `script/run target/debug/cloudflare-gui`. Running
`target/debug/cloudflare-gui` directly skips the signing and brings the prompt back. Without the
identity (CI, a fresh machine) the runner just runs the binary. While a prompt is open, the window
shows "Reading the API token from the Keychain…".

`script/bundle` signs ad hoc too, so a locally installed release build needs the same re-sign or the
prompt comes back:

```sh
cargo build --release
script/bundle target/release/cloudflare-gui <version> <out-dir>
codesign --force --sign "cloudflare-gui (self-signed)" --identifier dev.cloudflare-gui "<out-dir>/Cloudflare GUI.app"
```

Then copy the app into `/Applications`.

## Releases

`.github/workflows/release.yml` runs on a `v*` tag. It checks the tag matches the `version` in
`Cargo.toml`, runs the tests, builds `aarch64` and `x86_64`, joins them with `lipo`, and wraps
the result with `script/bundle`, which makes the ad-hoc-signed `Cloudflare GUI.app` and the zip.
It then publishes a GitHub release with generated notes. To rebuild an existing tag, run the
workflow manually with that tag.
