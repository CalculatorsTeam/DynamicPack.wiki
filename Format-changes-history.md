# Changes format

## 1.0.16 (build 16) **(in dev)**
1. `dynamicmcpack.json` (client file)

    For remote.type is `modrinth` key `game_version` now supports a new enim constant `no_specify`

    :warning: Backward compatibility: if `game_version` not set, now mod use by default `no_specify` instead of `current`
