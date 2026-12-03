# [L-01] An owner whose funded upgrade is still waiting loses descendant payments to its upline

## Severity

Low

## Location

`TrustPoly.sol#L168-L185`, `TrustPoly.sol#L208-L212`, `TrustPoly.sol#L221-L231`, `TrustPoly.sol#L259`

## Summary

`processOneUpgrade` is permissionless, and the contract never runs it by itself. While an owner's funded upgrade is waiting, a descendant's upgrade processed first finds the owner ineligible. The owner's position is consumed, and the payment rolls up to an ancestor or to dev/fee. Anyone can pick that order, including the ancestor that receives the payment.

## Description

Upgrades are described as mandatory (L168), but they only happen when someone calls `processOneUpgrade`. The contract never upgrades anyone by itself. After crediting a recipient, `_routeCompensation` only emits an event (L259).

Eligibility is checked against the owner's level at the time of the call:

```solidity
return p.exists && p.qualified && p.level >= level && p.received[level] < paymentCap[level];   // L211
...
paidPositionBitmap[ownerId][level] |= mask;                    // L224: consumed even if the owner is ineligible
...
uint256 recipient = ownerId;
while (recipient != 0 && !_eligible(recipient, level)) {       // L229
    recipient = participants[recipient].sponsorId;             // L230
}
```

Take an owner O at L-1 whose upgrade to L is funded but has not run. A descendant P, L+1 generations below O, also has its upgrade to L due:

- **O processed first:** O reaches level L and is paid `paymentAmount[L]` for P's position.
- **P processed first:** O is still at L-1, so `_eligible` fails. O's position is marked consumed at L224, and the payment goes to the first eligible ancestor above O, or to dev/fee if there is none.

Anyone can call `processOneUpgrade` for any id. So while O's upgrade is waiting, anyone can process P first, and the ancestor that receives the payment has a reason to do so.

## Impact

O permanently loses the payment for that position: 311 × 2^L POL, from 622 POL at L1 to 39,808 POL at L7. It goes to O's upline or to dev/fee. O's `received[L]` is not incremented, so other positions or roll-ups can still fill O's cap later. The contract stays solvent; only the recipient changes.

## Likelihood

The issue needs an upgrade to stay unprocessed while other transactions happen. If every due upgrade is processed before the next transaction, at most one participant is ever waiting on an upgrade, so this cannot happen. Two random 400-registration trees processed that way never had more than one waiting.

The contract does not enforce prompt processing. It never runs upgrades itself; it only emits `UpgradeReserved`. Any delay opens the window, such as users not calling `processOneUpgrade` or a keeper being down.

## Proof of concept

Save the shared harness as `test/Base.sol`; every PoC in this report imports it. Save the test as `test/L01_UpgradeOrder.t.sol`.

Run: `forge test --match-path test/L01_UpgradeOrder.t.sol -vv`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

import {Test} from "forge-std/Test.sol";
import {TrustPoly} from "../src/TrustPoly.sol";

abstract contract Base is Test {
    TrustPoly tp;
    address dev = makeAddr("dev");
    address fee = makeAddr("fee");
    address f1 = makeAddr("founder1");
    address f2 = makeAddr("founder2");
    uint256 internal nonce;

    function setUp() public virtual {
        tp = new TrustPoly(dev, fee, f1, f2);
    }

    function reg(uint256 sponsor) internal returns (uint256 id) {
        address w = address(uint160(0x100000 + nonce++));
        vm.deal(w, 362 ether);
        vm.prank(w);
        id = tp.register{value: 362 ether}(sponsor);
    }

    /// Registers two children under `sponsor` and returns them.
    function fill(uint256 sponsor) internal returns (uint256 a, uint256 b) {
        a = reg(sponsor);
        b = reg(sponsor);
    }
}
```

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

import {Base} from "./Base.sol";

contract L01_UpgradeOrder is Base {
    uint256 S; uint256 O; uint256 A; uint256 A1; uint256 A2;

    function _build() internal {
        S = reg(1);                     // S under founder 1
        (O,) = fill(S);                 // S qualifies
        tp.processOneUpgrade(S);        // S -> L1
        (A,) = fill(O);                 // O qualifies: 687.8 POL, upgrade to L1 pending
        (A1, A2) = fill(A);
        fill(A1);                       // A1 qualifies, upgrade to L1 pending
        fill(A2);                       // A2 qualifies, upgrade to L1 pending
        (uint256 owner,) = tp.designatedPosition(A1, 1);
        assertEq(owner, O);
        assertTrue(tp.upgradePending(O) && tp.upgradePending(A1));
    }

    /// Control: owner settled first -> owner is paid.
    function test_OwnerFirst_OwnerPaid() public {
        _build();
        tp.processOneUpgrade(O);
        uint256 before = tp.balanceOf(O);
        tp.processOneUpgrade(A1);
        assertEq(tp.balanceOf(O) - before, 622 ether);
    }

    /// Any caller settles the descendant first -> owner's position is consumed, upline is paid.
    function test_DescendantFirst_OwnerLosesPosition() public {
        _build();
        (, uint16 pos) = tp.designatedPosition(A1, 1);
        uint256 sBefore = tp.balanceOf(S);

        vm.prank(address(0xBEEF));
        tp.processOneUpgrade(A1);

        assertEq(tp.balanceOf(S) - sBefore, 622 ether, "paid to O's upline");
        assertTrue(tp.isPositionPaid(O, 1, pos), "O's position consumed");
        assertEq(tp.receivedAt(O, 1), 0, "O's cap untouched");

        tp.processOneUpgrade(O);
        assertEq(tp.balanceOf(O), 65.8 ether, "O ends with 65.8 instead of 687.8");
    }
}
```

## Recommendation

Refuse to roll past an ancestor whose own upgrade is due. This makes callers settle top-down. It cannot deadlock: anyone can settle the waiting ancestor, and that ancestor's own payment goes further up the tree.

```solidity
error RecipientUpgradePending(uint256 id);

uint256 recipient = ownerId;
while (recipient != 0 && !_eligible(recipient, level)) {
    // A due (mandatory) upgrade must be settled before it can make the owner ineligible.
    if (participants[recipient].level < level && upgradePending(recipient)) {
        revert RecipientUpgradePending(recipient);
    }
    recipient = participants[recipient].sponsorId;
}
```

## Team Response

Fixed.

We accept this finding as valid and intend to fix it. A qualified participant whose mandatory upgrade is fully funded should not lose a designated payment solely because that upgrade has not yet been processed.

# [L-02] L0 is reported as a 311 POL payment that is never funded or credited

## Severity

Low

## Location

`TrustPoly.sol#L5-L6`, `TrustPoly.sol#L13-L14`, `TrustPoly.sol#L90-L96`, `TrustPoly.sol#L216-L220`, `TrustPoly.sol#L246-L257`

## Description

```solidity
/// @dev Registration funding = 362 POL entry fee + separate 311 POL L0 event.   // L6
uint256 public constant REGISTRATION_FUNDING = ENTRY_FEE;                          // L14: 362 POL only
...
if (msg.value != REGISTRATION_FUNDING) revert IncorrectRegistrationFunding();      // L96: 673 POL reverts
...
if (level == 0 && ownerId != 0 && !_eligible(ownerId, 0)) return;                  // L217: position not consumed
...
if (level != 0) {                                                                  // L249: L0 credits nothing
    r.balance += amount;
}
...
emit CompensationPaid(payerId, ownerId, recipient, level, pos, amount);            // L253: amount = 311 POL
```

