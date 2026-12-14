# Olympix pre-audit submission: Agon contracts

## 1. Summary

| Item | Value |
| --- | --- |
| Project | Agon contracts (`agon-contracts/`, from `Agon-build/agon-contracts`, base commit `34e9d67`) |
| Date | 2026-12-14 |
| Review level | Max (Critical, High, Medium, Low), plus Slither and Foundry tests |
| Solidity compiler | 0.8.24 (`pragma solidity 0.8.24`, `solc = "0.8.24"`, optimizer on, 200 runs, `via_ir` off) |
| Dependencies | forge-std `620536fa5277db4e3fd46772d5cbc1ea0696fb43`, OpenZeppelin Contracts `dbb6104ce834628e473d2173bbc9d47f81a9eec3` |
| Target chain assumed | Arc Testnet |
| Scope | Every production contract in `agon-contracts/src/`. Tests, mocks, deploy scripts and `lib/` were not reviewed. |

Hashes were taken with `sha256sum` before any change and again after the last fix. Paths are relative to the project root.

| File | SHA-256 before the review | SHA-256 after the fixes |
| --- | --- | --- |
| `agon-contracts/src/AgonArena.sol` | `ccadac2e0ab8cbac436fe414b1c5ce2184accb163f063b97119ffc26fe21284e` | `ccadac2e0ab8cbac436fe414b1c5ce2184accb163f063b97119ffc26fe21284e` (unchanged) |
| `agon-contracts/src/AgonArenaV2.sol` | `e8068c8096a4ee526340d7564661e701b13e0f7d75a50a03660d42a2f945a549` | `e8068c8096a4ee526340d7564661e701b13e0f7d75a50a03660d42a2f945a549` (unchanged) |
| `agon-contracts/src/AgonJobEscrowV2.sol` | `086c12fca6be3a82774ae086bd76b47c2744ec3590c10d70b9fa8f8cdc728fb6` | `0e3f656effea2a3a2f07b5bf5e499dc6a91387660a4554efcd05ceb42efad123` |
| `agon-contracts/src/AgonPrizeVault.sol` | `c225b37191b295a4bec2c9c0d7b1591ac26f2ebbd1cae96f28c1279b80ad3ea0` | `e0d1d8953c85eb8fe1448e55d8eff7d4be3cce7dc046a048c0e3f42e24798f2b` |
| `agon-contracts/src/AgonProfileRegistry.sol` | `9f279f129c3c58d0f5d263621fe8bf518aad55c71c65e3431aabb6ade4df4e3b` | `9f279f129c3c58d0f5d263621fe8bf518aad55c71c65e3431aabb6ade4df4e3b` (unchanged) |
| `agon-contracts/src/AgonSeasonCommits.sol` | `4ef5229a249188f6cc3edfe88b64efcc3069d6c2bb0cafc00be4028a0a045f1a` | `4ef5229a249188f6cc3edfe88b64efcc3069d6c2bb0cafc00be4028a0a045f1a` (unchanged) |
| `agon-contracts/src/AgonServiceRegistryV2.sol` | `626f111194edd9354de3d1babaedf49fc3c5d0e13b297812df5eb152caac8709` | `626f111194edd9354de3d1babaedf49fc3c5d0e13b297812df5eb152caac8709` (unchanged) |
| `agon-contracts/src/interfaces/IAgonServiceRegistry.sol` | `f712016727104a325e987bc6c7c18bae79e7f499aa5e767eaeba34a77bfe07cf` | `f712016727104a325e987bc6c7c18bae79e7f499aa5e767eaeba34a77bfe07cf` (unchanged) |
| `agon-contracts/src/interfaces/IERC8004Identity.sol` | `61eaca006d941cc30b52d9d03fb81151377fbe883d116f6fb1e2ef923e506052` | `61eaca006d941cc30b52d9d03fb81151377fbe883d116f6fb1e2ef923e506052` (unchanged) |

Behavior changes made by the fixes (everything else is unchanged):

1. `AgonJobEscrowV2.exitStaleDispute` can now be called by anyone once the 14-day resolver window has passed. Before, only the buyer or the provider could. The refund still goes only to the buyer, and the window and status checks are unchanged (F-01).
2. `AgonPrizeVault.createPool` no longer reverts when the protocol fee cannot be sent to the treasury (for example a blocklisted treasury). The fee is credited to the treasury and withdrawn later with `withdrawCredit`, the same as every other payout (F-04).
3. `AgonPrizeVault.createPool` is now `nonReentrant` (F-10). No change for a normal USDC token.
4. Comment-only change: the NatSpec of `AgonJobEscrowV2.cancelProtocolFeeChange` now matches the code (F-16).

