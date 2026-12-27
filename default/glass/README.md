# Glass Theme
This stylesheet uses the cPanel Glass theme. It is a minimal light theme, with not much to it.

# Installation, and customization
Aside from the main installation instructions, this theme requires a special configuration to work properly.  
FontAwesome icons are used in it, so you need to add them to your code.  
Add this to your header advertising area:
```html
<script src="https://kit.fontawesome.com/8b2e8e690f.js" crossorigin="anonymous"></script>
```
You may elect to replace our link with [your own kit's](https://fontawesome.com/kits), provided you use FontAwesome 5.x.

## Why are there two icon_spritemap files, and what do they do?
``icon_spritemap.css`` is the default stylesheet for Glass and imports [jupiter-icons](../jupiter-icons).

``icon_spritemap_paperlantern.css`` is kept as an optional alternative if you want the local Paper Lantern icon sprites instead.

Basic icon positioning is provided in the CSS files.

# Credits
[Anyx](https://github.com/4yx) and [Spooky Kipper](https://github.com/SpookyKipper) for modifying the theme to work with VistaPanel.

[creatort](https://github.com/creatort) and [iFastNet's cPanel Demo](https://sv4.byethost4.org:2083/login/?user=demobye&pass=password) for providing the files required.
