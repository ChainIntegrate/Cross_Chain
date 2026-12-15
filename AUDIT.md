# Security, Privacy & Bug Audit — Cross_Chain

| | |
|---|---|
| **Audit date** | 2026-09-27 (rev. 1–3); 2026-09-29 (rev. 4); 2026-10-01 (rev. 5); 2026-10-02 (rev. 6); 2026-10-04 (rev. 7, rev. 8); 2026-10-05 (rev. 9, rev. 10); 2026-10-12 (rev. 11); 2026-10-19 (rev. 12); 2026-10-26 (rev. 13); 2026-10-29 (rev. 14) |
| **Commit audited** | `f56dd29` (rev. 1–3); `47642bc` (rev. 4); `40f0bc0` (rev. 6); `1eabad2` (rev. 11); `61b50e1` (rev. 13); `3c1e147` (rev. 14), all on branch `main`. Rev. 5 covered deployed contracts and the relayer (section 8) |
| **Revision** | 3 — rev. 2 reclassified H-03, M-05, I-01 and I-02 after the maintainer's feedback (salt/IV are public format values; all profiles and addresses shown belong to the maintainer and are public by choice); rev. 3 adds L-09, found while testing the new implementation-publishing page, and M-08, after the maintainer described how the site is deployed; M-08 was fixed and verified on the live site the same day; rev. 4 adds the two WalletConnect pages (section 7); rev. 5 the gas relay (section 8); rev. 6 a review of the whole repository with the system live (section 9); rev. 7 the sponsor paymaster `UPVerifyingPaymaster` (section 10). Section 11 records the design decisions of the paid subscriptions; rev. 8 and 9 are the launch reviews of the whole system, toolkit and signing service (section 12); rev. 10 records the fixes of SP-A and SP-B in the signing service; rev. 11 is the re-audit of the whole system with the Android app (section 13); rev. 12 (2026-10-19) records the fixes of every item still open: SP-C, GS-2, N-2, F2-2, N-3 (full Content-Security-Policy), W-tel and M-08 (verified on the live site) in sections 12–13, and L-8 and I-1 to I-7 in section 9 |
| **Scope** | Rev. 1–3: every file in the repository at the time: 6 HTML tools, `decrypt.js`, README, images in `guide-assets/`, and the full git history. Rev. 4: the WalletConnect pages `up-wallet.html` and `up-walletconnect-basenames.html`, the vendored `vendor/walletkit-1.6.0.min.js` and `config.example.js`. Rev. 5: `Extension4337`, `contracts/UPPaymaster.sol`, the relayer and the gas-relay setup batches. Rev. 6: the whole repository, pages, shared scripts, contracts and relayer. Rev. 11: the whole system again, with the signing service and the Android app `up-wallet-android` |
| **Method** | Manual code review, cross-check against the LUKSO reference contracts (`@lukso/lsp6-contracts` 0.16.3, `@lukso/lsp23-contracts` 0.16.3; for rev. 4 also `@lukso/lsp-smart-contracts` 0.14.0 for LSP0, LSP6 `isValidSignature` and LSP17), browser end-to-end tests with mocked wallets/RPCs/WalletConnect (Playwright + Chromium), a git history review for secrets and personal data, and, for rev. 4, live tests by the maintainer on Base and Polygon mainnet |

**Review policy (from 2026-10-29).** The whole project is reviewed **every six months by two LLMs of different providers**, each from the same written brief, in separate environments with no shared context; the maintainer reads both reports and decides what to fix, and the decisions are recorded here. The first pair was done on 2026-10-29 (Claude, section 17; Codex, its summary to come with the fixes); the next is due around April 2027. **A structural change is reviewed again right after its release, whatever the date** (decided 2026-11-03: the release goes out after the tests and the live tests, the review then reads the code as released, and the gaps it finds are fixed in a patch release): how a key is kept or signs (for example the key signing inside the hardware, roadmap step 8), the contracts, the gas relay's money flow, or a wider reach of the extension (dApps in the browser's tabs, roadmap step 5). Ordinary changes rely on the tests and the live tests until the next six-monthly pair. Not a professional audit, which stays planned for the gas relay when the paid service has significant users or funds.

> **Not a professional audit.** Every review in this file is the maintainer's own or AI-assisted, with local tests. The paymasters and LUKSO's `Extension4337` have never had a professional audit. One is required before the paid relay service holds significant customer funds.

## Contents

