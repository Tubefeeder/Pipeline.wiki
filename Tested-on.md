<!-- This page is free to edit by everyone, so please add your distribution to the list if you got Tubefeeder working.

You may also add some instructions if installing was not trivial (e.g. installation of other packages).
Do not put in install instructions already mentioned in this wikis [installation page](https://github.com/Schmiddiii/Tubefeeder/wiki/Installation). -->

Even if your distribution is not listed right here, it might still work.

## Manjaro

* Phosh
    * Beta 5
* Plasma
    * Beta 2: `libhandy` must be installed manually: `sudo pacman -S libhandy`

## Arch Linux Arm

* Phosh
    * 2021/02/14

## PostmarketOS / Alpine

* Phosh
    * 2021/06/07 (OnePlus 6)

### Build instructions

These instructions are for native building on device.

Install dependencies:
```bash
sudo apk add git cargo glib glib-dev cairo-dev pango-dev atk-dev gdk-pixbuf-dev gtk+3.0-dev libhandy1-dev mpv youtube-dl
```

Clone the repo and build:
```bash
git clone https://github.com/Schmiddiii/Tubefeeder
cd Tubefeeder

cargo build --release
```