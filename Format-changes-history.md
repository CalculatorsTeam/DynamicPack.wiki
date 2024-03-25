# Changes format

## 1.0.17 - 1.0.18
added "name" and "default_active" for content in dynamic_repo

## 1.0.16 (build 16)
1. `dynamicmcpack.json` (client file)

    For remote.type is `modrinth` key `game_version` now supports a new enim constant `no_specify`

    :warning: Backward compatibility: if `game_version` not set, now mod use by default `no_specify` instead of `current`