1. [Summary](#1-summary)
2. [Architecture and trust model](#2-architecture-and-trust-model)
3. [Findings](#3-findings) — each with severity, location, impact, fix and status
4. [Things that were checked and found correct](#4-things-that-were-checked-and-found-correct)
5. [Residual risks and recommendations](#5-residual-risks-and-recommendations)
6. [How the fixes were verified](#6-how-the-fixes-were-verified)
7. [Rev. 4 — WalletConnect pages (UP Wallet and Basenames demo)](#7-rev-4--walletconnect-pages-up-wallet-and-basenames-demo)
8. [Rev. 5 — Gas relay: Extension4337, paymaster, relayer](#8-rev-5--gas-relay-extension4337-paymaster-relayer)
9. [Rev. 6 — Full-repository review (2026-10-02)](#9-rev-6--full-repository-review-2026-10-02)
10. [Rev. 7 — `UPVerifyingPaymaster` review (2026-10-04)](#10-rev-7--upverifyingpaymaster-review-2026-10-04)
11. [Design decisions on paid subscriptions (2026-10-04)](#11-design-decisions-on-paid-subscriptions-2026-10-04)
12. [Rev. 8–9 — Launch reviews of the whole system (2026-10-04 and 2026-10-05)](#12-rev-89--launch-reviews-of-the-whole-system-2026-10-04-and-2026-10-05)
13. [Rev. 11 — Re-audit of the whole system (2026-10-12)](#13-rev-11--re-audit-of-the-whole-system-2026-10-12)
14. [Scope of the next review: changes since 2026-10-19](#14-scope-of-the-next-review-changes-since-2026-10-19)
15. [Rev. 13 — External review of the whole system (2026-10-26)](#15-rev-13--external-review-of-the-whole-system-2026-10-26)
16. [Scope of the next review: changes since 2026-10-26](#16-scope-of-the-next-review-changes-since-2026-10-26)
17. [Rev. 14 — External review of the whole system, with the browser extension (2026-10-29)](#17-rev-14--external-review-of-the-whole-system-with-the-browser-extension-2026-10-29)
18. [External incident: LUKSO's email-based recovery (2026-11-17/18)](#18-external-incident-luksos-email-based-recovery-2026-1117-18)
19. [Rev. 14b and 15 — Second provider (2026-10-29) and two-provider review (2026-11-04): public summary](#19-rev-14b-and-15--second-provider-2026-10-29-and-two-provider-review-2026-11-04-public-summary)

---

## 1. Summary

The tools are static, client-side pages. They never ask for a private key: every transaction is signed in the user's own wallet. That keeps the attack surface small. Even so, the audit found several ways a user could lose funds or deploy an unusable profile without being warned. The most serious was **missing checks on which chain the signing wallet is connected to**, together with checks that stayed valid after the user changed network, inputs or account.

| Severity | Count | Fixed | Open (recommendation only) |
|---|---|---|---|
| High | 2 | 2 | 0 |
| Medium | 9 | 9 | 0 |
| Low | 12 | 11 | 1 |
| Informational | 13 | 3 | 10 (documented / accepted / planned) |

Rev. 4 (section 7) adds M-09, L-10 to L-12 and I-07 to I-13. Rev. 5 (section 8, 2026-10-01) covers the experimental gas relay (ERC-4337) with its own numbering, G-H1 to G-I3. Rev. 6 (section 9, 2026-10-02) reviews the whole repository with its own numbering, H-1 to I-7: both High findings (H-1, H-2) and L-2, L-3 are fixed, L-5 is accepted, the rest is a hardening backlog; the key-concentration item was resolved on 2026-10-03. The pages it covers are **experimental**: unlike the other tools, they sign messages and send arbitrary transactions on behalf of the profile, so their residual risk is inherently higher and depends on the user reading what is shown.

Severity scale: **High** means funds can be lost or sent to the wrong place, or personal data is exposed. **Medium** means the page gives a wrong or misleading security result, or there is a realistic injection or supply-chain vector. **Low** means a robustness or UX flaw with limited impact. **Informational** covers hardening advice and accepted design risks.

---

## 2. Architecture and trust model

```
 LUKSO extension (window.lukso) ──► reads the UP address only (no signature, except donations on LUKSO)
 Signing wallet (EIP-6963 / window.ethereum) ──► signs the deploy / transfer / test transaction
 Public RPC of the selected chain ──► every read-only check (getCode, estimateGas, balances)
 cdnjs (ethers 6.13.4) ──► the only third-party script
```

**Trusted:** the user's wallets, the ethers library (now pinned with SRI) and the LUKSO factory at `0x2300000A84D25dF63081feAa37ba6b62C4c89a30`.

**Untrusted:** anything pasted by the user (calldata, addresses, custom RPC URLs), RPC responses, and error messages derived from them.

**Key invariant the fixes enforce:** *the chain the checks ran on == the chain the user selected == the chain the wallet will sign on*, and a check is only valid for the exact inputs, account and network it verified.

---

## 3. Findings

### H-01 — Send/Test pages never check the signing wallet's chain (funds can move on the wrong chain)

- **Files:** `up-invia-fondi.html`, `up-test-operazione.html` (also `up-multichain-deploy-v2.html`)
- **Impact:** All checks (balance, Key Manager existence, gas estimate) ran against the RPC of the selected network. The transaction itself was then sent through the wallet on **whatever chain the wallet happened to be on**. A UP and its Key Manager have the **same addresses on LUKSO and on every chain where they were redeployed**. So a wallet left on LUKSO would pass the wallet-side step and transfer real LYX from the original profile, when the user meant to send, for example, ETH on Base. The confirmation popup would show the right recipient, which makes the mistake easy to miss.
- **Fix:** Added a new `checkChains()` helper. It reads `eth_chainId` from **both** the RPC and the wallet and blocks unless both equal the selected chain. For a custom RPC, the RPC's own chainId is the reference. The check runs at *Check* time and again right before signing. If the wallet's network cannot be read, the page now **blocks** instead of silently continuing.
- **Status:** ✅ Fixed

### H-02 — Deploy page: a successful Verify stayed valid after changing network, inputs or account

- **Files:** `up-deploy-public.html` (same pattern in `up-invia-fondi.html` and `up-multichain-deploy-v2.html`)
- **Impact:** After *Verify*, the *Deploy* button stayed enabled even if the user then:
  - selected another network (typing in the filter box also silently changes the selected option), or
  - edited the calldata or the expected address, or
  - switched the wallet account or network.

  *Deploy* read the **current** network, while the implementation-bytecode, "already deployed" and balance checks had been done on the **previous** one. The page could therefore deploy on a chain where the LSP0/LSP6 implementations do not exist. That produces a "mute" profile at the user's address, which is irreversible. A custom RPC also skipped the wallet-chain comparison entirely (`net.chainId` was `null`). If the wallet-network read failed during *Deploy*, the deploy went ahead anyway.
- **Fix:**
  - `invalidateCheck()` runs on every relevant input, on network change (including changes caused by the filter box) and on the wallet's `chainChanged`/`accountsChanged` events.
  - A `checkedContext` snapshot (RPC, chainId, signer) is compared again before signing.
  - *Verify* always re-decodes the calldata currently in the textarea.
  - A signer account that differs from the verified one is blocked.
  - Failing to read the wallet network is now blocking.
- **Status:** ✅ Fixed

### M-01 — DOM XSS through pasted calldata, expected address, RPC errors or wallet responses

- **Files:** all tool pages
- **Impact:** Several values were interpolated into `innerHTML` without escaping:
  - the expected address, in the "does not match" badge;
  - ethers error messages, which echo the offending input (e.g. `invalid BytesLike value (value="<img …>")`);
  - custom-RPC error messages;
  - account strings returned by injected wallets.

  A realistic attack is social engineering: *"paste this calldata to recover your profile"*. The injected script would then run in a page where the user's wallets are connected, and could fire transaction requests or rewrite the page's instructions.
- **Fix:** Added an `escapeHtml()` helper. Every interpolation of non-constant data into `innerHTML` now goes through it. Logs already used `textContent` and needed no change.
- **Status:** ✅ Fixed (tested: a `<img onerror>` payload in the calldata no longer executes)

### M-02 — Key Manager address and bytecode computed from a hard-coded implementation

- **Files:** `up-deploy-public.html`, `up-verify-only.html`, `up-invia-fondi.html`, `up-test-operazione.html`
- **Impact:** LSP23 clones the secondary contract from `secondaryContractDeploymentInit.implementationContract`, the address **named in the calldata**. The salt is `keccak256(abi.encodePacked(primaryAddress))` (verified in `LSP23LinkedContractsFactory.sol`). The pages always used the constant `0x2fe3…f8a4` instead. For any profile created with a different Key Manager version, the pages would:
  - predict the wrong Key Manager address, so the "already exists" check ran on the wrong address;
  - report a failed deploy after a successful one (bytecode mismatch);
  - on the Send/Test pages, send transactions to an address with no code. A call to an EOA or empty address **succeeds without doing anything**, so the user is told the transfer worked while nothing moved.
- **Fix:**
  - The Deploy and Verify pages use `decoded.secondary.impl` everywhere (address prediction, implementation check and post-deploy bytecode check).
  - The Send and Test pages read the Key Manager from the UP itself (`LSP0.owner()`) and require it to have bytecode. This also follows later ownership changes.
- **Status:** ✅ Fixed

### M-03 — Permission classification wrong: real `ALL_PERMISSIONS` shown as "limited"

- **File:** `up-deploy-public.html`
- **Impact:** "Full control" was detected by strict equality with `0x…7f3f06`, the set the UP browser extension grants. LSP6 `ALL_REGULAR_PERMISSIONS` is `0x…7f3f7f` (`LSP6Constants.sol`). As a result:
  - a controller holding the real ALL_PERMISSIONS, or any superset, was shown with the yellow "limited permissions" badge;
  - controllers holding only `CHANGEOWNER`, `ADDCONTROLLER`, `EDITPERMISSIONS` or `DELEGATECALL` were also shown as "limited", although each of these alone allows a takeover.

  In a tool whose purpose is to show *who will control the profile*, this under-reports risk. The bit table also contained a non-existent `ERC1271_SIGN` permission at bit 23, and bits above 23 were silently ignored.
- **Fix:**
  - "Full control" now means *contains every bit of* `0x7f3f06`.
  - A new red "admin-level permissions" badge covers `CHANGEOWNER`, `ADDCONTROLLER`, `EDITPERMISSIONS`, `SUPER_DELEGATECALL` and `DELEGATECALL`.
  - Unknown bits are shown as `UNKNOWN_BIT_n`.
  - The bit table is aligned with `@lukso/lsp6-contracts` 0.16.3.
- **Status:** ✅ Fixed

### M-04 — Third-party script loaded without Subresource Integrity

- **Files:** all tool pages (`ethers 6.13.4` from cdnjs)
- **Impact:** A compromised CDN, or a TLS-intercepting network, could serve a modified ethers that rewrites transaction data before it reaches the wallet. This is a supply-chain risk on pages whose only job is to build transactions.
- **Fix:** Added `integrity="sha384-6Zl0Pc8zjSz8KvmNeXRvUQgY4ryFb+BwDvKCmLYcBME0joAaru491tQgi9B7zsMM"`, `crossorigin="anonymous"` and `referrerpolicy="no-referrer"`. The hash was computed from the official npm tarball `ethers@6.13.4` (`dist/ethers.umd.min.js`), and the page test confirmed that the browser accepts it.
- **Status:** ✅ Fixed

### M-05 — `decrypt.js` asked users to paste their password and encrypted secret into the source file

- **File:** `decrypt.js` (moved to `tools/decrypt.js` after the audit, so it is not published with the website)
- **Impact:** Users were told to edit the script and paste their **backup password and encrypted secret** into it. An edited copy is easy to commit, sync to a cloud folder or share by mistake, and the password also ends up in editor history and backups.
- **Note on salt and IV:** the script also embeds a salt and an IV. The maintainer confirmed that these are the **public values of the UP extension backup format**, published in LUKSO's repositories, and not secret. They are kept as defaults for convenience (press Enter to use them). If every backup shares the same salt and IV, the backup's security rests entirely on the strength of the password, so users should choose a strong one. That is a property of the extension's format, not of this repository.
- **Fix:** The script was rewritten:
  - it asks for the secret interactively, and for salt and IV with the public values as defaults;
  - it reads the password without echoing it (TTY raw mode);
  - it validates base64 and lengths;
  - it never touches disk or the network;
  - it zeroes the key buffers after use;
  - all messages are in English.

  A `.gitignore` was added so backups, keys and `.env` files are not committed by accident.
- **Status:** ✅ Fixed (tested through a pseudo-TTY with generated AES-256-GCM/PBKDF2 vectors, both with explicit values and with the default salt/IV; the password is not echoed).

### M-06 — Calldata selector not validated

- **Files:** `up-deploy-public.html`, `up-verify-only.html`, `up-multichain-deploy-v2.html`
- **Impact:** The first 4 bytes were stripped without checking them. Calldata for a different factory function with a compatible ABI tail would decode, "match", and be sent to the factory with a different selector.
- **Fix:** The pages now require the data to be hex **and** to start with `0x6a66a753`, which is `deployERC1167Proxies(...)` (value recomputed with ethers).
- **Status:** ✅ Fixed

### M-07 — `up-multichain-deploy-v2.html` lacked the safety checks of the public page

- **File:** `up-multichain-deploy-v2.html`
- **Impact:** The page had no wallet-chain check, no implementation-bytecode check and no Key Manager check. It ignored the funding `value` of the calldata. It re-enabled *Deploy* after every attempt, which allowed double submission, and it declared success on "any code at the address".
- **Fix:** The page was rewritten on the same checks as the public deploy page (see H-01, H-02, M-02, M-06). It now verifies the exact EIP-1167 runtime bytecode after the deploy.
- **Status:** ✅ Fixed

### M-08 — Deploying the site with `git pull` publishes the whole repository

- **Files:** web server configuration; new root `.htaccess`
- **Impact:** The website is deployed by running `git pull` in the web root. Everything in the repository is therefore reachable over HTTP unless the server blocks it:
  - `.git/`, which lets anyone download the **full history of a private repository**;
  - `tools/decrypt.js`, which should only be used offline by expert users;
  - `README.md` and `AUDIT.md`, the internal documentation and audit report.
- **Fix:** A root `.htaccess` returns 404 for `.git/`, `.gitignore`, `.htaccess`, `tools/` and every `.md` file (Apache, mod_alias). The README documents the nginx equivalent, an optional sparse checkout that keeps `tools/` off the server, and the URLs to check after each deploy.
- **Confirmed:** on 2026-09-27 the maintainer checked `https://crosschain-lukso.chainintegrate.it/.git/HEAD`, which returned `ref: refs/heads/main`: the git metadata was publicly readable. The whole history must therefore be treated as public. The audit found no secrets in it, but `.git/config` on the server may contain the credentials used for `git pull` (see below).
- **Follow-up:** after the fix was merged and pulled, `/tools/decrypt.js` was still served: the web server on this host does not apply `.htaccess`. The protection was therefore moved to the server's git clone, which works with any web server:
  - `git sparse-checkout set --no-cone '/*' '!/tools/'` keeps `tools/` out of the web root, now and on every future pull;
  - `mv .git /var/www/repos/crosschain-lukso.git && echo "gitdir: /var/www/repos/crosschain-lukso.git" > .git` moves the git metadata out of the web root, into `/var/www/repos` (created once with `sudo`, owned by the deploy user, mode 750, not the root of any site).

  `.git/config` was checked and contains no credentials (plain `https://github.com/...` remote). The maintainer plans to make the repository public, so the exposed history does not disclose anything that will not become public anyway.
- **Status:** ✅ Fixed. Verified on 2026-09-27 from the server with `curl`: `/.git/HEAD`, `/.git/config`, `/tools/decrypt.js` and `/decrypt.js` all return 404. `/.git` is now a one-line `gitdir:` file with no repository data.

### L-01 — Network filter could leave no option selected, causing an uncaught `TypeError`

- **Files:** all tool pages
- **Impact:** If a filter matched no network, `getNetwork()` returned `undefined` and `net.rpc` threw. The filter also changed the selection without firing `change`, so the custom-RPC fields did not appear or disappear.
- **Fix:** Added a `!net` guard. The filter now dispatches a `change` event.
- **Status:** ✅ Fixed

### L-02 — Balance display race condition on the Send page

- **File:** `up-invia-fondi.html`
- **Impact:** A slow RPC answering late could overwrite the balance shown for the network that is currently selected.
- **Fix:** Each request gets a sequence number, and stale responses are discarded.
- **Status:** ✅ Fixed

### L-03 — Send page accepted the zero address or the UP itself as recipient

- **File:** `up-invia-fondi.html`
- **Fix:** Both cases are now blocked, with an explicit message.
- **Status:** ✅ Fixed

### L-04 — Test page reported success without comparing the value read back

- **File:** `up-test-operazione.html`
- **Impact:** The page logged "write confirmed" with whatever `getData` returned. That could be an old value or empty, for example from a lagging RPC node.
- **Fix:** The page compares the value read back with the value written and retries up to 5 times.
- **Status:** ✅ Fixed

### L-05 — `getFeeData()` returning no price caused an opaque crash

- **Files:** Deploy, Send, v2
- **Fix:** A missing gas price is now reported as an explicit blocking error.
- **Status:** ✅ Fixed

### L-06 — Referrer leakage and `target="_blank"` without `rel`

- **Files:** all pages
- **Impact:** Navigation and RPC requests sent the page URL as referrer, including query parameters such as `?network=`. The explorer links in the guide opened with `target="_blank"` and no `rel`.
- **Fix:** Added `<meta name="referrer" content="no-referrer">` and `rel="noopener noreferrer"`.
- **Status:** ✅ Fixed

### L-07 — Hard-coded public RPC endpoints may be stale

- **Files:** all `CHAINS` tables. For example, `https://rpc.sepolia.org` is known to be unreliable or discontinued.
- **Impact:** Checks fail with network errors. The new chainId verification guarantees that a stale or wrong RPC cannot produce a *wrong* result, only a failed one.
- **Status:** ⏳ Open. Endpoints could not be tested from the audit environment. Periodically check each endpoint with `eth_chainId` and replace dead ones.

### L-08 — The local-server instructions bound to all interfaces

- **File:** `up-multichain-deploy-v2.html`
- **Impact:** `python3 -m http.server 8000` listens on `0.0.0.0`, which exposes the working folder to the local network. That folder may contain backups.
- **Fix:** The instructions now bind to `127.0.0.1`.
- **Status:** ✅ Fixed. ⏳ The same note applies to anyone serving the other pages locally; the README says so.

### L-09 — Gas price lookup depended on a third-party service on Polygon

- **Files:** `up-deploy-public.html`, `up-invia-fondi.html` (and the new `up-publish-implementation.html`)
- **Impact:** The pages used ethers' `getFeeData()`. On chainId 137, ethers 6.13.4 does not ask the RPC for the gas price: it calls the Polygon gas-station API (`gasstation.polygon.technology`). If that service is down, rate-limited or blocked by the browser or network, Verify fails with `error encountered with polygon gas station`, even though the RPC works.
- **Fix:** A new `estimateMaxGasPrice()` helper reads `eth_gasPrice` and the latest block's base fee directly from the selected RPC. It uses the same upper bound as ethers: `2 × baseFee + priority fee`. Signing is unaffected: the wallet computes its own fees, and ethers' JSON-RPC signer does not call `getFeeData()`.
- **Status:** ✅ Fixed (reproduced in the browser test with Polygon selected, then verified)

### I-01 — The guide instructs users to reveal and import the controller private key

- **File:** `up-crosschain-guide.html`, steps 1 and 8
- **Impact:** On chains other than LUKSO, only the original controller key can operate the profile. The address depends on the original calldata, so exporting the key is inherent to the approach and correctly documented. However, importing that key into a general-purpose wallet widens its exposure, and the **same key also controls the profile on LUKSO**. The original warning was a single generic sentence.
- **Fix:** The warnings in steps 1 and 8 (EN and IT) were rewritten as explicit rules:
  - the key is the profile, on LUKSO and on every chain, with no recovery;
  - never type it into a website, these tools included;
  - never send it to anyone, and support will never ask for it;
  - no screenshots, notes, cloud storage or messages; use a password manager or offline storage only;
  - use only a trusted device, without screen sharing, and clear the clipboard afterwards;
  - if exposed, move assets and replace the controller on **every** chain;
  - import into a dedicated wallet, check network, recipient and amount in the wallet popup, and remove the account when no longer needed.
- **Status:** ✅ Mitigated (the export itself is an accepted design requirement)

### I-02 — Guide screenshots show real addresses

- **Files:** `guide-assets/step1-tx-details.png`, `step-genesis-link.png`, `step4-controller-match.png` (and, until 2026-11-16, `step-connect-up.png` and `step3-controllers.png`: replaced by screenshots of the current Deploy tool with an example profile and an example controller, in Italian and English)
- **Impact:** The screenshots show the ChainIntegrate profile, its controller EOA `0x9C8F…5C9c`, the paying wallet `0x6c5d…15c9` and the browser profile avatar. All the addresses belong to ChainIntegrate, which has chosen to be fully public about them, and they are public on-chain data anyway. The only side effect is that publishing the controller makes it a more obvious target for phishing attempts.
- **Status:** ⏳ Accepted (deliberate choice of the maintainer)

### I-03 — No Content-Security-Policy

- **Files:** all pages
- **Impact:** A CSP would add defence in depth against injection. With inline scripts and inline `onerror` handlers, a meaningful policy needs either hashes or moving code into files. A policy with `'unsafe-inline'` would add little.
- **Recommendation:** Move inline code into `.js` files, remove the inline `onerror` attributes, then serve a header such as: `default-src 'self'; script-src 'self' https://cdnjs.cloudflare.com; connect-src https:; img-src 'self' data:; object-src 'none'; base-uri 'none'; frame-ancestors 'none'`. `frame-ancestors` only works as an HTTP header, and it also prevents clickjacking of the Deploy button.
- **Fix (2026-10-19, N-3 in section 12):** the inline `onerror` attributes were removed. Instead of moving the inline code into files, each page carries a `<meta http-equiv="Content-Security-Policy">` whose `script-src` lists the SHA-256 hashes of its inline scripts (`tools/csp.js`, checked by a GitHub workflow on every push). nginx sends a fixed policy for the rest (`default-src 'self'`, `object-src 'none'`, `base-uri 'none'`, `form-action 'none'`, `frame-ancestors 'none'`, frames only for WalletConnect Verify). The browser enforces both, so an injected inline script or handler does not run. `connect-src` and `img-src` allow any HTTPS host: the pages use the RPCs and explorers of many networks (custom RPCs included) and profile images hosted anywhere.
- **Status:** ✅ Fixed

### I-04 — Public RPC providers see the user's IP and the addresses queried

- **Impact:** Every check is an RPC call from the browser. The provider of each selected chain can link the user's IP address to their UP, controller and signer addresses. This is inherent to a serverless dApp, and no analytics or trackers are present in the pages.
- **Recommendation:** Say so in the site's privacy notice, and remind users that they can enter their own RPC through the "Custom RPC" option.
- **Status:** ⏳ Documented in the README

### I-05 — A personal Telegram handle is used as the support channel

- **Files:** footer of every page
- **Impact:** This is a deliberate choice, but it exposes a personal account. Users may also be targeted by impersonators ("support" DMs).
- **Recommendation:** Use an organisation-owned channel, and state on the pages that support will never ask for a private key, seed phrase or backup password.
- **Status:** ⏳ Open (informational)

### I-06 — Initial test page (v2) limited to a hard-coded list of profiles

- **File:** `up-multichain-deploy-v2.html` (table `KNOWN_DEPLOYMENTS`)
- **Impact:** The page only worked for three hard-coded profiles (`SimoneC`, `birra20venti`, `ChainIntegrate`), each with a label, its controller EOA and its full deployment calldata. The maintainer confirmed that all three belong to them and are public by choice, so there is no third-party privacy issue. The remaining drawbacks are that the page could not be used for any other profile, and that a label/address/controller mapping lived in page code.
- **Fix:** The table is removed. The initial test page (used on localhost before the public tools went online) now works like the public one: the user connects their UP, pastes their calldata, and the page checks that it produces the connected address. The page also got the public tool's safety checks (see M-07).
- **Status:** ✅ Fixed

---

## 4. Things that were checked and found correct

- **CREATE2 prediction of the primary contract.** The encoding `keccak256(abi.encode(salt, secondaryImpl, secondaryInitCalldata, addPrimaryContractAddress, extraInitParams, postDeploymentModule, postDeploymentModuleCalldata))` matches `_generatePrimaryContractProxySalt` in `LSP23LinkedContractsFactory.sol` 0.16.3. It was confirmed against a real mainnet deployment (the ChainIntegrate profile's calldata predicts `0x4a26…8c27`).
- **EIP-1167 bytecode.** The init code and runtime code constants match OpenZeppelin `Clones`.
- **Permissions data key.** `AddressPermissions:Permissions:<address>` prefix `0x4b80742de2bf82acb363` + `0000`, as in `LSP6Constants.sol`. Only the code comment describing how it is derived was wrong, and it has been corrected.
- **Donation flow.** It uses only `window.lukso`, checks for chainId 42 before sending, and parses the amount with `parseEther`. No issues found.
- **Log output.** All logs use `textContent`, so there is no injection through the log area.
- **Secrets.** No private keys, seed phrases, passwords or API keys were found in the working tree or anywhere in git history. The salt and IV in `decrypt.js` are public values of the backup format (see M-05). The deleted `guide-assets/service.txt` contained only a placeholder sentence.

---

## 5. Residual risks and recommendations

| ID | Action | Why |
|---|---|---|
| R-01 | ~~Redeploy the website with the fixed pages.~~ ✅ Done on 2026-09-27 (all fixes pulled on `crosschain-lukso.chainintegrate.it`). | The fixes only protect users once the published copies are replaced. |
| R-02 | ✅ Implement a CSP (I-03) and serve the site with `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer` and `frame-ancestors 'none'`. **Headers done on 2026-10-12:** the site is served with `X-Frame-Options: DENY`, `Content-Security-Policy: frame-ancestors 'none'`, `X-Content-Type-Options: nosniff` and `Referrer-Policy: no-referrer` (pages and images, checked with `curl -I`). **Full CSP done on 2026-10-19** (I-03, N-3). | Defence in depth, anti-clickjacking. |
| R-03 | Re-test all RPC endpoints (L-07), and whenever the ethers version is bumped, update the SRI hash (`openssl dgst -sha384 -binary ethers.umd.min.js \| openssl base64 -A`). | Otherwise a version bump breaks the pages or silently drops the integrity protection. **Checked again on 2026-11-24**: five dead RPCs replaced (XDC, Ethereum Classic, Moonriver, Sepolia, Amoy); Moonbeam, Blast and Degen Chain have no working public RPC now (`WALLET-BACKLOG.md` 2b). |
| R-04 | Consider moving the shared code (chain list, decoding, `checkChains`, `escapeHtml`) into one versioned JS file. | Six copies of the same logic had drifted apart. That drift caused several of the findings above. **Done for the chain list:** every active page loads the shared `chains.js` (and `sign-check.js`, `backup-check.js`, `deploy-check.js`, `asset-list.js` for the other shared checks). |
| R-05 | ~~Let redeployed profiles receive ERC-721 / ERC-1155 safe transfers with a minimal, stateless LSP17 extension published at the same address on every chain (I-12).~~ ✅ Done with `up-nft-receiver.html` (one atomic `executeBatch`; controller permissions restored byte for byte) and `contracts/NFTReceiverExtension.sol` (reproducible bytecode, see `contracts/README.md`). Tested on a local chain with LUKSO UP/LSP6 0.12.1 and 0.14.0; not yet on mainnet. | Marketplace purchases failed on redeployed profiles. |
| R-06 | Review `up-wallet.html` again (ideally with a second reviewer) before removing the "experimental" label, and after any change to its rejection rules, decoding or signing flow. | It is the only page that signs and sends arbitrary requests from third-party sites. |
| R-07 | Decide whether to keep `up-walletconnect-basenames.html`: `up-wallet.html` covers the same case with more checks. | Two bridges double the code to maintain; the demo is now only an example. **Decided 2026-10-03:** deprecated (banner, all actions disabled, no longer maintained). **Removed from the site on 2026-11-24**, with `up-multichain-deploy-v2.html` (AUDIT 2026-11-04 CC-07); they stay in the git history. |

---

## 6. How the fixes were verified

- **Syntax:** every inline `<script>` was extracted and checked with `node --check` (all 6 pages pass).
- **End-to-end:** a Playwright/Chromium suite loads each page, serves the ethers file through the real SRI check, and mocks `window.lukso`, the EIP-1193 signing wallet and the chain's JSON-RPC. Results:
  - SRI accepted, ethers loads ✔
  - Real mainnet deployment calldata decodes and matches the expected UP; the `0x7f3f06` controller is flagged as full control and the LSP1 delegate is recognised ✔
  - Verify passes with wallet and RPC on the selected chain; editing an input afterwards disables Deploy ✔
  - Wallet on chainId 42 while Base is selected → blocked on the Deploy page and the Send page ✔
  - `<img onerror>` payload in the calldata does not execute ✔
  - Send page reads the Key Manager from `owner()` and enables Send only on the correct chain ✔
  - Verify-only and v2 pages complete their checks; the Test page applies the `?network=` preset ✔
  - No uncaught page errors ✔
- **`decrypt.js`:** decrypted freshly generated AES-256-GCM/PBKDF2-SHA256 vectors through a pseudo-terminal, both with explicit salt/IV and with the defaults; the password was not echoed.
- **Not tested:** real transactions on live networks, and the reachability of the public RPCs (network egress to them was not available in the audit environment). For the WalletConnect pages, see section 7.5: they were tested live by the maintainer.

---

## 7. Rev. 4 — WalletConnect pages (UP Wallet and Basenames demo)

### 7.1 What the pages do

- **`up-wallet.html` (experimental).** A WalletConnect wallet whose account is the Universal Profile. A dApp connects with a `wc:` link and sees the UP address on one chosen network. Every transaction request is wrapped into `KeyManager.execute(UP.execute(CALL, to, value, data))` and signed by the controller in MetaMask. Every message signature is made by the controller and validated by the UP through ERC-1271.
- **`up-walletconnect-basenames.html` (experimental demo).** The first version of the same bridge, restricted to Base and to `register` on the two Basenames controllers. It is superseded by `up-wallet.html` (see R-07).

### 7.2 Architecture and trust model

```
 dApp (any website) ──WalletConnect (Reown relay)──► page: sees the UP address as account, on one network
 page ──► public RPC of the chosen network: compatibility check, decoding helpers, simulation, isValidSignature
 page ──► MetaMask (controller key): signs KeyManager.execute(...) or the message, after explicit confirmation
 KeyManager (LSP6) ──► enforces the controller's permissions on-chain; UP (LSP0) ──► performs the CALL
```

**Trusted:** the controller's wallet (it shows the final transaction or message and signs it), the UP's Key Manager (it enforces permissions on-chain), ethers (SRI-pinned) and the vendored WalletKit bundle (pinned, SHA-256 in `vendor/README.md`).

**Partly trusted:** Reown's relay and Verify service (they transport the session and state whether the dApp's domain is genuine), and the RPC of the chosen network (every check the page shows is computed from its answers; see I-08).

**Untrusted:** the dApp and everything it sends (metadata, requests, messages, transaction data), the site's self-declared name and URL.

**Invariants the pages enforce:**
1. The account presented to the dApp is the UP, on the chosen network only. Changing network or UP closes every session.
2. Before pairing and again before every request and every signature, a **compatibility check** re-reads: RPC chainId, MetaMask chainId and account, UP and Key Manager code, the controller's permissions. Pairing stays disabled until it is green.
3. A transaction is sent only if: `from` is the UP; it is not a contract creation; `to` is neither the UP nor its Key Manager (which could change controllers or permissions); the controller holds CALL/TRANSFERVALUE as needed; the wrapped call succeeds in simulation; UP and controller balances suffice; and the user clicked "Sign and send" and confirmed in MetaMask.
4. A signature is returned only if: the method is `personal_sign` or `eth_signTypedData_v4` (`eth_sign` and legacy typed data are always rejected); the account is the UP; typed data is not for another chain; the controller holds SIGN; the user clicked "Sign the message" and confirmed in MetaMask; the recovered signer is the verified controller; and the UP answers `isValidSignature` with `0x1626ba7e`.
5. Everything the dApp sends is rendered with `textContent`, never `innerHTML`.

### 7.3 Findings

#### M-09 — A transaction already broadcast could be reported as failed

- **Files:** `up-wallet.html`, `up-walletconnect-basenames.html`
- **Impact:** After MetaMask broadcast the wrapped transaction, the page sent the hash to the dApp. If that answer failed (session closed or request expired, which happens when the user takes long to decide), the error handler logged a generic error and answered "Send failed". The transaction was nevertheless on-chain. A user reading "error" could repeat the operation and pay twice.
- **Fix:** Once the transaction is broadcast, the request is closed first and the answer to the dApp is attempted separately. If it fails, the page says explicitly that the transaction **was sent**, must **not** be repeated, and should be checked on the explorer; it then keeps waiting for the receipt as usual.
- **Status:** ✅ Fixed (tested with a relay answer that fails after broadcast)

#### L-10 — A malformed `value` left the dApp's request unanswered

- **Files:** `up-wallet.html`, `up-walletconnect-basenames.html`
- **Impact:** `BigInt(tx.value)` was evaluated outside the error handling. A malformed value threw, the request was never answered and the dApp waited indefinitely.
- **Fix:** The value is parsed inside the checks; malformed or negative values are rejected with a message.
- **Status:** ✅ Fixed

#### L-11 — EIP-712 messages without a chainId were signed without a warning

- **Files:** `up-wallet.html`, `up-walletconnect-basenames.html`
- **Impact:** Typed data for another chain is rejected, but typed data whose domain has **no** `chainId` was accepted silently. Such a signature is not bound to a network and may be valid on every chain where the UP exists (the UP has the same address everywhere).
- **Fix:** A warning is shown before signing. Rejecting them outright would break legitimate dApps that omit the field.
- **Status:** ✅ Fixed (warning)

#### L-12 — Sessions restored from a previous visit were not re-validated

- **File:** `up-wallet.html`
- **Impact:** WalletKit restores sessions from browser storage. A session approved in an earlier visit for another UP or network could appear as active. Requests on it were already rejected (account and chain are checked on every request), so the impact was confusion rather than a wrong action.
- **Fix:** When WalletKit starts, sessions whose account is not exactly the current UP on the current network are disconnected.
- **Status:** ✅ Fixed

#### I-07 — One controller signature is valid for every UP that controller governs

- **Impact:** LSP6 `isValidSignature` (0.14 and later) recovers the signer from the hash and checks that it holds SIGN on this UP. It does not bind the signature to one account, so if the same controller governs several UPs, a message signed "for" one is valid for all of them.
- **Mitigation:** stated in the disclaimer and on every signature request; users are told to use one controller per UP.
- **Status:** ⏳ Accepted (property of LSP6)

#### I-08 — The page's checks are only as trustworthy as the RPC

- **Impact:** The compatibility check, token metadata, simulation and `isValidSignature` are read from the RPC of the chosen network. A malicious or broken RPC (for example a custom one) could make a harmful transaction look safe. MetaMask signs with its own RPC and shows the final data, but it only sees the wrapped call to the Key Manager.
- **Mitigation:** built-in networks use public RPCs; RPC and wallet chainIds must match; the user signs in MetaMask.
- **Status:** ⏳ Accepted. Recommendation: use a trusted RPC, especially with the custom option.

#### I-09 — Decoding covers only common calls; opaque content cannot be interpreted

- **Impact:** ERC-20/721/1155 transfers and approvals, Permit2 `approve` and LSP7/LSP8 calls are decoded, with strong warnings on approvals (including "unlimited"). Router calls (swaps, bridges, marketplaces), batched calls and `personal_sign` requests over a hash cannot be interpreted: an approval hidden inside them is not detected.
- **Mitigation:** such requests carry an explicit "not recognised / not readable" warning, raw data is shown, six well-known contracts are named when they have code on the chosen network (Permit2, Seaport 1.5/1.6, LI.FI Diamond, LI.FI Permit2 Proxy, 0x AllowanceHolder), also as the spender of a Permit2 signature with the note that a name says who receives the call, not what it does. The disclaimer states that ChainIntegrate takes no responsibility for requests approved on unclear content.
- **Status:** ⏳ Accepted (inherent to a generic wallet)

#### I-10 — Site identity relies on Reown Verify

- **Impact:** The dApp's name and URL are self-declared. The page rejects requests that Reown marks `INVALID` or as a scam, and warns on `UNKNOWN`. The Sign-In-with-Ethereum check compares the message's domain with the site's declared URL, so it catches a login message for another domain, but not a site that lies about its own URL while Verify is `UNKNOWN`.
- **Status:** ⏳ Accepted; the warning on `UNKNOWN` is shown on every request

#### I-11 — WalletConnect relay: privacy and availability

- **Impact:** Sessions go through Reown's servers, which see the session metadata (addresses, network, dApp). The Project ID is public by design; it lives in `config.js` on the server (git-ignored) and is protected by Reown's domain allowlist. If Reown is unavailable, the bridge does not work; funds are not affected.
- **Status:** ⏳ Documented in the disclaimer

#### I-12 — Redeployed UPs cannot receive ERC-721 / ERC-1155 safe transfers

- **Impact:** Safe NFT transfers call `onERC721Received` / `onERC1155Received` on the recipient. LSP0 answers them only through an LSP17 extension and otherwise reverts (`NoExtensionFoundForFunctionSelector`). Redeployed profiles usually have none, so marketplace purchases fail ("wallet cannot receive"), as seen on OpenSea during the live tests.
- **Mitigation:** the compatibility check shows, per standard, whether the UP can receive NFTs and why not (no extension, or an extension without code on that network).
- **Status:** ✅ Addressed by `up-nft-receiver.html` and `contracts/NFTReceiverExtension.sol` (see R-05). The fix is opt-in per UP and per network. **Published, with source verified, on Base, Polygon, Avalanche, Arbitrum One and LUKSO (status in `contracts/README.md`); enabled on the maintainer's UPs on Base and Polygon, and on the personal UP on Arbitrum One (2026-10-05).** **Verified on Base mainnet (2026-09-29):** after enabling it on the maintainer's personal UP (`0x328A…317b`), the UP bought an ERC-1155 (BasePaint) on OpenSea through Seaport 1.6 and received it, and the controller's permissions were unchanged.
- **Update (2026-10-05): LUKSO's official extension.** LUKSO already publishes `ERCTokenCallbacks` (`@lukso/lsp17-contracts` v0.17.4, `0x082d49D8487d2ed2527440c7879C66d850daaBc5`, Nick's factory with salt `0xfeed…feed`) on Base, Polygon, Arbitrum One, Avalanche and many other chains, not on LUKSO mainnet. The page now registers it for the three receiver callbacks. Its address was checked against the CREATE2 formula and its runtime hash against LUKSO's `deployments/contracts.json`; the page checks that hash on the network before using it. `supportsInterface` stays on `NFTReceiverExtension`, because `ERCTokenCallbacks.supportsInterface` also returns true for the LSP17Extension interface (`0xcee78b40`), and a UP registering it would declare being an LSP17 extension. Where ours is not published, `supportsInterface` goes to the official one and the plan says so. Where the official one is missing, ours is used for everything. UPs set up with ours keep working; the page offers to move their callbacks (`CHANGEEXTENSIONS`, same atomic batch and exact permission restore). ERC-777's `tokensReceived` is not registered. Tested on a local chain with LUKSO's exact creation code (24 checks: fresh UP, move from ours, only the official one, an official address without code), plus the Identity page's capability check.
- **Review of the fix (maintainer's audit of PR #33):**
  - **Data keys.** Each key is `bytes10(keccak256("LSP17Extension"))` + `0x0000` + the selector left-aligned in 20 bytes, as in `LSP2Utils.generateMappingKey(bytes10, bytes20)`. Each value is exactly 20 bytes, the extension address; the 21-byte "forward value" form is not used.
  - **Permission bits.** The temporary grant adds only `ADDEXTENSIONS` (`0x08`) and/or `CHANGEEXTENSIONS` (`0x10`), and only the bits the controller lacks.
  - **Restore.** The restore writes back the exact 32 bytes read from the UP, not a recomputed value.
  - **No side calls.** The batch holds only `setData`, `setDataBatch` and `setData`, each executed by the Key Manager on the linked UP with no value. In LSP0/LSP6 0.12.1 and 0.14 this makes no external call while the permission is elevated.
  - **How it was checked.** The page's own batch-building code was executed and every payload decoded, across four scenarios; all 32 checks pass.
- **Residual risk (low).** The permission bytes are read right before sending. If, between that read and the block that includes the transaction, **another** controller changes this controller's permissions, the restore step writes the older value and silently undoes that change. The grant step is computed from the same read, so it has the same window. This needs two controllers acting on the same UP within seconds, and a client-side page cannot close the window. Mitigation: do not change a controller's permissions from elsewhere while this page's transaction is pending; afterwards, the page's final check compares the controller's permissions with the original value and reports any mismatch.

#### I-13 — The vendored WalletKit bundle runs with full access to the page

- **Impact:** `vendor/walletkit-1.6.0.min.js` is third-party code. A tampered copy could alter requests or answers.
- **Mitigation:** the file is committed, pinned to an exact version, with its SHA-256 and rebuild steps in `vendor/README.md`, and served from the same origin (no CDN).
- **Status:** ⏳ Accepted. Recommendation: rebuild and compare the hash on every update.

### 7.4 Checked and found correct

- **Wrapping.** The transaction sent to MetaMask decodes as `KeyManager.execute(UP.execute(0 /* CALL */, to, value, data))` with the dApp's exact `to`, `value` and `data` (asserted in the tests). No `DELEGATECALL`, `CREATE` or `STATICCALL` path exists.
- **ERC-1271.** In `@lukso/lsp-smart-contracts` 0.14.0, LSP6 `isValidSignature` recovers the signer with `ECDSA.tryRecover(dataHash, signature)` and returns `0x1626ba7e` only if it holds SIGN. The page recovers the signer from the same hash (`hashMessage` for `personal_sign`, `TypedDataEncoder.hash` for EIP-712) before asking the UP.
- **Permission bits and data keys.** The permission table matches `LSP6Constants.sol`; SIGN is bit 21. The LSP17 extension key is `0xcee78b4094da86011096` + `0000` + selector + zero padding, as generated by `LSP2Utils.generateMappingKey` in LSP0.
- **Injection.** A Sign-In message containing `<img src=x onerror=…>` is displayed as text and does not execute. dApp names, URLs, messages, addresses and errors are always written with `textContent`.
- **Known-contract names.** The five addresses were checked on the block explorers and in each project's documentation. A name is never shown for an address without code on the chosen network (tested).

### 7.5 How it was verified

- **Mocked end-to-end suites** (Playwright + Chromium, mocked MetaMask with real ECDSA signatures, mocked RPC and WalletConnect):
  - `up-wallet.html`: 57 checks. They cover the compatibility check and its re-runs on MetaMask account/network changes, pairing and session rules, every rejection rule, decoding and warnings (approvals, unlimited amounts, NFTs, unknown calls, known contracts), LSP6 error decoding, simulation, the real send path and its wrapping, the M-09 case, signatures (SIWE phishing, typed data, orders, missing chainId, SIGN permission, UP refusal), the modal window and the language toggle.
  - `up-walletconnect-basenames.html`: 36 checks.
- **Live tests by the maintainer on mainnet**, with the maintainer's personal UP redeployed at `0x328A…317b`:
  - Base: a Basenames name registered to the UP including the primary-name signature (tx `0x73037e94…`), later transferred;
  - Polygon: Sign-In with OpenSea (ERC-1271 accepted by OpenSea), a POL → EURe swap through 0x AllowanceHolder (tx `0x390a2feb…`), a transaction to LI.FI (tx `0x5a61bb4f…`);
  - blocks observed in practice: wrong MetaMask account (not a controller), insufficient controller gas, message-signing formats refused;
  - an OpenSea session left half-open after reloading the dApp was fixed by disconnecting and reconnecting (no issue in the bridge).

---

## 8. Rev. 5 — Gas relay: Extension4337, paymaster, relayer

| | |
|---|---|
| **Date** | 2026-10-01 |
| **Scope** | LUKSO `Extension4337` (deployed bytecode = `@lukso/lsp17-contracts` 0.17.3 = `@lukso/lsp-smart-contracts` 0.17.4) integrated with the official LUKSO `UniversalProfile` / `LSP6KeyManager` 0.14.0 and 0.12.1 and EntryPoint v0.6; `contracts/UPPaymaster.sol`; `tools/relayer/relay.js`; the setup and revoke batches built by `up-gas-relay.html`; the three UPs set up on Base (ChainIntegrate `0x4a26…8c27`, personal `0x328A…317b`, Birra20venti `0x1d62…E718`) |
| **Method** | Independent AI-assisted review on a separate account, with the exact npm sources, read-only on-chain reports of the three UPs and a local chain running the real EntryPoint v0.6, LUKSO 0.14.0 / 0.12.1 bytecode, the deployed `Extension4337` creation code and `UPPaymaster` compiled from source (main run 39 of 41 checks passed on both versions; the 2 failures were P5a, a test artifact, and an isolated revoke run then passed; extra probes E1 and E3 passed, E2 observed). Cross-checked by the maintainer's assistant against the project's own local tests. **Not a professional audit.** Full report: `tools/audits/2026-10-01-extension4337-ups.md` (not published on the website) |

### 8.1 How authority is enforced

An operation is checked twice, on two different principals, against the same `callData`:
- **validation** checks the **signer**: `Extension4337` requires the 4337 bit, then asks the Key Manager (`lsp20VerifyCall`, read-only branch) whether the signer's own permissions and AllowedCalls allow the call;
- **execution** checks the **EntryPoint**: the UP is called with `msg.sender` = EntryPoint, whose permissions are exactly `0x500` (SUPER_CALL | SUPER_TRANSFERVALUE).

Both must allow the call. Nothing that needs SETDATA, CHANGEOWNER, extensions or DELEGATECALL can pass the second check.

### 8.2 Properties

| Property | Verdict |
|---|---|
| P1 — only a 4337 controller gets an op validated, within its own permissions and AllowedCalls | Holds |
| P2 — nothing through the EntryPoint changes UP data, permissions, extensions or owner | Holds, on one invariant (G-M2) |
| P3 — no replay across chains, UPs, nonces or EntryPoints | Holds (`userOpHash` binds all four) |
| P4 — the paymaster pays only for allowlisted UPs within the cap; only the owner moves the deposit; the relayer cannot redirect funds | Holds (griefing nuance: G-M1) |
| P5 — the revoke batch restores the pre-setup state exactly | Holds |

The three UPs are configured identically and as documented: `AddressPermissions[]` = URD (`0x060080`), controller (`0xff3f06`), EntryPoint (`0x500`); no AllowedCalls; extension key → `0x6D37…d4B2`. **Verdict for each: the 4337 setup adds no way to move funds beyond what the controller key already allows** (see 8.5 on what the "small amounts" advice really refers to).

### 8.3 Findings

| # | Severity | Finding | Status |
|---|---|---|---|
| G-H1 | High (operational, by design) | A compromised 4337 controller key can drain its UP **without holding gas**, with a MetaMask-signable signature. It grants nothing the key could not already do, but removes the "fund the key first" friction | **Accepted.** The exposure is the controller key itself, with or without 4337 (see 8.5); optional: a separate daily controller with minimal permissions and AllowedCalls |
| G-M1 | Medium | An allowlisted UP can grief the paymaster: an op that passes validation and reverts at execution is still charged, and anyone can submit it to the EntryPoint directly, bypassing our relayer's execution simulation | **Accepted with mitigations:** small deposit, per-op cap, allowlist only trusted UPs, remove a UP that misbehaves. Optional later: staked paymaster with `postOp` throttling |
| G-M2 | Medium | P2 rests on a single invariant: EntryPoint permissions = `0x500`. If a batch ever granted it SETDATA, the relayer path could rewrite the UP | **Fixed (monitoring).** Done: `up-gas-relay.html` section 2 (it was section 5 until it was moved up), a read-only check that runs by itself of EntryPoint = exactly `0x500` (error otherwise, with the advice to turn 4337 off and set it up again), extension key and code hash, controller list (duplicates, empty entries, leftover extension permissions, CHANGEOWNER, DELEGATECALL, 4337 signers), paymaster code, owner, cap, deposit and allowlist, and the site relayer; tested including a tampered EntryPoint. Done too: `tools/relayer/monitor.js`, the same checks every hour on the server for every listed UP, paymaster and the relayer, with email on change (tested with a tampered EntryPoint) |
| G-L1 | Low | `UPPaymaster` is unstaked and has no `postOp` accounting | Accepted (private use, EntryPoint v0.6) |
| G-L2 | Low | The URD holds REENTRANCY + SUPER_SETDATA (stock LUKSO URD permissions); not reachable through the 4337 path | Accepted |
| G-L3 | Low | The relayer bounded `preVerificationGas` only from below; an inflated value is charged to the paymaster up to the cap | **Fixed:** `relay.js` also refuses values above 3 × the minimum + 20,000 (tested) |
| G-I1 | Info | `value: 0` in the extension's `lsp20VerifyCall` is correct: TRANSFERVALUE is checked on the value inside `execute` | No action |
| G-I2 | Info | The extension does pre-verification only; safe because execution re-runs `lsp20VerifyCall` for the EntryPoint | No action |
| G-I3 | Info | No EntryPoint on LUKSO mainnet: the extension has probably never run in production; its upstream audit status is unknown | **Answered (2026-10-03):** LUKSO confirmed in the dev chat that `Extension4337` is experimental and has never been audited. Recorded in `contracts/README.md` and `tools/PLAN.md`; closed |

### 8.4 Privilege escalation

Fourteen paths were attacked: self-calls to the UP, calls to the Key Manager, ownership functions, `batchCalls`, DELEGATECALL, calls to the EntryPoint and the paymaster, other LSP17 extensions, SUPER_TRANSFERVALUE beyond the signer's rights, callData decoded differently in the two phases, and replay. Each is blocked by a specific check (file and line in the full report). No path gives an operation more rights than its signer already has.

### 8.5 Context: where the risk to funds really is

The review's advice to keep "small amounts" on these UPs must not be read as "4337 makes a UP risky". The maintainer's analysis, recorded here:

- **The main risk is the controller key, and it exists without 4337.** The controller (`0xff3f06`) can move any value and any token. Its private key is a hot key: imported in MetaMask and also held by the UP browser extension. Whoever steals it can empty the UP, exactly as with any address whose key sits in a connected wallet. Without 4337 the thief only had to send a few cents of gas to the key first, which stops nobody. So the funds on a UP are exposed to the same degree whether 4337 is on or off.
- **What 4337 really adds is contract risk.** An ordinary address has no code; a UP is code (UP, Key Manager and, with 4337, `Extension4337` and the EntryPoint). The UP and Key Manager are LUKSO's long-used contracts. `Extension4337` is the least proven part: its upstream audit status is unknown and it has probably never run on LUKSO mainnet. A bug that nobody has found could in theory move funds without the key. The review found none. This, not the key, is the risk specific to 4337.
- **One key, every chain.** The same controller controls the UP at the same address on every chain, so a stolen key exposes all of them at once, as for an ordinary address reused across chains.
- **The original controller cannot be retired.** A redeploy replays LUKSO's original deployment calldata, which sets the original controller. On every future chain the UP is born controlled by that key, whatever was changed elsewhere. Rotating keys therefore helps only on chains already deployed; the original key stays the root for new ones. Nobody replaying the same calldata can take the UP over: LSP23's post-deployment step (`executePostDeployment`, which writes the controllers) runs only while the module owns the UP, inside the factory's own transaction ([lukso-network/docs#1400](https://github.com/lukso-network/docs/pull/1400)), so every replay yields the same genesis controller.
- **What actually reduces the exposure:** keep the original controller key offline and use it only for new deployments; for daily use, add a second controller on each chain, ideally a hardware wallet used through MetaMask (it signs `personal_sign`, so it works with 4337), possibly with AllowedCalls; keep in the hot key only what you are prepared to lose. These measures apply to every UP, with or without 4337.

## 9. Rev. 6 — Full-repository review (2026-10-02)

An AI-assisted review of the whole repository at `40f0bc0`, with the system live on Base and Polygon. Full report: [tools/audits/2026-10-02-full-repository.md](tools/audits/2026-10-02-full-repository.md). It reproduced all contract builds, the ethers SRI and a clean `npm audit` of the relayer, and found the earlier High/Medium findings still fixed. The two new High findings are both on the ERC-4337 signing path; neither is a flaw in LUKSO's contracts or in the EntryPoint.

| # | Severity | Finding | Status |
|---|---|---|---|
| H-1 | High | The user-operation hash the controller signs came from the RPC (`getUserOpHash` over `eth_call`); a hostile RPC could have another operation signed, and the "compare with MetaMask" box compared two copies of the same value | **Fixed:** the hash is computed in the browser with the relayer's formula and the chainId already checked against RPC and wallet (`gas-relay-client.js`, `up-gas-relay.html`); the RPC's answer is only a cross-check and a mismatch stops before signing. The signature box also shows what the operation does (UP, destination, value, nonce, paymaster, chain). Tested with an RPC that answers a foreign hash |
| H-2 | High | A 32-byte `personal_sign` by a controller with the 4337 bit is a valid authorization for a UP operation (`Extension4337` recovers from `toEthSignedMessageHash(userOpHash)`); the UP Wallet signed opaque messages for dApps after a warning | **Fixed:** the UP Wallet refuses a 32-byte `personal_sign` when the controller has the ERC4337 bit or the UP has the `validateUserOp` extension (also when the check cannot be read); the Basenames demo refuses every 32-byte `personal_sign` (and since 2026-10-03 the demo is deprecated, all actions disabled). Tested |
| M-1 | Medium | An allowlisted UP's controller can extract paymaster gas up to the cap per operation (sharpens G-M1) | Open. Caps to be sized on the real maximum cost (now lower: verification reserve 180,000 instead of 400,000); the structural fix for a public service is a verifying paymaster (`tools/PLAN.md` 2.4 / gas-service idea) |
| M-2 | Medium | An input edited while Check runs is not invalidated | **Fixed (2026-10-04):** a generation counter, bumped by every change of an input, the network or the account. A Check (Send page), a Verify (Deploy page) or a preparation (Gas page: setup, revoke, test operation) that sees it change while it runs does not enable the next step and says why. The Deploy page's own programmatic write of the expected address now invalidates too. Tested: an amount edited during Check leaves Send off |
| M-3 | Medium | After signing, a relayer failure is reported as "not sent" although the operation can still land | **Fixed (2026-10-04):** after the signature, only a clear refusal on the first try counts as not sent. Anything unclear (no answer, 5xx, 429) posts the same signed operation again: the relayer recognises it, and the EntryPoint never runs a nonce twice. The page then asks the chain. If the operation is still not there, the page says "do not send again" with nonce and hash, and keeps a record in this browser. While it is unresolved, the controller's path (Send, UP Wallet) is blocked. The relayer path is allowed, because it takes the same nonce and so at most one of the two runs. At the next Check, an operation that did arrive is reported before anything else. The UP Wallet answers the dApp "outcome unknown". On the Gas page test path, B stays on and resends the same operation. Tested with a relayer whose answers are lost (before and after sending) |
| M-4 | Medium | Deploy "matches/verified" does not bind the primary init calldata and funding | **Fixed (2026-10-04):** a shared `deploy-check.js`. Before a deploy (and on the Verify page), the initialization must be LUKSO's standard one: the UP initialized with the post-deployment module as owner, the Key Manager given only the UP's address, no extra parameters. Otherwise Verify is blocked, and the decode box says what differs. Funding is shown on its own line, in the network's currency. On a deployed profile ("already deployed", the post-deploy check, the Verify page), `UP.owner()` must be the Key Manager and `KeyManager.target()` the UP; otherwise "not the profile you expect" replaces "verified". Tested with a calldata that predicts the same address but initializes the UP for another owner, a funded calldata, and deployed profiles linked or not; the link check also on the real LUKSO contracts |
| L-1 | Low | Transactions not bound to the checked chain (`chainId` not passed) | **Fixed (2026-10-04):** every transaction on every page passes the checked `chainId` (Send, Deploy and its backup and donation, Gas relay, Identity, NFT, Publish, Test, UP Wallet). ethers and the wallet refuse it on another chain. Tested: a wallet that moves to another chain at signing time refuses, and nothing is sent |
| L-2 | Low | The ERC4337 bit not shown in permission tables | **Fixed** in the UP Wallet (also counted as privileged) and the NFT page; the deploy page already showed it |
| L-3 | Low | A controller listed twice counted as its own backup | **Fixed** in `backup-check.js` and the deploy page |
| L-4 | Low | Stale reads in the backup flow | **Fixed (2026-10-04):** after a backup write, the page's next reads wait for a node at or after that block, and every read of the list is pinned to one block (`backup-check.js` takes a block tag). A node that stays behind is not used. After each confirmation, the whole list is compared with the list at the block before: any controller that disappeared (other than the one removed) is reported, instead of "added". Tested with a simulated lagging node, on a local chain |
| L-5 | Low | The backup copies the ERC4337 bit; revoke clears it only for the signer | **Accepted (final):** the backup keeps the bit by design, so it can sign relayed operations when the genesis key is unavailable. With H-2 fixed, a 4337 signer can no longer be tricked into an authorization by a dApp through these pages; revoking the relay for a UP means revoking the bit on each controller that has it |
| L-6, L-7 | Low | Recipient gaps on the Send page; WalletConnect telemetry and SRI | **Fixed**: L-6 on 2026-10-06 (section 12), L-7 on 2026-10-19 (W-tel, section 12) |
| L-8 | Low | Minor robustness (details in `tools/audits/2026-10-02-full-repository.md`) | **Fixed** (2026-10-19). The Send page now lives in UP Wallet, which refuses a token whose `decimals()` cannot be read and checks the balance after a send. UP Wallet's simulation decodes what the token's `transfer` / `transferFrom` / `approve` returned and refuses a `false` before the confirmation window. An undecoded revert shows its first bytes instead of `[object Object]` (`gas-relay-client.js`, and the wallet's simulation errors). Token names and symbols, the dApp's name and URL, the typed-data domain name and primary type, and revert reasons are put on one line, without control or bidi characters and with a length cap, before they are shown in the log or the request box, so they cannot add fake lines. The Test page runs one test at a time (a second click sends nothing); the chain check before sending is the `chainId` in the transaction (L-1). Through the site relayer the token's return value is not decoded yet: the balance check after the send still flags it |
| I-1 | Info | `?owner=` or an RPC-read owner can choose the paymaster the user funds | **Covered by GS-1** (2026-10-06): every Top up, cap and withdraw button needs the connected account to be the computed paymaster's on-chain owner, so a link with someone else's owner cannot be funded by mistake, and the page warns when the owner comes from the link |
| I-2 | Info | Admin gas page: cap and withdraw amounts shown without their unit; withdraw accepts any destination | **Fixed** (2026-10-19): before the wallet opens, every top up, cap and withdrawal is repeated with the network's name, its currency and the value in dollars (current value next to it), and the amount fields show the currency. A withdrawal to the zero address or to a contract that is not a Universal Profile is refused |
| I-3 | Info | Admin gas page: the setup silently replaces another `validateUserOp` extension; the plan is built from state, not from the payloads | **Fixed** (2026-10-19): the plan adds what the transaction really writes, decoded from its payloads (key, current value → new value). Replacing another extension is said in the plan (old → new) and needs a ticked acknowledgement. The browser remembers the replaced extension, and turning 4337 off from the page puts it back, if it still has code |
| I-4 | Info | The configuration check and the monitor do not check the Key Manager's `target()` nor pending owners | **Fixed** (2026-10-19): both check that the UP's owner is a Key Manager whose `target()` is the UP. Both report an ownership transfer in progress (LSP14 `pendingOwner`) of the UP, and the monitor and the paymaster panel also report one for the paymasters. Limit: a controller missing from `AddressPermissions[]` still cannot be found from the chain alone |
| I-5 | Info | "Compare with MetaMask" overstates what it proves | **Covered** by the H-1 fix and the sign box: the hash is computed by the page, checked against the RPC's, and the box shows UP, recipient, value, nonce, paymaster and chainId next to it |
| I-6 | Info | Guide inconsistencies around the controller key | **Fixed** (2026-10-19): the guide says in both languages that a stolen genesis key cannot be replaced on networks where the profile does not exist yet (the thief can deploy it first), and that "offline" in setup (B) means removing it from MetaMask as well. The two setups (A, B) had already reconciled "main account" vs "not your daily wallet" |
| I-7 | Info | Signatures are not bound to the UP | **Fixed** (2026-10-19): UP Wallet flags in red a SIWE whose account is not the UP, a Permit whose `owner` is not the UP and an EIP-3009 authorization whose `from` is not the UP, and shows every `TransferWithAuthorization` / `ReceiveWithAuthorization` as a signed transfer (amount, recipient, token) with a danger warning |

**Key concentration (report section 7).** The cassa is paymaster owner, deploy payer and full-permission backup of the three UPs on Base and Polygon. Agreed direction: move the backup off the cassa to a separate key (ideally a hardware wallet, never from the same seed as the cassa), then remove the cassa from the six controller lists; the paymaster can also change owner (two-step `transferOwnership` / `acceptOwnership`) without changing its address. **Done on 2026-10-03:** on all six UP/network pairs the cassa was removed and a separate key added as backup (`tools/logs/2026-10-03-backup-rotation.txt`); it is still a hot key, to be replaced by a hardware wallet. The cassa remains paymaster owner and deploy payer; the paymaster is on hold.

## 10. Rev. 7 — `UPVerifyingPaymaster` review (2026-10-04)

An AI-assisted review of `contracts/UPVerifyingPaymaster.sol` alone, on the day it went live. Full report: [tools/audits/2026-10-04-UPVerifyingPaymaster.md](tools/audits/2026-10-04-UPVerifyingPaymaster.md).

No Critical, High or Medium bug in the code. Every property a verifying paymaster must hold was checked and reproduced: 21 checks, 15 unit and 6 through the real EntryPoint v0.6. The properties:
- only the signer's approval sponsors an operation;
- an approval is bound to one operation, chain and paymaster, and used once;
- the cost is pinned and capped;
- the validity window is signed and enforced;
- no signature malleability;
- only the owner withdraws.

| # | Severity | Finding | Status |
|---|---|---|---|
| VP-H1 | High (operational, by design) | Whoever holds the signing key can approve operations for any sender, up to the cap each; the total is bounded only by the deposit | **Mitigated off-chain.** The key lives only on the server (mode 600), separate from the owner (the cassa). Approvals last 5 minutes; per-UP daily quotas and per-chain daily budgets are enforced in the service. Deposits are kept small and caps are sized on the real maximum cost (Avalanche lowered to 0.01 AVAX). "Stop now" on the gas page (`setSigner(0)`) is the break-glass. The monitor checks the signer and the deposit every hour, and since this revision raises a problem at once when a deposit falls fast (more than 2 caps, or more than half, between two runs). The weekly report shows what was paid |
| VP-L1 | Low | Cannot be staked, so public ERC-7562 bundlers refuse it | **Accepted:** it works only with the site's own relayer; written in `contracts/README.md`. Staking functions would need a new contract |
| VP-L2 | Low | `withdrawTo(0, …)` would burn the funds (owner only) | **Fixed in the page:** the gas page refuses the zero address in both withdraw forms (sections 3 and 3b), before MetaMask. The contract is unchanged: a fix there would need a new address on every chain |
| VP-L3 | Low | The cap is in native units, which differ per chain | **Done:** set per chain (0.01 AVAX, 0.0003 ETH on Base, its own value on Polygon); the page shows the currency |
| VP-I1 | Info | Its deterministic address differs from `UPPaymaster`'s | **Done:** `0xbEA7…d21e`, computed from the committed build input; relayer and monitor configured with it |
| VP-I2 | Info | `acceptOwnership` reverts with `NotOwner()` for a non-pending caller | **Accepted:** cosmetic; would need a new contract |
| VP-I3 | Info | The service must sign with EIP-191 `personal_sign` | **Done:** it does; covered by the signing-service tests |
| VP-I4 | Info | No events for funding and withdrawals | **Accepted:** the EntryPoint emits `Deposited` / `Withdrawn`; the weekly report reads the EntryPoint |
| VP-I5 | Info | No reproducible build committed | **Done before the review was filed:** `UPVerifyingPaymaster.input.json` and `.json` (creation code, runtime hash, address formula) |

## 11. Design decisions on paid subscriptions (2026-10-04)

These are deliberate choices, recorded so that they do not look like oversights later. They are not findings.

| # | Decision | Why | If it ever needs to change |
|---|---|---|---|
| D-1 | **Anyone can read a UP's subscription status and balance**, without a signature. The sponsor service's `/check` answers for any address with: none / requested / paid / active, the balance and the price. The subscription page shows this under the UP field, without MetaMask. | The Send page and the UP Wallet call `/check` before every operation, to offer the relayer option and show the balance. A signature there would cost the user one more prompt each time. The data is public anyway: the payment is a USDC transfer from the UP to ChainIntegrate's UP, and every sponsored operation is a public `UserOperationEvent` of the paymaster, with the UP's address. Together with the public price list, they give the subscription, the usage and the balance. Connecting MetaMask on the page would not hide anything: the service can be queried directly. | A read signed by the UP's controller (a `personal_sign` message with a timestamp, checked against the UP's permissions), on the page and in the relayer option. |
| D-2 | **The e-mail is never returned by the service.** Only the operator (server file, mode 600) and the user's own inbox see it. | Personal data: given only for the activation and the balance alerts. | — |
| D-3 | **Activation and top-ups are manual.** The service records a payment but credits nothing until the operator runs `activate`. There is no automatic charge or renewal. | The operator checks each payment before crediting. Nothing moves the user's funds except the user's own signed payment. | — |

## 12. Rev. 8–9 — Launch reviews of the whole system (2026-10-04 and 2026-10-05)

Two AI-assisted reviews of the whole system, the public toolkit and the private signing service together: on 2026-10-04 (`ae025ea`, service `b68a5cc`) and on 2026-10-05 (`77e9d30`, service `7b5c6e4`, with paid subscriptions). The second supersedes the first. Both reproduced the four contract builds byte for byte, checked the ethers SRI, installed both server lockfiles (0 vulnerabilities) and re-ran the EntryPoint v0.6 harnesses. **Not a professional audit.**

The full reports are in the private repository of the service, because they describe its code and its open issues in detail. This section summarizes them.

**Verdict.**
- No Critical or High finding.
- H-1 and H-2 (section 9) are fixed, with no bypass. The split of the gas page into `gas-relay-page.js` preserved both.
- The contracts are unchanged and reproducible.
- The new subscription page builds the payment from its own constants and only lets the service's answer *block* a signature, never drive it.
- One Medium, on the availability of the paid service: no funds at risk and no UP at risk.

| # | Severity | Finding | Status |
|---|---|---|---|
| SP-A | Medium | Signing service: the subscription bootstrap can be abused to use up a chain's daily sponsorship budget (denial of sponsorship to paying customers; no funds lost) | **Fixed** (rev. 10): a subscription payment is approved only for a set-up Universal Profile holding the amount; budget reserved by an approval ends when the approval expires, and the real on-chain cost replaces it |
| SP-B | Low | Signing service: the address that receives a UP's low-balance e-mails can be set by someone who does not control the UP | **Fixed** (rev. 10): the address comes from the last paid subscription |
| SP-C | Low | Signing service: balance checked at approval, charged at execution (a small overdraft is possible; financially negligible) | **Fixed** (2026-10-19, private service): an approval holds its price on the balance until the operation is charged or the approval expires; a new approval needs the balance minus what is held, across chains |
| GS-1 | Low | `up-gas-relay-admin.html`: the sponsor paymaster's **Top up** button is not gated on the owner. A page opened with `?owner=<other>` computes another paymaster, and the cassa could fund one it does not own (carries G-N5) | **Fixed** (2026-10-06): both Top up buttons need the active account to be the paymaster's on-chain owner, checked again right before sending; an owner taken from a link that differs from the one saved in the browser is shown as a warning and not saved over it |
| GS-2 | Low | `gas-relay-client.js`: one pending-operation record per network and UP. Signing a second relayed operation while one is outstanding replaces the first record, so a "it arrived after all" notice can be lost (no double spend: same nonce) | **Fixed** (2026-10-19): a list per network and UP (up to 10; an older page's single record is read as a list). Each unclear operation that lands after all is reported once, one per check; one whose nonce another operation used is dropped without a false report; while waiting for its own operation, the page also reports an earlier one that landed. A failed read changes nothing |
| N-1 | Low (privacy) | `up-identity.html` / `asset-list.js`: images of airdropped tokens are loaded automatically, so a token's creator can learn the viewer's IP address and when the UP was viewed | **Fixed** (2026-10-06): images and LSP4 metadata load by themselves only from inline data, ipfs:// through the page's gateways, and the gateways' and the indexer's own image hosts; anything else shows a dashed thumbnail and loads on a click, with a note saying that server will see the IP. The profile's own LSP3 images are unchanged |
| N-2 | Low | `up-identity.html`: the profile write takes the Key Manager from the RPC without the `deploy-check.js` link check (impact benign: a call from the controller, value 0) | **Fixed** (2026-10-19): before simulating, the page runs `DeployCheck.link` on the UP's owner (the UP is owned by it and it controls this UP); otherwise it stops, names the owner and what it controls, and signs nothing |
| L-6 | Low | Send page: the UP's own Key Manager, the EntryPoint and the paymasters are not refused as recipients (carried from section 9) | **Fixed** (2026-10-06): the Send page refuses them before any simulation, naming the contract and why |
| SP-2 | Info | Signing service: no timeout on the RPC calls of an approval | **Fixed** (2026-10-12): every RPC request of the service fails after 30 s (configurable) instead of 5 minutes |
| F2-2 | Info | `up-subscribe.html`: the e-mail reaches the service with the approval request, before the user signs | **Fixed** (2026-10-19): the approval request carries no e-mail; after the controller signs, `gas-relay-client.js` sends it to `/relay/sponsor/email` with the operation's hash and the signature, and sends the payment only once it is recorded. The service records it only for a payment it approved, with no e-mail yet, signed by a 4337 controller of that UP |
| N-3 | Info | No Content-Security-Policy on the site (section 5) | **Fixed** (2026-10-19): per-page `script-src` with the hashes of the inline scripts (`<meta>`, written by `tools/csp.js`, checked in CI) plus a fixed nginx policy for everything else; inline `onerror` handlers removed. Checked in Chromium on every page: no violation, and a script or `onerror` handler injected into the page is blocked. The nginx policy is live (checked with `curl -I` on 2026-10-19). See I-03 |
| W-tel | Info | WalletConnect: telemetry not turned off on `Core`; `vendor/walletkit-1.6.0.min.js` loaded without SRI (same origin) | **Fixed** (2026-10-19): the walletkit bundle is loaded with SRI on both pages that use it; every `Core` is created with `telemetryEnabled: false` and its event client muted before it starts (2.25.0 sends an "INIT" event with the client id even with telemetry off; checked: no request to `pulse.walletconnect.org` any more). The dApp-side bundle (`vendor/signclient-2.25.0.min.js`) was rebuilt to export `Core` for the same |
| — | Info | `/check` gives any UP's status and balance to anyone | Accepted: decision D-1 (section 11) |
| — | Info | Subscribers' e-mails: erasure on request | Done: written procedure in the service's runbook |
| M-08 | — | Confirm on the live site that `/.git/HEAD`, `/tools/…` and `*.md` are not served (the reviews had no access to it) | **Verified** (2026-10-19): nginx returns 404 for dot files, `/tools/` and `*.md` by itself (`snippets/crosschain-deny.conf`), not only through the git clone's layout. Checked on the live site with curl: `/.git`, `/.git/HEAD`, `/.gitignore`, `/.htaccess`, `/tools/`, `/tools/decrypt.js`, `/AUDIT.md`, `/README.md`, `/vendor/README.md` give 404; the pages, images, `vendor/` scripts and `/relay/info` still give 200 |

**Carried, by design:** VP-H1 (the signing key can approve operations up to the cap until the deposit or the daily budget runs out; mitigated by the dedicated key, caps, budgets, 5-minute approvals, `setSigner(0)` and the monitor's drawdown alarm) and VP-L1 (the sponsor paymaster cannot be staked: site relayer only).

**Order of the fixes:** SP-A and SP-B first, because subscriptions are open (fixed in rev. 10, verified live on 2026-10-05 on Base, Polygon and Arbitrum One); then GS-1, N-1 and L-6 (fixed on 2026-10-06); then the rest.

## 13. Rev. 11 — Re-audit of the whole system (2026-10-12)

AI-assisted review of `Cross_Chain` @ `1eabad2`, the signing service @ `f423066` and the new Android app `up-wallet-android` @ `dd67424`; it supersedes the reviews of section 12. The full report is in the service's private repository. Not a professional audit.

**Verdict.**
- Good for the current scope once W-H1 is fixed; it is fixed below.
- The contracts are byte-identical and unchanged.
- SP-A, SP-B, GS-1, N-1, L-6, and H-1 / H-2 of section 9 were checked again and are fixed.
- The Android app has a minimal attack surface: no backup, no cleartext, no exported service, no keys. Its native `fetch` only reaches the site's `relay/` paths.

| # | Severity | Finding | Status |
|---|---|---|---|
| W-H1 | High | `up-wallet.html`: the refusal of 32-byte `personal_sign` (H-2) was checked only on the chosen network. A `personal_sign` signature carries no chain: asked on LUKSO, or on any network without the 4337 setup, it could authorize an operation of the same UP on a network where the UP has it, and drain the UP there | **Fixed** (2026-10-12): every 32-byte `personal_sign` from a dApp is refused, whatever the network; the message says why. Tested: refused with a controller without the ERC4337 permission and a UP without the extension The Android app carries the fix from 0.7.15 (it bundles the page) |
| W-L1 | Low (privacy) | `up-identity.html`: the profile's own avatar and background loaded by themselves; a link to the page with a crafted UP made the viewer's browser call a server chosen by that UP's owner (N-1 residual) | **Fixed** (2026-10-12): the same rule as token images. IPFS and inline images load by themselves; others wait for a click |
| W-L2 | Low | Arc: the native currency (USDC) is handled with 18 decimals; if Arc used 6, native amounts would be off | **Checked** (2026-10-12): the relayer's native balance read by the RPC, 0.527157980590810174 with 18 decimals, is the balance Arc's explorer shows (0.52715798 USDC). Arc's native USDC has 18 decimals, as the project assumes (its ERC-20 interface, used by the subscription page, has 6). No change needed |
| W-L3 | Low | Relayer: the minimum `preVerificationGas` adds an L1 data fee only on OP-stack and Arbitrum chains; an L2 of another kind would be under-reimbursed | Accepted: Arc is presented as a layer 1, so no L1 data fee is expected; the risk would be only to the relayer's own funds, which the monitor watches (low-balance alert) |
| W-L4 | Low | `usd-price.js`: a Chainlink price up to 24 h old is accepted, and round completeness is not checked | **Fixed** (2026-10-12): a price is also stale when its round is not complete (`answeredInRound < roundId`) or its update time is missing or in the future. The 24 h window stays, since some of these feeds update once a day. Operator tools only |
| — | Info | dApp requests: the gas relay's EntryPoint and paymasters were refused only by panel 6, not on the dApp path | **Fixed** (2026-10-12): refused on the dApp path too |
| — | Info | `asset-list.js` accepted `data:image/svg+xml` image URLs | **Fixed** (2026-10-12): removed from the accepted formats |
| — | Info | EIP-7702 delegated accounts are accepted as plain wallets by panel 6 | Accepted: they are wallets |
| — | Info | Recipient by name: index names are not unique | Accepted: name, full address and the warning are shown, and the address is checked on the chain |
| — | Info | Relayer `allowedOrigins` defaults to `[]` | **Checked** (2026-10-12): the server's configuration lists the site's origin |
| — | Info | `up-subscribe.html`: the sign box does not decode the inner USDC transfer (receiver and amount are page constants, checked against the service and covered by the signed hash) | Open: optional |
| — | Info | Android: `uuid` advisory reaching the app through `@metamask/connect-evm` (no upstream fix yet; negligible for this use); the `ws` advisory is only in the build toolchain | Tracked |
| — | Info | No CSP; browser-visible Alchemy / WalletConnect keys (domain-restricted) | CSP fixed (N-3, section 12); the keys are accepted (domain-restricted, not secret) |
| — | Info | MetaMask Connect license (non-commercial or up to 10,000 monthly users) | Noted in the app's README and footer |

The items that were still open from section 12 (SP-C, GS-2, N-2, F2-2, N-3, W-tel, M-08) keep their rows there; SP-2 was fixed the same day. By 2026-10-19 all of them are fixed, M-08 verified on the live site (rev. 12).

**Server follow-up the same day (operations, not a finding).** Free public RPCs throttled the server on Polygon (`polygon.drpc.org` refused about one log read in five, then `polygon-bor-rpc.publicnode.com` refused some too). The relayer and the signing service's approvals now use an Alchemy key made for the server: Node API only, no domain restriction, allowlisted to the server's IP, kept only in the two configuration files under `/etc` (mode 600), written without appearing on a command line. The signing service reads events through a separate public RPC (`logsRpc`), whose failures only delay charges, never lose them. The site keeps a public RPC (each visitor's browser makes its own requests). See `tools/relayer/README.md` and the service's `OPERATIONS.md`.

---

## 14. Scope of the next review: changes since 2026-10-19

Brief for the next review, an external AI-assisted one of the **whole project** (the three repositories, everything in them). Not findings: what changed since the last review, which deserves the closest look, and the items already known. Reviewed so far only by the maintainer, with local tests and live tests on the networks named.

**Commits.** `Cross_Chain` from `7916adb` (2026-10-19) to the current `main`; `up-wallet-android` from `dd67424` (reviewed on 2026-10-12) to the current `main` (0.9.2); the private signing service from `f423066` (its changes are summarized below; its reviewer gets the repository separately).

### 14.1 The phone key (Android app 0.9.0)

The app no longer signs through MetaMask: it creates a secp256k1 key on the phone and signs with it, after the fingerprint or the PIN, for every signature.

- **App** (`up-wallet-android`): `android/.../PhoneKeyPlugin.java` (the key encrypted with an AES-256-GCM Android Keystore key bound to user authentication for every use, StrongBox when available; the private key decrypted only to sign, then wiped; each signature checked against the stored address), `Secp256k1.java` (Bouncy Castle: RFC 6979, low s, v 27/28; JUnit vectors from ethers), `app/phone-key.js` (the EIP-1193 provider announced through EIP-6963: `personal_sign`, `eth_signTypedData_v4`, `eth_sendTransaction` built and sent raw; reads forwarded to the network's RPC).
- **Site**: `up-backup.html`, "Authorize a phone": adds the phone's address as a controller with `0xa40500` (`SUPER_TRANSFERVALUE`, `SUPER_CALL`, `SETDATA`, `SIGN`, `ERC4337`) and `AllowedERC725YDataKeys` limited to `LSP3Profile`; revoked with the existing "Remove". The texts for the app (`PHONE_I18N` in `up-wallet.html`, `PHONE_TEXT` in `gas-relay-client.js`) apply only when the app marks the page (`html.phone-key`).
- **Look at:**
  - the provider signs whatever the page asks: the page's checks (the 32-byte refusal of H-2 / W-H1, the request window) are the only gate, and the vendored WalletConnect bundle runs in the same page (I-13). Is anything reachable that asks for a signature without the request window?
  - whether `SUPER_CALL` lets the phone key reach admin actions anyway (a call to the UP itself or to its Key Manager, `setData` through `execute`, LSP17 extensions), so that "never controller management" holds;
  - `ERC4337` on the phone key: a signature alone authorizes an operation of the UP, on every network where the key is a controller and the 4337 setup exists;
  - the Keystore parameters (authentication for every use, API levels below 30, invalidation when biometrics change), what happens to the key on uninstall, backup or a new fingerprint, and that the key never reaches the WebView.

### 14.2 The operator's top-up from USDC (`lifi-topup.js`, `up-gas-relay-admin.html` section 3c)

The operator's page asks LI.FI's public API for a route from USDC on Base to a network's gas token and, after the operator signs in MetaMask, deposits the result on a paymaster.

- **Checks in the page:** the transaction goes to LI.FI's Diamond (`0x1231DEB6f5749EF6cE6943a275A1D3E7486F4EaE`) on Base; its BridgeData and swap calldata are decoded; the receiver is the operator's own account and the destination the chosen network; only routes without a call on arrival (`allowDestinationCall=false`); on Arc, the USDC interface (`0x3600…`, 6 decimals) is accepted as the gas token and scaled to 18 decimals; on arrival the paymaster deposit is prepared, still signed by the operator; on Arc 0.05 USDC stays on the account for MetaMask's fee.
- **Look at:** whether a hostile or compromised API answer can pass the checks and send funds elsewhere (receiver, destination chain, token, amounts, approvals left behind), and the arrival detection.

### 14.3 Deposits and limits counted in operations

`op-cost.js` (cost of one operation per network), the operator's page, the relayer's monitor (`tools/relayer/monitor.js`, `balances.js`: minimum deposits of 100 operations for the public paymaster and 20 for the personal one) and, in the private service, a daily limit per network in operations (`dailyOps`, counting operations run plus open approvals). Look at: rounding, a missing or zero cost, and whether a limit can be passed with approvals that are never run.

### 14.4 UP Wallet

- `call-decode.js` (DeFi decoders: Universal Routers, KyberSwap, LI.FI, Across, Spark, Aave v3 and v4, CoW orders) and `abi-decode.js` (verified ABIs from Blockscout, kept 7 days in the browser): decoded text comes from untrusted calldata and from an explorer. Can it mislead (a wrong recipient or amount shown as safe), or inject?
- `token-image.js` and the profile pictures: the N-1 rule (images load by themselves only inline, on IPFS or on Alchemy's CDN).
- The UP switch (0.9.2): UP addresses saved in the browser, switching closes the WalletConnect sessions after a confirmation.
- Network switch requests refused with 4001; the controller as fallback when the site relayer cannot take an operation; unrecognised calls offered for copy or e-mail (`mailto:`, sent only by the user).

### 14.5 Relayer and signing service

`callGasLimit` up to 2,000,000 in the relayer, the signing service and `gas-relay-client.js` (before: lower). The signing service also has the e-mail after the signature (F2-2) and the balance held at approval (SP-C), already listed as fixed in section 12.

### 14.6 Known open items, not to report again

- M-1 (section 9): an allowlisted UP's controller can extract paymaster gas up to the cap per operation; bounded by the caps, open by design.
- L-07: the periodic check of the public RPC endpoints.
- Section 13, Info: `up-subscribe.html`'s sign box does not decode the inner USDC transfer (optional).
- `WALLET-BACKLOG.md`: two wording items of UP Wallet (the gas relay box when the signer is not a controller; the "admin permissions" note for a controller whose only privileged bit is ERC4337).
- Decisions: D-1 (section 11, `/check` is public); no professional audit until the paid relay service has significant users or funds.

---

## 15. Rev. 13 — External review of the whole system (2026-10-26)

External AI-assisted review of the three repositories: `Cross_Chain` @ `61b50e1`, the signing service @ `d7b36c0`, `up-wallet-android` @ `51a8b38` (0.9.2), with the brief of section 14; it supersedes the review of section 13. The full report is in the service's private repository. Not a professional audit.

**Verdict.** No Critical or High. The contracts are byte-identical and unchanged; H-1, H-2 (section 9), W-H1 (section 13), GS-1, N-1, L-6 and the service's SP-2, SP-C and F2-2 were checked again and are fixed. The phone key is "well engineered": generated on the phone, encrypted under a Keystore key that needs the user for every use, wiped after signing, never reaching the page; signing through Bouncy Castle, checked against ethers vectors in CI; permissions with no governance bit and a clean revocation. XSS clean across the new decoders; the LI.FI top-up "funds-safe"; supply chain solid.

| # | Severity | Finding | Status |
|---|---|---|---|
| PK-1 | Medium | `up-backup.html` filled the phone's address from the link (`?phone=`): a link made by someone else could have an admin authorize the attacker's key, which can move the UP's funds | **Fixed** (2026-10-26): an address from the link needs a confirmation that it is the one the app shows ("This phone" panel); without it, nothing is sent and the page says why. An address typed by hand needs none |
| WEB-1 | Medium | The response headers against framing (`X-Frame-Options`, `frame-ancestors`) and the rest of the CSP were only described in the README; the committed `.htaccess` set none | **Fixed** (2026-10-26): the nginx snippets of the live server are committed (`tools/nginx/security-headers.conf`, `tools/nginx/crosschain-deny.conf`) and `.htaccess` sets the same headers for Apache. The live site sends them since 2026-10-12 (R-02) |
| PK-2 | Low | The refusal of opaque 32-byte messages (H-2) was only in the page; the phone key signed any 32-byte digest | **Fixed** (2026-10-26, app 0.9.3): `app/phone-key.js` refuses a 32-byte `personal_sign` itself. The gas relay signs through `upwallet_signUserOperation`: the key gets the operation, checks the EntryPoint, the chain and that the sender is the page's UP, and computes the hash itself |
| PK-3 | Low | "Limited permissions" meant limited governance, not limited assets: the phone key can move all the UP's funds | **Fixed** (wording, 2026-10-26): the Backup page, the guide and the READMEs say "no admin permissions, but access to all the UP's funds". Narrower permissions (`CALL` and `TRANSFERVALUE` with AllowedCalls) are not used: they would need a list of every contract the user calls |
| PK-4 | Low | The fingerprint prompt said only "Sign a message" | **Fixed** (2026-10-26, app 0.9.3): the prompt says what is signed, built from the signed data: the message's text (or its size), the typed data's domain, the transaction's function, the operation's recipient, value and function |
| SP-A, SP-B, SP-C2 | Low | Signing service: an e-mail could be bound with the public signature of a payment already on chain; the old e-mail path on `/sign`; an operation read twice counted twice in the day's budget | **Fixed** (2026-10-26), see the service's `audits/README.md` |
| SUP-1 | Low | `vendor/qrcode-generator-1.4.4.js` loaded without Subresource Integrity or a documented hash | **Fixed** (2026-10-26): `integrity` on both loads; SHA-256 and how to rebuild it in `vendor/README.md` (identical to the npm package) |
| — | Info | `phone-key.js` forwarded any unknown method to the network's RPC | **Fixed** (2026-10-26): only read methods are forwarded; anything else is refused (4200) |
| — | Info | `dailyOps` bounds the number of operations, not their cost | Noted in the service's `OPERATIONS.md` |
| — | Info | `personal_sign` accepts either parameter order (heuristic) | Accepted: the account must be the phone key's in either case |
| — | Info | LI.FI bridge calldata decoded heuristically (first tuple) | Accepted: bounded by the exact-amount approval and the receiver and token checks |
| — | Info | The service trusts `logsRpc` for complete logs; the report dates operations by record time | Accepted: a missed log pauses customers (fails safe); the report is for the operator |

The two wording items of `WALLET-BACKLOG.md` were closed in the same change: the gas relay box points to the Backup page when the signer is not a controller at all, and a controller whose only privileged bit is ERC4337 gets its own note.

---

## 16. Scope of the next review: changes since 2026-10-26

Brief for the next review of the **whole project**, now four repositories: `Cross_Chain`, `up-wallet-android`, the new `up-wallet-extension` and the private signing service. Not findings: what changed since rev. 13 (section 15), what deserves the closest look, and what is already known. Reviewed so far only by the maintainer, with local tests and live tests (the extension on Windows 11 with Chrome: a key with Windows Hello, authorized from the Backup page, a hup.social like on LUKSO signed through WalletConnect).

**Commits.** `Cross_Chain` from `61b50e1` to the current `main`; `up-wallet-android` from `51a8b38` (0.9.2) to the current `main` (0.9.7); `up-wallet-extension` entire (new, 0.1.7); the signing service from `d7b36c0` (the fixes of SP-A, SP-B and SP-C2, already listed in section 15; `usd-price.js` copied again; the extension's origin in `allowedOrigins`, a server setting described in its `OPERATIONS.md`).

### 16.1 The browser extension (`up-wallet-extension`, new)

The UP Wallet page packaged as a Manifest V3 extension for Chrome, Edge and Brave (Chromium 121 or later), with a key of its own: the computer needs no MetaMask to use dApps. Its id is fixed (`bjndlbdefcelfamapgpimaiaboehehek`, by the manifest's `key`), because the passkey belongs to it.

- **The page** (`scripts/build.js`): the same `up-wallet.html` and scripts, taken from `Cross_Chain` at the commit pinned in `UPSTREAM.json`; ethers from npm, checked against the page's own SRI hash; the inline scripts moved to files; the page's meta CSP replaced by the manifest's (`script-src 'self'; object-src 'self'; base-uri 'none'; frame-ancestors 'none'`). `ext/ext-shim.js` sends the relay's relative calls to the site and opens the site's other pages there. Permissions: `storage`, `sidePanel`, `contextMenus`, `offscreen`; host permissions: the site only; no content scripts, no `externally_connectable`.
- **The key** (`ext/signer.html`, `ext/signer.js`, the signing window): the only place where the key is opened. A secp256k1 key created there, stored in `chrome.storage.local` only encrypted with AES-256-GCM; the AES key from a passkey through WebAuthn's PRF extension (HKDF-SHA256 of the PRF value, the credential bound to the extension's id), or from a password (at least 12 characters, PBKDF2-SHA256 with 600,000 rounds). For each request the window computes the digest from the request itself (message, typed data, transaction, ERC-4337 operation), shows it, asks for the passkey or the password, signs, checks the signature against the stored address and answers with the signature only. It refuses opaque 32-byte messages, another account, another UP's operation and EntryPoints other than v0.6. It decodes a transaction to the Key Manager (`execute(bytes)`): the UP's `execute` or `executeBatch` inside, each call's recipient, value and function.
- **The provider** (`ext/device-key.js`): announced to the page through EIP-6963 as "Computer key (UP Wallet)", with the phone key's protocol (`upwallet_signUserOperation` for the gas relay). It prepares transactions (nonce, gas, fees from the network's RPC), has them signed by the window, checks the signed transaction (sender, chain) and sends it raw. Only read methods reach the RPC. Requests reach the window through `chrome.storage.session` (`req:<id>`) and the answers come back as runtime messages.
- **WalletConnect** (`ext/wc-host.html`, `ext/wc-host.js`, `ext/wc-remote.js`): the WalletKit client runs in an offscreen document, so that sessions stay while the browser runs; the page uses it through a port, with the same calls as its own client, and its own checks and request window. A request with no wallet page open opens the wallet in a popup window; the page takes back the session's network, UP and computer key, and receives the request once its checks are green. A wallet closed with a proposal or a request not answered rejects it.
- **Since 0.1.6** (0.1.7 is the same, built with the Alchemy key for the token lists): the signing window's buttons answer only a second after the request is shown; the panel "This computer" shows the key's own balance and sends it to the page's UP ("Send the key's balance to the UP": a plain transfer, the recipient always the page's UP, the amount the balance minus the maximum fee, through the signing window); at every opening the key connects by itself (`eth_requestAccounts`, no signature) with the last UP; Chrome's "Site access" withheld is detected (`chrome.permissions.contains`) and asked for again on a click (`chrome.permissions.request`); the request notification's click focuses the wallet's tab or window (`window.__upwalletFocus`).
- **Server side**: the relayer and the signing service accept the extension's origin (`chrome-extension://bjndlbdefcelfamapgpimaiaboehehek`) in `allowedOrigins`, in their configuration files on the server; the WalletConnect project allows it in its domain list.
- **Look at:**
  - whether any extension context other than the signing window (the page, the WalletKit bundle in the offscreen document, the service worker) can obtain a signature without the window showing what is signed, or forge a `signer-result` message that the provider accepts;
  - the key's storage: the encryption, the PRF and PBKDF2 parameters, the salt and IV handling, the key wiped after signing, what an attacker with the browser profile's files (no passkey, no password) can do offline, and the password's strength floor;
  - whether the digest the window computes is always the one it shows (typed data with odd types or domains, transactions of every type, operations), and the Key Manager decoding for malformed or nested payloads;
  - the balance transfer: can anything other than the page's UP become its recipient, or its amount exceed the balance minus the fee;
  - the WalletConnect bridge: who can connect the `wc` port, the message validation, a popup opened by a dApp's request (repeated requests, a request while another waits), sessions resumed for another UP or network;
  - the build: what is copied from `Cross_Chain`, the SRI checks, the CSP; and that `tools/` and other private files never reach the package.

### 16.2 Controller names (`backup-check.js`, `up-backup.html`)

A name for each controller ("Office PC · extension"), kept on the UP on each network: an LSP2 mapping key, `bytes10(keccak256("UPWalletControllerName"))` + `0000` + the controller's address, the value the name in UTF-8 (one line, no control or bidi characters, at most 64 characters). Written by an admin controller with "Authorize a device" (same transaction) or alone (one `setData`); cleared with "Remove" (same transaction); shown on the Backup page and in the extension's panel "This computer". One key per device by choice: keys are never exported, imported or synced (documented in the READMEs). **Look at:** the names as untrusted text (injection, look-alike names, a name that misleads about who a controller is), the plans and re-reads after confirmation, and that a name never affects a permission or a check.

### 16.3 UP Wallet page and the Android app (0.9.3 to 0.9.7)

- `up-wallet.html`: UP CIE Link statements (`personal_sign` of the "up-cie-link statement v2" format, recognized only in that exact format and checked against the request: origin, chain, UP, contract, times); LUKSO Testnet (4201) and the "Every network" view on testnets; a numbered page version (0.10.0) with the extension's or the app's version; LUKSO as the starting network; the UP searched by name in LUKSO's profile index (`envio.lukso-mainnet.universal.tech`); the texts of the computer key (`html.computer-key`). Page 0.11.0: "Only simulation" and the last UP kept in the browser (`upwallet.simulate`, `upwallet.lastUp`); the site relayer ticked by itself where it is available (`GasRelayClient.attach({ defaultOn })`, unticked by the user it stays so for that network, UP and controller); Blockscout's spam only for tokens marked scam; the index read, and Alchemy's fallback to Blockscout, shown; euro stablecoins (EURe, EURC, by address and symbol) priced with Chainlink's EUR / USD feeds (`usd-price.js`, checked by `description()` as the others); Morpho's VaultBundlesV1 on Arbitrum One.
- The app: the fixes of section 15 (PK-2, PK-4) in 0.9.3; the phone key with a custom RPC (0.9.4); a quiet keep-alive notification channel (0.9.5); the version line and "Authorize a device" (0.9.6); in 0.9.7 the fingerprint prompt of a transaction to the Key Manager says what the UP does inside `execute(bytes)`, the panel "This phone" shows the key's name and its own balance, sent to the UP as in the extension, and the key connects by itself at every opening.
- **Look at:** the CIE Link checks (can a statement for another dApp, chain or UP pass as matching?), the name search (a name that resolves to a look-alike address), that the fixes of PK-2 and PK-4 hold, the site relayer on by default (an operation sent through the relayer or the paid paymaster without the user meaning it), and the euro prices (a token priced as a euro stablecoin that is not one).

### 16.4 Known open items, not to report again

- M-1 (section 9), L-07, D-1 (section 11), as in section 14.6.
- `up-subscribe.html`'s sign box does not decode the inner USDC transfer (optional, section 13).
- The EUR / USD feed addresses in `usd-price.js` were not checked against Chainlink's directory from the maintainer's session: a wrong one gives no price (its `description()` must be "EUR / USD"), never a wrong one.
- The extension's id is fixed by a key in its repository (`ext-config.json`): anyone can build a package with the same id. Chrome installs only what the user loads, and the passkey and the stored key belong to the installed copy; a future store version will have the store's id.
- No professional audit until the paid relay service has significant users or funds (section 15, README).

---

## 17. Rev. 14 — External review of the whole system, with the browser extension (2026-10-29)

External AI-assisted review of the four repositories, with the brief of section 16: `Cross_Chain` @ `3c1e147` (page 0.11.0), the signing service @ `65b4441`, `up-wallet-android` @ `8d3f363` (0.9.7), `up-wallet-extension` @ `e6f06a7` (0.1.7, new). It supersedes the review of section 15. The full report is in the service's private repository. **Not a professional audit, but an in-depth one:** the full diff of every repository since 2026-10-26, the new extension read from scratch (its key handling traced in the code, line by line), every earlier finding's fix checked again in the code, each "look at" item of section 16 worked through. Not verified from the reviewer's environment: the live site's response headers and the on-chain state (RPCs and explorers blocked by its network); the maintainer verified both live.

**Verdict.** No Critical, High or Medium. Every earlier finding is fixed, checked in the code: PK-1 and WEB-1 (Medium), PK-2, SP-A2, SP-B2, SP-C2. The contracts are unchanged (no diff in `contracts/`). The browser extension is "well engineered", held to the same standard as the phone key:
- the key encrypted with AES-256-GCM, its AES key from a passkey (PRF, user verification at every signature) or a password;
- decrypted only in the signing window, for one signature, then wiped, and the signature checked against the stored address;
- what is signed computed by the window from the request itself, the Key Manager's `execute(bytes)` decoded, the buttons armed after a moment;
- the 32-byte, other account, other UP and EntryPoint refusals in the key's own path;
- no content scripts, no `externally_connectable`, host permissions on the site only, `script-src 'self'`;
- the build pinned to a Cross_Chain commit, ethers checked against the page's SRI hash.

| # | Severity | Finding | Status |
|---|---|---|---|
| EXT-1 | Low | The extension's password fallback: the encrypted key and the PBKDF2 salt are in the browser profile, so whoever copies the profile can try passwords offline (600,000 rounds and 12 characters raise the cost; PBKDF2 is GPU-friendly) | **Accepted** (2026-10-29): the password is the fallback for a computer whose passkeys give no PRF value; the passkey is the default and the recommended way (Windows Hello on an up-to-date Windows, or Google Password Manager), and its secret never leaves the authenticator. Documented in the extension's README and in the warning; a memory-hard function (scrypt) is not planned for the fallback |
| REL-1 | Low | The site relayer is ticked by default where it is available (`GasRelayClient.attach({ defaultOn })`), the paid paymaster included: an operation can use the subscription without the user choosing that payer each time | **Accepted** (2026-10-29), by design: UP Wallet is meant to work with the site relayer almost by default, and today its main user is the maintainer. Every operation is still signed by the user, the payer is shown in the request window and on the card's gas chip, and once unticked it stays so for that network, UP and controller. To be revisited if other users ask for it |
| CSP-1 | Low | The server's Content-Security-Policy header keeps `'unsafe-inline'` in `script-src` | **Kept, by design**: the browser applies the header's policy and each page's own `<meta>` policy together, and a script must pass both. The `<meta>` policy allows inline scripts only by their SHA-256 hash (`tools/csp.js`), so it is the one that blocks injected scripts. A header without `'unsafe-inline'` would also need every page's hashes, kept in the server's configuration and changed on the server at every script change; without them it would block the site's own scripts. `'unsafe-inline'` in the header leaves the decision to the page's policy |
| EXT-2 | Info | The extension's id is fixed by a public key in its repository: anyone can build a package with the same id | Accepted (section 16.4): Chrome installs only what the user loads; the passkey and the stored key belong to the installed copy; a store version will have the store's id |
| ORIG-1 | Info | `allowedOrigins` (relayer, signing service) is a browser-side check: a non-browser client can send any `Origin`, and an empty list checks nothing | Checked: both services list the site and the extension in production (the relayer answered the extension's origin with 200 on 2026-10-28). The real authorization stays the UP's signature and the subscriber check |
| NAME-1 | Info | Controller names are untrusted labels: a misleading or look-alike name is possible | Accepted: cleaned (control, bidi, zero-width characters removed, 64 characters at most), shown as text, never used in a check; the address is always shown with it |
| RPC-1 | Info | A custom RPC chosen by the user can mislead what is read (balance, nonce, gas), not what is signed | Accepted: the key signs locally what the signing window or the prompt decodes, and the signature is checked |
| CIE-1 | Info | UP CIE Link statements: worth testing with adversarial statements | Noted: a text statement, not a 32-byte hash, shown before signing; the reviewer found no flaw |
| EURO-1 | Info | EUR / USD feed addresses not checked against Chainlink's directory | Open (`WALLET-BACKLOG.md`): display only, and a wrong feed gives no price (`description()` must be "EUR / USD"); Arbitrum One's seen right live on 2026-10-29 |

**What has been checked across the reviews.** This file is the register: each section lists the scope, what was checked and found correct, the findings and their status, and how the fixes were verified (sections 4, 6, 7.4, 7.5, 8, 9 to 15, and this one). Summary of the reviews and their results: README, "Audit trail".

---

## 18. External incident: LUKSO's email-based recovery (2026-11-17/18)

An attacker exploited a vulnerability in LUKSO's email-based Universal Profile recovery service; the LUKSO blockchain and the Universal Profile contracts were not affected ([LUKSO's post mortem](https://medium.com/@lukso/post-mortem-security-incident-in-the-email-based-recovery-system-029f6f241e2b)). Cross_Chain's tools, UP Wallet and the signing service do not use that service. The profiles operated by ChainIntegrate were checked on chain on 2026-11-18: not affected.

---

## 19. Rev. 14b and 15 — Second provider (2026-10-29) and two-provider review (2026-11-04): public summary

Published on 2026-11-24, once the findings below were fixed. Section 17 said "no Critical, High or Medium" for the review of 2026-10-29 by the first provider; the **second provider's** review of the same day (Codex) found four Medium issues, all in the signing service's accounting, kept private while they were open.

**Rev. 14b — second provider, 2026-10-29.** The rule decided for rare cases: when something fortuitous and small goes wrong (a request across UTC midnight, a late observation, a reorganization of a chain, a damaged file), the operator bears the loss, never the customer.

| # | Severity | Finding | Status |
|---|---|---|---|
| A01 | Medium | The signing service's open reservations were dropped at UTC midnight; a customer's balance could go below zero and be taken from the next top-up | **Fixed** (2026-11-24): open approvals and their holds survive midnight; a balance never goes below zero, the rest is the operator's loss |
| A02 | Medium | A renewed approval of the same operation skips the day's quota and budget | **Accepted**: the operator's limits only, no customer loss; the hold on a customer's balance is kept (2026-11-24) |
| A03 | Medium | A damaged cursor file restarted the watch at the current block: a subscription payment in the blocks in between would not be credited | **Fixed** (2026-11-24): a damaged cursor stops the watch (customers paused, the operator e-mailed); a procedure sets it again without losing blocks |
| A04 | Medium | No rollback of a charge after a deep reorganization of a chain | **Accepted** with a procedure (2026-11-24): the customer is refunded twice the charge |
| A05 | Low | WalletKit's license not served (the server answers 404 for `.md`); no license files in the clients' packages | **Fixed** on the site (`vendor/walletkit-1.6.0.LICENSE.txt`, linked from the footer); the clients with their next releases |
| A06 | Low | Documentation stronger than the threat model | **Fixed** in part (README: what "non-custodial" means, the third parties, the open-source parts); the clients' texts with their releases |
| A07 | Low | The builds depended on line endings | **Fixed** here (`.gitattributes`); the clients with their next releases |
| A08 | Low | Android: device-to-device transfer not excluded explicitly | Open: with the app's next release (the app's notice says it now) |
| A09 | Low | Nodemailer below 10.1.4 | **Fixed** (2026-11-24): 10.3.1 in the relayer, its monitor and the signing service |
| A10 | Low | The signing service's queue unbounded; `relay/info` uncached | **Fixed** (2026-11-23/24) |

**Rev. 15 — two providers, 2026-11-04.** Cross_Chain @ `0384f03`, the signing service, the extension 0.1.9 and the app 0.10.0, reviewed by two providers from the same brief. The decisions and statuses per repository: this repository's [`tools/audits/2026-11-04-review.md`](tools/audits/2026-11-04-review.md), and `audits/2026-11-04-review.md` in `up-wallet-extension` and `up-wallet-android`.

| Area | Findings | Status on 2026-11-24 |
|---|---|---|
| Signing service | SPN-01 (High): an approval's fee fields were not bounded, so its holder could take up to the cap per operation from the deposit; SPN-02, SPN-03, SPN-04 (Medium): an imitation of a UP could get unpaid operations, unbounded log lines, the subscribers' data without retention; Low and Info items | **All fixed**: SPN-01 on 2026-11-04 (no sign of use on chain), the others on 2026-11-23/24 |
| Site, relayer | CC-01 (Medium): the per-UP limit charged before the checks; CC-02 (Medium): no privacy notice for the site; Low and Info items | **Fixed**, except the L1 fee at the effective price (CC-10, with the wallets' next releases) |
| Extension | EXT-01, EXT-02, EXT-03 (Medium): the wallet page not isolated from the signing window; typed data and the UP's call arguments shown incompletely; Low items | EXT-01 to EXT-03 **fixed** (0.2.0 to 0.2.3); the Low items with the next releases |
| Android app | AND-01, AND-02 (Medium): as EXT-02 and EXT-03; Low items | AND-01, AND-02 **fixed** (0.10.1); the Low items with the next releases |

---

## 20. LUKSO documentation: extension permissions act as the profile (2026-12-14)

LUKSO now documents ([lukso-network/docs#1399](https://github.com/lukso-network/docs/pull/1399)) that ADDEXTENSIONS and CHANGEEXTENSIONS let a controller register any address for a function selector; the UP then calls that address as `msg.sender`. Such a controller can move the UP's LSP7 tokens and LSP8 NFTs, give approvals and change settings in any contract that trusts the UP as `msg.sender` (it cannot spend the LYX already in the UP). AllowedCalls and AllowedERC725YDataKeys do not limit these permissions: in practice they count as an admin permission.

| Where | Before | Now (UP Wallet page 0.15.3) |
|---|---|---|
| Backup page (`up-backup.html`) | The warning "these permissions give full control" only for ADDCONTROLLER / EDITPERMISSIONS (`BK.ADMIN`); a controller with only ADDEXTENSIONS or CHANGEEXTENSIONS was described as "limited" | The warning (adding, changing permissions, and the box under the checkboxes) for any of CHANGEOWNER, ADDCONTROLLER, EDITPERMISSIONS, ADDEXTENSIONS, CHANGEEXTENSIONS (`ACTS_AS_UP`), with a line in plain words; a non-admin controller holding one of them says so on its card. `BK.ADMIN` still means "an admin, a backup" |
| UP Wallet (`up-wallet.html`) | `PRIVILEGED` without ADDEXTENSIONS / CHANGEEXTENSIONS: such a controller got no "privileged" note (with ERC4337, "4337 only") | Both added to `PRIVILEGED`, used only by the check's two notes; the note names the extensions |
| Signing window (`sign-plan.js`, extension and app) | A write of the UP's data in red only for LSP6 keys | LSP17 extension and LSP1 delegate keys in red too, with the wallets' next releases |

Already in place: the device keys (`0xa40500`) and the EntryPoint (`0x500`) hold no extension permission; `up-authorize-lukso.html` counts bits 0 to 6 as managing the UP; UP Wallet never lets a dApp write an LSP17 key (`UP_DATA_BLOCKED`) and never sends anything to the Key Manager. Tests: a controller with only ADDEXTENSIONS, only CHANGEEXTENSIONS or only CHANGEOWNER shows the warning on the Backup page (all three places) and ADDEXTENSIONS alone, or with ERC4337, gives the "privileged" note in UP Wallet; the same tests fail on the previous version; the device keys' permissions show neither.