Two existing tests asserted the old `NotParty` refusal for `exitStaleDispute` and were updated: `test_staleDisputeExitRefundsBuyerForEitherParty` in `test/AgonJobEscrowV2.t.sol` and `test_settlement_paths_refuse_the_wrong_status` in `test/Branches.t.sol`.

Reviewed twice. Round 1 ran on the original source. Round 2 ran after the F-01, F-04 and F-10 fixes. The round 2 findings (F-14, F-15, F-16 and extra locations for F-03) are new observations on code the fixes did not touch, not regressions. The NatSpec edit for F-16 was made after round 2 and was not re-reviewed by the reviewers. It changes no executable code.

This is a best-effort review against Arc Studio's internal rule corpus. It is not a substitute for the Olympix audit.

## 2. Findings

Line numbers refer to the source as it was before the review (the "before" hashes above). Severity is the lead reviewer's rating after weighing the two reviewers' ratings. Where they differed, both are shown in section 4.

| ID | Severity | Source | Title | File and line | Status | Fix or reason |
| --- | --- | --- | --- | --- | --- | --- |
| F-01 | Medium | Review | A blocklisted buyer cannot end a stale dispute, so its refund can stay locked | `AgonJobEscrowV2.sol:365-370` | Fixed | `exitStaleDispute` is now open to anyone after the resolver window. The money still goes only to the buyer. |
| F-02 | Medium | Review | A request hash can be reserved by an unrelated participant, blocking the real request | `AgonArena.sol:122-129,153` | Open | Any fix changes who may use a hash or how hashes are stored. Needs your decision. |
| F-03 | Low | Review | Custom errors carry no values (job id, status, amounts, versions) | `AgonJobEscrowV2.sol:132-159` (also `AgonPrizeVault.sol:86-102`, `AgonServiceRegistryV2.sol:57-67`, `AgonArena.sol:77-86`) | Open | Adding parameters changes every error selector and breaks integrations and tests. Needs your decision. |
| F-04 | Low | Review | A blocklisted treasury blocks creating any pool that carries a fee | `AgonPrizeVault.sol:147` | Fixed | The fee goes through `_send`, so a failed transfer is credited instead of reverting. |
| F-05 | Medium | Review | New escrow jobs still pay the old identity owner after the agent identity is transferred | `AgonJobEscrowV2.sol:238-253`, `AgonServiceRegistryV2.sol:236-240` | Open | Fixing it means refusing jobs after a transfer until the new owner republishes. Needs your decision. |
| F-06 | High | Slither | `arbitrary-send-erc20`: `createPool` pulls USDC from `sponsor` | `AgonPrizeVault.sol:146` | False positive | `sponsor == msg.sender` is enforced at line 126, so only the caller's own approval can be spent. |
| F-07 | Medium | Slither | `incorrect-equality` (5 places): comparisons with zero | `AgonJobEscrowV2.sol:201`, `AgonServiceRegistryV2.sol:247,257,266`, `AgonProfileRegistry.sol:142` | False positive | They test whether a record exists in storage the contract wrote. None compares a balance. |
| F-08 | Medium | Slither | `reentrancy-no-eth` in `_payProvider` | `AgonJobEscrowV2.sol:468-474` | False positive | Status and settlement are written before any transfer. Every entry point that settles is `nonReentrant`. |
| F-09 | Low | Slither | `reentrancy-benign` in both `_send` helpers | `AgonJobEscrowV2.sol:509-517`, `AgonPrizeVault.sol:294-302` | False positive | The only writes after the call are the credit records. Entry points are `nonReentrant` and the token is USDC. |
| F-10 | Low | Slither | `reentrancy-events` in `createPool` | `AgonPrizeVault.sol:116-149` | Fixed | `createPool` is now `nonReentrant`. The detector no longer reports it on the re-run. |
| F-11 | Low | Slither | `timestamp` (26 functions) | All five stateful contracts | False positive | Every window is at least an hour long and each boundary is strict on one side, so a few seconds of drift cannot change an outcome. |
| F-12 | Informational | Slither | `low-level-calls` in both `_send` helpers | `AgonJobEscrowV2.sol:510`, `AgonPrizeVault.sol:295` | False positive | The raw call is deliberate: it lets a failed transfer to a blocklisted address become a credit. |
| F-13 | Informational | Slither | `missing-inheritance`: `AgonServiceRegistryV2` does not inherit `IAgonServiceRegistry` | `AgonServiceRegistryV2.sol:8`, `IAgonServiceRegistry.sol:9` | Open | The interface is a separate reader-side copy, pinned by `test/RegistryInterface.t.sol`. Inheriting means reworking the registry types. Your call. |
| F-14 | Medium | Review | A pause postpones the refund exits it is documented not to block | `AgonJobEscrowV2.sol:390-395,436-441`, `AgonPrizeVault.sol:254-267` | Open | The pause-extends-deadlines rule is intended. Bounding it is a design change. Needs your decision. |
| F-15 | Low | Review | A matured fee increase can be applied just before a buyer's `createJob` | `AgonJobEscrowV2.sol:199-210,224-246` | Open | Fixing it adds a maximum-fee argument to `createJob`, which changes its ABI. Needs your decision. |
| F-16 | Low | Review | NatSpec said a fee change can be cancelled "before it becomes effective", but the code allows it until applied | `AgonJobEscrowV2.sol:212` | Fixed | The comment now describes the code. No executable change. |

