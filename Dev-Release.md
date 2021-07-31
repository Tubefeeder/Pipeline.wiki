# Things to do when publishing a new release

- Update `Cargo.toml`: version
- Update version in about page, `src/gui/header_bar.rs`
- Update `packaging/de.schmidhuberj.tubefeeder.appdata.xml`: releases with description
- Build AppImage
- Validate AppImage
- Github release
- Update flathub `cargo-sources.json`
- Update flathub `de.schmidhuberj.tubefeeder.json` module tubefeeder with released tar.gz and sha256
- Validate flatpak
