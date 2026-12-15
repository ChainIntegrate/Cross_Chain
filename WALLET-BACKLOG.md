# UP Wallet: changes waiting for the next batch

Changes to `up-wallet.html` and its scripts are collected here and made together, in one PR, then
one app release. Changes to the other pages asked at the same time are listed below, under "Other
pages", and go in the same batch (they need no app release). Changes to the Android app alone
(up-wallet-android) are listed with them, marked "App only", and go in the same app release. Remove an
item when its PR (or, for the app, its release) is done; an item that other files cite by its number
stays, marked "Done.", until those mentions are updated.

## Open

1. **Maintainer: the EUR / USD feeds** (`usd-price.js`, `EUR_FEEDS`). Arbitrum One's is right (seen live
   2026-10-29, extension 0.1.7: 5 EURe ≈ 5.59 USD, the KPK EURe vault priced); Ethereum's, Polygon's and
   Base's are still to compare with data.chain.link (EUR / USD). A wrong one only gives no price ("—").
2. **From the review of 2026-10-29 by a second provider.** The findings, the checks and the maintainer's
   decisions are in the signing service's private repository (`audits/2026-10-29-codex-review.md`); the
   public summary is in `AUDIT.md` section 19 (2026-11-24). Done on 2026-11-24: the site and page (WalletKit's
   license as `.txt`, the README's claims, the contracts' status, `.gitattributes`), the relayer (`relay/info`
   cached, Nodemailer 10.3.1), the signing service (all its items), the HSTS header (to install on the server).
   Still open, with the wallets' next releases:
   - *Extension:* the license and notice files in the zip; the build tolerant to line endings
     (`.gitattributes` in its repository); the tests made robust (wait instead of reading at once).
   - *App:* the license and notice files in the APK; explicit `dataExtractionRules` (checked by installing
     over the last release: same key, a signature works); the diagnostic log redacting addresses and amounts
     (`diag.js`; the notice already says an error line may contain them); the build tolerant to line endings.
