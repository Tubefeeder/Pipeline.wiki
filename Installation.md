# Prerequisites (on your Pinephone)
* [mpv](https://mpv.io/)
* [youtube-dl](https://youtube-dl.org/) (will often be installed with mpv)

# Installation with AppImage
Note: This method can be significantly slower to open on the Pinephone.
It is recommended for testing the application.

Download the AppImage from the [releases](https://github.com/Schmiddiii/Tubefeeder/releases) tab to your Pinephone.
I recommend the usage of [appimaged](https://github.com/probonopd/go-appimage) to integrate the application to your 
environment.

# Alternative: Getting the binary
## Downloading the binary

* Download the newest binary in the `Releases` tab of Github
* Download `tubefeeder.desktop`, `tubefeeder.png` `tools/install.sh`, put these in the same folder as the downloaded binary
* Jump to the section `Automated installation`

## Compiling the binary
Note: This method of installation is recommended, if you want the newest features and have experience in compiling.

### Prerequisites (on your computer)
* [Docker](https://www.docker.com/)
* [Cross](https://github.com/japaric/rust-cross)

### Compilation
* Clone this repository, `cd` into it
* Run `docker build -t tubefeeder docker/` (this may take a long time)
* Run `cross build --target=aarch64-unknown-linux-gnu` (this may also take a long time)


# Installation on the Pinephone
## Automated installation
* Enable [ssh](https://www.ssh.com/ssh/) on the Pinephone, usually by running `sudo systemctl start sshd`
* Run `chmod +x ./tools/install.sh`
* Run `./tools/install.sh {user} {ip}`, replace `{user}` with the user on the Pinephone (e.g. `manjaro`) and `{ip}` with the ip address of the device (usually starting with `192.168.`)

## Manual installation
* Enable [ssh](https://www.ssh.com/ssh/) on the Pinephone, usually by running `sudo systemctl start sshd`
* Copy the compiled binary to the Pinephone (e.g. `scp target/aarch64-unknown-linux-gnu/debug/tubefeeder {user}@{ip}:~/.local/bin/tubefeeder`, replace `{user}@{ip}` with the user and ip of your device, create any directories if any errors happen)
* Optional but highly encouraged:
    * Change `{user}` in the `tubefeeder.desktop` file to the user of your pinephone 
    * Copy the .desktop file (e.g. `scp tubefeeder.desktop {user}@{ip}:~/.local/share/applications`)
    * Copy the .png file (e.g. `scp tubefeeder.png {user}@{ip}:~/.local/share/icons`)