- **Funding.** The NatSpec (L6, L90) says registration funds 362 POL plus a separate 311 POL L0 event. In fact `register` accepts exactly 362 POL, and sending 673 POL reverts. `L0_FUNDING` is never used.
- **Reported but not credited.** When L0 runs through `processLiveL0`, the only path that routes it (see L-03), it credits nothing (L249), yet it emits `CompensationPaid` with 311 POL and stores 311 in `semanticRoutes`.
- **Not consumed.** For L0, an ineligible owner's position is not consumed; the function returns early at L217. This contradicts the comment at L219-L220.

## Impact

Indexers and dashboards overstate each sponsor's income by 311 POL per child. One that adds `EntryDistributed.sponsorAmount` to `CompensationPaid.amount` shows 654.9 POL per child, while the actual credit is 343.9 POL.

If an L0 route ever reached the fallback with `ownerId == 0`, it would also send out 311 POL that was never deposited. That cannot happen today: the L0 owner is always the sponsor, and founders never create L0 events. It would become reachable after a refactor.

## Likelihood

Every L0 record emits the 311 POL amount, so every off-chain system that reads `CompensationPaid` gets the wrong figure.

## Proof of concept

Uses the shared harness `test/Base.sol` from L-01.

Save as `test/L02_L0Phantom.t.sol`.

Run: `forge test --match-path test/L02_L0Phantom.t.sol -vv`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

import {Vm} from "forge-std/Vm.sol";
import {Base} from "./Base.sol";
import {TrustPoly} from "../src/TrustPoly.sol";

contract L02_L0Phantom is Base {
    bytes32 constant PAID = keccak256("CompensationPaid(uint256,uint256,uint256,uint8,uint16,uint256)");

    function test_L0_DocMismatch_PhantomEvent() public {
        uint256 s = reg(1);

        address w = makeAddr("docReader");          // pays 362 + 311 as the NatSpec says
        vm.deal(w, 673 ether);
        vm.prank(w);
        vm.expectRevert(TrustPoly.IncorrectRegistrationFunding.selector);
        tp.register{value: 673 ether}(s);

        (uint256 c1,) = fill(s);                    // s qualifies on the 2nd registration

        uint256 before = tp.balanceOf(s);
        vm.recordLogs();
        tp.processLiveL0(c1);
        Vm.Log[] memory logs = vm.getRecordedLogs();
        uint256 amount;
        for (uint256 i; i < logs.length; ++i) if (logs[i].topics[0] == PAID) (, , amount) = abi.decode(logs[i].data, (uint8, uint16, uint256));
        assertEq(amount, 311 ether, "event says 311 POL paid");
        assertEq(tp.balanceOf(s), before, "nothing credited");
    }
}
```

## Recommendation

L0 is a record, not a payment: the comment at L246-L247 says no second 311 POL credit is made. Make the code, events and documentation match:

- emit `amount = 0` for L0;
- fix the NatSpec at L6 and L90, and remove `L0_FUNDING`;
- add `if (level == 0 && ownerId == 0) return;` before the fallback branch;
- state the L0 exception in the comment at L219-L220.

## Team Response

Fixed.

We accept this finding as valid and plan to fix it. Low severity appears appropriate for the reporting and documentation mismatch described.

The intended registration funding remains exactly 362 POL: 343.90 POL sponsor credit, 10.86 POL developer allocation and 7.24 POL fee allocation. No additional 311 POL payment is intended.

We agree that L0 bookkeeping must not report an additional financial credit. We plan to align the events, semantic records, constants and documentation with the actual accounting, and explicitly prevent an unfunded L0 fallback transfer.

# [L-03] Automatic L0 compensation routing is unreachable

## Severity

Low

## Location

`TrustPoly.sol#L95`, `TrustPoly.sol#L104-L105`, `TrustPoly.sol#L117-L125`, `TrustPoly.sol#L127-L138`, `TrustPoly.sol#L163-L166`

## Description

```solidity
if (s.directCount >= 2) revert SponsorFull();          // L95
...
bool sponsorWasQualified = s.qualified;                // L104: read before the sponsor can qualify
s.directCount++;                                       // L105
...
if (s.directCount == 2) {
    s.qualified = true;                                // L118: the only write to `qualified`
    ...
}
// Separate funded L0 event from the new entrant.
p.eventGenerated[0] = true;                            // L124
if (sponsorWasQualified) _routeCompensation(id, 0);    // L125: never runs
```

`register` is meant to route the new entrant's L0 event at L125, but that call can never run:

- A sponsor becomes qualified only when its `directCount` reaches two (L117-L118). Founders are created unqualified (L81-L88).
- A sponsor that already has two children is rejected at L95.
- So every sponsor that passes L95 still has `qualified == false` when L104 reads it: it has 0 children at the first registration and 1 at the second.

L124 marks the L0 event as generated, but nothing routes it. Every L0 event must instead be recorded manually through `processLiveL0` (L127-L138), once per child, after the sponsor has qualified.

Reading the flag after L118 would not fix this. The second child would route, but the first child would still need `processLiveL0`.

## Impact

The automatic L0 routing that `register` describes never happens. Registration records no L0: no `PositionConsumed` or `CompensationPaid` event is emitted, `received[0]` stays 0, and the level-0 bitmap stays empty. Each record needs a separate `processLiveL0` call. Nobody has a reason to make it, because L0 credits no balance (L249), so L0 records are missing unless a keeper calls it for every child.

Nothing makes L0 come first either. `upgradePending` (L163-L166) does not check it, so a sponsor can upgrade to L1 and beyond while its children's L0 events are still unrecorded.

No funds are affected. The sponsor's 343.9 POL is credited at L114 either way, and only L0 routing and view functions read `received[0]` and the level-0 bitmap.

## Proof of concept

Uses the shared harness `test/Base.sol` from L-01.

Save as `test/L03_L0DeadBranch.t.sol`.

Run: `forge test --match-path test/L03_L0DeadBranch.t.sol -vv`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

import {Vm} from "forge-std/Vm.sol";
import {Base} from "./Base.sol";

contract L03_L0DeadBranch is Base {
    bytes32 constant CONSUMED = keccak256("PositionConsumed(uint256,uint8,uint16,uint256)");

    function test_RegisterNeverRoutesL0() public {
        uint256 s = reg(1);

        vm.recordLogs();
        (uint256 c1, uint256 c2) = fill(s);                // s qualifies on the 2nd child
        Vm.Log[] memory logs = vm.getRecordedLogs();
        for (uint256 i; i < logs.length; ++i) assertTrue(logs[i].topics[0] != CONSUMED, "register routed L0");

        assertTrue(tp.isQualified(s));
        assertEq(tp.receivedAt(s, 0), 0, "no L0 recorded");
        assertFalse(tp.isPositionPaid(s, 0, 0));
        assertFalse(tp.isPositionPaid(s, 0, 1));

        // s upgrades while its L0 receipts are still unrecorded.
        assertTrue(tp.processOneUpgrade(s));
        assertEq(tp.levelOf(s), 1);
        assertEq(tp.receivedAt(s, 0), 0);

        // L0 is only recorded by a separate call per child, even after the upgrade.
        assertTrue(tp.processLiveL0(c1));
        assertTrue(tp.processLiveL0(c2));
        assertEq(tp.receivedAt(s, 0), 2);
    }
}
```

## Recommendation

Decide whether L0 should be recorded at registration.

**If it should,** route both children in the block where the sponsor qualifies, and remove L104 and L125. The first child's L0 cannot already have been processed, because `processLiveL0` returns false while the sponsor is unqualified, so this cannot revert.

```diff
-        bool sponsorWasQualified = s.qualified;
         s.directCount++;
 ...
         if (s.directCount == 2) {
             s.qualified = true;
             emit Qualified(sponsorId);
             _emitReserveIfPending(sponsorId);
+            _routeCompensation(directChildren[sponsorId][0], 0);
+            _routeCompensation(id, 0);
         }

         // Separate funded L0 event from the new entrant.
         p.eventGenerated[0] = true;
