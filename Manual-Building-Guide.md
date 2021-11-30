Here's the guide for how to build the game manually.

## Windows

1. Install and update MSYS2, following the directions listed on https://www.msys2.org/.
2. Launch MSYS2 MinGW and install required packages depending on your machine (do **NOT** launch "MSYS2 MSYS"):
  * 64-bit: Launch "MSYS2 MinGW 64-bit" and install: `pacman -S git make python3 mingw-w64-x86_64-gcc mingw-w64-x86_64-SDL2 mingw-w64-x86_64-glew`
  * 32-bit: Launch "MSYS2 MinGW 32-bit" and install: `pacman -S git make python3 mingw-w64-i686-gcc mingw-w64-i686-SDL2 mingw-w64-i686-glew`
  * Do not install `gcc`.
3. Clone the repo with `git clone https://github.com/MorsGames/sm64plus.git`, then enter it with `cd sm64plus`.
4. Place an SM64 ROM with the filename `baserom.us.z64` into the newly created `sm64plus` folder, so the assets can get extracted.
5. Run `make` inside that sm64plus folder to build the game itself. You can add `-j4` to improve build speed (hardware dependent based on the number of CPU cores available).
  * If you're building for 32-bit, you should also include `TARGET_32BIT=1` after `make`.
6. The executable binary will be located at `build/us_pc/sm64.us.f3dex2e.exe`.

## Linux

1. If you want to use the launcher, open the terminal in the same folder as the launcher, otherwise just do it where you want to install the game.
  * The launcher is currently not available on Linux yet.
2. Install the prerequisites:
  * On Debian / Ubuntu: `sudo apt install -y git build-essential pkg-config libusb-1.0-0-dev libsdl2-dev`
  * On Arch / Manjaro: `sudo pacman -S base-devel python sdl2 glew`
  * On Fedora: `sudo dnf install make gcc python3 glew-devel SDL2-devel`
3. Clone the repo with `git clone https://github.com/MorsGames/sm64plus.git`.
4. Place an SM64 ROM with the filename `baserom.us.z64` into the newly created `sm64plus` folder, so the assets can get extracted.
5. Run `make` inside that sm64plus folder to build the game itself. You can add `-j4` to improve build speed (hardware dependent based on the number of CPU cores available).
  * Please note that 32-bit Linux builds are not tested.
6. The executable binary will be located at `build/us_pc/sm64.us.f3dex2e`.