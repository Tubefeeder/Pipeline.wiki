# Prerequisites (on your computer)
* [Docker](https://www.docker.com/)
* [Cross](https://github.com/japaric/rust-cross)

# Prerequisites (on your Pinephone)
* [mpv](https://mpv.io/)
* [youtube-dl](https://youtube-dl.org/) (will most of the time be installed with mpv)

# Installation on the Pinephone
* Clone this repository, `cd` into it
* Run `docker build -t tubefeeder docker/` (this may take a long time)
* Run `cross build --target=aarch64-unknown-linux-gnu` (this may also take a long time)
* Copy the compiled binary to the Pinephone (e.g. `scp target/aarch64-unknown-linux-gnu/debug/tubefeeder manjaro@192.168.123.456:~/.local/bin`, replace `manjaro@192.168.123.456` with the user and ip of your device)
* Optional but highly encouraged:
    * Change `manjaro` in the `tubefeeder.desktop` file to the user of your pinephone 
    * Copy the .desktop file (e.g. `scp tubefeeder.desktop manjaro@192.168.123.456:~/.local/share/applications`)