-        if (sponsorWasQualified) _routeCompensation(id, 0);
```

This also records L0 before the sponsor's first upgrade, because a sponsor cannot upgrade before it qualifies.

**If it should not,** delete L104, L125 and the comment at L123, and document `processLiveL0` as the only way L0 is recorded.

## Team Response

Fixed.

We accept this finding as valid and plan to fix it. Low severity appears appropriate for the bookkeeping issue described.

Our intended behaviour is to record both children's L0 positions automatically when the second direct registration qualifies the sponsor, without requiring separate processing calls. This must be coordinated with L-02: registration remains 362 POL, each sponsor allocation remains 343.90 POL, and L0 bookkeeping must create no additional financial credit or transfer.

# [L-04] The roll-up loop has no bound

## Severity

Low

## Location

`TrustPoly.sol#L228-L231`

## Description

```solidity
while (recipient != 0 && !_eligible(recipient, level)) {   // L229
    recipient = participants[recipient].sponsorId;         // L230
}
```

Unlike the owner lookup in `designatedPosition` (L193-L199), which takes at most eight steps, this loop only stops at an eligible ancestor or at the root. Each participant has at most two children, but nothing limits the depth of the tree. A chain in which each member recruits one person is valid, and every member of it is unqualified, so the loop walks through all of them. Ancestors below the payment's level, or at their cap for it, are skipped too.

Each ineligible ancestor the loop passes costs about 4.7k gas: 727,266 gas through 100 ancestors, and 4,923,978 gas through 1,000. Several thousand ineligible ancestors in a row would make every upgrade routed through them impossible to execute. That is roughly 6,000-9,500 at a 30-45M block gas limit, and fewer if a per-transaction gas cap applies. Through 7,000 ancestors, one upgrade needs 32,908,655 gas and reverts when given 30M.

## Impact

No one below such a chain can upgrade. Every upgrade there rolls into the chain, because nobody below it can reach the level that would stop the walk. Those participants stay at L0 until enough chain members become eligible, and since nothing can be withdrawn below L7, their balances stay locked.

Ancestors are fixed at registration, so an attacker cannot put such a chain above an existing participant. The risk is limited to unusually deep, inactive branches.

## Proof of concept

Uses the shared harness `test/Base.sol` from L-01.

Save as `test/I01_RollupGas.t.sol`.

Run: `forge test --match-path test/I01_RollupGas.t.sol --use 0.8.24 --optimize --optimizer-runs 200 --gas-limit 18446744073709551615 -vv`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

import {console2} from "forge-std/console2.sol";
import {Base} from "./Base.sol";

contract I01_RollupGas is Base {
    function _rollupGas(uint256 depth) internal returns (uint256 used) {
        (uint256 top,) = fill(1);
        tp.processOneUpgrade(1);                    // founder eligible at L1
        uint256 cur = top;
        for (uint256 i; i < depth; ++i) cur = reg(cur);   // single-child (unqualified) chain
        uint256 p = reg(cur);
        fill(p);
        uint256 g = gasleft(); tp.processOneUpgrade(p); used = g - gasleft();
    }

    function test_RollupDepth100() public { console2.log("roll-up through 100 :", _rollupGas(100)); }
    function test_RollupDepth1000() public { console2.log("roll-up through 1000:", _rollupGas(1000)); }
}

contract I01_RollupOutOfGas is Base {
    uint256 p;

    function setUp() public override {
        super.setUp();
        (uint256 top,) = fill(1);
        tp.processOneUpgrade(1);                          // founder eligible at L1
        uint256 cur = top;
        for (uint256 i; i < 7_000; ++i) cur = reg(cur);   // 7,000 unqualified ancestors
        p = reg(cur);
        fill(p);                                          // p qualifies, upgrade to L1 pending
    }

    function test_RollupDepth7000() public {
        uint256 g = gasleft(); tp.processOneUpgrade(p); console2.log("roll-up through 7000:", g - gasleft());
    }

    function test_Depth7000_DoesNotFitIn30M() public {
        (bool ok,) = address(tp).call{gas: 30_000_000}(abi.encodeCall(tp.processOneUpgrade, (p)));
        assertFalse(ok, "upgrade fits in 30M gas");
        assertEq(tp.levelOf(p), 0, "p is stuck at L0");
        assertTrue(tp.upgradePending(p));
    }
}
```

```solidity
roll-up through 100 : 727266
roll-up through 1000: 4923978
roll-up through 7000: 32908655
```

## Recommendation

Cap the number of steps, and send the payment to the fallback when the cap is reached.

## Team Response

Fixed.

We accept the unbounded roll-up traversal finding as valid and plan to address it.

We agree that processing must have a practical gas bound. However, introducing a step cap that redirects payments to fallback changes recipient-selection behaviour. We have not approved that economic change.

# [I-01] `isPositionPaid` returns true for positions that paid someone else

## Severity

Informational

## Location

`TrustPoly.sol#L203-L206`

## Description

The bitmap bit means "consumed", not "paid to the owner". It is also set when the owner is ineligible and the payment rolls up (L221-L225). So `isPositionPaid` returns true for a position that never paid its owner. The error name `PositionAlreadyPaid` has the same problem.

## Proof of concept

In the L-01 proof of concept, after `processOneUpgrade(A1)`:

```solidity
assertTrue(tp.isPositionPaid(O, 1, pos));   // "paid"...
assertEq(tp.receivedAt(O, 1), 0);           // ...but O received nothing; S was paid
```

## Recommendation

Rename it to `isPositionConsumed`, and the error to `PositionAlreadyConsumed`.

## Team Response

Fixed.

We accept this finding as valid and agree with Informational severity for the naming issue described.

We plan to rename `isPositionPaid` to `isPositionConsumed` and `PositionAlreadyPaid` to `PositionAlreadyConsumed`. Position consumption must remain distinct from an actual credit to its designated owner.

# [I-02] Test-only `semanticRoutes` ledger roughly doubles upgrade gas

## Severity

Informational

## Location

`TrustPoly.sol#L8-L10`, `TrustPoly.sol#L239`, `TrustPoly.sol#L254`, `TrustPoly.sol#L257`

## Description

The contract is described as "production-oriented" (L5), yet it ships a ledger marked "TEST-BUILD". Every routed payment writes a new struct of 6 storage slots to `semanticRoutes`, duplicating data the events already carry.

