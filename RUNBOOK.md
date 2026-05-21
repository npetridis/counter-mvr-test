# Runbook — `@tokenfactory/hello` MVR rehearsal

A linear, copy-pasteable sequence for deploying the `counter` package to Sui
mainnet and registering it as `@tokenfactory/hello` in MVR. The goal is to
exercise every script in your `sui-mvr-linking-playbook.md` end-to-end against
a throwaway target so the same scripts can be run with confidence for the
Securitize deployment.

> **Two points of no return** — both clearly marked below:
> - **PNR-1:** mainnet publish (the package address is then permanent)
> - **PNR-2:** `move_registry::assign_package` (the `@tokenfactory/hello`
>   binding is then permanent and the slot is consumed forever)

---

## Resolved values

| Key                       | Value                                                                |
| ------------------------- | -------------------------------------------------------------------- |
| MVR name                  | `@tokenfactory/hello`                                                |
| Deployer / SuiNS owner    | `0x4ad3bce3e3b2e4ebac53caccb277750a89d47a55d981e80fac1e57efc641fbdd` |
| SuiNS NFT object ID       | `0xb051a12e26fc97913d8ea91f1cba1b109a36757cf5534de5931314481f0954ef` |
| SuiNS registry package    | `0xd22b24490e0bae52676651b4f56660a5ff8022a2576e0089f79b3c88d44e08f0` |
| Mainnet balance (preflight) | 26.22 SUI                                                          |

Full machine-readable form: `config.json`.

---

## Phase 0 — Pre-flight (5 min)

```sh
# 0.1 — Sui CLI version (anything >= 1.40 is fine; check Sui release notes if older)
sui --version

# 0.2 — Confirm active env *and* address match config.json
sui client active-env
sui client active-address
# Expected: mainnet, 0x4ad3bce3e3b2e4ebac53caccb277750a89d47a55d981e80fac1e57efc641fbdd

# 0.3 — If active address is wrong, switch it (no key import needed if already in keystore)
sui client switch --address 0x4ad3bce3e3b2e4ebac53caccb277750a89d47a55d981e80fac1e57efc641fbdd

# 0.4 — If the mainnet env is missing, add it
sui client new-env --alias mainnet --rpc https://fullnode.mainnet.sui.io:443
sui client switch --env mainnet

# 0.5 — Balance check
sui client gas
# Expected: at least one coin with >= 0.5 SUI; the rehearsal end-to-end costs <0.3 SUI

# 0.6 — Confirm SuiNS NFT ownership at the protocol level (not just the wallet UI)
sui client object 0xb051a12e26fc97913d8ea91f1cba1b109a36757cf5534de5931314481f0954ef
# Expected: domain_name = tokenfactory.sui, owner = your address
```

**Checkpoint:** all six checks pass. If any fail, fix before going further.

---

## Phase 1 — GitHub repo (10 min)

The `git_versioning::set` call in Phase 4 binds `PackageInfo` to a specific
(repo, branch, path, sha). The repo must exist and the commit must be
reachable *before* you publish, otherwise the explorer's "Source Code" tab
shows a broken link.

```sh
# 1.1 — Create the repo on GitHub (public, no template, no README — we have one)
gh repo create counter-mvr-test --public --description "Throwaway MVR rehearsal package — @tokenfactory/hello" --confirm
# Or via the GitHub UI.

# 1.2 — Initialize and push from the project dir
cd /path/to/counter-mvr-test
git init -b main
git add .
git commit -m "Initial: counter package vendored from MystenLabs/sui examples"
git remote add origin https://github.com/<YOUR_GH_USER>/counter-mvr-test.git
git push -u origin main

# 1.3 — Capture the commit SHA — paste this into config.json `gitVersioning.sha`
git rev-parse HEAD
```

**Checkpoint:** repo is public, `main` branch has the initial commit, SHA
recorded in `config.json`. Also update the two `<YOUR_GH_USER>` placeholders
in `config.json` under `metadata.documentation_url`, `metadata.homepage_url`,
and `gitVersioning.repository_url`.

---

## Phase 2 — Build + test locally (2 min)

