# [M-01] The oracle reports older USDe prices as fresh to the market

## Severity

Medium

## Location

`ChainlinkOracle.sol#L66-L94`, `LengoMarket.sol#L149-L153`, `LengoMarket.sol#L319-L325`

## Summary

The USDe market sets a two-hour price age limit. The adapter reports the current block time for prices that pass its 25-hour check, so the market cannot enforce the two-hour limit.

## Description

The adapter reads the round’s `updatedAt` and checks it against the feed’s configured `maxStaleness`. It substitutes `block.timestamp` when the configured window exceeds 7,200 seconds and the round passes the adapter’s check. The condition in code depends only on the configured window.

`LengoMarket._price()` compares the returned timestamp with the immutable `maxOracleAge`. The substituted timestamp makes the apparent age zero. `getMarketState()` exposes that timestamp as `collPriceAt`, so consumers of that view also lose the age of the underlying quote.

## Impact

An old price can continue to govern borrowing, collateral withdrawals while debt is outstanding, and liquidation. A material change in collateral value can lead to excess borrowing or liquidation at an outdated valuation.

## Likelihood

The timestamp substitution occurs on ordinary USDe price queries. A pricing impact requires an update delay and a material price move while the previous answer remains usable. WETH uses the same adapter branch, and its effective window aligns with Lengo’s published policy for its 24-hour feed.

## Evidence

The adapter enforces its own age limit and then substitutes the current block time when the configured window exceeds 7,200 seconds (ChainlinkOracle.sol L88–93).

```solidity
if (block.timestamp > at && block.timestamp - at > cfg.maxStaleness) {
    return (price, 0);
}
// If fresh within a longer stablecoin heartbeat (e.g. 24h), surface current timestamp when at < block.timestamp - 3600
// while preserving exact Chainlink timestamp for short-heartbeat feeds like ETH/USD.
updatedAt = cfg.maxStaleness > 7_200 ? block.timestamp : at;
```

The market uses the returned timestamp for its age check. A substituted timestamp produces an apparent age of zero (LengoMarket.sol L149–153).

```solidity
function _price(address asset, bool requireFresh) internal view returns (uint256 p) {
    uint256 at;
    (p, at) = oracle.getPrice(asset);
    if (requireFresh && (p == 0 || block.timestamp - at > maxOracleAge)) revert StalePrice();
}
```

The market view also exposes the substituted timestamp as `collPriceAt` (LengoMarket.sol L324–324).

```solidity
(collPrice, collPriceAt) = oracle.getPrice(address(collateral));
```

The deployment records set a two-hour market limit for both USDe and WETH. The prior remediation set both adapter windows to 90,000 seconds. Chainlink lists a 3,600-second USDe heartbeat and an 86,400-second ETH heartbeat (USDe deployment receipt; WETH deployment receipt; Adapter remediation; Chainlink feed directory; Lengo security disclosures).

| Collateral | Actual round age in the supplied sample | Age returned by the adapter |
| --- | --- | --- |
| USDe | 1,517 s | 0 s |
| WETH | 2,411 s | 0 s |

Both samples were within two hours and show the timestamp substitution. The 25-hour limit follows from the configuration and the source. The supplied notes omit the sample block and round IDs.

## Recommendation

Return the original `updatedAt` with valid rounds and signal explicitly when a quote is unavailable. Use separately configured freshness limits where collateral and debt feeds have different update cadences. Review the USDe window against its one-hour heartbeat and account for WETH’s 24-hour heartbeat when migrating the immutable markets.

## Team Response

Fixed. `ChainlinkOracle.getPrice` now always returns the round's own `updatedAt`, and each market enforces its own `maxOracleAge` against the real quote age. The WETH market's default `maxOracleAge` is now 90,000 seconds to cover the 24-hour ETH/USD heartbeat; USDe keeps 7,200 seconds. The deployed contracts are immutable, so the fix takes effect with the v2 deployment. For the live USDe market, a timelock transaction sets the adapter's USDe `maxStaleness` to 7,200 seconds, so the adapter reports the real round time.

# [M-02] Full utilization can delay supplier withdrawals at a fixed borrowing rate

## Severity

Medium

## Location

`LengoMarket.sol#L33-L45`, `LengoMarket.sol#L123-L127`, `LengoMarket.sol#L201-L211`, `LengoMarket.sol#L261-L269`

## Summary

A market can lend all its idle USDG. Suppliers then depend on liquidity returning before their withdrawals can settle, and the borrowing rate does not rise with utilization.

