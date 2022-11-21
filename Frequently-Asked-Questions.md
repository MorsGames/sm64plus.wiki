Before trying any of these suggestions for the commonly faced issues, please make sure that your launcher and the game itself are updated to the latest version.

The game's current version is **v2.1.1**, and the launcher's current version is **v2.1.1**.

- [General](#general)
  - [How do I install/build the game?](#q-how-do-i-installbuild-the-game)
  - [How do I update the game?](#q-how-do-i-update-the-game)
  - [It's showing me a bunch of text on a black screen, some of it says "warning". Is that normal?](#q-its-showing-me-a-bunch-of-text-on-a-black-screen-some-of-it-says-warning-is-that-normal)
- [Technical Issues & Troubleshooting](#technical-issues--troubleshooting)
  - [I can't build and I'm on Windows. I'm getting an error!](#q-i-cant-build-and-im-on-windows-im-getting-an-error)
  - [I can't build and I'm on Steam Deck!](#q-i-cant-build-and-im-on-steam-deck)
  - [I could get to the main menu, but the game doesn't launch when I choose "Start Game".](#q-i-could-get-to-the-main-menu-but-the-game-doesnt-launch-when-i-choose-start-game)
  - [My controller doesn't work in the game. What do I do?](#q-my-controller-doesnt-work-in-the-game-what-do-i-do)
  - [Some of the textures appear black and purple, how do I fix this?](#q-some-of-the-textures-appear-black-and-purple-how-do-i-fix-this)
  - [How do I fix only Mario appearing completely black?](#q-how-do-i-fix-only-mario-appearing-completely-black)
  - [The game is running too fast!](#q-the-game-is-running-too-fast)
- [Modding / Hacks](#modding--hacks)
  - [Can I use ROM hacks with this?](#q-can-i-use-rom-hacks-with-this)
  - [Can I use mods made for other SM64 ports with this?](#q-can-i-use-mods-made-for-other-sm64-ports-with-this)
  - [What about Render96? Can I use it with SM64Plus?](#q-what-about-render96-can-i-use-it-with-sm64plus)
- [Suggestions](#suggestions)
  - [Can you add \*insert feature here\*?](#q-can-you-add-insert-feature-here)
  - [Can you add online multiplayer?](#q-can-you-add-online-multiplayer)
  - [Can you make a Super Mario Sunshine Plus / Ocarina of Time Plus / \*insert game here\* Plus?](#q-can-you-make-a-super-mario-sunshine-plus--ocarina-of-time-plus--insert-game-here-plus)
- [Other](#other)
  - [What is the best version of the PC port? Is it this?](#q-what-is-the-best-version-of-the-pc-port-is-it-this)
  - [How do I access the hidden settings?](#q-how-do-i-access-the-hidden-settings)
  - [Can I have the logo of the game?](#q-can-i-have-the-logo-of-the-game)
  - [Where can I listen to the launcher music?](#q-where-can-i-listen-to-the-launcher-music)
  - [Is there Linux or Mac support?](#q-is-there-linux-or-mac-support)
  - [Can I play the game on a console via homebrew?](#q-can-i-play-the-game-on-a-console-via-homebrew)
  - [Is your game safe?](#q-is-your-game-safe)
  - [Will Nintendo take this game down?](#q-will-nintendo-take-this-game-down)

<br>

***

<br>

# General

<br>

## **Q:** How do I install/build the game?

**A:** Run the installer, and do what it says. Once it's done run the launcher, and do what that says as well. It's way easier than you might think!

<br>

## **Q:** How do I update the game?

**A:** You can safely install the latest version of the game on top of your existing installation. Your save file and existing settings will be fine.

<br>

## **Q:** It's showing me a bunch of text on a black screen, some of it says "warning". Is that normal?

**A:** Yeah, it's building the game. You just have to be patient and wait until it's done.

<br>

***

<br>

# Technical Issues & Troubleshooting

<br>

## **Q:** I can't build and I'm on Windows. I'm getting an error!

**A:** It seems like reinstalling both [MSYS2](https://www.msys2.org/) and/or the game itself fixes the issues for most people. There are also reports of certain antivirus software (like Avast) interfering with the building process, so disabling your antivirus temporarily could also help. If you're not comfortable with doing that, [give this question a look.](#q-is-your-game-safe)

One other alternative is to use [sm64pcBuilder2](https://sm64pc.info/sm64pcbuilder2/) instead to build the game, which is a very straightforward process as well. You can also just build the game manually, following the instructions from the [Manual Building](https://github.com/MorsGames/sm64plus/wiki/Manual-Building) page. These instructions assume that you have some basic knowledge about how this stuff works, however, and aren't written for complete beginners.

If these don't help, you can ask for help on our [Discord server](http://discord.mors-games.com/). That being said, most of the time building issues are caused by MSYS2 and not the port itself. In such cases we won't be able to really help you much beyond what was already suggested here.

If you do decide to join and ask for help though, **do not ask for help without following these steps first, do not DM the server staff members with questions directly, be descriptive about your issue beyond "I get an error", and most do not ask us for help about issues with sm64pcBuilder2 or building manually.**

<br>

## **Q.** I can't build and I'm on Steam Deck!

**A:** It turns out Steam Deck doesn't really come with all the build tools needed. Unfortunately, I don't really have one, so at the moment I don't have a solution for how to make it work. If you have another computer with Linux installed you can build the game there and move the files over, however.

<br>

## **Q:** I could get to the main menu, but the game doesn't launch when I choose "Start Game".

**A:** Try restarting your computer. If that makes no difference head to `GAME DIRECTORY/sm64plus/build/us_pc/` and try opening the executable there directly.

If you get an error about the game not supporting your PC you can try rebuilding the game from the main menu, using the "Update" option. If that also doesn't work, you can try the solutions from the question above.

<br>

## **Q:** My controller doesn't work in the game. What do I do?

**A:** The game supports many different types of controllers, but it's impossible to have 100% compatibility with all of them. Here are a few things you can try:

- Make sure that you have the latest version of the game.
- Add the game to your Steam library, which seems to make most controllers work.
- Ask Google. If you have a controller that was not made to be used on PC (like a DualShock 2, Wii Remote, or a Wii U Gamepad) then there isn't much we can do.

Please keep in mind that 3rd party controller button names not matching their descriptions in the input config menu is normal. Just remap your buttons according to that.

<br>

## **Q:** Some of the textures appear black and purple, how do I fix this?

**A:** Try deleting the `%LOCALAPPDATA%\SM64Plus\gfx` folder.

On non-Windows platforms, you can also try passing the path to the `gfx` directory as the first argument to the executable; by default, it's generated at `sm64plus/build/us_pc/gfx`.

<br>

## **Q:** How do I fix only Mario appearing completely black?

**A:** Reset your settings from the presets page. You can find it within the launcher's settings menu as the leftmost page.

<br>

## **Q:** The game is running too fast!

**A:** You can try switching to the OpenGL graphics backend from the launcher. Alternatively, you can also try to limit the game's FPS using Nvidia's control panel or other 3rd party tools. Make sure that you limit `sm64.us.f3dex2e.exe`'s frame rate, and not `Super Mario 64 Plus.exe`'s.

<br>

***

<br>

# Modding / Hacks

<br>

## **Q:** Can I use ROM hacks with this?

**A:** Unfortunately, no. It's not possible to add support for ROM hacks without creating individual versions for every ROM hack out there.

If you really need to play SM64 ROM hacks on the PC port, check [this question](#q-what-is-the-best-version-of-the-pc-port-is-it-this).

<br>

## **Q:** Can I use mods made for other SM64 ports with this?

**A:** You can install custom texture packs by following the guide [here](https://github.com/MorsGames/sm64plus/wiki/Custom-Texture-Support). As for custom models, you can install those easily using [sm64pcBuilder2](https://sm64pc.info/sm64pcbuilder2/) but they are not officially supported.

There is no direct support for other kinds of mods, including audio packs. Check [this question](#q-what-is-the-best-version-of-the-pc-port-is-it-this) to learn more about the reasoning behind that.

<br>

## **Q:** What about Render96? Can I use it with SM64Plus?

**A:** Short answer: No.

Long answer: The official Render96 texture pack kind of works with SM64Plus, only with the exception of skybox textures. The models and other features of it are not supported.

Once again maybe give [this question](#q-what-is-the-best-version-of-the-pc-port-is-it-this) a read too.

<br>

***

<br>

# Suggestions

<br>

## **Q:** Can you add \*insert feature here\*?

**A:** It depends. I try to limit myself and only use the assets that are provided by the ROM itself, like the models, textures, etc. There are also certain things that I cannot change without making those changes permanent and not toggleable, like the level design.

For other things, feel free to request anything from me on [Discord](http://discord.mors-games.com/), if I like the idea I might add it in eventually with an update.

<br>

## **Q:** Can you add online multiplayer?

**A:** No.

Adding online multiplayer to any game is already a rather difficult task, but adding it to a game that's not already built with multiplayer in mind is even harder. So that alone would take as much effort as everything else that's already in this fork, combined.

There's another fork of the PC port that aims to add online co-op into the game, so you might as well give that a try instead. Check [this question](#q-what-is-the-best-version-of-the-pc-port-is-it-this) if you need a link.

<br>

## **Q:** Can you make a Super Mario Sunshine Plus / Ocarina of Time Plus / \*insert game here\* Plus?

**A:** Also no.

These fan projects are things I make during my free time, and they do take a lot of effort to make. I can't really take on such a commitment just because a few people asked me to. If I'm already interested in making something, I'll probably make it eventually, if it's possible that is.

"If it's possible" is the key phrase here. I based my work here on the existing [SM64 PC Port](https://github.com/sm64-port/sm64-port) and the [SM64 Decompilation Project](https://github.com/n64decomp/sm64). Things like those don't really exist for most games.

<br>

***

<br>

# Other

<br>

## **Q:** What is the best version of the PC port? Is it this?

**A:** Not exactly. There are multiple forks (different versions made by different people) of the original PC port of Super Mario 64, and they all make different changes to the base game with different goals in mind.

The main goal of SM64Plus is to have an easy way to play the game with many modern QoL improvements while keeping things relatively faithful to the original N64 version. One of my other goals was doing all that all the while giving the player full control over what those improvements are, which is not something you can find in other forks. If you want you can even make the game look and behave even closer to the original N64 version than any of the other forks ever did.

Because of this, however, SM64Plus is rather lacking in a few areas. As mentioned in other answers the mod support is rather limited, there are very few graphical enhancements, and there's no extra content beyond some extra game modes that are only thrown in as bonuses. In addition, I went for a more "quantity over scope (but not quality)" approach here so there's a limit of how complex a setting can be, which prevents me from adding every possible QoL update into this fork.

Thankfully though, there are quite a few other forks of the original SM64 PC port out there, with different goals compared to SM64Plus.

To heavily simply...
- **For casual playthroughs:** SM64Plus, but the other forks mentioned here are also good.
- **For modding:** [sm64ex](https://github.com/sm64pc/sm64ex), [sm64ex-alo](https://github.com/AloXado320/sm64ex-alo), or [Moon64](https://github.com/UnderVolt/Moon64).
- **For best visuals:** [Render96ex](https://github.com/Render96/Render96ex) or [sm64rt](https://github.com/DarioSamo/sm64rt).
- **For playing ROM Hacks:** Different branches and forks of [jesusyoshi54/sm64ex-alo](https://github.com/jesusyoshi54/sm64ex-alo).
- **For multiplayer:** [sm64ex-coop](https://github.com/djoslin0/sm64ex-coop).
- **For creating machinimas:** [Saturn](https://github.com/Llennpie/Saturn).
- **For a more vanilla experience:** SM64Plus with the Vanilla preset, or just an emulator.

You can install most of these with [sm64pcBuilder2](https://sm64pc.info/sm64pcbuilder2/).

_(Disclaimer: I am only sort of a contributor for Render96ex, and am not associated with the rest at all. Don't blame me if anything happens with them!)_

<br>

## **Q:** How do I access the hidden settings?

**A:** In the launcher there are a few pages of settings that are not normally accessible by default.

To access them you have to hold down the backspace key (or the select button of your controller) on the disclaimer screen until the screen goes white. You will then get a message that tells you that you have enabled the hidden categories. You have to do this every time you run the launcher if you want to change any of those settings.

<br>

## **Q:** Can I have the logo of the game?

**A:** [There you go!](https://cdn.discordapp.com/attachments/828684639618203688/828756298643931176/sm64plus-centred.png) Full credit goes to [Benial](https://twitter.com/Benial17) for it, he did an amazing job. :)

<br>

## **Q:** Where can I listen to the launcher music?

**A:** [It's available on SoundCloud.](https://soundcloud.com/catonator-1/menu-theme-super-mario-64-plus) I held [Catonator](https://www.catonator.net/) hostage and forced him to compose this for me. I keep him in my basement and only feed him whenever he composes a new song for me. So far he seems to be still alive.

<br>

## **Q:** Is there Linux or Mac support?

**A:** The game can be manually compiled for Linux and Mac, and a Linux version of the launcher is currently planned. The Mac support, however, is still currently in need of additional testing and lacks a build guide.

<br>

## **Q:** Can I play the game on a console via homebrew?

**A:** Not yet.

<br>

## **Q:** Is your game safe?

**A:** As long as you've downloaded the launcher from MFGG, yeah absolutely!

If your antivirus is giving you any warnings, it's most likely false. You especially shouldn't trust Chrome as it tends to mark things as suspicious often for little to no reason.

That being said, nobody is forcing you to play this game, so if you don't trust it then you don't have to play it.

<br>

## **Q:** Will Nintendo take this game down?

**A:** Nintendo hasn't taken down the repositories of any of the other PC port forks yet, and it's been over a year since the release of this fork, so I doubt it, but cannot say anything for sure.

They _did_ take down compiled assemblies before though, hence why with SM64Plus you have to build the game yourself, using an original ROM file of the game.

[There's also this Twitter thread to consider.](https://twitter.com/OfficialMFGG/status/1121019925521489920)