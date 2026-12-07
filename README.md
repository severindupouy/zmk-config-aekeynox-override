# Ækeynox user config

Template for your own Ækeynox configuration, built on the alpha releases of [bitxikeria/zmk-config-aekeynox](https://github.com/bitxikeria/zmk-config-aekeynox): an unofficial fork running the release process proposed in [OneDeadKey/zmk-config-aekeynox#180](https://github.com/OneDeadKey/zmk-config-aekeynox/issues/180).

Create your config repo with **Use this template** (suggested name: `zmk-config-aekeynox-override`), then:

- set your options in `config/settings.h`;
- list your keyboards in `build.yaml`;
- choose the Ækeynox version with `revision:` in `config/west.yml`.

On each push to `main`, GitHub Actions builds the firmware and publishes it on the **Releases** page: `<repo>-<commit>.zip`.

A `revision:` tag fixes Ækeynox, not its dependencies (`zmk`, `zmk-behavior-dead-key`, `zmk-behavior-mod-hold`, `temper-zmk-config`), which follow their `aekeynox` branch: building the same tag later can produce a different firmware if one of them changed.
To rebuild a release identically, use the commits listed in its `manifest.lock.yml`.
