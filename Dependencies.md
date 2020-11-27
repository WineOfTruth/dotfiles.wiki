# Dependencies

## Operating System

This setup could be reproduced on any GNU/Linux distribution using Systemd.
It could however not be could not be fully reproduced on macOs or Bsd systems. 

An initial minimal installation of the operating system is recommended. This means an installation without a desktop environment (such as Xfce, Gnome or Kde) as the window manager and the hotkey deamon might interfere with the desktop environment (another reason why [ricers](https://www.reddit.com/r/unixporn/wiki/themeing/dictionary#wiki_rice) use Arch BTW). 

## Programs

| Role  | Program |
| ------------- | ------------- |
| Display Server  | X11 ([Xorg](https://wiki.archlinux.org/index.php/Xorg)) |
| Window Manager  | [Bspwm ](https://github.com/baskerville/bspwm)  |
| Hotkey daemon | [Sxhkd](https://wiki.archlinux.org/index.php/Sxhkd)|
|RandR | [xorg-xrandr](https://www.archlinux.org/packages/?name=xorg-xrandr)|
|Compositor | [Picom](https://github.com/yshui/picom)|
| Bars | [Polybar](https://github.com/polybar/polybar)|
|Terminal Emulator | [Kitty ](https://github.com/kovidgoyal/kitty)|
| Shell | Zsh|
| Music Player Server | [MPD](https://wiki.archlinux.org/index.php/Music_Player_Daemon)|
| MPD client (Cli) | [ncmpcpp](https://wiki.archlinux.org/index.php/Ncmpcpp)|
| MPD client (Gui) | [Ario](https://www.archlinux.org/packages/community/x86_64/ario/)|
| Lockscreen | [this](https://github.com/Unixado/betterlockscreen) fork of [betterlockscreen](https://github.com/pavanjadhaw/betterlockscreen)|
| Wallpaper setter for X | [Nitrogen](https://wiki.archlinux.org/index.php/Nitrogen) and [feh](https://wiki.archlinux.org/index.php/feh)|
| Dmenu replacement (Window switcher, application launcher, etc.) | [rofi](https://github.com/davatorium/rofi)|
| Audio visualizer | [Glava](https://github.com/jarcode-foss/glava)|
| File manager (Cli) | [ranger](https://github.com/ranger/ranger) | 
| File manager (Gui) | [Thunar](https://docs.xfce.org/xfce/thunar/start)|
| Document viewer | [Zathura](https://pwmt.org/projects/zathura/) |

## Fonts

Some fonts will need to be installed to achieve the same results as in the screenshots.<br/>
`Free Sans Regular`<br/>
`ttf-nerd-fonts-symbols`<br/>
`FiraCode Nerd Font`<br/>
`ttf-font-awesome`<br/>

* The default font used globally in GTK and qt5 applications as well as in the polybar bar is the `Free Sans Regular` font. This font could be found in the `gnu-free-fonts` package available in most distribution official repositories. 

* The terminal emulator (kitty) and Vim use the following fonts for text, symbols, icons and powerline glyphs: `ttf-nerd-fonts-symbols`and [FiraCode Nerd Font](https://github.com/ryanoasis/nerd-fonts/tree/master/patched-fonts/FiraCode).

* Polybar requires `ttf-font-awesome`to display bar glyphs.

## Icons 

The [papirus](https://github.com/PapirusDevelopmentTeam/papirus-icon-theme) icon theme is used in the screenshots. The color of "places" and folders have been changed using the [papirus folders](https://github.com/PapirusDevelopmentTeam/papirus-folders) script.