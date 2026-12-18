# Goomovil Connect

Goomovil Connect is a customized remote desktop
and technical assistance client based on RustDesk.

Maintained by Codesis S.L. (Goomovil).

Website: https://goomovil.net
Privacy information: https://goomovil.net/legal.html

## License

GNU AGPL-3.0. See LICENCE.

Original project:
https://github.com/rustdesk/rustdesk

## Supported platforms

- Windows x64
- macOS Apple Silicon

## Build information

Windows builds use the Goomovil GitHub Actions
workflows and the original RustDesk submodule,
with the customization patch included in
goomovil/patches/hbb-common.patch.

Remote assistance must be authorized by the
device owner or an authorized administrator.

## Code signing

The macOS distribution has been signed and
notarized by Apple.

Windows code signing is currently pending.
