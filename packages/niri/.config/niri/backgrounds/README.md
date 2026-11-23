`adwaita-dark.png` is GNOME's official Adwaita Dark wallpaper, converted from
JPEG XL to PNG and resized/cropped to 2560×1600 for Swaybg compatibility.

Source: [GNOME gnome-backgrounds 49.0](https://github.com/GNOME/gnome-backgrounds/blob/49.0/backgrounds/adwaita-d.jxl).
Copyright: GNOME background contributors.
License: [CC BY-SA 3.0 US](https://creativecommons.org/licenses/by-sa/3.0/us/),
as declared in [upstream COPYING](https://github.com/GNOME/gnome-backgrounds/blob/49.0/COPYING).

`tubes-d.png` is the active wallpaper (Niri through Swaybg, and the Swaylock
lock screen). It is `tubes-d.jxl` converted to 8-bit PNG and center-cropped to
3840×2160, because Swaybg and Swaylock have no JPEG XL loader here. Regenerate it with:

    magick tubes-d.jxl -depth 8 -gravity center -crop 4096x2304+0+0 +repage -resize 3840x2160 -strip tubes-d.png
