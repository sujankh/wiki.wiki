Based on: [http://zork.net/~st/jottings/gnome-i3.html](http://zork.net/~st/jottings/gnome-i3.html)


Ctrl + Space Issue on emacs: https://askubuntu.com/questions/463686/the-ctrl-space-does-not-set-mark-in-emacs
Turns out Ctrl+space is by default used to change Input language.

For an entry in Login window:
Create `/usr/share/xsessions/i3-with-gnome.desktop` with the following content. You don't need the `.xsession` file once you create this.

```
[Desktop Entry]
Name=i3GNOME
Comment=This session logs you into GNOME
Exec=gnome-session --session=gnome-plus-i3 --disable-acceleration-check
Type=Application
Keywords=tiling;gnome
```

`gnome-plus-i3` is the `.session` file described in the gnome-i3 blog above. However modify it to this:
```
[GNOME Session]
Name=GNOME + i3
RequiredComponents=i3;gnome-flashback-services;
```

I've been having this issue where `nautilus` launches once you're logged in: Use `gsettings set org.gnome.desktop.background show-desktop-icons false`

Launch any needed `gnome` settings tool from the command line with `gnome-...`