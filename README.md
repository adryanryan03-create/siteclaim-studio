# SiteClaim Studio

Web front-end for the SiteClaim Intelligent Contract on GenLayer StudioNet:
challenge-response website ownership proof (deterministic token, same-host
rule, 30-day expiry, public re-verification).

**Every status shown is read live from contract state when the page loads**
(`get_claim` / `list_claims` via genlayer-js against StudioNet) — nothing
is hardcoded. The contract itself reports EXPIRED once `expires_at` passes
and stores REVOKED when re-verification finds the token gone, so the page
reflects expiry and revocation exactly as stored on-chain. Unknown claim
ids revert in the contract and render as NOT FOUND (try claim `999` in the
lookup box). Each read shows the claim id, site, token, claimant,
verified/expiry timestamps and the time the state was read.

Live seed: claim 0, PriceGuard Studio site, proof at its `/proof.txt`.

- App: https://adryanryan03-create.github.io/siteclaim-studio/
- Contract: `0x3f9FA1D32809C8e8B7203A3b05A0D7350B00f028`
- Explorer: https://explorer-studio.genlayer.com/address/0x3f9FA1D32809C8e8B7203A3b05A0D7350B00f028
- Source: https://github.com/adryanryan03-create/siteclaim-genlayer
