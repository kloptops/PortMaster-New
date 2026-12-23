## Notes

Thanks to [Alex Batalov](https://github.com/alexbatalov) and the contributors of [Fallout 2 Community Edition](https://github.com/fallout2-ce/fallout2-ce), Orson for the first version of this port, and
[BinaryCounter](https://github.com/binarycounter/OmniOSK) for the on-screen keyboard, and
[zakirullin](https://github.com/zakirullin) for the idea of larger fonts for handhelds.

Buy Fallout 2 on GOG, download the offline installer for Windows (setup_fallout2_...exe) and copy it to `ports/fallout2`. It's unpacked on the first start. Or copy `master.dat`, `critter.dat`, `patch000.dat`, `data` and `sound` there from an installed game.

Saves are in `ports/fallout2/data/savegame`. Saves and files from older versions of this port keep working.

Conversations, messages and floating text use a larger font (Roboto Condensed). For the original one, or to play in a
language that isn't Western European, delete `ports/fallout2/fonts`.

## Controls

| Button | Action |
|--|--|
| Left stick | Pointer (d-pad on devices without sticks) |
| Right stick | Scroll the map |
| A / B | Left click / right click (change the pointer) |
| X / Y | Inventory / character |
| D-pad up / down | Skilldex / Pip-Boy |
| D-pad left / right | Other hand / the weapon's next mode |
| L1 / L2 | Start combat / end turn |
| R1 / R2 | Slow pointer / end combat |
| Start | Menu, cancel |
| Select + A / B | Enter / 0 |
| Select + X / Y | Quick save / quick load |
| Select + L1 / R1 | Save / load |
| Select + L2 / R2 | Center on the player / automap |
| Select + d-pad | Replies 1 to 4 |
| Select + Start | Quit |

The keyboard opens by itself when there's something to type: D-pad or pointer to choose, A to type, B to delete,
Y for shift (twice to lock it), X for symbols, Start to cancel.

## Compile

On Debian 11, on the architecture you build for. The patches are in `ports/fallout2/patches`.

```shell
export PATCHES=/path/to/ports/fallout2/patches
apt install build-essential git libegl-dev libgles-dev libxext-dev pkg-config python3-pip wget zlib1g-dev
pip3 install 'cmake==3.31.*'

# Debian 11's SDL2 is too old for the keyboard. Players use the one on their device.
wget -qO- https://github.com/libsdl-org/SDL/releases/download/release-2.26.2/SDL2-2.26.2.tar.gz | tar xz
cd SDL2-2.26.2
./configure && make -j$(nproc) && make install
cd ..

git clone https://github.com/fallout2-ce/fallout2-ce.git
cd fallout2-ce
git checkout 2f41bc8
git apply $PATCHES/fallout2-ce.patch
cmake -B build -DCMAKE_BUILD_TYPE=Release -DFALLOUT_VENDORED=OFF
cmake --build build
build/ce-dat-tool create files/ce.dat build/ce.dat

cd ..
git clone https://github.com/binarycounter/OmniOSK.git
cd OmniOSK
git checkout 969a572
git submodule update --init
git apply $PATCHES/omniosk.patch
cmake -B build -DCMAKE_BUILD_TYPE=Release -DOMNI_BUILD_TESTS=OFF -DOMNI_BUILD_EVDEV=OFF
cmake --build build
```
