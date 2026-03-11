# 🟩v4.0.0 (11/03/2026):

## New Settings:
- Added the "V-Sync" setting to prevent screen tearing.
- Added the "Anti-Aliasing" setting, which uses MSAA to smooth out jagged edges (similarly to how the N64 does it).
- Added the "Anisotropic Filtering" setting, which improves the quality of textures at oblique angles.
- Added the "N64 Blur" setting, which adds a simple blur effect to make the game look more like the original N64 version.
- Added the "Fix Text Typos" setting, which fixes various typos in the original game's text, including (but not limited to) Yoshi's infamous "Mario!!! It that really you???".
- Added the "Improved C-Button Camera" setting, which allows for more precise camera rotation using the C-Buttons.
- Added the "Block Non-XInput Controllers" setting, which disables support for non-XInput controllers, since they can cause conflicts with certain remapping software (like BetterJoy).

### Changes:
- Dropped the Direct3D 11 and Direct3D 12 backends. The game now exclusively uses OpenGL for graphics and SDL2 for windowing.
- Replaced the clunky "Custom Fullscreen Resolution" settings with the "Fullscreen Display Mode" setting. Same idea, but way more intuitive.
- The "Internal Resolution" setting is completely overhauled. It's now a simple multiplier instead of requiring separate width and height values. In addition, it now uses nearest neighbor filtering for upscaling and works on OpenGL.
- Replaced the "Force 4:3" setting with the "Aspect Ratio" setting, which now also allows you to force a 16:9 aspect ratio.
- Improved how the game handles the 4:3 aspect ratio. The game no longer renders black bars and adjusts rendering resolution accordingly.
- The game now supports `gamecontrollerdb.txt` and comes with it by default for better controller support.
- Renamed the "Input Mapping" and "Key Mapping" settings sections to "Controller Mapping" and "Keyboard Mapping" respectively.
- Removed the "Fix Exploits" setting and merged it into the "Apply Bug Fixes" setting, which was renamed to "Fix Gameplay Bugs". Take a shot each time I say the word "setting".
- Made the "Fix Gameplay Bugs" setting also fix the slightly broken jingle that plays when you talk to Yoshi.
- Switched to a more accurate frame limiter that will hopefully reduce stuttering, at the cost of a slight CPU usage increase.
- Moved the "Make Secrets Visible" setting to the "Cheats" section.
- Moved the "Mouse" section to the end.
- Removed the "Wireframe Mode" setting, as it only worked with the Direct3D 11 backend.
- Rewrote the descriptions for a vast majority of the settings.
- Adjusted all the presets. Now, the "Recommended" preset renders the game at a lower internal resolution by default, though you can always adjust the settings to your liking. Also disabled rumble in the "Vanilla" preset, since the original North American version of the game didn't have rumble support.

### Fixes:
- Fixed the lighting being wrong on Mario's head at the beginning.
- Fixed the longstanding issue of certain UI elements being mirrored in Encore Mode.
- Fixed the console output not being present on Windows.
- Fixed the game icon not being present on the build itself on Windows.
- Fixed the game not being DPI aware on Windows (at least with the OpenGL backend).
- Fixed the mouse wheel input potentially not getting registered when spinning too fast.
- Fixed some potential performance issues with the way the game handles the mouse input.


# 🟥v3.1.2.1 (12/01/2025):

### Fixes:
- Fixed various sphere maps (reflections) that were incorrectly oriented, such as Metal Mario's and the ones for [Bob-Omb Battlefield water bombs](https://twitter.com/MorsGames/status/1878198118262469113).


# 🟨v3.1.2 (09/01/2025):

### Changes:
- You no longer lose health underwater with "No Healing Mode" enabled.

