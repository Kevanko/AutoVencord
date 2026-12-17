# Phoenix native additions

These source patches target [Vencord-Phoenix 59b0607](https://github.com/Swagi-REDACTED/Vencord-Phoenix/tree/59b060718a2d0992782edc0775ca744d19f2870d) and [Sunbird 45cdc6a](https://github.com/sunbird-tools/sunbird/tree/45cdc6a2ecb9e0adf4d773c2c0f8f97695983559). Apply vencord.patch at the fork root. In native/phoenix/vendor/sunbird at the pinned revision apply the fork's native/phoenix/sunbird-settings.patch first, then sunbird.patch. Keep the upstream GPL and EUPL notices.

Build from native/phoenix in an x64 Visual Studio developer shell with LLVM on PATH, LIBCLANG_PATH set to its bin directory and Rust 1.100.1.

    cargo build --locked --profile dev-fast -p phoenix_mod_host
    cargo test --locked --profile dev-fast -p phoenix_mod_host --lib

    cargo build --locked --release -p phoenix_mod_loader
    cargo test --locked --release -p phoenix_mod_loader

- The loader delegates foreground shortcut activation to the official Discord launcher when the same Phoenix executable is running. Background starts leave that session hidden.
- ReadAllNotificationsButton mounts below Home. It selects distinct server IDs from the active profile, including servers without read-state records and invokes the client's server action. Direct messages are excluded.
- CallTimer shows elapsed call time in the user panel. Joining before startup is not covered.
- DisableCallIdle covers the local DM idle timeout only.
- RelationshipNotifier shows live removal notices including manual removals. It does not reconstruct changes while offline.

This is a local build. The upstream beta installer and repair action distribute upstream binaries only. Rebase and rebuild these patches for new versions. Do not copy a previous host DLL into an untested client version.
