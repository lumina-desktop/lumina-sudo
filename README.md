# lumina-sudo

lumina-sudo is a small graphical front end for `sudo`. It shows a window that asks for the password and then runs the given command as the administrator. If `sudo` does not need a password (for example, the credentials are still cached), the command runs without the window.

lumina-fm2 uses it for the "Open as Root" function.

This repository is a temporary home for the program. It exists so that the program can be built and tested before the Lumina desktop repository is published.

The license is the 3-clause BSD license. Refer to the `LICENSE` file.

![](./images/lumain-sudo.png)

## Requirements

| Item | Version |
| --- | --- |
| C++ compiler | C++17 |
| CMake | 3.16 or later |
| Qt6 | 6.5 or later: Core, Gui, Widgets, LinguistTools |
| LibLumina | 6.0 or later |
| sudo | Needed when the program runs |

Install liblumina first. The Qt6 packages that liblumina needs are also needed here. In addition, this program needs the Qt6 translation tools:

| System | Additional packages |
| --- | --- |
| Arch Linux | `qt6-tools` |
| Debian, Ubuntu | `qt6-tools-dev qt6-tools-dev-tools qt6-l10n-tools` |
| FreeBSD | `qt6-tools` |

## Build and install

Run these commands in the directory of this repository. `CMAKE_PREFIX_PATH` is the install prefix of liblumina.

```
cmake -S . -B build -DCMAKE_INSTALL_PREFIX=/usr/local -DCMAKE_PREFIX_PATH=/usr/local
cmake --build build -j
sudo cmake --install build
```

On FreeBSD, use `doas` in place of `sudo` if that is what your system has.

The install step puts `lumina-sudo` in `<prefix>/bin` and the translation files in `<prefix>/share/lumina-desktop/i18n`.

Other programs start `lumina-sudo` by name, so the directory `<prefix>/bin` must be in `PATH`.

### Install with the script

`dev-install.sh` does the build and the install in one step. It looks for liblumina in `$HOME/lumina-dev` (the default prefix of the `dev-install.sh` script of liblumina) and installs the program in `/usr/local`:

```
./dev-install.sh
```

To use a different install prefix, give it as the argument. If liblumina is in a different directory, set `LUMINA_DEV`, for example `LUMINA_DEV=/usr/local ./dev-install.sh`. The script uses `sudo` or `doas` for the install step only when you cannot write to the prefix. The build directory is `$HOME/build/lumina-sudo-install`.

## Use

```
lumina-sudo <command> [arguments]
```

Example:

```
lumina-sudo lumina-fm2
```

The exit code of `lumina-sudo` is the exit code of the command.

## Known limits

- The program looks for its translation files only in `/usr/local/share/lumina-desktop/i18n`. With a different install prefix, the program shows English text.
- The icons of the window (`src/lock.svg` and the files in `src/icons/`) are not built into the program yet.
