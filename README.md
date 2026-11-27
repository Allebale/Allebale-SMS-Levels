# Allebale's Super Mario Sunshine levels

Custom levels for Super Mario Sunshine, made with the World editor in the [SMS Launcher](https://github.com/Allebale/sms-launcher-extended-world-editor). Each one plays as a level of its own, with episodes, an episode select and Shines of its own (special Shines), which never count toward your save file's 120.

## Levels

### Christmas Mountain

![Christmas Mountain](pictures/christmas-mountain.png)

Help Santa save Christmas from Bowser Jr. Visit a snowy Christmas village and Santa's Workshop.

- **Episodes:** Tree, House
- **Inside:** the Candy Factory and the Ice Cave
- **Made on:** the North American disc (GMSE01)
- Best with the [Christmas Additions](https://github.com/Allebale/christmas-additions) mod, which brings the Christmas music, Santa, gingerbread men and the rest of the decorations to life.

## How to play

1. In the SMS Launcher, open **Settings → Levels** and press **Download** on the level. The launcher builds it from your own copy of the game.
2. Play, open the [Map Teleport](https://github.com/Allebale/map-teleport) map (N, or D-pad up) and press **Y** (Tab on the keyboard) for its Custom levels page.
3. Choose the level and press **A**. Its episode select opens, as for the game's own worlds.

You need a game with custom levels (the launcher's game build that has them) and your own Super Mario Sunshine disc image.

## What's in a release

The files live in `levels/`. Raising the version in `release.ini` (and updating `RELEASE_NOTES.md`) makes a new release of every level by itself.


Each release has every level's World editor file (`<level>.smsworld`). The file holds only what was made for the level: its edits, models and pictures. None of the game's own files are in it, so the launcher puts the level together from your disc when you download it.