```sh
cd counter
sui move build
# Expected: BUILDING counter, no errors. Build artifacts in ./build/

sui move test
# Expected: 1 passed, 0 failed (counter_test::test_counter)
```

**Checkpoint:** clean build, test green. If the build complains about the
framework rev, the Sui CLI is out of sync with `framework/mainnet`; either
update the CLI or pin to a known-good rev (e.g. `framework/mainnet@<sha>`).

---

## Phase 3 — Testnet dry run (optional, ~15 min)

The MVR registry does **not** exist on testnet, so this phase only exercises
the publish + `PackageInfo` portion of the playbook. Use it to catch any
script regressions cheaply before touching mainnet.

```sh
# 3.1 — Switch to testnet and fund the address
sui client switch --env testnet     # add via `new-env` if missing
sui client faucet                   # or use the Discord !faucet channel
sui client gas                      # confirm balance

# 3.2 — Edit Move.toml: change rev from framework/mainnet to framework/testnet
# (Or use a sibling Move.testnet.toml — your call.)

# 3.3 — Run playbook Phase 3 scripts
NETWORK=testnet npm run publish-and-package-info
NETWORK=testnet npm run set-display-and-metadata    # reverse resolution only

# 3.4 — Confirm reverse resolution works on Suivision/testnet
# Paste the testnet packageId into https://testnet.suivision.xyz/
# It should NOT show an MVR name (because no MVR on testnet) but the
# PackageInfo and Display metadata should be visible.

# 3.5 — Revert Move.toml back to framework/mainnet before Phase 4
```

**Checkpoint:** the publish + PackageInfo scripts ran cleanly with no
unhandled errors; testnet `deployment-testnet.json` was written. If anything
in the scripts threw, fix the scripts *before* Phase 4 — mainnet gas is real.

---

## Phase 4 — MAINNET publish + PackageInfo (~5 min)

> **🚨 POINT OF NO RETURN #1.** Once the publish succeeds, the package
> address is permanent. The deployment file (`deployment-mainnet.json`)
> becomes the single source of truth for every subsequent step.

```sh
# 4.1 — Final pre-flight (re-verify env one more time)
sui client active-env       # must be mainnet
sui client active-address   # must be 0x4ad3...fbdd
sui client gas              # at least one coin >= 0.5 SUI

# 4.2 — Run the publish + PackageInfo script
NETWORK=mainnet npm run publish-and-package-info

# Expected: deployment-mainnet.json populated with packageId, upgradeCapId,
# publisherId, displayId, packageInfoId. Capture all five.

# 4.3 — Set display + metadata + git_versioning
#   - Display::set      — explorer card (name, image_url, project_url, description)
#   - PackageInfo::set_metadata key="default" — REVERSE resolution to @tokenfactory/hello
#   - PackageInfo::set_git_versioning — repo+branch+path+sha so source verification works
NETWORK=mainnet npm run set-display-and-metadata

# 4.4 — Confirm all 5 objects ended up in custody address
sui client objects 0x4ad3bce3e3b2e4ebac53caccb277750a89d47a55d981e80fac1e57efc641fbdd | grep -E "(UpgradeCap|PackageInfo|Publisher|Display)"
```

**Checkpoint:**
- `deployment-mainnet.json` has all five object IDs filled in.
- On <https://suivision.xyz/package/{packageId}> the package shows the
  Display card (name, icon, description, project url).
- The reverse-resolution `default` metadata key resolves to
  `@tokenfactory/hello` (the explorer will show this *after* PNR-2).

---

## Phase 5 — MAINNET MVR registration (~3 min)

> **🚨 POINT OF NO RETURN #2.** `assign_package` permanently binds
> `@tokenfactory/hello` to the `PackageInfo` from Phase 4. The slot under
> `tokenfactory.sui` is consumed forever — even if you delete the package
> later, the name stays burned.

The script should hard-prompt for a typed confirmation of the exact MVR name
before signing — your playbook already does this (the readline `Type the
exact MVR name to confirm:` gate). Don't bypass it.

