## Installation
```bash
git clone https://github.com/baskerville/bspwm.git
git clone https://github.com/baskerville/sxhkd.git

yay -S libxcb xcb-util xcb-util-keysyms xcb-util-wm

cd bspwm
make
sudo make install

## Now same for sxhkd
cd sxhkd
make
sudo make install
```

## Copying config
```bash
cp sxhkd/examples/background_shell sxhkdrc ~/.config/sxhkd/
cp bspwm/examples/bspwmrc ~/.config/bspwm/
```

## config for sxhkd looks like this
```
# Reload functions
super + Escape
	"$XDG_CONFIG_HOME"/sxhkd/functions

super + Enter
    termite

super + f
    firefox-developer-edition
```

This did not work.
