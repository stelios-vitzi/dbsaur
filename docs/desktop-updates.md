# Desktop updates

Signed release builds check GitHub's latest published release on every launch,
without blocking the workspace. The update bar also provides a manual check,
download progress, retry after failure, and **Install and restart**. Installation
requires confirmation; save your work first. **Later** postpones the update until
you check again or reopen the app. Offline checks leave the workspace usable.

Windows NSIS installations, macOS app bundles, and Linux AppImages support this
flow. Windows setup asks whether to install for the current user (without
elevation) or all users (with administrator permission). Updates preserve that
scope; all-users updates and uninstalling require elevation. Local builds
have updates disabled unless configured with a signing key.

Releases provide Windows setup `.exe`, Linux `.deb`, `.rpm`, and portable
`.AppImage` packages, and a universal macOS `.dmg`. The macOS `.app.tar.gz`, signatures,
and `latest.json` remain release assets for the updater; users should use the
five direct download links at the top of the release notes for manual installs.
SHA-256 manifests and license notices are also retained.

DEB and RPM installations should be updated manually by installing the newer
package with APT or DNF. The Linux updater manifest continues to target AppImage;
automatic updates of DEB/RPM installations are not configured or verified.

MSI and standalone Windows executables are no longer published.
Before switching from an existing MSI installation, uninstall it and install the
NSIS setup executable manually. Remove existing DEB/RPM installations with their
package manager before switching to AppImage. This format migration has not been
verified as an automatic update path. Local builds can still explicitly request
alternative formats with `cargo xtask build --bundles <format>`.

## Maintainer setup

### Operating-system trust

Updater signatures verify updates inside DBsaur. Authenticode establishes a
Windows publisher identity, and Developer ID signing and notarization establish
trust for macOS Gatekeeper. By default, releases build unsigned Windows installers
and ad-hoc signed macOS apps. Windows can show a SmartScreen warning, and macOS
may require approval in Privacy & Security. The release download notes report
the signing mode for both platforms.

Set the repository variable `MACOS_CODE_SIGNING` to `true` to opt in to Developer
ID signing and notarization. Configure these Actions secrets:

- `APPLE_CERTIFICATE`: base64-encoded Developer ID Application `.p12`.
- `APPLE_CERTIFICATE_PASSWORD`: its export password.
- `APPLE_SIGNING_IDENTITY`: the full Developer ID Application identity.
- `APPLE_ID`, `APPLE_PASSWORD` (an app-specific password), and `APPLE_TEAM_ID`
  for notarization.

Set the repository variable `WINDOWS_CODE_SIGNING` to `true` to opt in to
Authenticode signing. Configure these Actions secrets:

- `WINDOWS_CERTIFICATE`: base64-encoded signing `.pfx`, with its private key.
- `WINDOWS_CERTIFICATE_PASSWORD`: its export password.

For Windows signing, set repository variable `WINDOWS_TIMESTAMP_URL` to the timestamp endpoint
provided by your certificate authority. Tauri signs the application and NSIS
installer during bundling, before updater signatures and checksums are generated.
The Windows opt-in verifies both Windows signatures. The macOS opt-in runs
codesign, Gatekeeper, and stapler validation. Credentials must support unattended
signing; a hardware-backed or hosted signing service may require a different
Windows signing command. These paths need hosted validation with real identities.
See Tauri's [macOS signing](https://v2.tauri.app/distribute/sign/macos/) and
[Windows signing](https://v2.tauri.app/distribute/sign/windows/) instructions.

For direct Windows downloads, sign the application and installer with a trusted
code-signing identity and timestamp the signatures. SmartScreen can still warn
on new signed files while reputation builds; EV certificates no longer grant an
automatic bypass. Microsoft documents Store distribution as a way to avoid these
warnings. There is no installer flag that guarantees suppression. See
[Microsoft's SmartScreen guidance](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation).
macOS distribution without Gatekeeper warnings requires Developer ID signing and
Apple notarization. These OS signing services are not configured by the updater
key settings below.

See the [Windows installer notes](../src-tauri/windows/README.md) for the scope
implementation, icon generation, and manual installer verification.

### Updater signing

Generate a persistent signing key with the Tauri CLI, outside this repository:

```sh
cargo tauri signer generate -w /secure/location/dbsaur-updater.key
```

Keep a secure backup. Releases are built by the private `desktop-builder` repository.
Configure there:

- `TAURI_UPDATER_PUBLIC_KEY` in `release-dbsaur.yml`: the contents of the generated `.pub` file.
- Secret `DBSAUR_TAURI_SIGNING_PRIVATE_KEY`: the contents of the private key file.
- Secret `DBSAUR_TAURI_SIGNING_PRIVATE_KEY_PASSWORD`: its password, if it has one.

Never commit the private key or paste it into issues or logs. Keep the public key
stable: changing it prevents existing installations from trusting new updates.
The workflow embeds the public key in release builds and signs native updater
artifacts. The release stops before any build when the private key is missing.

The release job combines signed assets into `latest.json`, with Windows x64
and Linux x64. macOS packages are paused. The app reads
`https://github.com/stelios-vitzi/dbsaur/releases/latest/download/latest.json`.
Only newer versions are offered; draft releases are not offered. Manually
published releases need the same complete manifest and correctly signed assets.
A release starts when a version tag matching `v<major>.<minor>.<patch>` is pushed, for
example `git tag v0.4.0` followed by `git push origin v0.4.0`. The tagged commit must be on
`main` and contain `.github/workflows/release.yml`, which needs the secret `BUILDER_TOKEN`:
a fine-grained token for `desktop-builder` only, with *Actions: read and write*. Tests,
dependency audits, and the disposable database integration must pass before publication.
The installer version is the version in the tag.

Install the first release containing this updater manually. Older DBsaur
installations cannot discover updates until they have the updater code. Verify
an actual update from one signed release to a newer signed release on each OS;
unit tests and compilation do not exercise installer permissions or replacement.

Local native builds keep updates disabled by default. To test signed bundles,
provide the signing environment variables and a Tauri configuration override
containing `bundle.createUpdaterArtifacts: true` and `plugins.updater.pubkey`;
pass the override through `cargo xtask build --config <file>`. Keep generated
key material outside the repository.
