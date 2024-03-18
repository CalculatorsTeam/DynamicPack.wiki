# Modrinth integration
**If you want your resource pack to be automatically updated using this mod from the [Modrinth](https://modrinth.com) servers, you need to take a couple of simple steps.**

## Add file `dynamicmcpack.json` to root of you pack zip file.
```json
{
  "current": {
    "version_number": "7.1"
  },
  "remote": {
    "game_version": "1.20.1",
    "modrinth_project_id": "better-leaves",
    "type": "modrinth"
  },
  "formatVersion": 1
}
```

When uploading a version to modrinth, the version_number field must match in the file you are uploading and in the upload settings on modrinth itself.


## IDEA / Not released
if remote.game_version == "current" then use current client version (automatically updates resourcepacks after update minecraft...)