## Description

Each market has its own immutable APR. The seven deployment records specify rates from 6.5% to 9%, including 8% for WETH. Borrowing can consume the available idle balance subject to the borrower’s LTV checks. The protocol specifies neither a minimum liquidity reserve nor a withdrawal deadline (Published market parameters).

## Impact

A supplier retains a claim on the pool but cannot redeem more USDG than the pool holds idle. The delay can persist while borrowing demand remains high. Repayments, liquidations that return USDG, and new supply can restore liquidity.

## Likelihood

This becomes relevant when requested withdrawals exceed idle liquidity. Lengo explicitly discloses the 100%-utilization case. This filing assesses that economic trade-off. The demonstrated impact is delayed redemption.

## Evidence

The borrowing path permits a request equal to the available liquidity (LengoMarket.sol L203–206).

```solidity
if (assets == 0) revert ZeroAmount();
accrue();
if (assets > idle) revert InsufficientLiquidity();
uint256 shares = assets.mulDiv(RAY, borrowIndex, Math.Rounding.Ceil);
```

Withdrawals enforce the current idle balance (LengoMarket.sol L261–265).

```solidity
function withdrawSupply(uint256 assets) external nonReentrant returns (uint256 shares) {
    if (assets == 0) revert ZeroAmount();
    accrue();
    if (assets > idle) revert InsufficientLiquidity();
    shares = _toShares(assets, Math.Rounding.Ceil);
```

The existing withdrawal-limit test passed at the audit commit (Withdrawal-limit test; Published utilization disclosure).

## Recommendation

If the protocol requires a liquidity buffer, evaluate a utilization cap or a kinked rate curve. Model the proposed 90–95% utilization ceiling against expected withdrawals. A rate curve changes incentives, and a buffer can absorb withdrawals only up to the liquidity available.

## Team Response

Acknowledged. Version 1 keeps a fixed per-second borrow APR (`aprWad`) for predictability. A utilization-based rate curve is planned for version 2.

# [L-01] Collateral dust can prevent liquidation from reaching the bad-debt write-off

## Severity

Low

## Location

`LengoMarket.sol#L143-L145`, `LengoMarket.sol#L220-L225`, `LengoMarket.sol#L288-L305`, `AUDIT_SCOPE.md#L50-L56`

## Summary

Liquidation writes off residual debt only after the remaining collateral reaches zero. A rounding edge case can prevent settlement before the position reaches that check.

## Description

When the collateral would be exhausted, the market recalculates how much USDG that collateral covers. If the result rounds to zero, repayment reverts before collateral and debt shares can be cleared. Several successful liquidations may precede the final write-off. A borrower repayment, additional collateral, or a price change can alter the outcome.

## Impact

Residual debt shares continue contributing to the projected value of supplier assets until settled or written off. Small positions may also be uneconomic to liquidate. Suppliers withdrawing available idle liquidity before loss recognition can leave more of the loss with remaining suppliers. That allocation effect is tracked separately in I-02.

## Likelihood

The rounding case depends on the token’s precision, the remaining collateral and its price. Lengo’s v1.0 disclosures already identify dust preventing write-off. The evidence establishes the accounting condition and does not quantify outstanding mainnet losses (Lengo dust disclosure).

## Evidence

Repayment requires a positive amount (LengoMarket.sol L223–224).

```solidity
uint256 debt = p.debtShares.mulDiv(borrowIndex, RAY, Math.Rounding.Ceil);
if (debt == 0 || maxAssets == 0) revert ZeroAmount();
```

Residual debt shares are removed only after collateral exhaustion (LengoMarket.sol L300–306).

```solidity
// residual bad debt: recognized as a loss to lenders, never hidden
if (p.collateral == 0 && p.debtShares > 0) {
    uint256 bad = p.debtShares.mulDiv(borrowIndex, RAY, Math.Rounding.Ceil);
    totalDebtShares -= p.debtShares;
    p.debtShares = 0;
    emit BadDebt(borrower, bad);
}
```

The ordinary collateral-exhaustion test passed. It covers successful write-off with a positive repayment (Existing write-off test).

## Recommendation

Define a dust-settlement rule that accounts for the remaining collateral and recognizes only demonstrably unrecoverable debt. A permissionless settlement function should require fresh valuation and full accounting for recoverable collateral before assigning a supplier loss. A minimum opening size can reduce uneconomic positions, but partial repayments can still leave small balances.

