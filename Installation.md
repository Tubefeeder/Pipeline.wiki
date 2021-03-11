# Prerequisites (on your computer)
* [Docker](https://www.docker.com/)
* [Cross](https://github.com/japaric/rust-cross)

# Prerequisites (on your Pinephone)
* [mpv](https://mpv.io/)
* [youtube-dl](https://youtube-dl.org/) (will most of the time be installed with mpv)

# Installation on the Pinephone
## Compilation
* Clone this repository, `cd` into it
* Run `docker build -t tubefeeder docker/` (this may take a long time)
* Run `cross build --target=aarch64-unknown-linux-gnu` (this may also take a long time)

## Installing on the Pinephone (automated way)
* Enable [ssh](https://www.ssh.com/ssh/) on the Pinephone, usually by running `sudo systemctl start sshd`
* Run `chmod +x ./tools/install.sh`
* Run `./tools/install.sh {user} {ip}`, replace `{user}` with the user on the Pinephone (e.g. `manjaro`) and `{ip}` with the ip address of the device (usually starting with `192.168.` 

## Installing on the Pinephone (manual way)
* Enable [ssh](https://www.ssh.com/ssh/) on the Pinephone, usually by running `sudo systemctl start sshd`
* Copy the compiled binary to the Pinephone (e.g. `scp target/aarch64-unknown-linux-gnu/debug/tubefeeder {user}@192.168.123.456:~/.local/bin`, replace `{user}@192.168.123.456` with the user and ip of your device)
* Optional but highly encouraged:
    * Change `{user}` in the `tubefeeder.desktop` file to the user of your pinephone 
    * Copy the .desktop file (e.g. `scp tubefeeder.desktop {user}@192.168.123.456:~/.local/share/applications`)