Slither ran on the whole project, excluding `lib/`, `test/` and `script/`. It reported 39 results on the original source (F-06 to F-13) and 38 after the fixes (the `reentrancy-events` result is gone). Finding sources: F-01, F-02, F-03 (round 1) and F-14, F-15, F-16 (round 2) came from the two reviewers. F-04 and F-05 came from the lead reviewer's own read of the code. F-06 to F-13 came from Slither.

## 3. Tests

Exact command run (from `agon-contracts/`; the two variables only keep build output out of the repository, so plain `forge test` is equivalent):

```
FOUNDRY_OUT=/tmp/agon-out FOUNDRY_CACHE_PATH=/tmp/agon-cache forge test
```

Focused run of the new file: `forge test --match-path test/OlympixReview.t.sol`.

| Result | Count |
| --- | --- |
| Full suite, 30 test suites: passed | 273 |
| Full suite: failed | 0 |
| Full suite: skipped | 1 (`test/fork/ArcBlocklist.fork.t.sol`, runs only with `ARC_TESTNET_RPC_URL` set under Arc Foundry) |
| New file `test/OlympixReview.t.sol`: passed / failed | 29 / 0 |

Proof that the fixes matter: the same new tests run against the original `AgonJobEscrowV2.sol` and `AgonPrizeVault.sol` failed 7 of 25 (all five F-01 tests, `test_F04_blockedTreasury_poolStillFunds` and `test_F10_createPool_isNonReentrant`) and pass with the fixes. The three later tests for F-14, F-15 and F-16 were added after that comparison.

Test files changed or added: `test/OlympixReview.t.sol` (new), `test/AgonJobEscrowV2.t.sol` and `test/Branches.t.sol` (one assertion each, see section 1).

Tests whose name contains `_open_` pass today and document a finding that is still open. They must be changed when you decide how to fix it.