| Upgrade | With ledger | Without ledger | Overhead |
| --- | --- | --- | --- |
| Paid to the owner | 243,469 gas | 125,342 gas | 118,127 gas |
| Fallback to dev/fee | 181,195 gas | 82,970 gas | 98,225 gas |

On a fallback route, the owner and recipient fields are zero, so it writes fewer slots.

## Proof of concept

Uses the shared harness `test/Base.sol` from L-01.

First generate the comparison contract, which is the same code with the three `push` calls removed:

`sed -e 's/contract TrustPoly {/contract TrustPolyNoLedger {/' -e '/semanticRoutes.push/d' src/TrustPoly.sol > src/TrustPolyNoLedger.sol`

Save as `test/I03_LedgerGas.t.sol`.

Run: `forge test --match-path test/I03_LedgerGas.t.sol --use 0.8.24 --optimize --optimizer-runs 200 -vv`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

import {console2} from "forge-std/console2.sol";
import {Base} from "./Base.sol";
import {TrustPoly} from "../src/TrustPoly.sol";
import {TrustPolyNoLedger} from "../src/TrustPolyNoLedger.sol";

interface ITP {
    function register(uint256) external payable returns (uint256);
    function processOneUpgrade(uint256) external returns (bool);
    function balanceOf(uint256) external view returns (uint256);
}