## Team Response

Fixed. When the remaining collateral is too small for the covered repayment to round above zero, liquidation now seizes it without a repayment and writes off the unrecoverable debt instead of reverting. Fresh prices are still required.

# [L-02] Custom oracle integrations rely on an implicit common price scale

## Severity

Low

## Location

`IPriceOracle.sol#L4-L6`, `LengoMarket.sol#L155-L168`, `ChainlinkOracle.sol#L36-L49`, `ChainlinkOracle.sol#L78-L85`

## Summary

LengoMarket assumes collateral and debt prices use the same USD scale. The oracle interface exposes a price and timestamp without specifying the scale in its signature or interface documentation.

## Description

The market adjusts each asset amount for token decimals. The price scale comes from the oracle that the deployer supplies to the constructor. The production Chainlink adapter reads and stores feed decimals at configuration, normalizes answers to eight decimals and uses an eight-decimal fixed USDG price.

## Impact

An incompatible replacement integration in a future market could misvalue collateral relative to debt and miscalculate borrowing limits or liquidation amounts. Differing native feed decimals are already handled by the scoped adapter.

## Likelihood

This requires a future deployment with an incompatible adapter or an upstream precision change inconsistent with the cached configuration. The reviewed markets have immutable oracle references. No mismatched production quote scale was established.

## Evidence

The interface exposes no price-scale metadata (IPriceOracle.sol L4–6).

```solidity
interface IPriceOracle {
    function getPrice(address asset) external view returns (uint256 price, uint256 updatedAt);
}
```

The in-scope production adapter explicitly normalizes the source answer (ChainlinkOracle.sol L78–85).

```solidity
uint256 raw = uint256(answer);
if (cfg.feedDecimals == 8) {
    price = raw;
} else if (cfg.feedDecimals < 8) {
    price = raw * (10 ** (8 - cfg.feedDecimals));
} else {
    price = raw / (10 ** (cfg.feedDecimals - 8));
}
```

## Recommendation

Specify a common eight-decimal USD unit in the interface documentation and validate it in integration tests for each approved adapter. Refresh and verify cached feed precision when the underlying feed configuration changes.

## Team Response

Fixed. `IPriceOracle` documents the 8-decimal USD unit and exposes `priceDecimals()`, and `LengoMarket` requires 8 at deployment. `ChainlinkOracle` re-reads each feed's decimals on every quote and returns no price if they no longer match the configured value.

# [L-03] Market accounting assumes exact token transfers and stable raw balances

## Severity

Low

## Location

`LengoMarket.sol#L26-L30`, `LengoMarket.sol#L179-L186`, `LengoMarket.sol#L220-L232`, `LengoMarket.sol#L247-L258`

## Summary

The market credits collateral, supplied USDG and repayments using the requested transfer amount. These accounting paths assume the contract receives that exact amount and that its raw token balance stays stable between transfers.

## Description

A transfer-fee token can deliver less than the recorded amount. A balance-changing rebase can make the contract’s token holdings diverge from its internal totals without any market call. The reviewed market constructors fix both asset addresses. Lengo expressly excludes fee-on-transfer listings. An equity token’s UI multiplier alone does not demonstrate a rebase of its raw ERC-20 balance (Asset controls and listing policy).

## Impact

In an incompatible market, recorded collateral or available liquidity can exceed the tokens held. A repayment credited at face value could also extinguish more debt than the market received. A positive rebase could instead leave an unaccounted surplus.

## Likelihood

The impact requires a listed asset with incompatible raw-balance behavior, or a later change in the behavior of a listed token. The review identified no such behavior in a current market.

## Evidence

Collateral accounting uses the requested quantity (LengoMarket.sol L183–186).

```solidity
positions[msg.sender].collateral += assets;
totalCollateral += assets;
collateral.safeTransferFrom(msg.sender, address(this), assets);
emit CollateralDeposited(msg.sender, assets);
```

Supplier accounting increases idle liquidity by the nominal transfer amount (LengoMarket.sol L254–258).

```solidity
supplyShares[msg.sender] += shares;
totalSupplyShares += shares;
idle += assets;
debtAsset.safeTransferFrom(msg.sender, address(this), assets);
emit Supplied(msg.sender, assets, shares);
```

Repayment credits idle liquidity and then requests the transfer (LengoMarket.sol L228–232).

```solidity
p.debtShares -= shares;
totalDebtShares -= shares;
idle += paid;
debtAsset.safeTransferFrom(payer, address(this), paid);
emit Repaid(payer, account, paid, shares);
```

