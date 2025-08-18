# i3-resize

## A short python script for resizing i3 windows.

The current i3 resize commands let you grow and shrink
in a specified direction, but there is no functionality
to do something along the lines of:

> Grow to the right, if we can't, shrink to the left

This script adds that. Simply add it to your i3 config
and pass in the arguments, there is support for forks
with gaps as well.

Example:

```
bindsym $mod+Control+h exec python $CONFIG/i3/dynamic_resize.py -d left  -g 5 0
bindsym $mod+Control+l exec python $CONFIG/i3/dynamic_resize.py -d right -g 5 0
bindsym $mod+Control+k exec python $CONFIG/i3/dynamic_resize.py -d up    -g 5 0
bindsym $mod+Control+j exec python $CONFIG/i3/dynamic_resize.py -d down  -g 5 0
```

Demo Video:
![Demo](./demo.gif)
