# Counter-Strike 2 Game State Integration plugin for Clipline

A standalone Clipline game-tracker plugin that turns Valve Game State
Integration (GSI) snapshots into timeline markers for Counter-Strike 2
replays.

- Kills, deaths, assists, and headshots
- Multikills and round MVPs
- Bomb planted, defused, and exploded
- Round starts, round wins, and losses
- Map and match facets for search

The plugin is a pure, synchronous JavaScript transform. Clipline owns the
loopback GSI listener, writes the CS2 `.cfg`, and injects the Setup tab; this
repository only ships `clipline-plugin.json`, `transform.js`, and the icon.

## Install

1. Open **Clipline → Settings → Games**.
2. Enable **Developer Mode**.
3. Under **Install from GitHub**, paste
   `https://github.com/Clipline-CC/clipline-plugin-cs2` and click **Install**.
4. Review the permission summary and click **Approve & install**.
5. Open the host-provided **Setup** tab and click **Install** to write the CS2
   GSI config, then enable **Counter-Strike 2** under **Supported Games**.

Installed plugins start disabled and remain marked **Unreviewed**; Clipline
never runs game code and never injects into the CS2 process.

To test a local checkout instead, enable **Developer Mode**, click **Choose
plugin folder...**, and select this repository.

## Plugin layout

```text
clipline-plugin.json      # manifest (id: clipline_cs2, version 1.0.0)
transform.js              # synchronous GSI -> PluginDataV1 transform
assets/icon.png           # 64x64 PNG icon
fixtures/                 # captured GSI .jsonl fixtures + .golden.json outputs
```

`presentation` is deliberately unprivileged: the event rail, the `map` search
facet, and a read-only General tab. Clipline injects the CS2 Setup tab,
on-enable prompt, and row status itself for any `cs2_gsi` plugin.

## Test locally

`clipline-plugin-test` lives in the Clipline workspace
(`crates/clipline-plugin-runtime`) and validates the manifest as an
unreviewed local plugin, replays a captured fixture, checks respawn
continuity, and diffs against a golden file.

```bash
git clone https://github.com/Clipline-CC/clipline.git
cd clipline

# Human summary for one fixture
cargo run -p clipline-plugin-runtime --bin clipline-plugin-test -- \
  ../clipline-plugin-cs2 ../clipline-plugin-cs2/fixtures/casual-round.jsonl

# Golden diff
cargo run -p clipline-plugin-runtime --bin clipline-plugin-test -- \
  ../clipline-plugin-cs2 ../clipline-plugin-cs2/fixtures/casual-round.jsonl \
  --golden ../clipline-plugin-cs2/fixtures/casual-round.golden.json

# Respawn continuity (only for fixtures with more than 5 events)
cargo run -p clipline-plugin-runtime --bin clipline-plugin-test -- \
  ../clipline-plugin-cs2 ../clipline-plugin-cs2/fixtures/casual-round.jsonl \
  --respawn-every 5
```

Regenerate a golden after an intentional transform change:

```bash
cargo run -p clipline-plugin-runtime --bin clipline-plugin-test -- \
  ../clipline-plugin-cs2 ../clipline-plugin-cs2/fixtures/casual-round.jsonl --json \
  > ../clipline-plugin-cs2/fixtures/casual-round.golden.json
```

Fixtures are auth-stripped GSI POST bodies, one JSON object per line, with no
`auth` object and no player names beyond the local player.

## CI

`.github/workflows/ci.yml` validates the manifest, asserts that every fixture
has a golden, and builds `clipline-plugin-test` from
[Clipline-CC/clipline](https://github.com/Clipline-CC/clipline) to replay every
fixture against its golden.

## License

Dual-licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE))
- MIT license ([LICENSE-MIT](LICENSE-MIT))

at your option, matching Clipline.