## Recommendation

Document balance-changing rebases alongside the existing transfer-fee exclusion, verify raw-balance behavior during asset onboarding, and monitor upgradeable tokens. For markets intended to support transfer fees, reconcile accounting with amounts received. For rebasing tokens, use a compatible share-based wrapper or an explicit rebase-aware accounting model.

## Team Response

Fixed. Collateral deposits, supply and repayments pull tokens through `_pullExact`, which reverts with `UnsupportedToken` if the amount received differs, so transfer-fee tokens are rejected. Rebasing tokens are acknowledged: they are not supported and are not listed, as documented in `AUDIT_SCOPE.md`, and each new asset's raw-balance behaviour is checked before listing.

# [L-04] The market pause and collateral cap can block borrower top-ups while liquidation stays available

## Severity

Low

## Location

`LengoMarket.sol#L110-L119`, `LengoMarket.sol#L123-L132`, `LengoMarket.sol#L179-L187`, `LengoMarket.sol#L215-L221`, `LengoMarket.sol#L275-L285`

## Summary

An existing borrower cannot add collateral while the market is paused or if the deposit would exceed the collateral cap. Liquidation remains available under its ordinary health and price checks.

## Description

The same deposit checks apply to new positions and to borrowers trying to improve an existing position. The guardian controls both the pause and the cap. Interest on outstanding debt continues accruing with elapsed time during a pause.

## Impact

A borrower who could restore their health factor by posting collateral may need to obtain USDG to repay instead. Guardian intervention can therefore narrow a borrower’s options during market stress. The position must still meet the liquidation conditions.

## Likelihood

The restriction applies during any guardian pause or when remaining cap headroom is insufficient. Lengo explicitly tests its policy of allowing repayment and liquidation during a pause (Pause-policy test).

## Evidence

Collateral deposits check both the pause flag and the aggregate cap (LengoMarket.sol L179–184).

```solidity
function depositCollateral(uint256 assets) external nonReentrant {
    if (paused) revert MarketPaused();
    if (assets == 0) revert ZeroAmount();
    if (totalCollateral + assets > collateralCap) revert CapExceeded();
    positions[msg.sender].collateral += assets;
    totalCollateral += assets;
```

Liquidation accrues interest and checks borrower health (LengoMarket.sol L275–277).

```solidity
function liquidate(address borrower, uint256 maxRepayAssets) external nonReentrant returns (uint256 repaid, uint256 seized) {
    accrue();
    if (healthFactor(borrower) >= WAD) revert Healthy();
```

## Recommendation

Consider a bounded rescue-deposit allowance for borrowers with outstanding debt. Specify how much collateral qualifies and preserve the cap’s exposure limit. If adopting a liquidation grace period, define coverage both during the pause and after reopening, and keep repayment available. Aave V3 provides an optional reserve-level grace period on unpause (Aave Pool Configurator).

## Team Response

Fixed. A borrower with outstanding debt can add collateral while the market is paused or the collateral cap is full, up to the amount that restores `maxLtv` at fresh prices. Repayment stays open, and no liquidation grace period was added.

# [L-05] Weekend AAPL feed closures block price-dependent market actions

## Severity

Low

## Location

`ChainlinkOracle.sol#L88-L93`, `LengoMarket.sol#L149-L153`

## Summary

The AAPL/USDG market uses a 24/5 equity feed and a 25-hour freshness window. Once a scheduled closure lasts longer than that window, the market rejects the last published AAPL quote. Over the observed December 4–7 weekend, the interval between consecutive rounds exceeded the window by **27h 58m 03s**.

## Description

Chainlink’s Robinhood 24/5 equity feeds can hold the last published price during market closures and do not publish off-hours heartbeats. If the round age exceeds `cfg.maxStaleness`, `ChainlinkOracle.getPrice()` returns the price with `updatedAt = 0`. Any market call that reaches `_price(asset, true)` then reverts with `StalePrice()`. The freshness check treats a scheduled closure and an unexpected publication outage alike (Chainlink session behavior).

## Impact

- **Liquidation** of an otherwise eligible position is delayed, including a position that falls below the health threshold through interest accrual (Liquidation checks).
- **Collateral withdrawals with outstanding debt** cannot settle, even for borrowers with ample excess collateral. Debt-free withdrawals skip the price check (LTV check · Withdrawal path).
- **New borrowing** is blocked. This limits new exposure, but the published freshness policy does not quantify the associated weekend borrowing interruption (Borrowing path · Lengo security disclosures).

