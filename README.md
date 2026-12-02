# Church Studio releases

This repo is the **update channel for Church Studio**: the Church Control plugin and the Studio theme on OBS Studio 32.2.2 with DistroAV (NDI). It holds release files only, no code. Church Control checks it for new versions by itself.

**Looking for something to install on your own OBS?** Use the plugins that work with any OBS 31.1 or newer:
- [Studio UI](https://github.com/flyhighbarney/church-studio-ui): the calmer Church Studio interface and the Studio theme.
- [Studio Mixer](https://github.com/flyhighbarney/studio-mixer): the Sound Desk, a mixing desk with an Autopilot that mixes your band.

Each release carries these files:
- `ChurchStudio-Update-<version>.exe`: the plugin and the theme. Church Studio downloads it by itself and installs it when OBS closes.
- `manifest.json`: what Church Studio reads to find out whether a newer version is out.
- `SHA256SUMS.txt`: checksums. Church Studio checks the update's SHA-256 before running it.
- `church-studio-<version>-source.zip`: the source code of the plugin, the theme and the installer (GPL-2.0-or-later).

To install a version by hand, close OBS and run its `ChurchStudio-Update-<version>.exe`. That also goes back to an older version. The first install on a new PC uses the full Church Studio setup, which isn't published here.

Church Studio builds on [OBS Studio](https://obsproject.com) and [DistroAV](https://github.com/DistroAV/DistroAV), which are both GPL-2.0. It is not made or endorsed by the OBS Project or NDI.

Security problems: please report them privately, see [SECURITY.md](SECURITY.md).
