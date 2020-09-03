# Programs & Dependencies

### Operating System

This setup could be reproduced on any GNU/Linux distribution using Systemd.
It could however not be could not be fully reproduced on macOs or Bsd systems. 

### Programs 

##### Program dependencies

Windowing System : X11<br/>
Window Manager : [Bspwm ](https://github.com/baskerville/bspwm)<br/>
Hotkey daemon : [Sxhkd](https://wiki.archlinux.org/index.php/Sxhkd)<br/>
Compositor : [Picom](https://github.com/yshui/picom)<br/>
Top Bar : [Polybar](https://github.com/polybar/polybar)<br/>
Terminal Emulator : [Kitty ](https://github.com/kovidgoyal/kitty)<br/>
Shell : Zsh<br/>
Music Player Server : [MPD](https://wiki.archlinux.org/index.php/Music_Player_Daemon)<br/>
MPD client : [ncmpcpp](https://wiki.archlinux.org/index.php/Ncmpcpp)<br/>
Lockscreen : [this](https://github.com/Unixado/betterlockscreen) fork of [betterlockscreen](https://github.com/pavanjadhaw/betterlockscreen)<br/>
Wallpaper setter for X : [Nitrogen](https://wiki.archlinux.org/index.php/Nitrogen) and [feh](https://wiki.archlinux.org/index.php/feh)<br/>
Dmenu replacement (Window switcher, application launcher, etc.) : [rofi](https://github.com/davatorium/rofi)<br/>

#### Nice to have programs on any system

Audio visualizer : [Glava](https://github.com/jarcode-foss/glava) <br/>
Process Manager : Htop <br/>
System information tool: [neofetch](https://github.com/dylanaraps/neofetch)

### Font dependencies

Some fonts will need to be installed to achieve the same results as in the screenshots.

* The default font used globally in GTK and qt5 applications as well as in the polybar bar is the `Free Sans Regular` font. This font could be found in the `gnu-free-fonts` package available in most distribution official repositories. 

* The terminal emulator (kitty) uses the following fonts for symbols and text respectively : `ttf-nerd-fonts-symbols`and [Meslo Nerd Font](https://github.com/ryanoasis/nerd-fonts/tree/master/patched-fonts/Meslo).

* Polybar requires `ttf-font-awesome`to display bar glyphs.

