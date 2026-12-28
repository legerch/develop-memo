This file list all needed packages for **Ubuntu OS** according to each usage.

**Table of contents :**
- [1. Mandatory commands](#1-mandatory-commands)
  - [1.1. Apt manager](#11-apt-manager)
  - [1.2. Snap](#12-snap)
  - [1.3. Flatpak](#13-flatpak)
  - [1.4. AppImages](#14-appimages)
  - [1.5. Firmware update](#15-firmware-update)
- [2. Developer tools](#2-developer-tools)
  - [2.1. Standard](#21-standard)
  - [2.2. Terminal](#22-terminal)
  - [2.3. Serial communication](#23-serial-communication)
    - [2.3.1. Tio](#231-tio)
    - [2.3.2. Minicom](#232-minicom)
      - [2.3.2.1. Installation](#2321-installation)
      - [2.3.2.2. Usage](#2322-usage)
      - [2.3.2.3. Configuration](#2323-configuration)
        - [2.3.2.3.1. Fail to write](#23231-fail-to-write)
        - [2.3.2.3.2. Enable colors output](#23232-enable-colors-output)
        - [2.3.2.3.3. Enable wrapping long lines](#23233-enable-wrapping-long-lines)
  - [2.4. Analyzers](#24-analyzers)
    - [2.4.1. Memory profiler](#241-memory-profiler)
    - [2.4.2. Function/performance profiler](#242-functionperformance-profiler)
    - [2.4.3. Thread profiler](#243-thread-profiler)
    - [2.4.4. Include analyzer](#244-include-analyzer)
  - [2.5. Input simulator](#25-input-simulator)
  - [2.6. Logs](#26-logs)
    - [2.6.1. Installation](#261-installation)
    - [2.6.2. Custom configuration](#262-custom-configuration)
      - [2.6.2.1. glogg](#2621-glogg)
      - [2.6.2.2. klogg](#2622-klogg)
  - [2.7. File comparaison viewer](#27-file-comparaison-viewer)
  - [2.8. Image comparaison viewer](#28-image-comparaison-viewer)
  - [2.9. Hexadecimal viewer](#29-hexadecimal-viewer)
  - [2.10. Documentation](#210-documentation)
  - [2.11. CTRL-C memory](#211-ctrl-c-memory)
  - [2.12. Charts tools](#212-charts-tools)
  - [2.13. Box of tools for developers](#213-box-of-tools-for-developers)
  - [2.14. Color picker](#214-color-picker)
  - [2.15. QrCode](#215-qrcode)
  - [2.16. Arduino development](#216-arduino-development)
- [3. Buildroot/kernels requirements](#3-buildrootkernels-requirements)
  - [3.1. Mandatory packages](#31-mandatory-packages)
  - [3.2. Optional packages](#32-optional-packages)
- [4. Edition tools](#4-edition-tools)
  - [4.1. Qt](#41-qt)
  - [4.2. Visual Studio Code](#42-visual-studio-code)
  - [4.3. Gedit](#43-gedit)
  - [4.4. Vi](#44-vi)
- [5. Git UI](#5-git-ui)
  - [5.1. Generic](#51-generic)
  - [5.2. Compatibe 50/72 rule](#52-compatibe-5072-rule)
- [6. System management](#6-system-management)
- [7. Data recovery tools](#7-data-recovery-tools)
- [8. Networking tools](#8-networking-tools)
- [9. Emails](#9-emails)
- [10. Graphics libraries](#10-graphics-libraries)
- [11. Multimedia tools](#11-multimedia-tools)
  - [11.1. Generic](#111-generic)
  - [Images](#images)
  - [11.2. GStreamer](#112-gstreamer)
  - [11.3. Music](#113-music)
  - [11.4. Smileys](#114-smileys)
  - [11.5. Screen tools](#115-screen-tools)
    - [11.5.1. Screen sharing](#1151-screen-sharing)
    - [11.5.2. Screen mirroring](#1152-screen-mirroring)
- [12. GNOME Customization](#12-gnome-customization)
  - [12.1. GNOME Extensions](#121-gnome-extensions)
  - [12.2. GNOME Editor](#122-gnome-editor)
- [13. Microsoft tools](#13-microsoft-tools)

# 1. Mandatory commands

## 1.1. Apt manager
- Update your system :
```shell
sudo apt update
sudo apt full-upgrade
```

- Install/uninstall package :
```shell
sudo apt install <package_name>
sudo apt purge --autoremove <package_name>
```

## 1.2. Snap

List of available package can be found at [snapcraft repositories][snapcraft-repositories].  
Official documentation can be found at [snapcraft documentation][snapcraft-documentation].  

- Update all packages :
```shell
sudo snap refresh
```

- Revert to a previous snap version package :
```shell
sudo snap revert <package_name>
```

- Install/uninstall package :
```shell
sudo snap install <package_name>
sudo snap remove --purge <package_name>
```

- List installed packages :
```shell
snap list
```

## 1.3. Flatpak

Official documentation can be found at [flatpak documentation][flatpak-documentation].  
One main flatpak repository is [flathub][flatpak-repositories]

- Update all packages :
```shell
flatpak update
```

- Install/uninstall package :
```shell
flatpak install <package_name>
```

- List installed packages :
```shell
flatpak list --app
```

## 1.4. AppImages

AppImage are standalone packages, those can be "tricky" to manage, so some utilities are available to help with:
- [GearLevel][gearlevel-repository]

## 1.5. Firmware update

Host firmware can be updated too (bios, device firmware, etc...).  
This is possible thanks to [Linux Vendor Firmware Service][lvfs-official] which is a secure portal which allows hardware vendors to upload firmware.

In order to update host firmware, _firmware update daemon_ must be installed :
```shell
sudo apt install fwupd
```
> _fwupd_ versions are also available through **Snap** and **Flatpack**

- Display supported devices :
```shell
fwupdmgr get-devices
```

- Update firmwares of supported devices :
```shell
fwupdmgr refresh        # This option will download the latest metadata from LVFS
fwupdmgr get-updates    # This option will display the available updates for any devices on the system

fwupdmgr update         # This option download and apply all updates for your system
```
> Tutorials used to write this section :
> - [lvfs-official]
> - [lvfs-repository]
> - [lvfs-ubuntu]
> - [lvfs-tutorial-linoxide]

# 2. Developer tools
## 2.1. Standard

```shell
sudo apt install build-essential moreutils git git-email tree
```
> If you intend to contribute to mainline project, use a git editor which allow to follow 50/72 rule (see [git editor compatible with 50/72 rule][anchor-git-ui-50-72])

## 2.2. Terminal

Terminal is shipped by default but some customizations can help for development :
- General
  - **Theme** : `Dark`
- Keyboard shortcut :
  - **New tab** : `CTRL + T`
  - **Previous tab** : `CTRL + LEFT`
  - **Next tab** : `CTRL + RIGHT`
- Profils
  - Colors
    - **Use system theme** : `true`
    - **Palette** : `Tango`

## 2.3. Serial communication
### 2.3.1. Tio

A fully-featured serial communication terminal can be found at [_Tio_ repository][tio-repo] (the documentation is more than complete !).

> [!TIP] 
> [Custom configuration file][tio-cfg] and [custom scripts][tio-scripts] are also available

### 2.3.2. Minicom
#### 2.3.2.1. Installation
```shell
sudo apt install minicom
```

#### 2.3.2.2. Usage

- Start a session :
```shell
sudo minicom -D /dev/ttyUSB0 -b 115200 -c on -w
```

- Display help : `CTRL+A Z`
> **Warning** : be careful, in some distributions, keyboard shortcut terminal has `CTRL+A` set for _select all_.  
> `minicom` command will not be available if this shortcut is set.

- Exit session : `CTRL+A X`
- Send file by using protocol _zmodem_, _ymodem_, _xmodem_ or _kermit_ : `CTRL+A S`
> Ressources used :
> - [StackExchange - File transfer using YMODEM sz][minicom-send-file]

#### 2.3.2.3. Configuration

##### 2.3.2.3.1. Fail to write

Minicom **read** properly but **writing** failed (no entry is written when pressing keyboard) :
1. Start _minicom_ configuration : `sudo minicom -o -s`
2. Select `Serial port setup` entry with **ENTER** :
   1. Disable _Hardware flow control_ option (under _minicom 2.8_, key to set this value is **F**)
   2. Press **ENTER** to go back to main menu
3. Save setup as default setup with `Save setup as dfl` entry with **ENTER**
4. Go to `Exit from Minicom` to quit minicom configuration

> Ressources used to resolve the issue :
> - [AskUbuntu - Minicom doesn't work][minicom-write-failure-thread-askubuntu]
> - [Tutorial : Configure minicom for a USB-to-Serial Converter][minicom-write-failure-tutorial]

##### 2.3.2.3.2. Enable colors output

To enable color output with _minicom_, you need to use option : `minicom -c on`
> Ressources used :
> - [debian.org : color for minicom ?][minicom-color-option-thread-debianorg]

##### 2.3.2.3.3. Enable wrapping long lines

To enable wrap with _minicom_, use option `-w` (`--wrap`).

## 2.4. Analyzers
### 2.4.1. Memory profiler

- Valgrind memcheck
```shell
valgrind --tool=memcheck --leak-check=full --show-leak-kinds=all --track-origins=yes --track-fds=yes
```

### 2.4.2. Function/performance profiler

- Valgrind callgrind
```shell
valgrind --tool=callgrind
```
> [!TIP]
> To be able to read generated files, we can use [KCachegrind utility][kcachegrind]

### 2.4.3. Thread profiler

- Valgrind hellgrind
```shell
valgrind --tool=helgrind
```

### 2.4.4. Include analyzer

Multiple project can help to remove uneeded includes directives:
- [minclude][minclude]
- [cland][clangd-doc-unused-header]
- [include-what-you-use]

## 2.5. Input simulator

Sometimes, it can be useful to emulate keyboard/mouse events, below a list of such utilities:
- [tio/input-emulator][input-sim-tio]
- [ydotool][input-sim-ydotool]
- [xdotool][input-sim-xdotool] (only works with **X11**)

## 2.6. Logs
### 2.6.1. Installation
```shell
sudo apt install glogg
```
> [glogg][glogg-repository] hasn't been updated since _august 2018_, [klogg][klogg-repository] seems to be a really good fork but doesn't provide any `apt` packaging yet...

### 2.6.2. Custom configuration
#### 2.6.2.1. glogg

| Description | Filters | Ignore case | Fore Color | Back Color |
|:-:|:-:|:-:|:-:|:-:|
| Debug messages | `.debug` | false | blue | white |
| Warnings messages | `.warn` | false | white | orange |
| Any warnings messages | `warning` | true | white | orange |
| Critical messages | `.crit` | false | white | red |
| Error messages | `.err` | false | white | red |
| Any error messages | `error` | true | white | red |
| Any failure messages | `fail` | true | red | white |
| Board is started | `syslog.info syslogd started` | false | black | lime |
| Application is restarted | `Scheduling for restart` | false | black | fuchsia |

#### 2.6.2.2. klogg

[klogg][klogg-repository] allow to import/export a group of highlighters, doesn't need to set it manually accross multiple devices.  
A custom _klogg highlighters_ configuration can be found at [klogg-highlighters][res-klogg-highlighter].

## 2.7. File comparaison viewer

```shell
sudo apt install meld
```

## 2.8. Image comparaison viewer

- [Image Compare][img-compare-repo] (available on [Flathub][img-compare-flatpak])
- [Online Image Comparator][img-comparator-online]

## 2.9. Hexadecimal viewer

- [ImHex][imhex]
```shell
flatpak install flathub net.werwolv.ImHex
```

- [Gnome hex editor][gnome-hex-editor]
```shell
sudo apt install ghex
```

## 2.10. Documentation

```shell
sudo apt install doxygen doxygen-gui doxygen-doc
```
> [!NOTE]
> If graphs are needed, package `graphviz` will also be necessary.    
> See [Doxygen tutorial][doc-doxygen] to see how to use _Doxygen_ tool.

## 2.11. CTRL-C memory

- [Clipboard history][gnome-clipboard-history]
- [CopyQ][copyq-official] (note that this utility doesn't properly work with _wayland_ environment).

## 2.12. Charts tools

```shell
sudo snap install drawio
```

## 2.13. Box of tools for developers

- [Dev toolbox][developer-toolbox]
```shell
flatpak install flathub me.iepure.devtoolbox
```

## 2.14. Color picker

- [eyedropper][eyedropper-repository] :
```shell
flatpak install flathub com.github.finefindus.eyedropper
```

- [ColorPicker][colorpicker-repository] :
```shell
sudo snap install color-picker
```

## 2.15. QrCode

- [qrencode][qrencode-man] :
```shell
sudo apt install qrencode
```

## 2.16. Arduino development

See [Doc - Arduino development][doc-arduino] for more details.

# 3. Buildroot/kernels requirements

In order to use [Buildroot][br-getting-started] framework to build _custom Linux OS_ and to compile [Linux kernel][kernel-index], some packages are needed.  
List of packages are based on manuals available at :
- [Buildroot - requirements][br-requirements]
- [Kernel - requirements][kernel-requirements]

## 3.1. Mandatory packages

[Standard developer tools][anchor-dev-tools-std] are needed, then install :
```shell
sudo apt install patch gzip bzip2 perl cpio unzip rsync python3 python-is-python3 # Buildroot
sudo apt install jfsutils flex bison util-linux reiserfsprogs xfsprogs btrfs-progs quota libssl-dev fakeroot u-boot-tools #kernel
```

## 3.2. Optional packages

- **KConfig GUI** (used for _buildroot, kernel, busybox, u-boot, etc..._)
  - Using _ncurses5_ : `sudo apt install libncurses-dev`
  - Using _Qt_ : `sudo apt install qtbase5-dev`
  - Using _gtk_ : `sudo apt install libglade2-dev libglib2.0-dev libgtk2.0-dev`
- **Statistics tools** (used to create graphs): `sudo apt install python3-matplotlib`

# 4. Edition tools
## 4.1. Qt

See [Doc - Qt][doc-qt] for more details

## 4.2. Visual Studio Code

See [Doc - Visual Studio Code][doc-vscode] for more details

## 4.3. Gedit

Install & plugins :
```shell
sudo apt install gedit gedit-plugins
```

Themes :
- [Dracula][theme-gedit-dracula]

## 4.4. Vi

**Vi** is already installed by default, but doesn't have color support and navigation is not easy (characters are added when using arrow keys), so we need to use **Vim** instead :
```shell
sudo apt install vim
```
> **Note :** Command to use will still be `vi mydoc-to-edit.txt`.

# 5. Git UI
## 5.1. Generic

- [GitKraken][gitkraken-doc-install]

## 5.2. Compatibe 50/72 rule

To get more infomations about **50/72 rule**, see [git commit message][doc-git-commit-message].
- [GNOME Commit][git-app-commit]

# 6. System management

```shell
sudo apt install htop lm-sensors udisks2
sudo apt install baobab         # Disk Usage Analyzer, representation of a disk drive's contents (see https://gitlab.gnome.org/GNOME/baobab)
sudo apt install y-ppa-manager  # a PPA exist for this package

flatpak install flathub net.nokyan.Resources # Task manager which provide more infos than Ubuntu default (see https://github.com/nokyan/resources)
```

# 7. Data recovery tools

- [ddrescue][ddrescue-official] (multiple tutorials are also available: [Ubuntu][ddrescue-ubuntu], [Malekal][ddrescue-malekal] and [Tutox][ddrescue-tutox])

# 8. Networking tools

- Network management:
```shell
sudo apt install net-tools libpcap-dev libnet1-dev rpcbind openssh-client openssh-server nmap
```

- Network analyzer:
```shell
sudo apt install wireshark iperf3
```

- Network transfer:
  - QuickShare support via [Packet][packet]
  - FTP:
```shell
sudo apt install filezilla
```
  
- Access-point analyzer: see [access-point ressource][doc-net-access-point] documentation

# 9. Emails

- Thunderbird :
```shell
sudo apt install thunderbird thunderbird-locale-fr
```
> Note that a [thunderbird snap][snap-package-thunderbird] version also exist.

- GNOME Evolution :
```shell
sudo apt install evolution
```

# 10. Graphics libraries

[OpenGL][opengl] :
```shell
sudo apt install freeglut3 libopengl0
```

Mesa :
```shell
sudo apt install mesa-utils
```

# 11. Multimedia tools
## 11.1. Generic
```shell
sudo apt install vlc gimp mediainfo-gui
sudo apt install ffmpeg
sudo apt install gthumb
sudo apt install libreoffice # a PPA also exist for libreoffice

sudo snap install discord
``` 

## Images

Useful image tools:
- [Flameshot][flameshot-home]

## 11.2. GStreamer

List of plugins:
```shell
sudo apt install libgstreamer1.0-0  # Mandatory 
sudo apt install gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly
sudo apt install gstreamer1.0-libav # Useful for codecs
```

GStreamer utilities:
```shell
sudo apt install gstreamer1.0-tools
```

Useful for development with GStreamer API:
```shell
sudo apt install libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev
```

## 11.3. Music

We can install **Spotify** via snap package:
```shell
sudo snap install spotify
```

> [!TIP]
> For better integration with **Gnome**, we can use extensions which provide tray icons and controls:
> - [Now Playing][now-playing-home] (see [source repository][now-playing-repo])
> - [Spotify Controls][spotify-extension-home] (see [source repository][spotify-extension-repo])

## 11.4. Smileys

- [Smile][smile-app]
```shell
flatpak install flathub it.mijorus.smile
```

## 11.5. Screen tools
### 11.5.1. Screen sharing

- [DwService][dwservice-home]
- [AnyDesk][anydesk-home] (available on [flathub][anydesk-flathub])

### 11.5.2. Screen mirroring

To mirror a screen to an external display via network, we can use [Gnome Network Displays][gnome-net-displays]:
```shell
flatpak install flathub org.gnome.NetworkDisplays
```

# 12. GNOME Customization
## 12.1. GNOME Extensions

To manage gnome extension, we can use [Gnome extension manager][gnome-extension-manager].
Some useful extensions:
- System informations
  - [Vitals][gnome-vitals]: Allow to see multiple system informations directly in panel (temperature, CPU usage, RAM usage, network, etc...)
  - [Freon][gnome-freon]: Simply monitor temperature (**warning:** Can induce _lags_ on polling, verify if extension is still maintained...)
- Custom behaviours
  - [Custom Command Menu][gnome-ccm]: Allow to create custom commands button grouped inside a drop-down menu to launch custom commands/scripts
  - [Custom Command Toggle][gnome-cct]: Allow to create a custom button toggle in the **Gnome quick menu** to launch custom commands/scripts

## 12.2. GNOME Editor

GNOME allow preferences customization of properties with `gsettings` tool :
```shell
# To get value
gsettings get <path_element> <property>
# To set value
gsettings set <path_element> <property>
```
> [!TIP]
> If GUI solution is preferred, you can use [dconf-editor] tool.

Useful properties :
- Show hidden files : `gsettings set org.gnome.nautilus.preferences show-hidden-files true`
- Remove trash icon from the dock : `gsettings set org.gnome.shell.extensions.dash-to-dock show-trash false`

# 13. Microsoft tools

- Microsoft teams : `sudo snap install teams`

<!-- Anchor of this page -->
[anchor-dev-tools-std]: #21-standard
[anchor-git-ui]: #5-git-ui
[anchor-git-ui-50-72]: #52-compatibe-5072-rule

<!-- Links of this repository -->
[doc-arduino]: ../../../Arduino/
[doc-doxygen]: ../../../Documentation/
[doc-git-commit-message]: ../../../Git/git-commit-message.md
[doc-net-access-point]: ../../../Network/access-point/
[doc-qt]: ../../../Qt/
[doc-vscode]: ../../../IDE/VsCode/

[res-klogg-highlighter]: ressources/klogg/logs.conf

<!-- External links -->
[br-getting-started]: https://buildroot.org/downloads/manual/manual.html#_getting_started
[br-requirements]: https://buildroot.org/downloads/manual/manual.html#requirement

[anydesk-home]: https://anydesk.com/fr
[anydesk-flathub]: https://flathub.org/en/apps/com.anydesk.Anydesk
[clangd-doc-unused-header]: https://clangd.llvm.org/guides/include-cleaner
[copyq-official]: https://hluk.github.io/CopyQ/
[colorpicker-repository]: https://github.com/keshavbhatt/ColorPicker
[dconf-editor]: https://doc.ubuntu-fr.org/dconf-editor
[developer-toolbox]: https://beta.flathub.org/apps/me.iepure.devtoolbox
[dwservice-home]: https://www.dwservice.net/fr/home.html
[eyedropper-repository]: https://github.com/FineFindus/eyedropper
[flameshot-home]: https://flameshot.org/
[gearlevel-repository]: https://github.com/mijorus/gearlever
[git-app-commit]: https://apps.gnome.org/fr/app/re.sonny.Commit/
[gitkraken-doc-install]: https://support.gitkraken.com/how-to-install/
[gnome-ccm]: https://extensions.gnome.org/extension/7024/custom-command-list/
[gnome-cct]: https://extensions.gnome.org/extension/7012/custom-command-toggle/
[gnome-clipboard-history]: https://extensions.gnome.org/extension/4839/clipboard-history/
[gnome-extension-manager]: https://flathub.org/apps/com.mattjakeman.ExtensionManager
[gnome-freon]: https://github.com/UshakovVasilii/gnome-shell-extension-freon
[gnome-hex-editor]: https://wiki.gnome.org/Apps/Ghex
[gnome-net-displays]: https://flathub.org/en/apps/org.gnome.NetworkDisplays
[gnome-vitals]: https://github.com/corecoding/Vitals
[img-comparator-online]: https://www.textcompare.org/image/
[img-compare-flatpak]: https://flathub.org/en/apps/io.github.gimletlove.imagecompare
[img-compare-repo]: https://github.com/gimletlove/imagecompare
[imhex]: https://github.com/WerWolv/ImHex
[include-what-you-use]: https://github.com/include-what-you-use/include-what-you-use
[kcachegrind]: https://apps.kde.org/fr/kcachegrind/
[minclude]: https://github.com/jhasse/minclude
[packet]: https://flathub.org/en/apps/io.github.nozwock.Packet
[qrencode-man]: https://linux.die.net/man/1/qrencode
[smile-app]: https://flathub.org/apps/it.mijorus.smile

[ddrescue-official]: https://www.gnu.org/software/ddrescue/
[ddrescue-ubuntu]: http://doc.ubuntu-fr.org/ddrescue
[ddrescue-malekal]: https://www.malekal.com/ddrescue-comment-recuperer-les-donnees-disque-endommage/
[ddrescue-tutox]: https://tutox.fr/2025/03/30/ddrescue-mon-dernier-espoir/

[glogg-repository]: https://github.com/nickbnf/glogg
[klogg-repository]: https://github.com/variar/klogg

[flatpak-documentation]: https://docs.flatpak.org/en/latest/using-flatpak.html
[flatpak-repositories]: https://flathub.org/home

[input-sim-tio]: https://github.com/tio/input-emulator
[input-sim-xdotool]: https://github.com/jordansissel/xdotool
[input-sim-ydotool]: https://github.com/ReimuNotMoe/ydotool

[lvfs-official]: https://fwupd.org/
[lvfs-repository]: https://github.com/fwupd/fwupd
[lvfs-ubuntu]: https://doc.ubuntu-fr.org/lvfs
[lvfs-tutorial-linoxide]: https://linoxide.com/how-to-update-firmware-on-ubuntu-using-fwupd/

[kernel-index]: https://www.kernel.org/doc/html/v5.15/index.html
[kernel-requirements]: https://www.kernel.org/doc/html/v5.15/process/changes.html#minimal-requirements-to-compile-the-kernel

[minicom-write-failure-thread-askubuntu]: https://askubuntu.com/questions/638378/minicom-doesnt-work
[minicom-write-failure-tutorial]: https://www.centennialsoftwaresolutions.com/post/configure-minicom-for-a-usb-to-serial-converter
[minicom-color-option-thread-debianorg]: https://lists.debian.org/debian-user/1996/10/msg00239.html
[minicom-send-file]: https://unix.stackexchange.com/questions/273178/file-transfer-using-ymodem-sz

[opengl]: https://doc.ubuntu-fr.org/opengl

[snapcraft-repositories]: https://snapcraft.io/
[snapcraft-documentation]: https://snapcraft.io/docs
[snap-package-thunderbird]: https://snapcraft.io/thunderbird

[now-playing-home]: https://extensions.gnome.org/extension/10736/now-playing-card/
[now-playing-repo]: https://github.com/epogonii/nowplaying-card
[spotify-extension-home]: https://extensions.gnome.org/extension/7406/spotify-controls/
[spotify-extension-repo]: https://github.com/Sonath21/spotify-controls

[theme-gedit-dracula]: https://draculatheme.com/gedit

[tio-repo]: https://github.com/tio/tio
[tio-cfg]: ressources/tio/config
[tio-scripts]: ressources/tio/scripts/
