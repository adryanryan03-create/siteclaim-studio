# SiteClaim Studio

Web front-end for the SiteClaim Intelligent Contract on GenLayer StudioNet:
challenge-response website ownership proof (deterministic token, same-host
rule, 30-day expiry, public re-verification).

## Core workflow (runs in the browser)

1. Connect a browser wallet on StudioNet, or use the free StudioNet demo
   wallet generated and stored only in the browser's local storage. The app
   requests free test GEN from the Studio faucet (`sim_fundAccount`).
2. Enter a website URL and organisation name, then **Register claim**. The app
   sends `register_claim`, waits until the new claim appears in contract
   state, and displays the issued token with copy-ready `proof.txt` content.
3. Publish that exact token on the claimed host, enter the proof URL, then
   **Verify published token**. The app enforces the same-host rule before
   sending `verify_claim`, waits for `check_count` to increase, and renders
   the resulting status plus the latest consensus check (token found,
   identity match, result, finding).
4. Use **Re-verify existing claim** for a VERIFIED claim; a missing token
   flips it to REVOKED on-chain, while a still-valid token extends expiry.

**Every status shown is read live from contract state**
(`get_claim` / `list_claims` via genlayer-js against StudioNet) — nothing
is hardcoded. The contract itself reports EXPIRED once `expires_at` passes
and stores REVOKED when re-verification finds the token gone. Unknown claim
ids revert in the contract and render as NOT FOUND (try claim `999` in the
lookup box).

Live seed: claim 0, PriceGuard Studio site, proof at its `/proof.txt`.

- App: https://adryanryan03-create.github.io/siteclaim-studio/
- Contract: `0x3f9FA1D32809C8e8B7203A3b05A0D7350B00f028`
- Explorer: https://explorer-studio.genlayer.com/address/0x3f9FA1D32809C8e8B7203A3b05A0D7350B00f028
- Contract source: https://github.com/adryanryan03-create/siteclaim-genlayer
- App source: https://github.com/adryanryan03-create/siteclaim-studio
