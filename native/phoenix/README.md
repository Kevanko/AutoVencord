# Phoenix native additions

These source patches target [Vencord-Phoenix 59b0607](https://github.com/Swagi-REDACTED/Vencord-Phoenix/tree/59b060718a2d0992782edc0775ca744d19f2870d) and [Sunbird 45cdc6a](https://github.com/sunbird-tools/sunbird/tree/45cdc6a2ecb9e0adf4d773c2c0f8f97695983559). Apply vencord.patch at the fork root. In native/phoenix/vendor/sunbird at the pinned revision apply the fork's native/phoenix/sunbird-settings.patch first, then sunbird.patch. Keep the upstream GPL and EUPL notices.

Build from native/phoenix in an x64 Visual Studio developer shell with LLVM on PATH, LIBCLANG_PATH set to its bin directory and Rust 1.100.1.

    cargo build --locked --profile dev-fast -p phoenix_mod_host --features native-only
    cargo test --locked --profile dev-fast -p phoenix_mod_host --features native-only --lib
    cargo build --locked --release -p phoenix_compatibility --features native-only

    cargo build --locked --release -p phoenix_mod_loader
    cargo test --locked --release -p phoenix_mod_loader

- For Stable 2.0.101989 the native-only host and scanner exclude PhoenixSwitcher. Pair the scanner and host hashes in launch.json with nativeOnlyExecutable set to the tested Discord executable SHA-256. A changed executable falls back to stock Discord. The previous configuration must be backed up before local installation.
- GPUI and settings row fallbacks reference [SunBirdnuZa a19bba2](https://github.com/MManuZa/SunBirdnuZa/commit/a19bba2098cde861dd96a285c0461a647311a606). The sidebar handler must follow a page write. Message painting, foreground color, pending delete and forced redraw are unavailable on this build.
- The loader restores and verifies the existing window before using the official launcher. Background launches keep a running session hidden.
- FakeNitro rewrites outgoing media only for a confirmed free active account with the corresponding bypass enabled. Partial profile updates preserve known subscription status.
- ReadAllNotificationsButton mounts below Home. It selects distinct server IDs from the active profile, including servers without read-state records and invokes the client's server action. Direct messages are excluded.
- CallTimer shows elapsed call time in the user panel. Joining before startup is not covered.
- DisableCallIdle covers the local DM idle timeout only.
- RelationshipNotifier shows live removal notices including manual removals. It does not reconstruct changes while offline.

This is a local build. The upstream beta installer and repair action distribute upstream binaries only. Rebase and rebuild these patches for new versions. Do not copy a previous host DLL into an untested client version.
