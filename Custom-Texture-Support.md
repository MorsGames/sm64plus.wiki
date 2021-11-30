SM64Plus allows you to replace the default in-game textures with your very own ones, and even install custom texture packs.

To do that you have to first build the game with custom texture support enabled.

# Enabling the Custom Texture Support
* ### With the Launcher
  * #### Without a Prior Build
    When you get to the disclaimer screen on your first run press the backspace key. You will get a message that says that the custom texture support is enabled. You can then continue the building process as normal.

  * #### With a Prior Build
    On the main menu choose "Update" and "Pull, Clean & Rebuild" while holding the backspace key. This will essentially toggle the custom texture support on and off, so you can also use this method to disable custom textures if you are experiencing issues with it.

* ### With Manual Building
All you have to do is to pass `CUSTOM_TEXTURES=1` as a parameter to the `make` command. If you have a prior build make sure to use the `make clean` command first!

# Installing Texture Packs
You can install custom texture packs by copying the texture files to the %LOCALAPPDATA%\SM64Plus\gfx folder and replacing the existing texture files there.

The folder layout and file names for the textures are mostly the same as what most other PC port forks use. The only difference is that unlike some port SM64Plus makes use of segmented skybox textures. So if the texture pack you're using doesn't have segmented skybox textures, you won't be able to see any difference in how the skybox looks.

# Downsides
Custom texture support can introduce stutters on lower end devices, and can occasionally cause minor texture bugs. None of these are major issues, but to keep the game's stability at maximum the custom texture support is made optional.