```sh
# 5.1 — Run the MVR registration script. It executes:
#   move_registry::register(registry, suins_nft, "hello", clock) -> AppCap
#   set_metadata(appCap, "description"|"icon_url"|"documentation_url"|"homepage_url"|"contact")  x5
#   assign_package(registry, appCap, packageInfo)
#   transfer AppCap to custody address
NETWORK=mainnet npm run mvr-register

# When prompted, type EXACTLY: @tokenfactory/hello
# Any typo aborts the script — by design.

# 5.2 — Capture the AppCap object ID into deployment-mainnet.json
```

**Checkpoint:** transaction succeeds, AppCap is in the custody address, MVR
registry now has an `AppRecord` keyed at `@tokenfactory/hello`.

---

## Phase 6 — Verification (~5 min)

Both directions must resolve cleanly before declaring the rehearsal a pass.

```sh
# 6.1 — Forward resolution (name -> package ID) via the MVR resolver
curl -s "https://mainnet.mvr.mystenlabs.com/v1/names/@tokenfactory/hello" | python3 -m json.tool
# Expected: package_address matches deployment-mainnet.json.packageId

# 6.2 — Reverse resolution (package ID -> name) via PackageInfo `default` metadata
sui client object <packageInfoId> --json | python3 -c "import json,sys; d=json.load(sys.stdin); print(d['content']['fields'])"
# Expected: metadata table contains key='default' value='@tokenfactory/hello'

# 6.3 — Suivision
# Visit: https://suivision.xyz/package/<packageId>
# Expect: branded name "@tokenfactory/hello" in the header instead of the raw hex,
# Display card visible, Source Code tab linking to your GitHub commit.

# 6.4 — Suiscan
# Visit: https://suiscan.xyz/mainnet/object/<packageId>
# Expect: similar branded view.
```

**Checkpoint:** all four checks pass. If forward resolution returns 404, the
MVR API may need a few minutes to index — retry in 5 min before debugging.

---

## Phase 7 — Capture lessons for Securitize

Before tearing down or moving on, write down anything that surprised you,
in `LESSONS.md` next to the playbook:

- Any script that needed a tweak (e.g. wrong arg type, missing await,
  outdated MVR core module path).
- Any explorer that took unusually long to show the branded name.
- Total gas spent (sum the `gasUsed` from each transaction digest).
- The exact MVR core package address that `@mvr/core` resolved to on
  mainnet — pin this in Securitize's config to avoid future ambiguity.
- Whether the prompt-confirmation gate fired correctly on `assign_package`.

These notes will translate directly into Securitize's deployment plan, where
the cost of an avoidable mistake is several orders of magnitude higher than
the 0.3 SUI you just spent.

---

## If something goes wrong

| Failure                                          | What to do                                                                                                                                                               |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Publish fails with "module verification error"   | Most often a framework mismatch — Sui CLI version is older than `framework/mainnet`'s expected protocol version. Update the CLI.                                          |
| Publish succeeds but `PackageInfo` isn't created | The publish + PackageInfo are usually a single PTB in the playbook. If split, re-run only the PackageInfo creation step against the just-published `packageId`.            |
| `move_registry::register` fails with "name taken" | Someone else (or a previous you) already registered `@tokenfactory/hello`. Pick a different app name (`hello2`, `rehearsal`, etc.) and update `config.json`.              |
| `assign_package` aborts with "already assigned"   | The AppRecord has already been bound. Forward resolution should already work — verify, then there's nothing more to do.                                                  |
| Forward resolution returns 404 after >15 min     | Check that `assign_package` actually landed in the same tx as `register` (or in any successful subsequent tx). If not, the AppCap exists but the binding never happened. |
| Reverse resolution returns wrong name             | Re-run `set_metadata` on `PackageInfo` with key `default` and the correct value `@tokenfactory/hello`. This is *not* irreversible — it's a normal metadata update.       |

---

## Estimated total cost

| Step                                  | Approx gas |
| ------------------------------------- | ---------- |
| Publish + create PackageInfo (Phase 4) | ~0.15 SUI  |
| set_display + metadata + git_versioning | ~0.03 SUI  |
| MVR register + set_metadata x5 + assign_package | ~0.05 SUI |
| **Total**                             | **<0.25 SUI** |

You have 26.22 SUI — about 100x headroom.
