# Future

A light GTK 3 and GTK 4 theme: light blue surfaces, slate text, and thin lines of light on whatever is on, open or in focus.

![The widgets of the theme](preview.png)

## Install

```sh
git clone https://github.com/QuantxAmpere/Future-gtk-theme ~/.local/share/themes/Future
gsettings set org.gnome.desktop.interface gtk-theme Future
```

The folder has to be called `Future`, because that is the name of the theme.

libadwaita programs ignore the theme name. For those, put this line into `~/.config/gtk-4.0/gtk.css`, with your own home directory:

```css
@import url("file:///home/YOU/.local/share/themes/Future/gtk-4.0/gtk.css");
```

`index.theme` also names an icon theme `Future`, which is not part of this repository. Any other icon theme works.

## Files

| File | Content |
| --- | --- |
| `gtk-3.0/gtk.css`, `gtk-4.0/gtk.css` | The theme itself. Make changes here. |
| `gtk-3.0/base.css`, `gtk-4.0/base.css`, `gtk-4.0/base-tweaks.css`, `assets/`, `gtk-3.0/thumbnail.png` | Unchanged files from adw-gtk3; some have a new name. |

## Credits and license

Based on [adw-gtk3](https://github.com/lassekongo83/adw-gtk3) by lassekongo83 and contributors, the port of the libadwaita theme to GTK 3.
Like adw-gtk3, this theme is under the [LGPL 2.1](LICENSE).