### Fixes:
- [Fixed building issues with newer versions of GCC and MSYS2](https://github.com/MorsGames/sm64plus/pull/101) thanks to [Phytolizer](https://github.com/Phytolizer).
- Restored the rumble feature on controllers, which was previously completely broken, believe it or not.
- Fixed Z-fighting issues with shadows and the water.
- Fixed a bug where leaving the level after collecting a star would restart the level if "Auto Switch to the Next Mission" was enabled.
- Made the window remember its size after toggling fullscreen in the OpenGL mode.
- [Fixed texture loading issues on Linux](https://github.com/MorsGames/sm64plus/pull/104) thanks to [eohannes](https://github.com/eohannes).


# 🟨v3.1.1 (09/08/2023):

### New Settings:
- Added the "Easy Bowser Throws" cheat.

### Changes:
- Added a fix for [Big Goombas getting marked as dead after getting punched](https://twitter.com/MarioBrothBlog/status/1651978702408876032) to the "Fix Various Bugs" setting.
- Made long jumping with the "Improved Controls" setting enabled behave exactly the same as long jumping without that setting enabled, so now performing BLJs is much easier, just like how it would be without that setting enabled.

### Fixes:
- Fixed King Bob-omb's eyes being rendered incorrectly.
- Fixed the modified credits text. (Hopefully!)
- [Fixed compilation and audio issues on macOS](https://github.com/MorsGames/sm64plus/pull/83) thanks to [sofakng](https://github.com/sofakng).


# 🟩v3.1.0 (10/03/2023):

### New Settings:
- Added the "Invisible Mode" setting, which makes Mario completely invisible.
- Added the "Rock Paper Scissors" setting to the "For Fun" category, which gives Mario a random victory pose just like Super Mario Odyssey.
  
### Fixes:
- "Skip Cutscenes" setting no longer leaves a messed-up model of Lakitu in front of the castle.
- Fixed donut platforms ignoring the "Draw Distance" setting.
- Fixed the "Draw Distance" setting sometimes getting set to "1x" by default instead of "Disabled".
- Fixed a minor issue with the "Always Stay in Course" setting.
- Fixed the "Debug Object Spawner" cheat so it works now.
- Fixed a typo in the newly added secret dialog box.
- Fixed inconsistent default rumble strength. (The setting itself somehow still doesn't work fully.)


# 🟥v3.0.0.1 (18/11/2022):

> This one used to be called `v3.0.1`, but that really doesn't fit the currently established versioning scheme.

### Fixes:
- Fixed a debug setting always being enabled.


# 🟦v3.0.0 (18/11/2022):

### New Settings:
- Added the controller rumble feature from the Shindou version of the game. Strength of it can be adjusted from the "Input Mapping" page.
- Added 11 new preset color palettes for Mario, and added more customization settings for custom Mario colors. Now you can change the color of his hat, shirt, overalls, shoes, hair, and gloves all separately.
- Added a setting to disable the "M" logo on Mario's cap, as it cannot be recolored by the color settings.
- Added the "Save the Lives Count" setting, which allows you to save the number of lives you got to your save file.
- Added the "Better Enemies" setting, which makes some of the enemies generally better to deal with.
- Added the "Bring Mips Back" setting, which makes Mips return to the castle after you collect 120 stars with a brand new dialogue.
- Added the "Fix Exploits" setting, which fixes several exploits in the game like the bomb clip, hands-free holding, and the Backwards Long Jump.
- Added "Debug Object Spawner" as a new cheat.
- Brought the "Mad Penguin" easter egg back as a setting in the hidden "For Fun" page.

### Changes:
- Completely overhauled the "Stay in Course After Getting a Star" setting. You no longer get kicked out of a course after defeating a boss or getting any of the stars. This should make the whole experience way more seamless. The original behavior of the setting is still available if you enable hidden settings.
- Completely overhauled the custom camera mode. It should now feel much more natural to use and behave much closer to the cameras of more modern 3D platformers. To streamline things many of the related customization settings have been removed.
- Changed how controller button mapping works to make it more user-friendly. This makes button mapping way harder without the use of the launcher, however.
- Made Mario crouch faster with the "Improved Controls" setting enabled.
- Made it easier to do long jumps with the "Improved Controls" setting.
- Made jumping out of the water easier with the "Improved Swimming" setting.
- Made collecting a star with the "Stay in Course After Getting a Star" setting refill your health.
- Tweaked the difficulty of the "Constant Chase!" mode option for the "Green Demon" mode, and made it way more forgiving as a whole. For those who want an experience closer to how it was before, now there's an "Unfair Chase!!!" option as well.
- Replaced the "Disable Low-Poly Models" setting with a "Level of Detail" setting.
- Reorganized the settings completely, merging some of them together and renaming some of the existing ones. For example:
  - Renamed the "Make It Easier to Talk to the NPCs" setting to "Better NPCs" for consistency.
  - Removed the "Disable Repeat Boo Messages" setting, as it's now a part of the "Better Enemies" setting.
  - Removed the "Fix BLJ" and "Fix the Bomb Clip" settings, as they are now a part of the "Fix Exploits" setting.
  - And more...
- Rewrote the descriptions of a majority of the settings.
- Altered the default presets slightly.
- Removed the game version from the window title.
- Changed the default working directory to `~/.config/SM64Plus` on Linux.
- Updated the codebase to include the latest commits to the sm64-port repository, and made countless technical changes and fixes in the process. This ideally shouldn't make any visible differences in gameplay.

### Fixes:
- Fixed a bug that would cause the level progression to break when "Tie Bowser's Sub to Missions" and "Stay in Course After Getting a Star" settings are both enabled.
- Fixed getting a star from a Toad and choosing "Not Now" when "Stay in Course After Getting a Star" is enabled crashing the game.
- Fixed custom player colors affecting other objects in the game.
- Made Mario's face not get affected by the custom player colors.
- Made fixes to mouse movement in Mario's face screen.
- Fixed the "Press Start" text overlapping the HUD when the "Show the Collected Stars" setting is enabled.
- Prevented being able to control the camera during the demo.
- Made the mouse cursor not disappear in front of the game window when the game doesn't have focus.
- Fixed inconsistencies with some internal setting names.
- Fixed many other minor issues.


# 🟩v2.2.0 (25/01/2022):

> This one used to be called `v3.1.1`, but that really doesn't fit the currently established versioning scheme.

### New Settings:
- Added the "Odyssey Rolling" setting.

### Other Additions:
- [Added partial support for MacOS](https://github.com/MorsGames/sm64plus/pull/51) thanks to [IlFalco1992](https://github.com/IlFalco1992). Please note that at the moment there are no guides for manually building the game for macOS, and the support for macOS won't be officially maintained after the release of this version. If the support breaks at some point you're free to make your own PR to help fix the issue.

### Changes:
- Custom textures are now enabled by default.

### Fixes:
- Fixed the custom textures not working properly.
- Fixed the encore mode color changes not working with custom textures disabled. This reverts the behavior of the encore mode back to how it worked in earlier versions of the game if custom textures are disabled.
- Fixed a minor visual issue with the "Invert Horizontal Camera Controls" and "Invert Vertical Camera Controls" settings in the launcher.


# 🟩v2.1.0 (30/11/2021):

### New Settings:
- Added Kaze's "BLJ Everywhere" cheat upon popular request.
- Added the "Use Beta-like Camera" setting to the "Restorations" category.

### Changes:
- Made the custom texture support optional for performance and stability reasons. You now have to build the game with `CUSTOM_TEXTURES=1` to enable it. There is also a special launcher shortcut for this.
- Moved all the preset files to the game's repository instead of bundling them with the launcher.
- Moved all the settings and categories to an external JSON file, which is stored in the game's repository. This means that from now on changes to individual settings will only be included in this changelog.
- Split the "Fix Various Bugs" setting into two, one for collision-related fixes, and one for the rest.
- Also made both settings fix more in-game bugs.
- Made the "Make Mario Sparkle at Course Spawn" setting more accurate to the pre-release footage.
- Made the "Debug Movement Mode" setting force disable "D-Pad Movement" when enabled.
- Rearranged some of the settings.
- Tweaked some of the descriptions for the settings.

### Fixes:
- Fixed many issues regarding the "Stay in Course" setting.
- Fixed the inverted camera settings not working consistently.
- Fixed the unused pyramid cutscene breaking when triggered while riding a shell.
- Fixed some setting name inconsistencies.


# 🟥v2.0.0.1 (21/08/2021):

> This one used to be called `v2.0.1`, but that really doesn't fit the currently established versioning scheme.

### Fixes:
- Fixed an issue where building would fail if the path contained the game had a space in it.
- Fixed "Overall Volume" setting not changing the volume of certain sounds.
- Fixed weird sound volume issues from happening when the "Overall Volume" setting is set to a low number.


# 🟦v2.0.0 (21/08/2021):

### New Settings:
A TON of new settings and features were added in this update. All of them won't be listed here, but some of the more notable ones are:
- Added an "Overall Volume" setting.
- Added a "Custom Camera" system that can be fully customized.
- Added color settings that will let you change Mario's colors.
- Added a bunch of cheats, some new, some moved from old debug settings.

### Other Additions:
- Added OpenGL as a new graphics backend.
- Added a ton of missing features from the Windows version to the Linux version, making it almost on par with the exception of the launcher and Direct3D backends.
- Added an extra option for the "Green Demon Mode" that makes it extra challenging!

### Changes:
- Switched to SDL2 for input and audio handling (as well as windowing under OpenGL). What this means is that more controllers are now natively supported.
- Made it so that the "Fix Various Bugs" setting now fixes more bugs present within the game. Sorry speedrunners.
- Made the "Improved Controls" setting also even more improved.
- Made the "Backward Speed Cap" setting a part of "Improved Controls".
- Split "Improved Controls" into "Improved Controls" and "Improved Swimming".
- Removed "XL Mode".
- Removed the "Restore Mother Penguin's Sad Eyes" easter egg.
- Fixed various minor bugs and oversights.
- Renamed, relocated, and tweaked a bunch of other settings.


# 🟨v1.1.4 (07/06/2021):

> This one used to be called `v1.1.3.3`, but that really doesn't fit the currently established versioning scheme.

### Fixes:
- Fixed the underwater shells disappearing after getting grabbed.
- Made the ground pound behavior the same as the base game when "Improved Controls" is disabled.
- Fixed a potential bug involving collecting a star after dying.


# 🟥v1.1.3.2 (01/05/2021):

### Other Additions:
- [Allowed passing the gfx directory as a command line argument on Linux](https://github.com/MorsGames/sm64plus/pull/25), thanks to [coolreader18](https://github.com/coolreader18).

### Fixes:
- [Fixed the use of non-portable printf, which caused the textures not to load under certain Linux distros](https://github.com/MorsGames/sm64plus/pull/24), thanks to [ioncorimenia](https://github.com/ioncorimania).
- [Fixed the game not properly exiting on Linux.](https://github.com/sm64-port/sm64-port/pull/35), thanks to [baosen](https://github.com/baosen).


# 🟥v1.1.3.1 (23/04/2021):

### Fixes:
- Fixed the broken encore palette for Wet Dry World.


# 🟨v1.1.3 (23/04/2021):

### New Settings:
- Added a "Default Monitor" setting for Windows.
- Added "No Healing Mode", which makes it so that the only way to heal Mario is to collect a Power Star.

### Changes:
- Added an extra option for the "Moon Jump" setting that fixes the glitches present in the original version of the code.
- Increased the amount of damage taken from cold water in Hard Mode.

### Fixes:
- Fixed broken explosion graphics.
- Fixed the star inside the cage in Dire Dire Docks causing you to get stuck when you have "Stay in Level" on.
- Made it so that the default graphics backend is always D3D11 on Windows.
- Fixed issues regarding Linux support, so the game finally compiles under Linux.

### Other:
- This update also introduces the hidden "XL Mode" setting, as well as a hidden feature in the "Restore Mother Penguin's Sad Eyes" setting. Both are easter eggs that were removed in the next major release.


# 🟥v1.1.2.1 (14/04/2021):

### Fixes:
- Removed the mysterious 121st and 122nd stars.
- Fixed some issues regarding file select text.


# 🟨v1.1.2 (14/04/2021):

### New Settings:
- Added "Moon Jump" as a debug setting.

### Changes:
- Changed the "Nearest Neighbor Filtering" setting to "Texture Filtering", which now includes 3-point filtering as an option as well.
- Made it so that missing textures now use a black and purple checkerboard pattern, similar to the launcher.
  
### Fixes:
- Fixed an error on Linux builds (hopefully).


# 🟨v1.1.1 (13/04/2021):

### Other Additions:
- Added an error message to the game if the "gfx" folder can't be found.

### Changes:
- Changed the "Exit to Desktop" text to "Quit to Desktop".
- Made the game always use "%LOCALAPPDATA%\SM64Plus" as the working directory to simplify the code mess.
  
### Fixes:
- Fixed minor texture errors.


# 🟩v1.1.0 (13/04/2021):

### New Settings:
- Added the "Graphics Backend" setting, which makes it possible to switch between Direct3D11 and Direct3D12 without rebuilding.
- Added the "Improved Hanging" setting, which makes movement when hanging on ceilings faster, and removes the requirement of holding A.
- Added the "Restore Mother Penguin's Sad Eyes" setting, which restores the unused, sad-looking eye texture for the mother penguin.
- Added the "Casual Mode" setting, which makes Mario not lose any health when underwater, and reduces all damage taken by half.
- Added the "Paper Mode" setting, which makes Mario thin like paper.
- Added the "Wireframe Mode" setting. Guess what this one does.

### Other Additions:
- Added experimental support for texture packs. Read the FAQ to learn how to use them.
- Added a bunch of mouse-related settings. You can now control the camera and navigate some of the menus using your mouse.
- Added a key that makes Mario walk slower. This is to compensate for the lack of analog controls with a keyboard.

### Changes:
- Changed the way the textures are loaded.
- Removed the "HUD Upscaling" and "Texture Upscaling" settings. They were already pretty laggy, but with the introduction of texture packs they are not necessary anymore.
- Split the "Analog Stick Deadzone" setting into two, one for each analog stick.
- Changed the "Improved Metal Mario" setting to "Improved Powerups". It now also makes underwater shells last longer and makes Metal Mario's interactions with enemies and hazards more consistent.
- Changed the "Restore the Unused Trapdoor Sound" to "Restore Unused Sound Effects". It also now brings back the sound effects that were supposed to play during the Bowser defeat cutscenes.
- Made it so that "Fix Various Bugs" now fixes more bugs.
- Added more options for the "Infinite Lives Mode" and "Encore Mode" settings, allowing further customizability.
- Made it so that when Hard Mode is active Mario loses health slower underwater, and faster in toxic gas.
- Tweaked some of the Encore Mode palettes.
- Made some tweaks to the "Improved Controls", "Wall Sliding", and "Odyssey Ground Pound Dive" settings.
- Made it so that when getting a star in a sub-area with the "Stay in Level After Getting a Star" setting is on, you're now asked if you want to keep playing or not.
- In addition to the above, the lonely mushroom in TTM doesn't kick you out or cause a forced restart anymore.
- Made the game window be centered on the main display at the game start.
- [Added basic Linux support](https://github.com/MorsGames/sm64plus/pull/4) thanks to [Essem](https://github.com/TheEssem). Still needs further testing.

### Fixes:
- Fixed the broken audio volume settings.
- Fixed palette errors in Encore Mode.
- Fixed various issues regarding the "Manual Camera" setting.
- Reverted the level select level order back to the original and fixed a crash caused by missing characters.
- Fixed various other issues.


# 🟥v1.0.0.1 (06/04/2021):

> This one used to be called `v1.0.1`, but that really doesn't fit the currently established versioning scheme.

### Fixes:
- Fixed certain enemies (like Pokeys and Goomba triplets) not spawning when the draw distance is disabled.
- Fixed King Whomp's collisions not unloading after his defeat.
- Fixed other minor issues.


# 🟦v1.0.0 (05/04/2021)

Initial release!