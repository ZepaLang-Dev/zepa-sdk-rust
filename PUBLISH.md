# Publish zepa-sdk 0.3.0 to crates.io

Owner-gated (Smith) for future releases: crates.io account + API token. 0.3.0 was published on crates.io on 2026-12-31 from repo main
(the `zepa-sdk` name was claimed at 0.2.0). Steps 1–3 are already done if the account/token
from the 0.2.0 publish still exist — verify, don't recreate blindly.

1. Smith: sign in at https://crates.io with GitHub, verify email.
2. Smith: Account Settings → API Tokens → New Token, scope
   `publish-new` + `publish-update`, name `zepa-sdk-publish`.
   Never paste the token in chat.
3. Add it as GitHub Actions secret `CARGO_REGISTRY_TOKEN` in
   `ZepaLang-Dev/zepa-sdk-rust` (Settings → Secrets → Actions).
4. Repo main already carries 0.3.0; push any pending doc fixes via
   Browser web UI and confirm CI green (fmt/clippy/test).
5. Run Actions → "Publish to crates.io" (workflow_dispatch), or locally
   `cargo publish --dry-run` then `cargo publish`.
6. Verify https://crates.io/crates/zepa-sdk shows 0.3.0, docs.rs builds,
   then delete/rotate the token if desired and tag `v0.3.0`.
