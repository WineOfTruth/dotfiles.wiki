The top and bottom bars were configured in a minimal way to only contain essentials and be distraction free. 


<p align="center">
  <img src="https://github.com/Unixado/dotfiles/blob/master/.config/SetupScreenShots/PolybarScreenshot.png">
</p>

## Workspaces

The left of the bar displays workspaces configured in `$HOME/.config/bspwm/bspwmrc`; in our case 10 workspaces have been defined, each containing a set of window rules. The user can move to different workspaces by scrolling on the worspace section of the bar.<br/>

Workspaces can be in one of the following 3 states: <img align="right" src="https://github.com/Unixado/dotfiles/blob/master/.config/SetupScreenShots/PolybarWorkspaces.png"> 
  
1. Empty (No windows open) - left glyph
2. Occupied (One or more windows open) - center glyph
3. Focused (Current open workspace) - right glyph 

Workspaces can only be in one state at a time. If a workspace is "Focused" and "Empty", it will have a "Focused" state. The same is also true for "Occupied" and "Focused" workspaces. 

## Window title

The center of the bar displays the title of focused window. retrieve X window titles is done using [xtitle](https://github.com/baskerville/xtitle).<br/>
For example, a Vim instance editing the `$HOME/.config/bspwm/bspwmrc`file will display the following:
<p align="center">
  <img src="https://github.com/Unixado/dotfiles/blob/master/.config/SetupScreenShots/Xtitle.png">
</p>

## Time and Date

The time and date is displayed on far right of the bar in a 24 hour `HH:MM` format and `YY/MM/DD` format respectively. They are seperated by a seperator for clarity.
<p align="center">
  <img src="https://github.com/Unixado/dotfiles/blob/master/.config/SetupScreenShots/TimeandDatePolybar.png">
</p>

## Battery 

The battery percentage is showed on the right of the bar right next to the time and date. The text will be Green when the battery is in a "Charging" state. The text will have the same color as other bar texts when the battery is in "Full" or "Discharging" states.
| Charging  | Discharging |
| ------------- | ------------- |
|<img align="center" src="https://github.com/Unixado/dotfiles/blob/master/.config/SetupScreenShots/PolybarBatteryCharging.png">|<img align="center" src="https://github.com/Unixado/dotfiles/blob/master/.config/SetupScreenShots/PolybarBatteryDischarging.png">

## Keyboard layout

The Keyboard layout is shown on the right of the bar, next to the battery indicator and the volume indicator. A us keyboard layout will be shown as such: <img src="https://github.com/Unixado/dotfiles/blob/master/.config/SetupScreenShots/PolybarKeyboardLayout.png">

## Audio Volume indicator

The audio volume is shown on the right of the bar, next to the keyboard layout indicator. It shows the volume of the device that is output by [ALSA](https://www.alsa-project.org/wiki/Main_Page) (Advanced Linux Sound Architecture). The indicator will turn Red when the system audio is muted. Scrolling on the volume bar will increase/decrease the volume and clicking on the bar will mute/unmute the system audio.

| ALSA Volume Indicator  | ALSA Muted Audio |
| ------------- | ------------- |
|<img align="center" src="https://github.com/Unixado/dotfiles/blob/master/.config/SetupScreenShots/PolybarAudioVolume.png">|<img align="center" src="https://github.com/Unixado/dotfiles/blob/master/.config/SetupScreenShots/PolybarAudioVolumeMute.png">
