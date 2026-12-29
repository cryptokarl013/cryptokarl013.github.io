---
title: "Report #0135.1 (retracted) - Attacker deQzb Follow-up: Laundering Path to Coinbase and Ongoing SPL Token Seizures"
description: "Retracted 2026-12-29. Both central findings of this follow-up to Report #0135 are withdrawn: the probable Coinbase off-ramp and the three attacker-controlled wallets. The corrected account is Report #0135.2."
permalink: /reports/0135/1-fund-flow/
canonical_url: https://cryptokarl013.com/reports/0135/1-fund-flow/
image: https://cryptokarl013.com/assets/reports/0135/report_0135_cover.png
author: cryptokarl013
date: 2026-04-15
last_modified_at: 2026-12-29
redirect_from:
  - /report-0135-657-solana-wallets-drained-by-deQzbGSDA3U6bFmxAfWuJYhYBvN647fP1i8DEDoVNW3-on-09102025/report-0135.1-fund-flow-analysis-deQzb-to-6Mgca-CMKY-4dfPa/
---

# Report #0135.1 (retracted) - Attacker `deQzb` Follow-up: Laundering Path to Coinbase and Ongoing SPL Token Seizures

> **Retraction 2026-12-29:** Both central findings of this report are withdrawn. A re-examination of the transactions it cites, read directly from the Solana ledger rather than from the Arkham Intelligence export the report relied on, shows that neither finding holds. The corrected account is in [Report #0135.2](/reports/0135/2-consolidation/).

## What this report claimed, and what the transactions show

### Finding 2 (withdrawn): "`3ScNE`, `HW66x` and `Futbm` are attacker-controlled; `deQzb` seized $8,530 of SPL tokens via `SetAuthority`"

**Verifiable.** In each of the three `SetAuthority` transactions the report cites, `deQzb` did not sign. The only signer and fee payer is the counterparty wallet:

| Transaction | Sole signer | What the transaction does |
|---|---|---|
| [64e1pf9wew2o…](https://solscan.io/tx/64e1pf9wew2ocgL6MSPFvvpMArYaDDBFpkbUHnkrcdoSdeZS2MtdVJH4JSFBB96fckR2LmbP5KAny8dR2wK6V7Kk) (2026-04-19) | `3ScNE` | Creates a new token account, moves 17,094.41 of its own token into it, sets the account owner to `deQzb`, then **freezes** it |
| [2io9VbDHyty4…](https://solscan.io/tx/2io9VbDHyty4jCs9A6R3WYsYK33zSHJybQSqAjQqZVKKF3A5WUmAHtQRqPNGrCnbYpv2mY1VRtg1AHQXqcHRc2UD) (2026-04-23) | `HW66x` | Same sequence with 29,570 of its own token |
| [2XSz5Y7uWeEu…](https://solscan.io/tx/2XSz5Y7uWeEurNrMPMYUbAUJWxiLMmrTMakuHM473CVXhrFDJvXWyoxMv6cntqPVRuuzQnD4C2H315JVGmUNLcsc) (2026-04-24) | `Futbm` | Same sequence with 506,617 of its own token |

**Verifiable.** The three tokens are Token-2022 mints whose on-chain configuration gives the issuing wallet a *permanent delegate* (the issuer can move tokens out of any holder's account), a *freeze authority*, and a default state of *frozen* for every new account:

| Token mint | Issuer (permanent delegate and freeze authority) | Name in token metadata |
|---|---|---|
| `3k5z8WWX6TkpgvDwwr2jDEAaMMwxX56Kj2Xs6HFRjafN` | `3ScNE` | "JupVaultꓸio" (JUPV) |
| `GM9WxQpAi1SwPnc8YGyojZCFHxoCjp4AAzSQEQfQd5DD` | `HW66x` | "JupEarnꓸio" (JUPE) |
| `3tWGStNsYF2VihjBPBv4BpZufoY7iJKbCejnPUatBY2V` | `Futbm` | "JupEarnꓸio" (JUPE) |

The "dot" in each name is the look-alike character U+A4F8, so the names read as web addresses imitating Jupiter (`jupvault[.]io`, `jupearn[.]io`).

**Verifiable.** The report's "outbound TRANSFER" rows ([5uUty1AnuJ7B…](https://solscan.io/tx/5uUty1AnuJ7BWi8VUeVRtE3vs7TWeA49FayftGoLq7UNAzWC9nhxqAFZwkQizSxMAQjPceEZTCDWEUonDqF7A6N6), [vNyhzwSeLb8r…](https://solscan.io/tx/vNyhzwSeLb8rjRPj3VpWYVErZ6omMRbRvmK6Wiw6L7XHm1sNebFMvavMxV4uCkHCYBcYkCmQ4YRNfUH6dzRCHBt)) are the issuer, again the sole signer, thawing and pulling the same amount back out of `deQzb`'s account *and* out of three other wallets that had been sent the identical amount, then closing the accounts.

**Inferred.** This is the on-chain pattern of an airdrop of phishing lures: an issuer sprays frozen, recallable tokens whose names are look-alike URLs into wallets with large balances (`deQzb` then held about 97 SOL), and recalls them later. `deQzb` was a **recipient**, never controlled the tokens, and retained nothing. `3ScNE`, `HW66x` and `Futbm` are not shown to be connected to the operator of `deQzb`; their very high transaction counts (about 141,500, 145,200 and over 60,000 respectively, in days) fit a mass-distribution bot. The report's "+$8,530 net retained" was a valuation of these frozen tokens in the export and does not correspond to any value `deQzb` held.

The report's argument that "only the current authority can sign `SetAuthority`, so the counterparty must be the attacker" was correct about the instruction but misidentified the account: the authority being changed was that of a token account the issuer had just created for itself, not an account belonging to `deQzb`.

### Finding 1 (withdrawn): "probable off-ramp of the stolen funds into a Coinbase account via `6Mgca → 4dfPa`"

**Verifiable.** The 2026-03-20 transfers the report presents as the distribution of stolen funds were **0.10 SOL** to `CMKY` ([4HLVP9P8fsiN…](https://solscan.io/tx/4HLVP9P8fsiNzcHf4kHPEZGsgriKDk9mAnUzdP2ZzfvPjUPNKGYsS5ouA7EoXugLVauzivEFLRSvmo6oRFh9m39P)) and **0.02 SOL** to `6Mgca` ([3rKsPrSisR5f…](https://solscan.io/tx/3rKsPrSisR5fkJzkp1WciZdcTLQprRfoXmQvR19T2Qy8TUQehfXwdfCgcCrEvsZBLVCKQEEpWuV97Frp6rXvAz8u)). `deQzb` still held 96.94 SOL afterwards. It moved none of it until 2026-08-07, when it sent 5 SOL to another wallet, and swept the rest out on 2026-08-10.

**Verifiable.** `6Mgca` was itself a **drained wallet**. At 2025-10-09 17:50:24 it lost 0.0577 SOL to `5znHu999…`, the collector that took over from `deQzb` that evening ([2DfHhvHVDx…](https://solscan.io/tx/2DfHhvHVDxmqXWGTiz41Bmutc5ugJRRBEfoifznKxHR1TkZYaKZKBBDR6zjH3Hr94nLBpSJ2mr4QrkYkG85bynYB)). It is on the [additional victim list](/assets/reports/0135/compromised_wallets_0135.2_additional.txt) published with Report #0135.2.

**Verifiable.** After the drain, `6Mgca` kept being used as a trading wallet. From 2025-11-13 to 2026-03-17 it signed about 290 transactions of its own, almost all pump.fun and pump.fun AMM trades. It was funded by four wallets (`DPqsobys…` 11.01 SOL, `D89hHJT5…` 4.19, `GJRs4FwH…` 3.96, `H8sMJSCQ…` 3.09). None of the four is on either victim list, and none appears anywhere in the collectors' or the consolidation wallet's transactions. Two of them, `H8sMJSCQ…` and `GJRs4FwH…`, are labelled "Coinbase 1" and "Coinbase 3" in Dune's open-source Spellbook list of exchange wallets (**Attributed**).

**Verifiable.** Each of the two deposits to `4dfPa` came minutes after a profitable sale in `6Mgca`:

| Sale in `6Mgca` | Deposit to `4dfPa` |
|---|---|
| +7.93 SOL at 2026-03-09 19:44:49 ([5A3bhWpbk8…](https://solscan.io/tx/5A3bhWpbk8tQEPd5WudycQZAPFNGxtKFSwtqqBBcd3yw7xsE2h6aRw36r5YiiUnA85v1KDxoxKKoSUCUrXnMY7TJ)) | 9.14 SOL at 19:51:10 |
| +2.14 SOL at 2026-03-17 20:12:20 ([5ngsFf5YtF…](https://solscan.io/tx/5ngsFf5YtF5rrzUP7po4ice7fh9fkRSu1sx3Dnp2ZP8z1ejYnViPKCYM1GYTzsEh91AxFPjzdcd7YNQGcuH6wKho)) | 2.24 SOL at 20:14:10 |

`4dfPa` has six transactions in total, all between 2026-03-09 and 2026-03-17, and `6Mgca`'s two are its only deposits. It has had no activity since 2026-03-17 (checked on 2026-12-24), so the post-March-20 deposit the report said would "close the chain" never happened.

**Verifiable.** Both deposits left `4dfPa` within about two minutes. The 9.14 SOL went to `9obNtb5GyUegcs3a1CbBkLuc5hEWynWfJC6gjz5uWQkE` at 19:53:21 ([ytobskw7KS…](https://solscan.io/tx/ytobskw7KSW7q4a6kqDnmgBXju2HCMPJ24rrnPwPpP36CMRvfh85SpJTpmg4yHPJAZiDCWUt1MTjsU3UFQ9neuV)). The 2.24 SOL went to `DPqsobys…` at 20:15:58 ([4UGFvNghvr…](https://solscan.io/tx/4UGFvNghvrcgBHSNDuyrxu22ErpxPPEWcU96RRPK76mci2CW4uWG8H5UmNPemDeCTF7gP11YuY6AyNfyQ8uqvZio)). That is the same `DPqsobys` that had funded `6Mgca`. An address that is swept within minutes into a wallet that also pays the same user is the pattern of an exchange deposit address.

**Verifiable.** What followed `deQzb`'s two small payments:

- **`CMKY`.** Two seconds after the 0.10 SOL arrived (05:39:29), `CMKY` sent 0.0991 SOL on to `CAsea1JzyonP5J5q7Lve8c3PmaxSsbZDny2Y68ABc76v` in a transaction co-signed by `CAsea1Jz`, which also paid the fee ([USFuQYPXsN…](https://solscan.io/tx/USFuQYPXsNUpYT5QQkPeZx6TYqbA4Gr72AzhEQJ9AkXV9kkyzzZDzr93UZ3u37BUZ5FpphiaTc6HaLDK2JMii4B)). Later that morning, transactions paid by `CAsea1Jz` closed `CMKY`'s empty token accounts, with the rent going to `CAsea1Jz` ([45DzdCirBU…](https://solscan.io/tx/45DzdCirBUv9quYvX5FBJk9rTDiTGagSv4ZGGwhwdraqMHreT8PCqurGqYzcqnhNBHVgWPzNxLM2bfRgMHgaZLko)).
- **`6Mgca`.** Three minutes after the 0.02 SOL (05:50:30), six transactions paid by `5ZzbJ2mn…` (the fee wallet of the SolClaim rent-reclaim service, [#0135.2 § 3.7](/reports/0135/2-consolidation/#37-the-service-is-solclaim)) closed 28 of `6Mgca`'s token accounts, again with the rent going to `CAsea1Jz` ([5tXcm92cvj…](https://solscan.io/tx/5tXcm92cvjpukbfhdTNXjgA4n4NaSNEmBT2q9mSmFWha8mv9NexRtoYM6SH33v2S1RjurtwF83snXyS6RcNgyZRE)). The collector `5znHu999` sent `CAsea1Jz` 0.1 SOL the next day.

**Inferred.** `CMKY` and `6Mgca` are not intermediaries run by the drain's operator. They are wallets whose **keys the operator held**, used on 2026-03-20 as a pass-through and stripped of their token-account rent. The `6Mgca → 4dfPa` deposits are best explained as `6Mgca`'s owner moving their own trading profits to their own exchange account. The alternative is that the operator traded in a wallet it had already drained for four months, with money from four outside wallets, while the owner still held the key and could have taken the funds at any time. We consider that implausible.

This report therefore presented what is most probably **a victim's exchange deposit address** as the operator's off-ramp. We regret this. `CMKY`, `6Mgca` and `4dfPa` are removed from the catalogued cluster, and `6Mgca` is listed as a drained wallet.

## What remains valid

The observation that `deQzb` did not move the October 2025 proceeds out of the wallet between 2025-10-09 and 2026-03-20 stands, and in fact extends to 2026-08-07. Where those funds went is documented in [Report #0135.2](/reports/0135/2-consolidation/).

## Why this happened

The report relied on an Arkham Intelligence transfer export, which listed the issuers' authority changes as inbound "SET OWNER AUTHORITY" events with the issuer as counterparty and attached USD values to frozen tokens. The underlying transactions were not opened and read instruction by instruction before publication. The re-examination was done from the raw transactions; its scripts and raw responses can be provided on request via [Contact](/contact/).

*Original report text withdrawn per [Editorial Standards § 5](/editorial-standards/#5-take-down-and-retraction-policy).*
