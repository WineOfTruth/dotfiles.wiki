
general:
| Key Binding  | Associated Action |
| ------------- | ------------- |
| super + return  | open terminal (kitty) |
| super + space  | run rofi as program launcher |
| super + alt + space | run rofi as window switcher | 
| super + escape | reload sxhkd configuration files |

bspwm:
| Key Binding  | Associated Action |
| ------------- | ------------- |
| super + alt + q | logout of Xorg (return to TTY) |
| super + alt + r | restart bspwm |
| super + w | close focused window | 
| super + shift + w | kill focused window |
| super + m | switch between monocle and tiled layouts |
| super + y | send the newest selected node to the newest preselected node|
| super + g | swap the focused node with the biggest window |

States & Flags:
| Key Bindings  | Associated Action |
| ------------- | ------------- |
| super + t | set window state to "tiled"|
| super + shift + t | set window state to "pseudo tiled" |
| super + s | set window state to "floating" |
| super + f | set window state to "fullscreen" | 
| super + ctrl + m | set node flag to "marked" | 
| super + ctrl + x | set node flag to "locked" |
| super + ctrl + y | set node flag to "sticky" |
| super + ctrl + z | set node flag to "private" |

Focusing, Swapping and Resizing: 
| Key Binding  | Associated Action |
| ------------- | ------------- |
| super + h | focus the node in the west direction |
| super + l | focus the node in the east direction |
| super + j | focus the node in the south direction |
| super + k | focus the node in the north direction |
| super + p | select multiple nodes in a workspace | 
| super + b | select the brother node in a workspace | 
| super + comma | focus the first selected node when multiple are selected | 
| super + period | focus the last selected node when multiple are selected | 
| super + (shift) +  c | cycle through next/(previous) windows in a workspace | 
| super + grave | focus the last node | 
| super + tab | focus the last workspace | 
| super + { |  focus the previous workspace | 
| super + } | focus the next workspace | 
| super + o | focus the older node in the focus history | 
| super + i | focus the newer node in the focus history | 
| super + r | rotate all windows clockwise by 90 degrees | 
| super + shift + (1,2,..,0) | focus or send window to the given workspace | 
| super + shift + r | rotate all windows counterclockwise by 90 degrees | 
| super + alt + shift + r | flip desktop (What is on the right/top moves to the left/bottom) | 
| super + (left, down, up, right) | move a floating window | 
| super + alt + (h, j, k, l) | expand a window by moving its side outward (Vim keys) | 
| super + alt + shift + (h, j, k, l) | contract a window by moving its side inward (Vim keys)|

Preselect: 
| Key Binding  | Associated Action |
| ------------- | ------------- |
| super + ctl + (h,j,k,l) | preselect the direction (Vim directions) | 
| super + ctl + (1,2,..,9) | preselect the ratio | 
| super + ctl + (shift) + space | cancel preselection for focused node (desktop) | 

gaps : 
| Key Binding  | Associated Action |
| ------------- | ------------- |
| super + shift + y | remove all gaps |
| super + shift + u | set gaps t 5 pixels | 
| super + shift + i | set gaps to 10 pixels | 
| super + shift + o | set gaps to 20 pixels | 
| super + minus | make the gaps smaller by 2 pixels | 
| super + equal | make the gaps larger by 2 pixels | 


Power: 
| Key Binding  | Associated Action |
| ------------- | ------------- |
| super + alt + 1 | lock the screen (dimblur mode) | 
| super + alt + 2 | lock and suspend (dimblur mode) | 
| super + alt + 3 | reboot | 
| super + alt + 4 | poweroff | 

Applications: 
| Key Binding  | Associated Action |
| ------------- | ------------- |
| super + alt + s | take a screenshot using gnome-screenshot | 
| super + alt + f | launch Firefox | 
| super + alt + m | launch Ario | 
| super + alt + t | launch thunar | 
| distract mode | super + alt + z | 