| Finding | Tests in `test/OlympixReview.t.sol` |
| --- | --- |
| F-01 | `test_F01_blockedBuyer_strangerEndsStaleDispute`, `test_F01_staleExit_stillWaitsForTheResolverWindow`, `test_F01_staleExit_refusesAJobThatIsNotDisputed`, `test_F01_staleExit_cannotRunTwice`, `testFuzz_F01_anyCallerRefundsOnlyTheBuyer` (also the two updated existing tests) |
| F-02 | `test_F02_open_anotherParticipantCanReserveARequestHash` |
| F-03 | None (open, changes error selectors) |
| F-04 | `test_F04_blockedTreasury_poolStillFunds`, `test_F04_healthyTreasury_getsTheFeeDirectly`, `test_F04_zeroFeePoolSendsNothingToTheTreasury` |
| F-05 | `test_F05_open_newJobStillPaysTheFormerIdentityOwner` |
| F-06 | `test_F06_createPool_cannotSpendAnotherSponsorsApproval` |
| F-07 | `test_F07_missingRecordsRevertWithTheirOwnError` |
| F-08 | `test_F08_reentryDuringProviderPayoutIsBlocked` |
| F-09 | `test_F09_reentryDuringACreditedPayoutIsBlocked` |
| F-10 | `test_F10_createPool_isNonReentrant` |
| F-11 | `test_F11_failJob_edgeIsStrict`, `test_F11_reviewWindow_buyerOwnsTheLastSecond`, `test_F11_vault_rootPublishEdge`, `test_F11_arena_expiryEdge` |
| F-12 | `test_F12_escrowSend_creditsWhenTheTransferReverts`, `test_F12_escrowSend_paysDirectlyWhenTheTransferWorks`, `test_F12_noReturnTokenIsPaidDirectly`, `test_F12_returnFalseIsCreditedNotLost`, `test_F12_shortReturnIsCredited` |
| F-13 | `test_F13_registryAnswersTheInterfaceItDoesNotInherit` |
| F-14 | `test_F14_open_failJobStaysBlockedWhilePaused`, `test_F14_open_unpublishedRefundStaysBlockedWhilePaused` |
| F-15 | `test_F15_open_aMaturedFeeChangeAppliesToAPendingFunding` |
| F-16 | `test_F16_feeChangeCanBeCancelledUntilItIsApplied` |

## 4. Open items

Findings not marked Fixed. F-06 to F-12 are Slither results I checked and judged to be false positives. They need no decision, and the reasons are in section 2.

| ID | Risk in plain language | What you need to decide |
| --- | --- | --- |
| F-02 | Someone who owns any listed listing can copy another participant's request hash from the public network and register it first. The real participant's request then fails with `RequestAlreadyUsed`, and expiring the squatter's evaluation never frees the hash. They can only retry with a new validation request. Reviewers rated it Medium and High. I rated it Medium because it costs the victim time, not money. | Whether a hash should be unique per participant (changes the public `evaluationByRequestHash` lookup), or whether an evaluator must vouch for the hash before it is reserved. |
| F-03 | When a call fails, the error does not say which job, status, amount or version was involved. This makes support and monitoring harder. It does not affect funds. | Whether you accept an ABI break: new error parameters change every error selector, so your off-chain code and about a hundred test assertions must change together. |
| F-05 | If someone sells or transfers an agent's identity, the old owner stays the payee of new escrow jobs on that listing until the new owner publishes a new version (which resets verification). Buyers think they hire the new owner but pay the old one. Their money returns through `failJob` if the old owner does nothing. Not covered by the written intended-behavior notes. | Whether new jobs should be refused when the listing's stored payee is no longer the identity's current owner. |
| F-13 | None for funds. The registry and the interface can drift apart. The tests that pin them together are the only guard. | Keep the current design (a copy pinned by tests) or have the registry inherit the interface. |
| F-14 | A pauser who stays paused, or loses their key, keeps every unfinished job and every unpublished or unclaimed pool locked, because pausing moves the deadlines out for as long as it lasts. The written role notes say a pause cannot stop the buyer's exits, which is not true for `failJob`, `refundUnpublished` and `refundRemaining`. The functional reviewer rated it High. I rated it Medium because only a trusted role can cause it. | Whether to cap how long a pause can extend deadlines. Otherwise correct the written role notes and accept the trust in the pauser. |
| F-15 | A buyer can pay a higher fee than the one they saw when they signed. The increase is capped at 10%, scheduled two days ahead and publicly visible. The functional reviewer rated it Medium. I rated it Low for those limits. | Whether `createJob` should take a maximum fee from the buyer. This changes its signature. |

Notes for you:

- The documents under `agon-contracts/docs/audit/` were not changed, as asked. They are now out of date on one point: `INTENDED.md` item 12b lists `failJob` and `claimRefundAfterRejection` as open to anyone, and `exitStaleDispute` now belongs there too. `ROLES.md` also needs the F-14 correction if you keep the current pause rule.
- Rows 1 and 2 of the provenance table below come from round 1. Rows 3 and 4 come from round 2.

## 5. Audit Provenance

| Subagent | Dispatched | Files audited | Corpus rules cited |
|---|---|---|---|
| solidity-auditor | yes | 21 | no-corpus-rule, custom-error-context-parameters |
| functional-auditor | yes | 16 | — |
| solidity-auditor | yes | 21 | custom-error-context-parameters, inaccurate-natspec-documentation |
| functional-auditor | yes | 19 | — |