2b. **RPCs that stopped answering (checked on 2026-11-24 with a script from the maintainer's computer).**
   Replaced in `chains.js`: XDC (`xdc.public-rpc.com`), Ethereum Classic (`etc.etcdesktop.com`), Moonriver
   (`moonriver.drpc.org`), Ethereum Sepolia and Polygon Amoy (publicnode). No public RPC answered for
   **Moonbeam** (the official one gave a TLS error, 1rpc answers `eth_chainId` but not `eth_blockNumber`),
   **Blast** (publicnode, Ankr and dRPC refuse without a key) and **Degen Chain** (no host found): left as they
   are, to decide (try again later, or take them out of the list). The app and the extension get the new
   `chains.js` with their next build.
3. **The review of the release of 2026-11-03 by two providers** (`AUDIT.md`, review policy: right after
   the release). Released: app 0.10.0 (the signing window, `SignerActivity`, its own WebView with only the
   signing code; the plugin signs only for it), extension 0.1.9 (`ext/sign-plan.js`, shared with the app),
   page 0.14.0, and the LUKSO authorization page (`up-authorize-lukso.html`). The gaps found go in a patch
   release; app 0.9.8 and extension 0.1.8 stay the way back. App 0.10.0 tested live on the phone by the
   maintainer on 2026-11-03: it works. Extension 0.1.9 tested live on 2026-11-04: as expected.
   **Review done on 2026-11-04** (Claude, in depth, with local reproductions; Codex, lighter, no test run),
   on the app, the extension, the site and the signing service. **Fixed by 2026-11-24** except the Low items
   that need a new app or extension release (item 8); the public summary is in `AUDIT.md` section 19.
3b. **The review of 2026-11-24 by two providers** (run by the maintainer on the snapshots of that day:
   page 0.14.3, extension 0.2.7, app 0.10.2, the relayer and the signing service). No Critical or High;
   the findings, and how to act on each, are recorded in the signing service's private repository
   (`audits/2026-11-24-review.md`) and stay private until fixed. The maintainer decides item by item.
   Fixed on 2026-11-24: the signing window's calls (page 0.14.4, extension 0.2.8, app 0.10.3), then a batch
   of the extension, the app, the relayer and the CI (extension 0.2.9, app 0.10.4, Cross_Chain #267).
   Still open, to discuss: the password's key derivation, the device address from a link, the signing
   service and billing, the ethers update, the informational items. `AUDIT.md` gets the public summary.
4. **Done (PR #269, 2026-12-06). With "Simulation only" on, a message signature says it is real** (2026-11-04, from a user on
   hup.social: with simulation on, three signatures and a post, asked whether simulation works).
   Simulation applies to transactions only; message signatures (personal_sign, typed data) cannot be
   simulated and are always real, as the note under the checkbox says, but easy to miss. When the
   checkbox is on, the request window of a signature shows at the top a line such as "Simulation does not
   apply to signatures: this one is real, and signed only if you press Sign the message", in both
   languages. The page only (the app and the extension take it with the page).
5. **Done (PR #269, 2026-12-06). Low priority: changing network inside a WalletConnect session** (2026-11-04). Today the page keeps
   one network per session: a dApp's `wallet_switchEthereumChain` is refused and the session closed, so
   moving between networks in a dApp (Morpho, Base to Arbitrum One) means connecting again. Two cases:
   - *a dApp that offers only another network, then asks to switch to the page's* (Tunnel,
     https://www.tunnelapp.chat: its proposal lists only Base, then it asks for LUKSO): to check whether
     WalletConnect lets a wallet approve a session on a network the dApp did not list; if so, approve it
     on panel 1's network (only where the UP exists there), saying so in the log. Tunnel itself no longer
     needs it: the UP only links a Tunnel account at the start (done with LUKSO's extension);
   - *a switch asked inside a session* (Morpho): instead of closing, the page asks the user, and on
     confirmation changes panel 1's network and tells the dApp (`chainChanged`), only to networks where the
     UP exists and that the session lists. It changes a choice of design (one UP, one network per session):
     the checks per network, the site relayer's outstanding operations and the simulation must follow the
     new network, so it needs its own tests.

6. **Done (2026-12-05: the app's CI checks the file at the extension's pinned commit; both release workflows print its SHA-256; both READMEs say what it covers). App and extension: the shared signing file pinned and checked** (2026-11-04, from aye_iye on
   hup.social: "is the signing file pinned or hashed anywhere, so people can check the APK and the
   extension really run the same code?"). Today `app/sign-plan.js` (app v0.10.0) and `ext/sign-plan.js`
   (extension v0.1.9) are identical (SHA-256 `baf80c6032648b3865477fb651668a84f7f0d28e8e4b2dd48faa4cb7b320eee3`),
   but nothing enforces it: the app's `test/signer.js` compares them only when the extension is checked
   out next to it, so its CI skips the check. To do:
   - the app's CI fetches the extension at a pinned commit (in `UPSTREAM.json`, next to Cross_Chain's) and
     fails when the two files differ;
   - both release notes print the file's SHA-256 (written by the release workflows, not by hand);
   - the READMEs say what the hash covers: the source file. What runs is an esbuild bundle with ethers; a
     reproducible build, to check the APK and the zip themselves, is a later step.

7. **Done (PR #269, 2026-12-06). A verdict in large type at the top of the request window** (2026-11-04, from mrfunny: after a few
   uses nobody reads the long text). The page already grades every note (`line-ok`, `line-warn`,
   `line-danger`, in `requestNotes` and the rows' `warn` class): `showRequestModal` shows first, in large
   type, a one-line verdict from the worst one, e.g. "✅ Conforme ai controlli del wallet: nessun avviso" /
   "⚠️ Da controllare: <the first warning>" / "🛑 Pericolo: <the first danger>", in both languages; the
   details stay below. Never "sicuro" / "safe": the wallet says what its checks found, not that a request is
   safe. A request the page cannot decode at all is never "conforme"; nor is one whose site WalletConnect
   could not verify (validation not VALID), or whose calls are shown only by their function selector: those
   are at most "Da controllare". The page only; the app and the extension take it with the page.

8. **The review of 2026-11-04: what to change, per repository** (decided by the maintainer item by item;
   the ones that are not serious may stay open). Status on 2026-11-24: every High and Medium fixed and
   deployed; the Low items that need no wallet release done (site, relayer, signing service, the
   workflows, the READMEs); still open, with the next app and extension releases: EXT-04 / AND-03 (network
   name and payer in the signing window), AND-05 (native confirmation before deleting the phone key), the
   diagnostic log's redaction (AND-06), A05 / A07 / A08 (item 2), a stronger password function (EXT-05),
   and CC-10's L1 fee at the effective price (it raises the minimum `preVerificationGas` the wallets send).
   The public summary, with the 2026-10-29 Codex one, is in `AUDIT.md` section 19.
   - Cross_Chain (site, page, relayer): [tools/audits/2026-11-04-review.md](tools/audits/2026-11-04-review.md);
   - extension: `up-wallet-extension/audits/2026-11-04-review.md`;
   - app: `up-wallet-android/audits/2026-11-04-review.md`;
   - signing service (private): `cross-chain-sponsor/audits/2026-11-04-review.md`.
   Items 6 and 7 above and the LUKSO page's three changes (Other pages, 1) are part of it.

9. **Done (PR #269, 2026-12-06). Sign-in messages (SIWE, EIP-4361) laid out in the request window** (2026-11-04). Today a SIWE message
   in `personal_sign` is shown as raw text; LUKSO's extension lays it out, with clickable links. Example to
   reproduce: the sign-ins of Track & Trace (`traceability.chainintegrate.it`). When the content is a valid
   EIP-4361 message:
   - the statement shown first, as readable text;
   - the fields in a table: site, account, network (Chain ID), issued at, expires at (when present);
   - the "Resources" links clickable only when on the same domain as the connected site **and** that site
     is verified by WalletConnect (Verify VALID), opened in a new tab; links to other domains stay text,
     with a warning (phishing risk);
   - the exact text always available under "Show the exact text": it is what is signed;
   - no change to the existing checks (domain, controller, refusal of 32-byte hashes).
   The page only; the app and the extension take it with the page. Together with item 7 (the verdict) and
   CC-06 of the 2026-11-04 review (the "same site" tick only with Verify VALID).

10. **Half done (PR #269, 2026-12-06: the maximum fee at 1.5 × the base fee plus the tip. Still open: the verification gas estimated per operation, which needs live tests on each served network). The gas relay's worst case closer to the real cost** (2026-11-15). With a paymaster the EntryPoint
    bounds an operation by (call gas + 3 × verification gas + preVerificationGas) × maximum fee, and the
    paymaster refuses it above its cap per operation; the page checks the same before using the relayer
    (`gas-relay-client.js`). Two of its values are wider than needed: the verification gas is a fixed
    180,000 (`VERIFICATION_GAS`; times three, about three quarters of the total for a simple call), and the
    maximum fee is twice the base fee plus the tip. On Avalanche, with gas around 20 nAVAX, an `approve` from
    Yield Yak came to about 0.014 AVAX, above the cap of 0.01: every dApp needed gas on the controller until
    the cap was raised to 0.03 (on chain and in the signing service, 2026-11-15). To do:
    - the verification gas estimated per operation (a simulation of the UP's validation through the
      EntryPoint), with a margin, instead of the fixed 180,000; the fixed value kept as the upper bound;
    - the maximum fee at about 1.5 × the base fee plus the tip (the EntryPoint charges the effective price,
      the maximum is only a ceiling; the relayer simulates before sending, so a fee that became too low only
      means preparing the operation again);
    - within the signing service's bounds (2026-11-04 SPN-01: a fee up to 3 × base fee + tip, a
      verification gas up to 300,000), and with the relayer's preVerificationGas rule unchanged;
    - tested on every served network (Base, Polygon, Arbitrum One, Avalanche, Arc): the page's operations still
      run, and the worst case is about half of today's. The page only; the app and the extension take it with
      the page.

11. **Done (PR #269, 2026-12-06). BENQI's lending market: the withdrawal decoded, and the UP warned before depositing** (2026-11-15).
    The withdrawal of AVAX from qiAVAX (`0x5C04…Ef1c`, `redeemUnderlying(uint256)` `0x852a12e3`, and
    `redeem(uint256)` `0xdb006a75`) showed as an unrecognised call; the page decodes only the deposit
    (`mint()`). Its simulation from the UP failed: as in Compound, the market sends the AVAX with a transfer
    limited to 2,300 gas, and a UP (a proxy contract, whose `receive` runs code) cannot take it. The
    maintainer got the AVAX back by sending the qiAVAX to a MetaMask address and redeeming from there. To do,
    in `describeBenqi`:
    - `redeem` and `redeemUnderlying` decoded (the qiAVAX burnt, the AVAX asked, with the contract's own rate),
      with a red note: "BENQI sends AVAX with a gas-limited transfer that a Universal Profile cannot receive:
      the withdrawal fails from the UP. Send the qiAVAX to an ordinary address of yours and withdraw from
      there (no open loan on BENQI with this UP, or the transfer is refused)";
    - the same warning in the deposit's note (`benqiMintNote`), so it is known before depositing;
    - sAVAX (`0x2b2C…a4bE`): the unlock request `requestUnlock(uint256)` (`0xc9d2ff9d`, the sAVAX locked, about
      15 days, then a 2-day window to redeem) and the redemption `redeem(uint256)` decoded. Whether the
      redemption can pay a UP (how it sends the AVAX) is not checked (maintainer's decision, 2026-11-15): the
      note always says to unstake from an ordinary address (send the sAVAX there first), as he did.
    The page only; the app and the extension take it with the page. Everything else used from the UP on
    Avalanche on 2026-11-15 worked (Yield Yak, swaps; one WAVAX → AVAX swap done on LFJ for liquidity).

12. **Done. Extension, phase 2: UP Wallet offered to dApps as an injected wallet (EIP-1193, EIP-6963), WalletConnect
    removed from the extension** (2026-11-22; Cross_Chain roadmap step 5; the maintainer's decision of
    2026-11-22: the first change to the extension, together with EXT-01). **Released in extension 0.2.0
    (2026-11-23, the first full GitHub release, not a pre-release)**: the wallet page sandboxed behind a small
    privileged host (EXT-01), the provider on the sites connected one by one from panel 4, WalletConnect
    removed; tests 71/71 (CI with Playwright 1.56 and locally 1.63). Tested live by the maintainer on
    2026-11-23 with Aave V3 on 0.2.2: 0.2.1 could not read the active tab's site from the side panel (Chrome
    gives no activeTab when it opens the panel by itself); 0.2.2 opens the panel from the toolbar click and
    notes that tab's site (no new permission), and drops the footer's WalletConnect notice. Connecting a site
    is deliberately one by one (smaller attack surface, the wallet not announced to every site, no "all
    sites" permission); an "all sites" option, off by default, is not planned before the review. Then, live
    on 2026-11-23: 0.2.4 answers a site's request for another network with 4901 instead of 4001 (wagmi's
    connect, Aave's, drops the whole connection on 4001), Aave V3 on Arbitrum connected and used (a withdrawal
    through the gas relay); Arcstock works too. 0.2.5 to 0.2.7: Alchemy reached through the host (the sandboxed
    page's "null" origin is refused), without a host permission (Chrome leaves the Origin header out of a GET
    to a permitted host), and page 0.14.2 keeps Alchemy's tokens when only its NFT API refuses (403 to the
    extension's key). The signing window's EXT-02 and EXT-03 in 0.2.3. Page 0.14.4, for extension 0.2.8 and app
    0.10.3: the window no longer warns on every call it cannot decode by itself. The page gives it the
    signatures it knows (its decoders, the explorer's verified ABI of the called contract), each one only if it
    decodes the call; the window uses one only if its selector is the call's and it decodes the data exactly,
    and shows the function by name and arguments. Warning (amber): a permission (approve, permit, operator,
    delegate), an address argument such as "to" or "receiver" that is not the UP, bytes after the arguments,
    a call neither side can decode. Red: a description that does not match the data, a DELEGATECALL of the
    UP, a change of its owner or of its controllers' permissions. Next: the
    two-provider review right after the release (`AUDIT.md`, review policy). A structural change, in phases:
    - *first, the discovery test* (`up-wallet-extension/spike/eip6963-discovery/`, 2026-11-22): an unpacked
      extension with no key that announces "UP Wallet (test)" through EIP-6963 on https pages, answers a public
      address and the network, refuses every signature and logs the dApps' calls. The maintainer loads it and
      notes, for hup, Morpho, Aerodrome, KyberSwap, Yield Yak, BENQI, revoke.cash and Uniswap, whether it is listed
      in their "Connect" window and what they ask. Nothing is built until it shows that the dApps used list it;
    - then, in one release: the isolation of the signing window from the rest of the extension (2026-11-04
      review, EXT-01; `up-wallet-extension/audits/2026-11-04-review.md`), before any provider reaches other
      sites, and WalletConnect (WalletKit) removed from the extension: the largest third-party code leaves the
      privileged pages, and its sessions no longer need storing through the isolated host. The Android app
      keeps WalletConnect. The test (2026-11-22, results in the spike's README): listed and connected by hup,
      Morpho, KyberSwap, Yield Yak, BENQI, revoke.cash, Uniswap, Aave and Merkl; not by Aerodrome, whose
      "Browser wallet" is a fixed list. Decided on 2026-11-23: WalletConnect removed from the extension anyway;
      Aerodrome is used from the app (WalletConnect) or the site's page with MetaMask. Work on the extension's
      branch `phase2`: the isolation first (done on 2026-11-23, tests 55/55), then the provider;
    - then the provider: EIP-6963 only (nothing on `window.ethereum`, so MetaMask and LUKSO's extension keep
      working), on the sites the user connects only (Chrome's optional host permissions, granted site by site,
      instead of "all sites"), the origin taken from Chrome, structured requests only through the bridge, one
      request per site at a time, a list of connected sites; the request window and the signing window as
      today. The model of ChainIntegrate Account (`up-onboarding`, `docs/integration.md` section 4);
    - the network switch decided first (item 5): dApps with an injected wallet ask for it more often;
    - tests, the release, then the two-provider review right after it (`AUDIT.md`, review policy).

13. **App: a dApp browser inside UP Wallet, with an injected wallet (EIP-1193, EIP-6963); WalletConnect kept**
    (2026-11-22, as LUKSO's Universal Profiles app does). On the phone a browser cannot hold an extension: the
    dApp's own "Browser wallet" choice works only inside a wallet app's browser, which gives the page its wallet.
    The app gets one, next to WalletConnect:
    - *first, the discovery test*, as item 12: a test build with a browser tab that opens a dApp and gives it
      the same keyless provider as the extension's spike (public address, network, every signature refused, the
      calls logged); the maintainer notes for the dApps used whether they connect through "Browser wallet" and
      what they ask. Nothing is built before;
    - then the browser: its own WebView, separate from the wallet page and from the signing window
      (`SignerActivity`, already isolated since 0.10.0); https only, the address bar always showing the site; the
      origin taken from the WebView, not from the page; the provider on `window.ethereum` and through EIP-6963
      (inside its own browser the app is the only wallet, so nothing to share); a site connects only after the
      user allows it, with a list of connected sites; each request through the page's request window (checks,
      simulation) and then the signing window, as with WalletConnect today;
    - the network switch decided first (item 5);
    - tests, the release, then the two-provider review right after it (`AUDIT.md`, review policy).

14. **Done. Extension and app: a new release announced inside the wallet** (extension: done in 0.2.1, 2026-11-23, with the relayer's `GET /relay/versions`, deployed the same day;
    tested live: a build of 0.2.1's code as 0.2.0 announced 0.2.1, then 0.2.1 announced 0.2.2, updated from the
    notice's link; app: in 0.10.1, its releases full releases from then; tested live: 0.10.1 announced 0.10.2,
    updated from the notice's link) (2026-11-22, as ChainIntegrate Account does:
    `up-onboarding/extension/app.js`, `checkUpdate`). Today a user learns of a new version only from GitHub or a
    post. The wallet reads, at start, the latest version from ChainIntegrate's server (ChainIntegrate Account reads
    it from its service's health answer, `{ extension: { version, download } }`; here the site relayer's
    `relay/info`, or a small JSON on the site, updated with each release) and, when it is newer than its own,
    shows a box: "A new version is available", the version it has and the latest, how to update (the extension:
    copy the new folder's files over the current one and reload, never remove it, or the key is lost; the app:
    install the new APK over the old one, the key stays), and the download link. The link is used only if it is a
    release of ChainIntegrate's own repositories (`https://github.com/ChainIntegrate/…`), as ChainIntegrate Account
    checks, so a changed answer cannot send the user elsewhere. No automatic download or install; nothing sent
    about the user (a plain read). From the next release (maintainer's decision, 2026-11-22) both wallets are
    published as full GitHub releases, no longer pre-releases, as ChainIntegrate Account already is: GitHub's
    "latest" then names the newest version, so the server reads it from the GitHub API (cached, a few reads an
    hour) and the wallet asks only the server, never GitHub (no GitHub rate limit, the user's address not sent
    to GitHub). Each release workflow also attaches a copy with a fixed name (`up-wallet-extension.zip`,
    `up-wallet.apk`), so `…/releases/latest/download/<name>` is a link that never changes, for pages and guides.
    The prototype status stays said where it is said today (the name, the release notes, the README, the notice
    at first start): only GitHub's "Pre-release" label goes.

15. **Done (PR #269, 2026-12-06). The "Every network" view: networks closed, each read when opened** (2026-11-24, from the maintainer;
    not urgent). Today the overview reads all 9 networks at every opening and every "Refresh": each one's
    balance, tokens, NFTs, prices and positions. The token and NFT lists come from Alchemy on 6 of them with
    the site's key (free plan), shared by every visitor of the site and by the app: the only shared limit
    of the view (per second and per month; past it, Blockscout, which lists fewer tokens on Base and
    Polygon). Instead: the view opens with every network as a closed row (its name, and the total once
    read); a network is read only when its row is opened, and kept until "Refresh". Optionally a light first
    pass (the native balance only, from the public RPCs, which count per visitor) to show which networks hold
    something. Fewer Alchemy calls per visit, a faster first view. The page only (the app and the extension
    take it with the page); the identity page could follow the same way.

16. **Done (PR #269, 2026-12-06). An "Activity" list, and links to the explorer** (2026-11-25, from the maintainer; not urgent). Today
    the page has no history: the box at the bottom is the session's log, kept in memory only, so it is
    gone when the page closes or reloads (the extension's side panel or tab closed, the app stopped by
    Android or restarted, the site reloaded). After a send it writes the transaction's explorer address as
    plain text, not as a link. Proposed, in the page (the app and the extension take it with the page):
    - an **Activity** section kept on the device only (the page's storage: the extension's host, the app's
      WebView; never the server): for each operation the date, the network, the kind (a send, a dApp's
      transaction, an operation with the gas paid by the site, a signature), the site that asked, a summary,
      the outcome (done, failed, unknown) and an "Open in the explorer" button; the last 100 per UP, with
      a button to clear them;
    - per network, a "Whole history on the explorer" link to the UP's address page: the complete record,
      whatever device or controller made the operation;
    - the log's explorer addresses as links (small, can go first).
    The privacy notices (the app's, the site's) say what the device keeps.

17. **Done (PR #269, 2026-12-06). Choosing the browser wallet when there are several** (2026-12-05, from the maintainer: with Rabby
    installed next to MetaMask, the Backup page's "connect" opened Rabby). The pages that sign with a browser
    wallet (`up-backup.html`, `up-deploy-public.html`, `up-nft-receiver.html`, `up-publish-implementation.html`,
    `up-test-operazione.html`, `up-wallet.html`, `gas-relay-page.js`) take the first wallet that announces
    itself through EIP-6963 (LUKSO's left out), then `window.ethereum`. With two wallets, a short list
    (the name and icon each wallet announces) when connecting, the choice remembered per page. Until then:
    turn the other wallet off in `chrome://extensions` for the operation, then on again.

18. **Done (PR #269, 2026-12-06). The Backup page: the controllers' permissions, one by one** (2026-12-05, from the maintainer). Today
    the page adds a backup with the same permissions as the controller that signs, a UP Wallet device with a
    fixed daily-use set, renames and removes controllers; choosing single permissions is possible only in
    LUKSO's own app, and only on LUKSO. Proposed, on every network:
    - each controller's permissions listed in plain words, grouped (administration: CHANGEOWNER, ADDCONTROLLER,
      EDITPERMISSIONS, the extensions; funds: TRANSFERVALUE, CALL, SUPER_*; data; signing; 4337), with its
      allowed calls and data keys;
    - editing a controller's permissions (EDITPERMISSIONS) and adding one with chosen permissions
      (ADDCONTROLLER), with presets (administrator, daily use, read-only signer) and a custom choice;
    - a warning that cannot be missed: ADDCONTROLLER or EDITPERMISSIONS alone is already full control (a
      controller with EDITPERMISSIONS can give itself every permission; one with ADDCONTROLLER can add an
      address of its own with every permission), so either one makes a key an administrator; a daily-use key
      gets neither;
    - a check that the UP keeps at least one administrator after the change, and the same simulation and
      re-reading as today;
    - **on LUKSO, also signed with LUKSO's own wallet** (the Universal Profiles extension, or its app through
      WalletConnect), as "Authorize on LUKSO" does, besides MetaMask and Rabby, which stay offered on LUKSO
      too (the wallet list of item 17): the change sent as a transaction of the UP to itself
      (`setDataBatch`), after checking that the controller behind the wallet has ADDCONTROLLER and
      EDITPERMISSIONS; no genesis key imported into MetaMask. Today the page leaves LUKSO's wallet out and
      needs a plain account (MetaMask, Rabby) that is an administrator. UP Wallet's keys stay daily-use keys:
      connected, they can see the controllers, not change them (said so).

19. **Extension permissions act as the profile** (2026-12-15, from LUKSO's documentation,
    [lukso-network/docs#1399](https://github.com/lukso-network/docs/pull/1399); `AUDIT.md` section 20). Done in the
    site with page 0.15.3 (PR #274): the Backup page warns for CHANGEOWNER, ADDCONTROLLER, EDITPERMISSIONS,
    ADDEXTENSIONS and CHANGEEXTENSIONS, and says so on a non-admin controller's card; UP Wallet's "privileged"
    note counts the extensions. Done in the wallets' code (extension `d488a2d`, app `0a3ccbc`): the signing
    window shows in red a write of an LSP17 extension or of the LSP1 Universal Receiver Delegate. To do: both
    reach users with the next releases, with `UPSTREAM.json` pinned to the merge of PR #274.

## Other pages

1. **Done. The LUKSO authorization page: live tests, then the review** (2026-11-03). `up-authorize-lukso.html`
   was tested against a fake LUKSO node (25/25). Live, on the work UP: a device authorized with LUKSO's
   Universal Profile extension and one with the Universal Profiles app (WalletConnect), both 2026-11-03;
   the recovery key (ADDCONTROLLER only) identified and kept out of the removable devices. "Save the name"
   and "Remove the device" not tried live, taken as covered (maintainer, 2026-11-03): they write the same
   keys and values as the Backup page, tested live there, and go through the same sending path as the
   authorization, tested live here (removal needs EDITPERMISSIONS, which the admin key has; without it the
   simulation fails before anything is sent). Reviewed with the release on 2026-11-04: no logic error
   found. Its three small changes **done on 2026-11-24** (CC-04, CC-05, CC-09): the "public, no personal data"
   note next to the device name, the `chainId` in its transaction, and an address from a link used only
   after its last 8 characters are typed as the device shows them (the Backup page too).
