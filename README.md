# kamu-qz-tray

Installers of [QZ Tray](https://github.com/qzind/tray) for the Kotisivukamu
shop admin: the unmodified upstream source (the tag in `TRAY_VERSION`),
built with our certificate as the one it trusts. With it installed, the
dashboard prints shipping labels straight to the chosen printer. The tray
asks once per workstation whether to allow the site ("Remember this
decision", "Allow"); a stock QZ Tray would show an untrusted-site prompt
that cannot be remembered.

QZ Tray is LGPL 2.1 (QZ Industries, LLC); `LICENSE.txt` is upstream's, with
the licenses of its bundled libraries, and each installer carries the same
file. Nothing in its source is changed here; the build only adds
`certs/kotisivukamu-qz.crt`, which is upstream's documented way to use your
own root certificate. Each release also attaches the upstream source archive
it was built from.

## How trust works

- `certs/kotisivukamu-qz.crt` is a self-signed certificate (public, safe to
  commit). The build bundles it as `override.crt`, the trusted root. The
  build also passes `whitelist.use`, which should pre-allow it, but the
  2.3.0 macOS package came out without a `whitelist` folder, so expect the
  one-time prompt.
- The matching private key is **not** in this repo. It lives only in the
  `QZ_SIGNING_KEY` secret of the kotisivukamu API, which signs each print
  request for a signed-in member of a shop team.
- Replacing the certificate means a new installer on every workstation.
  The current one is valid until 2056.

## Building

- Manual run of the `build` workflow: installers as workflow artifacts.
- Pushing a tag `v<tray version>-<n>` (for example `v2.3.0-1`): the same
  build, published as a GitHub release.

Outputs: `kotisivukamu-qz-tray-windows-x86_64.exe`,
`kotisivukamu-qz-tray-macos-aarch64.pkg`,
`kotisivukamu-qz-tray-macos-x86_64.pkg`.

The installers are not code signed. Windows shows a SmartScreen warning
("More info" then "Run anyway"); on macOS open the package with a right
click and "Open".

## New upstream version

Change `TRAY_VERSION` to the new tag, run the workflow manually, install
and test one build, then tag.