The demonstrated impact is temporary unavailability. The last published round remains a closing-session reference, while the price at reopening may differ. The evidence below establishes publication times, not a realized loss.

## Likelihood

Deterministic whenever a weekend or holiday takes the interval between valid rounds past 90,000 seconds and the configuration remains in effect. The interruption lasts for the excess time until the next valid round. Its duration varies with the publication times on either side of the closure.

## Evidence

The deployment receipt confirms the AAPL/USDG market was created in block 122,340,371. The feed configuration transaction registered the AAPL proxy with a 90,000-second window. At verification block 132,682,033, the market’s `maxOracleAge()` and the adapter’s configured `maxStaleness` for AAPL both returned **90,000 seconds** (AAPL feed proxy).

The following consecutive proxy rounds were matched to the aggregator’s publication logs and block timestamps.

| Published (UTC) | AAPL proxy round ID | Publication block | Transaction |
| --- | --- | --- | --- |
| 2026-12-04 20:03:36 | `18446744073709552706` | 130,090,243 | Feed update |
| 2026-12-07 01:01:39 | `18446744073709552707` | 131,862,322 | Feed update |

The publication gap was **190,683 seconds (52h 58m 03s)**. Subtracting the 90,000-second window gives **100,683 seconds (27h 58m 03s)**. The adapter uses a strict greater-than comparison, so the round still passes at exactly 25 hours.

```solidity
if (block.timestamp > at && block.timestamp - at > cfg.maxStaleness) {
    return (price, 0);
}
```

```solidity
function _price(address asset, bool requireFresh) internal view returns (uint256 p) {
    uint256 at;
    (p, at) = oracle.getPrice(asset);
    if (requireFresh && (p == 0 || block.timestamp - at > maxOracleAge)) revert StalePrice();
}
```

## Recommendation

Define an explicit AAPL closure policy using the exchange calendar, including holidays and early closes, or use a suitable 24/7 smoothed feed if one becomes available. Keep new borrowing blocked during a recognized closure. Repayment and collateral deposits already operate independently of prices. For debt-backed withdrawals or liquidation, define whether the last valid quote may be used, for how long, and with what haircut or other protection against a reopening price gap.

Continue rejecting stale quotes during unrecognized outages. Treat `oraclePaused()` as a separate issuer control for price-dependent operations, and require a fresh round after a corporate-action pause or scheduled reopening (Chainlink corporate-action guidance).

## Team Response

Acknowledged. The AAPL market follows US market hours. While the feed is closed, borrowing, liquidation and collateral withdrawals with debt wait for a fresh price and resume when the session reopens. Repayment, debt-free collateral withdrawal and supply withdrawal need no price and stay open.

# [I-01] Market deployment accepts unchecked liquidation parameters

## Severity

Informational

## Location

`LengoMarket.sol#L86-L95`, `LengoMarket.sol#L164-L169`, `LengoMarket.sol#L275-L292`

## Summary

The market constructor validates the ordering of the borrowing and liquidation thresholds. It accepts the supplied close factor, liquidation bonus and maximum oracle age without checking their ranges or their relationship to the liquidation threshold. These parameters become immutable at deployment.

## Description

The close factor limits the share of outstanding debt that one liquidation can repay. The contract checks position health on each call and calculates the cap from the debt then outstanding. Lengo’s existing test explicitly expects a further liquidation to be available while the position remains unhealthy (Close-factor test).

A partial liquidation removes collateral worth the repaid debt plus the bonus. With a 5% bonus, the health factor falls if collateral value is already below 1.05 times debt value, assuming fixed prices, a positive residual debt, and no collateral exhaustion or rounding. Requiring health to improve on every liquidation could prevent settlement of deeply impaired positions.

## Impact

A new deployment with a zero close factor would reject every liquidation because the allowed repayment rounds to zero. A large bonus can also make a partial liquidation worsen health even near the eligibility threshold. The immutable parameters limit the team’s ability to correct a configuration error after deployment.

## Likelihood

This requires a deployment with unsuitable parameters. All seven reviewed deployment receipts specify a 50% close factor, a 5% bonus, a positive oracle age, and a liquidation threshold between 65% and 88% (Initial market configuration; Additional market configuration).

## Evidence

The constructor’s risk-parameter check is:

```solidity
require(p.maxLtv < p.liqThreshold && p.liqThreshold < WAD, "params");
```