contract I03_LedgerGas is Base {
    function _reg(ITP t, uint256 s) internal returns (uint256 id) {
        address w = address(uint160(0x200000 + nonce++));
        vm.deal(w, 362 ether);
        vm.prank(w);
        id = t.register{value: 362 ether}(s);
    }

    /// Upgrade whose payment is credited to the designated owner.
    function _ownerPaidGas(ITP t) internal returns (uint256 used) {
        uint256 S = _reg(t, 1); uint256 O = _reg(t, S); _reg(t, S);
        t.processOneUpgrade(S);
        uint256 A = _reg(t, O); _reg(t, O);
        t.processOneUpgrade(O);
        uint256 A1 = _reg(t, A); _reg(t, A);
        _reg(t, A1); _reg(t, A1);
        uint256 before = t.balanceOf(O);
        uint256 g = gasleft(); t.processOneUpgrade(A1); used = g - gasleft();
        assertEq(t.balanceOf(O) - before, 622 ether);
    }

    /// Upgrade whose payment falls back to dev/fee (founder's direct child).
    function _fallbackGas(ITP t) internal returns (uint256 used) {
        uint256 c = _reg(t, 1); _reg(t, c); _reg(t, c);
        uint256 g = gasleft(); t.processOneUpgrade(c); used = g - gasleft();
    }

    function test_LedgerOverhead() public {
        ITP full = ITP(address(new TrustPoly(dev, fee, f1, f2)));
        ITP lean = ITP(address(new TrustPolyNoLedger(dev, fee, f1, f2)));
        console2.log("owner-paid, with ledger   :", _ownerPaidGas(full));
        console2.log("owner-paid, without ledger:", _ownerPaidGas(lean));
        console2.log("fallback,   with ledger   :", _fallbackGas(full));
        console2.log("fallback,   without ledger:", _fallbackGas(lean));
    }
}
```

```solidity
owner-paid, with ledger   : 243469
owner-paid, without ledger: 125342
fallback,   with ledger   : 181195
fallback,   without ledger: 82970
```

## Recommendation

Remove the ledger before deployment and rely on the events.

## Team Response

Fixed.

We accept this finding as valid and agree with Informational severity for the unnecessary storage overhead described.

We plan to remove the test-only `semanticRoutes` ledger and its writes from the production build, retaining sufficient accurate events for payment tracing and indexer/dashboard reconstruction.

# [I-03] Gas optimizations and code quality notes

## Severity

Informational

## Location

`TrustPoly.sol`

## Description

**TP-GAS-01: constant tables in storage.** `paymentAmount`, `paymentCap` and `upgradeCost` (L16-L18) never change, but they are storage arrays, so every read is a cold `SLOAD`. All three are powers of two and can be pure functions, valid for `level <= 7`:

```diff
-uint256[8] public paymentAmount = [uint256(311 ether),622 ether,1244 ether,2488 ether,4976 ether,9952 ether,19904 ether,39808 ether];
-uint16[8] public paymentCap = [uint16(2),4,8,16,32,64,128,256];
-uint256[7] public upgradeCost = [uint256(622 ether),1244 ether,2488 ether,4976 ether,9952 ether,19904 ether,39808 ether];
+function _paymentAmount(uint8 level) internal pure returns (uint256) { return 311 ether << level; }
+function _paymentCap(uint8 level) internal pure returns (uint16) { return uint16(1) << (level + 1); }
+function _upgradeCost(uint8 level) internal pure returns (uint256) { return 622 ether << level; }
```

**TP-INFO-01: unreachable `PositionAlreadyPaid` checks.**

- L178: `p.level` only increases, one step at a time, and `eventGenerated[p.level]` is only ever set right after it.
- L223: each position belongs to exactly one descendant (the binary path from payer to owner), and each participant routes each level at most once. For L0, `processLiveL0` checks the bitmap before routing.

Remove both checks.

**TP-INFO-02: unused constants and immutables.**

- `L0_FUNDING` (L13) is never used.
- `REGISTRATION_FUNDING` (L14) is just another name for `ENTRY_FEE`.
- `founder1Id` and `founder2Id` (L22-L23) are written but never read inside the contract; they are only public getters.

The dead L0 branch in `register` is covered in L-03.

**TP-INFO-03: `register` pays dev/fee before updating state.** L112-L113 make external calls before the sponsor is credited (L114) and qualified (L118). `nonReentrant` blocks re-entry into state-changing functions, but view functions return stale values during those calls (Slither: `reentrancy-eth`). Move the two `_send` calls after the state updates.

**TP-INFO-04: `withdraw(0)` succeeds below CORONA.** It emits `Withdrawn(id, wallet, 0)` for any participant.

```diff
 function withdraw(uint256 amount) external nonReentrant {
+    if (amount == 0) revert InsufficientWithdrawable();
```

**TP-INFO-05: some views panic for `level > 7`.** `isPositionPaid` and `receivedAt` revert with an array out-of-bounds panic, while `designatedPosition` returns `(0, 0)`. Return `false` and `0` for `level > 7`.

**TP-INFO-06: `PaymentFallback` reports a partial `positionIndex`.** When the walk stops early (L195), `designatedPosition` returns the bits collected so far, and that partial index is emitted with `ownerId == 0`. Emit `0` as the index when `ownerId == 0`.

**TP-INFO-07: a participant's wallet cannot be changed.** An id is bound to the wallet that registered. A lost key, or a contract wallet that cannot accept native POL, means the balance can never be withdrawn. Add a function that lets the current wallet move its id to a new wallet.

**TP-INFO-08: any registrant can take a sponsor's free slot.** The sponsor does not have to agree, so it cannot keep its slots for its own recruits. A front-run registrant only loses gas. Let a sponsor approve registrations into its slots.

**TP-INFO-09: floating pragma and formatting.** `pragma solidity ^0.8.24` (L2) floats. L287-L292 and L303-L305 are not indented consistently. Pin the pragma to `0.8.24` and run `forge fmt`.

## Team Response

Acknowledged.

We acknowledge these recommendations. Informational severity appears appropriate for the cleanup items; the design-related items require separate assessment.

- TP-INFO-01: We do not yet approve removing duplicate-event or position checks. Retain them unless removal is justified and tested.
- TP-INFO-02: Remove genuinely unused constants where appropriate. Check application, indexer and test dependencies before removing public getters, including founder IDs.
- TP-INFO-07: Wallet migration is a separate feature decision, not approved by this response.

# [FR-01] L-01 variant: an owner still loses a position while the payment that funds its upgrade is waiting

## Severity

Low

## Location

`TrustPoly.sol#L438-L441`, `TrustPoly.sol#L473-L493`, `TrustPoly.sol#L495-L512`

## Summary

The L-01 fix pauses a route at an ancestor whose upgrade is already funded. It does not cover an owner whose upgrade is not funded yet but would be funded by another payment that is waiting to be processed. Processing order still decides whether that owner is paid, and anyone can pick the order.

## Description

`_advanceRoute` pauses only when the ancestor's upgrade is due at that moment:

```solidity
if (cursor == 0 || _eligible(cursor, route.level)) { _commitRoute(cursor); return true; }   // L478-L480
if (participants[cursor].level < route.level && upgradePending(cursor)) { ... return false; } // L482-L487
cursor = participants[cursor].sponsorId;                                                      // L488
```

`upgradePending` (L438-L441) requires `balance >= upgradeCost(level)`. An owner that is one payment short is skipped, and `_commitRoute` consumes its position.

Take an owner O at L1 with one L1 receipt, so a balance of 687.8 POL. It needs 1,244 POL for L2. Two upgrades are due:

- Q2, a grandchild of O, upgrading to L1. That payment goes to O and funds O's L2 upgrade.
- P, a great-grandchild of O, upgrading to L2. O owns that position.

Outcomes:

- **Q2 processed first:** O is funded, P's route pauses on O, O upgrades, and P pays O 1,244 POL.
- **P processed first:** O is not funded yet, so it is skipped. O's L2 position is consumed, and the 1,244 POL goes to the next eligible ancestor, or to dev/fee if there is none.

`processOneUpgrade` is permissionless, so anyone can process P first. Whoever receives the payment has a reason to: the ancestor, or dev/fee. According to `review/FINDINGS.md`, the developer also funds the processor.

## Impact

Same as L-01: O permanently loses one position at level L, worth 311 × 2^L POL (1,244 POL at L2, up to 39,808 POL at L7). The contract stays solvent; only the recipient changes.

## Likelihood

Same as L-01. It needs at least two upgrades to be due at the same time, which happens whenever processing is delayed.

## Proof of concept

Copy `TrustPoly.sol` from commit `ece995d` to `src/TrustPoly.sol`. Save the shared harness below as `test/Base.sol`; every fix-review PoC imports it. It deploys with real founder proofs, and every registration carries real sponsor, gateway and participant signatures. No state is seeded. It needs a recent forge-std (`vm.cool`).

**test/Base.sol**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import {Test} from "forge-std/Test.sol";
import {TrustPoly} from "../src/TrustPoly.sol";

/// Shared harness for the PR #8 candidate: real signed registrations, no state seeding.
abstract contract Base is Test {
    bytes32 constant DOMAIN_T =
        keccak256("EIP712Domain(string name,string version,uint256 chainId,address verifyingContract)");
    bytes32 constant FOUNDER_T =
        keccak256("FounderAdmission(uint8 participantId,address wallet,bytes32 configHash,uint64 deadline)");

    TrustPoly tp;
    address dev = makeAddr("dev");
    address fee = makeAddr("fee");
    uint256 constant F1PK = 0xF1;
    uint256 constant F2PK = 0xF2;
    uint256 constant GWPK = 0x6A7E;
    address f1;
    address f2;
    address gw;
    address[3] ctrls;

    mapping(uint256 => uint256) internal pkOf; // participant id => wallet key
    uint256 internal walletNonce;
    uint256 internal sponsorNonce;

    function setUp() public virtual {
        f1 = vm.addr(F1PK);
        f2 = vm.addr(F2PK);
        gw = vm.addr(GWPK);
        ctrls = [vm.addr(0xC1), vm.addr(0xC2), vm.addr(0xC3)];
        tp = _deploy(dev, fee);
        pkOf[1] = F1PK;
        pkOf[2] = F2PK;
    }

    function _sign(uint256 pk, bytes32 digest) internal pure returns (bytes memory) {
        (uint8 v, bytes32 r, bytes32 s) = vm.sign(pk, digest);
        return abi.encodePacked(r, s, v);
    }

    function _founderSig(uint256 pk, uint8 n, address w, bytes32 cfg, uint64 dl, address at)
        internal view returns (bytes memory)
    {
        bytes32 domain = keccak256(
            abi.encode(DOMAIN_T, keccak256("TrustPolyCandidateReference"), keccak256("1"), block.chainid, at)
        );
        bytes32 h = keccak256(abi.encode(FOUNDER_T, n, w, cfg, dl));
        return _sign(pk, keccak256(abi.encodePacked("\x19\x01", domain, h)));
    }

    function _deploy(address dev_, address fee_) internal returns (TrustPoly t) {
        address predicted = vm.computeCreateAddress(address(this), vm.getNonce(address(this)));
        bytes32 cfg = keccak256(abi.encode(f1, f2, dev_, fee_, gw, ctrls));
        uint64 dl = uint64(block.timestamp + 1 days);
        TrustPoly.FounderAdmission memory adm = TrustPoly.FounderAdmission(
            dl, _founderSig(F1PK, 1, f1, cfg, dl, predicted), _founderSig(F2PK, 2, f2, cfg, dl, predicted)
        );
        t = new TrustPoly(dev_, fee_, f1, f2, gw, ctrls, adm);
        require(address(t) == predicted, "address prediction");
    }

    function _directCount(uint256 sponsor) internal view returns (uint8 dc) {
        if (tp.directChildren(sponsor, 0) != 0) dc++;
        if (tp.directChildren(sponsor, 1) != 0) dc++;
    }

    function _intent(address w, uint256 sponsor) internal returns (TrustPoly.Intent memory i) {
        uint8 dc = _directCount(sponsor);
        i = TrustPoly.Intent({
            wallet: w,
            sponsorId: sponsor,
            expectedSlot: dc,
            placementVersion: dc,
            sponsorNonce: sponsorNonce++,
            gatewayNonce: 0,
            gatewayEpoch: tp.gatewayEpoch(),
            validAfter: 0,
            deadline: uint64(block.timestamp + 1 days),
            valueWei: 362 ether
        });
    }

    function _proofs(TrustPoly.Intent memory i, uint256 walletPk)
        internal view returns (bytes memory c, bytes memory a, bytes memory p)
    {
        c = _sign(pkOf[i.sponsorId], tp.intentDigest(i, true));
        a = _sign(GWPK, tp.intentDigest(i, false));
        p = _sign(walletPk, tp.participantDigest(i));
    }

    function _newWallet() internal returns (uint256 pk, address w) {
        pk = 0x100000 + walletNonce++;
        w = vm.addr(pk);
    }

    function reg(uint256 sponsor) internal returns (uint256 id) {
        (uint256 pk, address w) = _newWallet();
        TrustPoly.Intent memory i = _intent(w, sponsor);
        (bytes memory c, bytes memory a, bytes memory p) = _proofs(i, pk);
        vm.deal(w, 362 ether);
        vm.prank(w);
        id = tp.register{value: 362 ether}(i, c, a, p);
        pkOf[id] = pk;
    }

    function fill(uint256 sponsor) internal returns (uint256 a, uint256 b) {
        a = reg(sponsor);
        b = reg(sponsor);
    }

    /// Drive the active route until the stack is empty. Returns calls made and max per-call gas.
    function drain(uint256 payer) internal returns (uint256 calls, uint256 maxGas) {
        do {
            vm.cool(address(tp));
            uint256 g = gasleft();
            tp.processOneUpgrade(payer);
            g -= gasleft();
            if (g > maxGas) maxGas = g;
            calls++;
        } while (tp.routingDepth() != 0);
    }
}
```

Save the test as `test/FR01_TransitiveFunding.t.sol`.

Run: `forge test --match-path test/FR01_TransitiveFunding.t.sol --use 0.8.24 --optimize --optimizer-runs 200 -vv`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import {Base} from "./Base.sol";

contract FR01_TransitiveFunding is Base {
    uint256 S; uint256 O; uint256 A; uint256 Q1; uint256 Q2; uint256 P; uint256 Pa; uint256 Pa1; uint256 Pa2;

    function _build() internal {
        S = reg(1);
        (O,) = fill(S);
        assertTrue(tp.processOneUpgrade(S));      // S -> L1
        (A,) = fill(O);
        assertTrue(tp.processOneUpgrade(O));      // O -> L1, balance 65.8
        (Q1, Q2) = fill(A);
        assertTrue(tp.processOneUpgrade(A));      // A -> L1
        (P,) = fill(Q1);
        assertTrue(tp.processOneUpgrade(Q1));     // pays O: O = 687.8 (one L1 receipt)
        (Pa,) = fill(P);
        assertTrue(tp.processOneUpgrade(P));      // P -> L1
        (Pa1, Pa2) = fill(Pa);
        assertTrue(tp.processOneUpgrade(Pa));
        fill(Pa1);
        assertTrue(tp.processOneUpgrade(Pa1));    // pays P
        fill(Pa2);
        assertTrue(tp.processOneUpgrade(Pa2));    // pays P: P funded for L2
        fill(Q2);                                 // Q2 due for L1; that payment goes to O

        (uint256 ownerP,) = tp.designatedPosition(P, 2);
        (uint256 ownerQ2,) = tp.designatedPosition(Q2, 1);
        assertEq(ownerP, O);
        assertEq(ownerQ2, O);
        assertTrue(tp.upgradePending(P) && tp.upgradePending(Q2));
        assertEq(tp.balanceOf(O), 687.8 ether);
        assertFalse(tp.upgradePending(O), "O not funded for L2 yet");
    }

    /// Control: the funding payment is processed first -> O is paid for P's position.
    function test_FundingPaymentFirst_OwnerPaid() public {
        _build();
        assertTrue(tp.processOneUpgrade(Q2));     // O = 1309.8, now due
        assertFalse(tp.processOneUpgrade(P));     // pauses on O
        assertTrue(tp.processOneUpgrade(O));      // O -> L2
        assertTrue(tp.processOneUpgrade(P));      // O paid 1244
        assertEq(tp.receivedAt(O, 2), 1);
        assertEq(tp.balanceOf(O), 1309.8 ether);
    }

    /// Any caller (here the dev wallet, which receives the fallback) processes P first.
    function test_DescendantFirst_OwnerLosesL2Position() public {
        _build();
        uint256 claims = tp.developerFallbackClaim() + tp.feeFallbackClaim();
        vm.prank(dev);
        assertTrue(tp.processOneUpgrade(P));      // O skipped: not funded yet
        assertTrue(tp.isPositionConsumed(O, 2, 0), "O's L2 position consumed");
        assertEq(tp.developerFallbackClaim() + tp.feeFallbackClaim() - claims, 1244 ether, "paid to dev/fee");

        assertTrue(tp.processOneUpgrade(Q2));
        assertTrue(tp.processOneUpgrade(O));
        assertEq(tp.levelOf(O), 2);
        assertEq(tp.receivedAt(O, 2), 0);
        assertEq(tp.balanceOf(O), 65.8 ether, "O ends with 65.8 instead of 1309.8");
    }
}
```

## Recommendation

A small patch to `_advanceRoute` cannot fix this. The payout rule has to stop depending on call order. Options:

- Hold the payment for the designated owner while it is qualified and below level L, and release it when the owner reaches L. Roll it up only when the owner is at its cap for L.
- If the payout rule stays, document that processing order can change recipients. Have the processor settle shallower participants first, which covers this case.

## Team Response

Fixed.

We fixed this in `1edbd52`. A qualified recipient below the payment level now receives a held payment, released when it completes the required upgrade. Held funds cannot be withdrawn or fund their own unlocking upgrade, and they have no expiry or automatic reassignment.

# [FR-02] One unfinished route freezes all registrations and unrelated upgrades

## Severity

Low

## Location

`TrustPoly.sol#L214-L225`, `TrustPoly.sol#L255-L261`, `TrustPoly.sol#L345-L347`, `TrustPoly.sol#L446-L464`, `TrustPoly.sol#L473-L493`

## Summary

The fixes for L-01 and L-04 keep one route stack for the whole contract. While any route is unfinished, `register` and every unrelated `processOneUpgrade` revert with `RoutingBusy`. Anyone can open a route, and it stays open until someone finishes it.

## Description

- `processOneUpgrade` pushes a frame onto `routeStack` and walks at most `ROUTE_STEPS = 64` ancestors per call. The frame stays on the stack when the walk needs more steps or pauses on a funded ancestor (L473-L493).
- `register` has the `routingIdle` modifier, which reverts while the stack is not empty (L255-L261, L346).
- While the stack is not empty, `processOneUpgrade(id)` reverts unless `id` is the active payer or its exact blocker (L452-L459).

The baseline had no such coupling: an unprocessed upgrade never stopped registrations elsewhere in the tree.

A route stays open:

- for ceil(depth / 64) calls on a deep inactive branch: 4 calls for 200 ancestors, 110 for 7,000;
- indefinitely while it is paused on a funded ancestor and nobody processes that ancestor.

Anyone can open a route for any participant with a funded upgrade, at the cost of one transaction. A route opened for a descendant whose owner's upgrade is waiting pauses immediately; the L-01 PoC ordering does exactly that.

## Impact

- Until the active route is finished, no one can register anywhere in the tree, and no unrelated upgrade can be processed. Each call needed to finish it costs up to about 518k gas.
- Registration intents carry a deadline. Intents that expire during the lock must be signed again by the sponsor, the gateway and the participant.
- Liveness now depends entirely on someone driving every route to completion, and the contract gives no incentive to do so.

## Likelihood

Every route that pauses or needs more than 64 steps opens the lock. Ordinary descendant-first ordering pauses a route, and anyone can trigger one on purpose.

## Proof of concept

Uses the shared harness from FR-01. Save as `test/FR02_GlobalLock.t.sol`.

Run: `forge test --match-path test/FR02_GlobalLock.t.sol --use 0.8.24 --optimize --optimizer-runs 200 -vv`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import {console2} from "forge-std/console2.sol";
import {Base} from "./Base.sol";
import {TrustPoly} from "../src/TrustPoly.sol";

contract FR02_GlobalLock is Base {
    function test_ActiveRouteFreezesProtocol() public {
        // Unrelated participant under founder 2 with a funded upgrade.
        uint256 x = reg(2);
        fill(x);
        assertTrue(tp.upgradePending(x));

        // A 200-deep inactive branch under founder 1.
        (uint256 top,) = fill(1);
        tp.processOneUpgrade(1);
        uint256 cur = top;
        for (uint256 i; i < 200; ++i) cur = reg(cur);
        uint256 p = reg(cur);
        fill(p);

        // Anyone opens p's route; it needs several calls.
        vm.prank(address(0xBAD));
        assertFalse(tp.processOneUpgrade(p));
        assertEq(tp.routingDepth(), 1);

        // An unrelated upgrade under founder 2 is frozen.
        vm.expectRevert(abi.encodeWithSelector(TrustPoly.RoutingBusy.selector, p, 0));
        tp.processOneUpgrade(x);

        // A fully signed registration under founder 2 is frozen.
        (uint256 pk, address w) = _newWallet();
        TrustPoly.Intent memory i = _intent(w, 2);
        (bytes memory c, bytes memory a, bytes memory pp) = _proofs(i, pk);
        vm.deal(w, 362 ether);
        vm.prank(w);
        vm.expectRevert(abi.encodeWithSelector(TrustPoly.RoutingBusy.selector, p, 0));
        tp.register{value: 362 ether}(i, c, a, pp);

        // If the lock outlives the intent's deadline, all three proofs must be signed again.
        vm.warp(block.timestamp + 2 days);
        (uint256 calls,) = drain(p);
        vm.prank(w);
        vm.expectRevert(TrustPoly.AuthorizationExpired.selector);
        tp.register{value: 362 ether}(i, c, a, pp);
        console2.log("calls to release a 200-deep route:", calls + 1);
    }
}
```

```solidity
calls to release a 200-deep route: 4
```

## Recommendation

Do not lock the whole contract for one route. For example:

- When the walk reaches a funded ancestor, revert with `RecipientUpgradePending(id)` instead of pausing. Nothing is stored and nothing is locked; the caller settles the ancestor first.
- For walks longer than 64 steps, store a resumable cursor per payer instead of one global stack, and let registrations and other routes continue.

Any redesign needs its own review of the ordering and cap invariants.

## Team Response

Fixed.

We fixed this in `1edbd52`. Each payer now has its own bounded route, so an unfinished route no longer blocks registrations or other upgrades.

# [FR-03] New admission flow gives an off-chain gateway a veto and rejects contract and 7702 wallets

## Severity

Low

## Location

`TrustPoly.sol#L33-L74`, `TrustPoly.sol#L119`, `TrustPoly.sol#L183-L189`, `TrustPoly.sol#L345-L370`

## Summary

For TP-INFO-08 in I-03, sponsors cannot control who takes their slots. To address it, the fixes replaced `register(uint256)` with `register(Intent, consent, authorization, participantProof)`. Every registration now needs a signature from an off-chain gateway key as well as from the sponsor and the participant. This gives the gateway operator a veto over every registration. Only a fixed 2-of-3 controller set can replace the gateway, and the controllers can never be changed. Only plain EOAs can register.

## Description

- **Gateway veto.** `register` reverts unless `recover(intentDigest(i, false), authorization) == gateway` (L364). Without the gateway's signature, no one can join, even with the sponsor's consent. TP-INFO-08 only needed the sponsor's consent.
- **Fixed controllers.** `GatewayRotationAuthority` sets `controllers` in its constructor and has no function to change them (L35, L41-L51). `TrustPoly.rotationAuthority` is immutable (L119), and `rotateGateway` accepts calls only from it (L183-L189). If two controller keys are lost, the gateway can never be replaced. If the gateway key is also lost, registrations stop permanently.
- **EOA-only participants.** `register` reverts if `i.wallet.code.length != 0` (L349), and all three proofs are plain ECDSA signatures (L363-L365). Smart-contract wallets cannot register. Neither can EOAs with an EIP-7702 delegation, whose code is `0xef0100 || implementation`.

## Impact

- The gateway operator can block any registration, for any reason, and stops all registrations by going offline.
- If two controller keys and the gateway key are lost, registrations halt permanently. The contract is not upgradeable, so there is no recovery path.
- Users of smart-contract wallets or 7702-delegated EOAs cannot join.

## Likelihood

The gateway check applies to every registration, and the EOA check rejects every contract or 7702-delegated wallet. Key loss depends on how the keys are operated.

## Proof of concept

Uses the shared harness from FR-01. Save as `test/FR03_EOAOnly.t.sol`.

Run: `forge test --match-path test/FR03_EOAOnly.t.sol --use 0.8.24 --optimize --optimizer-runs 200 -vv`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import {Base} from "./Base.sol";
import {TrustPoly} from "../src/TrustPoly.sol";

contract FR03_EOAOnly is Base {
    /// An EOA with an EIP-7702 delegation (code = 0xef0100 || implementation) cannot register,
    /// even with valid sponsor, gateway and participant signatures.
    function test_DelegatedEOA_CannotRegister() public {
        uint256 s = reg(1);
        (uint256 pk, address w) = _newWallet();
        TrustPoly.Intent memory i = _intent(w, s);
        (bytes memory c, bytes memory a, bytes memory pp) = _proofs(i, pk);
        vm.etch(w, abi.encodePacked(hex"ef0100", address(0x1234)));
        vm.deal(w, 362 ether);
        vm.prank(w);
        vm.expectRevert(TrustPoly.InvalidAuthorization.selector);
        tp.register{value: 362 ether}(i, c, a, pp);
    }
}
```

## Recommendation

- If the goal is TP-INFO-08, require only the sponsor's consent, bound to wallet, sponsor, slot, nonce and deadline, and drop the gateway signature.
- If the gateway is a product requirement, document it as a trust assumption, and make the controller set replaceable by the controllers themselves.
- Remove the `i.wallet.code.length != 0` check. `i.wallet == msg.sender` and the participant signature already bind the caller. To support smart-contract wallets, accept ERC-1271 signatures.

## Team Response

Acknowledged.

We acknowledge this finding. The gateway approval, the fixed two-of-three controllers and ordinary-wallet-only admission are approved design choices, and we accept their limits: gateway downtime can stop new registrations, losing two controller keys and then the gateway key can stop registration permanently, and contract and EIP-7702 wallets cannot join.

# [FR-04] Route stack writes bring back about half of the removed ledger's gas

## Severity

Informational

## Location

`TrustPoly.sol#L216-L225`, `TrustPoly.sol#L466-L471`, `TrustPoly.sol#L495-L512`

## Description

Every upgrade now pushes a `RouteFrame` onto `routeStack` (L470) and pops it at the end (L511), even when the route finishes in the same call. Each push writes five storage slots plus the array length. Refunds recover only part of that, because they are capped at one fifth of the transaction's gas.

I-02 is fixed: the six-slot `semanticRoutes` ledger is gone. But the route stack brings back about half of its cost.

Net transaction gas per upgrade (storage cold, refunds applied):

| Upgrade | Baseline `e21281f` | Baseline without the ledger | `ece995d` |
| --- | --- | --- | --- |
| Paid to the owner | 258,960 | 140,834 | 192,586 (+51,752) |
| Fallback to dev/fee | 216,290 | 100,965 | 164,620 (+63,655) |

## Proof of concept

Uses the shared harness from FR-01. Generate the two comparison contracts from the audited commit:

```bash
git show e21281f:TrustPoly.sol | sed 's/contract TrustPoly {/contract TrustPolyBaseline {/' > src/TrustPolyBaseline.sol
sed -e 's/contract TrustPolyBaseline {/contract TrustPolyNoLedger {/' -e '/semanticRoutes.push/d' src/TrustPolyBaseline.sol > src/TrustPolyNoLedger.sol
```

Save as `test/FR04_RouteStackGas.t.sol`.

Run: `forge test --match-path test/FR04_RouteStackGas.t.sol --use 0.8.24 --optimize --optimizer-runs 200 -vv`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import {console2} from "forge-std/console2.sol";
import {Vm} from "forge-std/Vm.sol";
import {Base} from "./Base.sol";
import {TrustPolyBaseline} from "../src/TrustPolyBaseline.sol";
import {TrustPolyNoLedger} from "../src/TrustPolyNoLedger.sol";

interface ILegacy {
    function register(uint256) external payable returns (uint256);
    function processOneUpgrade(uint256) external returns (bool);
}

/// Per-upgrade transaction gas: baseline (with ledger), baseline minus ledger, PR #8.
/// Storage is cooled before each measured call; net = 21,204 intrinsic + exec - min(refund, total/5).
contract FR04_RouteStackGas is Base {
    uint256 n2;

    function _net(Vm.Gas memory g) internal pure returns (uint256 exec, uint256 net) {
        exec = g.gasTotalUsed;
        uint256 total = 21_204 + exec;
        uint256 refund = g.gasRefunded > 0 ? uint256(int256(g.gasRefunded)) : 0;
        uint256 cap = total / 5;
        net = total - (refund < cap ? refund : cap);
    }

    function _lreg(ILegacy t, uint256 s) internal returns (uint256 id) {
        address w = address(uint160(0x900000 + n2++));
        vm.deal(w, 362 ether);
        vm.prank(w);
        id = t.register{value: 362 ether}(s);
    }

    function _measureLegacy(ILegacy t, uint256 id) internal returns (uint256 exec, uint256 net) {
        vm.cool(address(t));
        t.processOneUpgrade(id);
        return _net(vm.lastCallGas());
    }

    function _measurePR(uint256 id) internal returns (uint256 exec, uint256 net) {
        vm.cool(address(tp));
        require(tp.processOneUpgrade(id));
        return _net(vm.lastCallGas());
    }

    function _legacyOwnerPaid(ILegacy t) internal returns (uint256, uint256) {
        uint256 S = _lreg(t, 1); uint256 O = _lreg(t, S); _lreg(t, S);
        t.processOneUpgrade(S);
        uint256 A = _lreg(t, O); _lreg(t, O);
        t.processOneUpgrade(O);
        uint256 A1 = _lreg(t, A); _lreg(t, A);
        _lreg(t, A1); _lreg(t, A1);
        return _measureLegacy(t, A1);
    }

    function _legacyFallback(ILegacy t) internal returns (uint256, uint256) {
        uint256 c = _lreg(t, 1); _lreg(t, c); _lreg(t, c);
        return _measureLegacy(t, c);
    }

    function _prOwnerPaid() internal returns (uint256, uint256) {
        uint256 S = reg(1); (uint256 O,) = fill(S);
        tp.processOneUpgrade(S);
        (uint256 A,) = fill(O);
        tp.processOneUpgrade(O);
        (uint256 A1,) = fill(A);
        fill(A1);
        return _measurePR(A1);
    }

    function _prFallback() internal returns (uint256, uint256) {
        uint256 c = reg(1); fill(c);
        return _measurePR(c);
    }

    function _log(string memory label, uint256 exec, uint256 net) internal pure {
        console2.log(label);
        console2.log("    exec", exec);
        console2.log("    tx net", net);
    }

    function test_UpgradeGas() public {
        ILegacy base = ILegacy(address(new TrustPolyBaseline(dev, fee, f1, f2)));
        ILegacy lean = ILegacy(address(new TrustPolyNoLedger(dev, fee, f1, f2)));
        (uint256 e, uint256 n) = _legacyOwnerPaid(base); _log("owner-paid baseline (ledger)", e, n);
        (e, n) = _legacyOwnerPaid(lean); _log("owner-paid baseline (no ledger)", e, n);
        (e, n) = _prOwnerPaid(); _log("owner-paid PR #8", e, n);

        ILegacy base2 = ILegacy(address(new TrustPolyBaseline(dev, fee, f1, f2)));
        ILegacy lean2 = ILegacy(address(new TrustPolyNoLedger(dev, fee, f1, f2)));
        (e, n) = _legacyFallback(base2); _log("fallback baseline (ledger)", e, n);
        (e, n) = _legacyFallback(lean2); _log("fallback baseline (no ledger)", e, n);
        tp = _deploy(dev, fee);
        (e, n) = _prFallback(); _log("fallback PR #8", e, n);
    }
}
```

## Recommendation

Walk the ancestors in memory first. Write a frame to storage only when the route cannot finish in the current call, because it pauses or runs out of steps.

## Team Response

Fixed.

We fixed this in `1edbd52`. A route now searches in memory and writes a frame to storage only when it cannot finish in the same call.

# [FR-05] Code quality notes on the remediation

## Severity

Informational

## Location

`TrustPoly.sol`

## Description

**FR-05-01: `processLiveL0` is dead code** (L402-L413). Both children's L0 positions are now recorded in the registration that qualifies the sponsor (L-03), so `processLiveL0` always returns `false`. Remove it, or document it as a no-op kept for ABI compatibility.

**FR-05-02: misleading error for a broken invariant.** `_commitRoute` reverts with `InsufficientWithdrawable` if the payer's level or funding changed during routing (L502). Use a dedicated error, such as `RouteInvariant()`.

**FR-05-03: prototype labels remain.** The NatSpec still says "Production-oriented prototype" (L77), and a comment starts with `// PROTOTYPE:` (L214). The EIP-712 domain name is `TrustPolyCandidateReference` (L128), and wallets show it to users when they sign. Changing the name changes every digest, so set the production name before deployment.

**FR-05-04: `processOneUpgrade` return value changed meaning.** It now returns `false` when a route makes partial progress or pauses, not only when nothing is due (L443-L446). A processor that loops `while (processOneUpgrade(id))` stops early. Document that processors must follow `routingDepth()` and `activeRoute()`.

**FR-05-05: registration still pushes the dev and fee shares.** The fixes moved routing fallbacks to `claimFallback` so that a rejecting beneficiary cannot stall the protocol (L234-L235). But `register` still sends the 3% and 2% shares directly (L399-L400). A dev or fee wallet that rejects native POL still makes every registration revert. Accrue these shares to `developerFallbackClaim` and `feeFallbackClaim` as well.

## Team Response

Acknowledged.

We acknowledge these notes and fixed or documented most of them:

- FR-05-01: kept for ABI compatibility and documented as a no-op.
- FR-05-02: fixed. `_commitRoute` reverts with `RouteInvariant()`.
- FR-05-03: fixed. The admission EIP-712 domain is now named The RM Circle 2.0.
- FR-05-04: documented. Processors follow `routeOf(payerId)`, not the return value.
- FR-05-05: acknowledged. Registration keeps paying the developer and fee shares directly.