It then stores the liquidation and freshness parameters directly:

```solidity
maxLtv = p.maxLtv; liqThreshold = p.liqThreshold; liqBonus = p.liqBonus;
closeFactor = p.closeFactor; aprWad = p.aprWad; maxOracleAge = p.maxOracleAge;
```

Liquidation calculates its repayment cap from the current debt balance:

```solidity
uint256 debt = debtOf(borrower);
uint256 cap = debt.mulDiv(closeFactor, WAD, Math.Rounding.Ceil);
repaid = Math.min(maxRepayAssets, cap);
if (repaid == 0) revert ZeroAmount();
```

## Recommendation

Require a close factor greater than zero and at most 100%, a positive maximum oracle age, and an explicit upper bound on the bonus. Validate that the liquidation threshold multiplied by one plus the bonus is below one, using consistent fixed-point units. This allows partial liquidation to improve health near the eligibility threshold. Document the per-call scope of the close factor and preserve a settlement path for positions whose remaining health cannot improve under the bonus model.

## Team Response

Fixed. The constructor now rejects a close factor of zero or above 100%, a zero `maxOracleAge`, a bonus above 20%, a `maxLtv` of zero or not below the liquidation threshold, and any configuration where the liquidation threshold times one plus the bonus is not below one. All seven deployed configurations still pass. The per-call scope of the close factor is documented in `AUDIT_SCOPE.md`.

# [I-02] Supplier exits can shift bad-debt losses to remaining suppliers

## Severity

Informational

## Location

`LengoMarket.sol#L143-L145`, `LengoMarket.sol#L237-L239`, `LengoMarket.sol#L261-L271`, `LengoMarket.sol#L300-L306`

## Summary

Suppliers can withdraw against a share value that still includes impaired debt at its full book value. Any subsequent write-off is reflected in the value of the shares that remain.

## Description

`totalSupplyAssets()` adds idle liquidity to the full book value of outstanding debt. `withdrawSupply()` checks that the pool has enough idle liquidity and calculates how many shares to burn using that total. The market removes residual debt from the total only when liquidation exhausts the borrower’s collateral and writes off the remaining debt shares.

## Impact

Exits before a write-off can settle at a higher share price. The eventual loss can therefore fall more heavily on suppliers who stay in the pool. The intended policy determines whether this allocation is acceptable.

## Likelihood

This requires impaired debt that remains on the books and enough idle cash to settle withdrawals before liquidation recognizes the loss. The source establishes the allocation behavior. The intended loss-sharing policy remains an open design question.

## Evidence

Supply assets include all outstanding debt shares valued at the projected index (LengoMarket.sol L143–145).

```solidity
function totalSupplyAssets() public view returns (uint256) {
    return idle + totalDebtShares.mulDiv(_projectedIndex(), RAY);
}
```

The share conversion includes that full asset value in its denominator (LengoMarket.sol L237–239).

```solidity
function _toShares(uint256 assets, Math.Rounding r) internal view returns (uint256) {
    return assets.mulDiv(totalSupplyShares + VIRTUAL_SHARES, totalSupplyAssets() + VIRTUAL_ASSETS, r);
}
```

A withdrawal checks idle liquidity and then uses that share conversion to calculate the shares to burn (LengoMarket.sol L261–265).

```solidity
function withdrawSupply(uint256 assets) external nonReentrant returns (uint256 shares) {
    if (assets == 0) revert ZeroAmount();
    accrue();
    if (assets > idle) revert InsufficientLiquidity();
    shares = _toShares(assets, Math.Rounding.Ceil);
```

Liquidation removes the borrower’s remaining debt shares from the market total only when the collateral balance is zero. That reduction lowers the supply asset value used for later withdrawals (LengoMarket.sol L301–306).

```solidity
if (p.collateral == 0 && p.debtShares > 0) {
    uint256 bad = p.debtShares.mulDiv(borrowIndex, RAY, Math.Rounding.Ceil);
    totalDebtShares -= p.debtShares;
    p.debtShares = 0;
    emit BadDebt(borrower, bad);
}
```

## Recommendation

Document when the protocol recognizes impairment and which suppliers bear a write-off. If withdrawing and remaining suppliers should share the loss, adjust the asset valuation before settling withdrawals or queue settlement until the relevant write-offs are applied.

## Team Response

Acknowledged. This is standard isolated-pool accounting when bad debt occurs before liquidation completes.
