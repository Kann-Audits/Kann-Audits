# [I-01] The gateway cannot withdraw an approval it has signed, and `gatewayUsed` never decides anything

## Severity

Informational

## Location

`TrustPoly.sol#L118`, `TrustPoly.sol#L176-L189`, `TrustPoly.sol#L349-L374`, `integration/d11-admission.mjs#L83-L103`

## Summary

Registration needs three signatures, but only two of the signers can take theirs back. The sponsor can call `revokeInvitation`. The gateway has no equivalent, and the gateway adapter signs whatever deadline the requester asks for. `gatewayUsed` is written on every registration but never decides anything.

This code was added during the first engagement's fixes (commit `ece995d`).

## Description

- **No gateway revocation.** `gatewayUsed[wallet][nonce]` is only ever set inside `register` (L373). Once the gateway has signed a `GatewayAuthorization`, the wallet can register until the approval's `deadline`, even if the gateway learns afterwards that it must not. The only lever is a 2-of-3 controller rotation. It raises `gatewayEpoch` (L187) and so cancels every outstanding approval at once, including unrelated ones.
- **The adapter lets the requester pick the expiry.** `authorizeRegistration` (`d11-admission.mjs#L92-L103`) signs the intent from the request. Its only time check is `validAfter <= now <= deadline` (L90), with no upper limit. A request with `deadline = 2^64 - 1` gets a valid gateway signature that never expires.
- **`gatewayUsed` is dead.** `register` checks `idOf[msg.sender] != 0` first (L355), and a wallet can register only once. A second use of any gateway nonce by the same wallet therefore already fails with `AlreadyRegistered`, and the `gatewayUsed` check at L364 never decides anything. The write at L373 costs 22,979 gas per registration: 298,390 gas against 275,411 gas for the same registration on a copy without the check (L364) and the write (L373).

## Impact

The gateway can withhold approvals but cannot withdraw one it has given, for as long as that approval is valid, and the adapter lets the requester choose how long that is. The sponsor's consent is still required and the sponsor can still revoke, so this weakens the gateway's control rather than opening registration to anyone. Every registration pays about 23k gas for a check that never decides anything.

## Proof of concept

Copy `TrustPoly.sol` from commit `4163e9d` to `src/TrustPoly.sol`. Save the shared harness below as `test/Base.sol`; every proof of concept in this report imports it. It deploys with real founder proofs, and every registration carries real sponsor, gateway and participant signatures. No state is seeded. It needs a recent forge-std (`vm.cool`, `vm.snapshotState`).

**test/Base.sol**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import {Test} from "forge-std/Test.sol";
import {TrustPoly} from "../src/TrustPoly.sol";

/// Shared harness: real founder proofs and signed registrations, no state seeding.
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
            abi.encode(DOMAIN_T, keccak256("The RM Circle 2.0"), keccak256("1"), block.chainid, at)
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

Save the test as `test/I01_GatewayApproval.t.sol`.

Run: `forge test --match-path test/I01_GatewayApproval.t.sol --use 0.8.24 --optimize --optimizer-runs 200 -vv`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import {Base} from "./Base.sol";
import {TrustPoly, GatewayRotationAuthority} from "../src/TrustPoly.sol";

contract I01_GatewayApproval is Base {
    function _signed(uint256 sponsor, uint64 deadline)
        internal
        returns (TrustPoly.Intent memory i, uint256 pk, bytes memory c, bytes memory a, bytes memory p)
    {
        address w;
        (pk, w) = _newWallet();
        i = _intent(w, sponsor);
        i.deadline = deadline;
        (c, a, p) = _proofs(i, pk);
        vm.deal(w, 362 ether);
    }

    /// Once the gateway has signed, it cannot withdraw that one approval. The wallet still
    /// registers days later. The only lever, a 2-of-3 rotation, also voids an unrelated approval.
    function test_I01_gatewayCannotWithdrawOneApproval() public {
        uint64 dl = uint64(block.timestamp + 7 days);
        (TrustPoly.Intent memory iw,, bytes memory cw, bytes memory aw, bytes memory pw) = _signed(1, dl);
        (TrustPoly.Intent memory iy,, bytes memory cy, bytes memory ay, bytes memory py) = _signed(2, dl);

        uint256 snap = vm.snapshotState();
        vm.warp(block.timestamp + 6 days);
        vm.prank(iw.wallet);
        tp.register{value: 362 ether}(iw, cw, aw, pw); // the gateway wanted W out: W still joins
        vm.revertToState(snap);

        // Rotation to the same gateway key: W is blocked, and so is the unrelated Y.
        GatewayRotationAuthority ra = tp.rotationAuthority();
        uint256 rdl = block.timestamp + 1 hours;
        bytes32 d = ra.rotationDigest(gw, rdl);
        ra.rotate(gw, rdl, _sign(0xC1, d), _sign(0xC2, d));
        vm.prank(iw.wallet);
        vm.expectRevert(TrustPoly.InvalidAuthorization.selector);
        tp.register{value: 362 ether}(iw, cw, aw, pw);
        vm.prank(iy.wallet);
        vm.expectRevert(TrustPoly.InvalidAuthorization.selector);
        tp.register{value: 362 ether}(iy, cy, ay, py);
    }

    /// gatewayUsed never decides anything: AlreadyRegistered (L355) is checked first,
    /// for the same and for any other gateway nonce.
    function test_I01_gatewayUsedNeverDecides() public {
        (TrustPoly.Intent memory i, uint256 pk, bytes memory c, bytes memory a, bytes memory p) =
            _signed(1, uint64(block.timestamp + 1 days));
        vm.prank(i.wallet);
        tp.register{value: 362 ether}(i, c, a, p);
        assertTrue(tp.gatewayUsed(i.wallet, 0));

        vm.deal(i.wallet, 362 ether);
        vm.prank(i.wallet);
        vm.expectRevert(TrustPoly.AlreadyRegistered.selector);
        tp.register{value: 362 ether}(i, c, a, p);

        TrustPoly.Intent memory j = _intent(i.wallet, 1);
        j.gatewayNonce = 7;
        (c, a, p) = _proofs(j, pk);
        vm.prank(i.wallet);
        vm.expectRevert(TrustPoly.AlreadyRegistered.selector);
        tp.register{value: 362 ether}(j, c, a, p);
    }
}
```

Adapter: save the script below as `integration/i01-deadline.mjs` in this repository and run `npm ci && node integration/i01-deadline.mjs`. It runs the unchanged `d11-admission.mjs` against a mocked chain.

```javascript
// I-01: the gateway adapter signs whatever deadline the requester supplies.
// Runs integration/d11-admission.mjs, unchanged, against a mocked chain.
import { Wallet, keccak256, Interface, verifyTypedData } from 'ethers';
import { authorizeRegistration, typedPayload, domain, TYPES } from './d11-admission.mjs';

const RUNTIME = '0x6080604052';
const CONTRACT = '0x00000000000000000000000000000000000c0de1';
const policy = { chainId: 137n, contract: CONTRACT, runtimeCodeHash: keccak256(RUNTIME) };

const gateway = Wallet.createRandom();
const sponsor = Wallet.createRandom();
const joiner = Wallet.createRandom();
const now = 1_800_000_000n;

// Minimal provider: answers getNetwork/getBlock/getCode/call the way ethers' Contract expects.
const iface = new Interface([
  'function idOf(address) view returns(uint256)',
  'function gateway() view returns(address)', 'function gatewayEpoch() view returns(uint256)',
  'function sponsorUsed(uint256,uint256) view returns(bool)', 'function sponsorRevoked(uint256,uint256) view returns(bool)',
  'function gatewayUsed(address,uint256) view returns(bool)',
  'function participant(uint256) view returns(bool exists,bool qualified,uint8 level,uint8 directCount,uint256 sponsorId,address wallet,uint256 balance,uint256 reserved,uint256 withdrawableBalance)'
]);
const answers = {
  idOf: [0n], gateway: [gateway.address], gatewayEpoch: [0n], sponsorUsed: [false], sponsorRevoked: [false],
  gatewayUsed: [false], participant: [true, true, 1, 0, 0n, sponsor.address, 0n, 0n, 0n]
};
const block = { number: 100, hash: '0x' + 'ab'.repeat(32), timestamp: Number(now) };
const rpc = {
  provider: null,
  async getNetwork() { return { chainId: 137n }; },
  async getBlock() { return block; },
  async getCode(addr) { return addr.toLowerCase() === CONTRACT ? RUNTIME : '0x'; },
  async call(tx) {
    const f = iface.parseTransaction({ data: tx.data });
    return iface.encodeFunctionResult(f.name, answers[f.name]);
  },
  async resolveName(n) { return n; }
};
rpc.provider = rpc;

const intent = {
  wallet: joiner.address, sponsorId: 1n, expectedSlot: 0n, placementVersion: 0n, sponsorNonce: 0n,
  gatewayNonce: 0n, gatewayEpoch: 0n, validAfter: 0n, deadline: (1n << 64n) - 1n, valueWei: 362n * 10n ** 18n
};
const sign = async (w, kind) => {
  const p = typedPayload(policy, kind, intent);
  return w.signTypedData(p.domain, { [p.primaryType]: p.types[p.primaryType] }, p.message);
};
const consent = await sign(sponsor, 'sponsor');
const participantProof = await sign(joiner, 'participant');

const out = await authorizeRegistration({
  application: 'MetaMask', intent, consent, participantProof, rpc, policy,
  signGateway: (d, t, i) => gateway.signTypedData(d, t, i)
});
const signer = verifyTypedData(domain(policy), TYPES.gateway, out.intent, out.authorization);
console.log('gateway approval issued:', signer === gateway.address);
console.log('approval deadline (unix):', out.intent.deadline.toString());
console.log('years from now:', ((out.intent.deadline - now) / 31_536_000n).toString());
```

Output:

```text
gateway approval issued: true
approval deadline (unix): 18446744073709551615
years from now: 584942417297
```

## Recommendation

- In the adapter, refuse to sign when `deadline - now` exceeds a short limit, for example 24 hours.
- In the contract, either add `revokeGatewayApproval(address wallet, uint256 nonce)`, callable only by `gateway`, that sets `gatewayUsed` (this gives the map a purpose), or remove `gatewayUsed` and `gatewayNonce` and document that the adapter's deadline limit is the gateway's only control.

## Team Response

Fixed.

We fixed this in `15e7bd2`. The contract and the gateway adapter now limit the signed admission window to 24 hours, and the current gateway can revoke a pending approval for one wallet, gateway nonce and epoch with `revokeGatewayApproval`. A revocation takes effect once mined and cannot undo a completed registration. `gatewayUsed` stays as a separate used-nonce record, and a rotation still invalidates every approval from the old epoch.

# [I-02] A signed gateway rotation can only be cancelled by executing another rotation

## Severity

Informational

## Location

`TrustPoly.sol#L53-L69`, `TrustPoly.sol#L183-L189`

## Summary

Once two controllers have signed `RotateGateway(target, next, nonce, deadline)`, anyone can submit it until `deadline`. There is no way to cancel it except executing a different rotation, which also cancels every pending registration approval.

This code was added during the first engagement's fixes (commit `ece995d`).

## Description

`GatewayRotationAuthority.nonce` only increases inside `rotate` (L67), and there is no other function. If the controllers change their minds after signing (a wrong `next` address, a compromised new gateway key, or leaked signatures), they must execute another rotation at the same nonce first, for example to the current gateway. That raises `gatewayEpoch` (L187) and invalidates every outstanding gateway approval, so every pending registrant has to collect new proofs.

## Impact

A signed rotation stays executable by anyone until its deadline. Cancelling it costs every pending registration its gateway approval.

## Proof of concept

Copy `TrustPoly.sol` from commit `4163e9d` to `src/TrustPoly.sol`. The tests import the shared harness `test/Base.sol` shown under I-01.

Save the test as `test/I02_RotationCancel.t.sol`.

Run: `forge test --match-path test/I02_RotationCancel.t.sol --use 0.8.24 --optimize --optimizer-runs 200 -vv`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import {Base} from "./Base.sol";
import {TrustPoly, GatewayRotationAuthority} from "../src/TrustPoly.sol";

contract I02_RotationCancel is Base {
    /// Controllers sign a rotation with a 30-day deadline, then want to cancel it. The only way is to
    /// execute another rotation (here to the current gateway), which raises gatewayEpoch and voids
    /// a pending registration approval as well.
    function test_I02_signedRotationOnlyCancelledByAnotherRotation() public {
        GatewayRotationAuthority ra = tp.rotationAuthority();
        address newGw = vm.addr(0xBEEF);
        uint256 dl = block.timestamp + 30 days;
        bytes32 d = ra.rotationDigest(newGw, dl);
        (bytes memory s1, bytes memory s2) = (_sign(0xC1, d), _sign(0xC2, d));

        (uint256 pk, address w) = _newWallet();
        TrustPoly.Intent memory i = _intent(w, 1);
        i.deadline = uint64(block.timestamp + 7 days);
        (bytes memory c, bytes memory a, bytes memory p) = _proofs(i, pk);
        vm.deal(w, 362 ether);

        uint256 kdl = block.timestamp + 1 hours;
        bytes32 k = ra.rotationDigest(gw, kdl);
        ra.rotate(gw, kdl, _sign(0xC1, k), _sign(0xC3, k));

        vm.expectRevert(bytes("two controllers"));
        ra.rotate(newGw, dl, s1, s2); // the old signatures are dead ...
        vm.prank(w);
        vm.expectRevert(TrustPoly.InvalidAuthorization.selector);
        tp.register{value: 362 ether}(i, c, a, p); // ... and so is this approval
        assertEq(tp.gatewayEpoch(), 1);
    }
}
```

## Recommendation

Add a function that only increments `nonce`. Cancelling is always safe, so it can be callable by any single controller, or by the same 2-of-3 signatures. Otherwise, keep rotation deadlines short and document it.

## Team Response

Fixed.

We fixed this in `a4108ef`. Two distinct controllers can now sign a separate cancellation, bound to the authority, the target, the chain, the rotation nonce and a deadline. A cancellation advances only the rotation nonce: the gateway, the admission epoch and existing admission approvals stay in place.

# [I-03] Deployment accepts contract addresses as the gateway and as controllers

## Severity

Informational

## Location

`TrustPoly.sol#L41-L51`, `TrustPoly.sol#L322-L334`

## Summary

The constructor requires both founders to be EOAs (L329), but only checks that the gateway (`signer`) and the three controllers are non-zero (L327, L45). `register` and `rotate` verify plain ECDSA signatures with `ecrecover`, which a contract such as a multisig cannot produce.

This code was added during the first engagement's fixes (commit `ece995d`).

## Description

- With a contract gateway, `recover(intentDigest(i, false), authorization) == gateway` (L368) can never hold, so no registration can ever succeed.
- With two or more contract controllers, `rotate` can never collect two controller signatures (L64-L66), so the gateway can never be replaced.

The founders sign a config hash that includes these addresses (L330), so this needs a configuration mistake that all parties approve. The contract is not upgradeable, so the fix would be a redeployment.

## Impact

A deployment with a contract gateway is closed to registration for good. With two contract controllers, the gateway can never be rotated.

## Proof of concept

Copy `TrustPoly.sol` from commit `4163e9d` to `src/TrustPoly.sol`. The tests import the shared harness `test/Base.sol` shown under I-01.

Save the test as `test/I03_ContractSigners.t.sol`.

Run: `forge test --match-path test/I03_ContractSigners.t.sol --use 0.8.24 --optimize --optimizer-runs 200 -vv`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import {Base} from "./Base.sol";
import {TrustPoly} from "../src/TrustPoly.sol";

contract NoKey {}

contract I03_ContractSigners is Base {
    /// The constructor requires EOA founders (L329) but accepts contracts as the gateway and as
    /// controllers. Neither can produce the ECDSA signatures that register() and rotate() recover.
    function test_I03_contractGatewayAndControllersAccepted() public {
        address contractGw = address(new NoKey());
        address[3] memory c = [address(new NoKey()), address(new NoKey()), vm.addr(0xC3)];
        address predicted = vm.computeCreateAddress(address(this), vm.getNonce(address(this)));
        bytes32 cfg = keccak256(abi.encode(f1, f2, dev, fee, contractGw, c));
        uint64 dl = uint64(block.timestamp + 1 days);
        TrustPoly.FounderAdmission memory adm = TrustPoly.FounderAdmission(
            dl, _founderSig(F1PK, 1, f1, cfg, dl, predicted), _founderSig(F2PK, 2, f2, cfg, dl, predicted)
        );
        TrustPoly t = new TrustPoly(dev, fee, f1, f2, contractGw, c, adm);
        assertEq(t.gateway(), contractGw);
        assertEq(t.rotationAuthority().controllers(0), c[0]);
        assertEq(t.rotationAuthority().controllers(1), c[1]);
        // No registration can carry a valid gateway signature, and only one controller can sign,
        // so the gateway can never be rotated away: registration is closed for good.
    }
}
```

## Recommendation

Require `signer.code.length == 0` and the same for each controller, as for the founders. Or support ERC-1271 signatures if a multisig gateway or multisig controllers are intended.

## Team Response

Fixed.

We fixed this in `4c8dbea`. The constructor requires a gateway and controllers without code, a rotation requires a new gateway without code, and both signing controllers must have no code when they rotate or cancel. Empty code alone does not prove key control, so before deployment an offline EIP-712 challenge (`integration/signer-setup.mjs`) confirms that each intended signer can sign for this exact setup.

# [I-04] Code quality notes on the admission and held-payment code

## Severity

Informational

## Location

`TrustPoly.sol`

## Description

These items come from the first engagement's fixes (commits `ece995d` and `1edbd52`), as noted per item.

**I-04-01: `placementVersion` duplicates `expectedSlot`** (L362, `ece995d`). Both must equal `directCount`, so any other `placementVersion` is rejected. It is the same value signed twice. Drop one, or give `placementVersion` its own meaning.

**Proof of concept: `test/I04_PlacementVersion.t.sol`**

Copy `TrustPoly.sol` from commit `4163e9d` to `src/TrustPoly.sol`. The tests import the shared harness `test/Base.sol` shown under I-01.

Run: `forge test --match-path test/I04_PlacementVersion.t.sol --use 0.8.24 --optimize --optimizer-runs 200 -vv`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import {Base} from "./Base.sol";
import {TrustPoly} from "../src/TrustPoly.sol";

contract I04_PlacementVersion is Base {
    /// placementVersion must equal expectedSlot (both are compared with directCount, L362).
    /// Any other value is rejected, so it is the same value signed twice.
    function test_I04_placementVersionDuplicatesSlot() public {
        (uint256 pk, address w) = _newWallet();
        TrustPoly.Intent memory i = _intent(w, 1);
        assertEq(i.expectedSlot, 0);
        i.placementVersion = 1;
        (bytes memory c, bytes memory a, bytes memory p) = _proofs(i, pk);
        vm.deal(w, 362 ether);
        vm.prank(w);
        vm.expectRevert(TrustPoly.InvalidAuthorization.selector);
        tp.register{value: 362 ether}(i, c, a, p);
    }
}
```

**I-04-02: the domain separator is computed three times per registration** (L126-L130, `ece995d`). `register` calls `intentDigest` twice (L367-L368) and `participantDigest` once (L369), and each rebuilds `domainSeparator()` with three hashes. Cache it in an immutable and rebuild it only when `block.chainid` differs from the deployment chain.

**I-04-03: mixed error styles** (`ece995d`). `TrustPoly` uses custom errors, but `OrdinarySignatures` (L6, L15-L20), `GatewayRotationAuthority` (L42-L47, L61-L66), `rotateGateway` (L184) and the constructor (L326-L332) use `require` strings. Use custom errors throughout.

**I-04-04: unused declarations.** Event `RoutingBlocked` (L315) has not been emitted since `1edbd52`. Error `RecipientUpgradePending` (L304) has been declared but never used since `ece995d`. Remove both.

**I-04-05: checks that cannot fail** (`1edbd52`). `RouteInvariant` (L497) cannot fail: a payer's level changes only in its own `_commitRoute`, and its balance only grows while its route is stored. The recipient check at L499 repeats `_canReceive` from L470 in the same call. The capacity check at L584 repeats it again for L1-L7, and for L0 the recipient has just passed `_eligible` (L555). Keep them only as intentional defensive asserts, and say so in a comment.

**I-04-06: interface and event** (`ece995d`). `TrustPoly` implements `rotateGateway` but does not declare `is IRotationTarget` (L28-L30, L79), so the compiler does not check the signature. `GatewayRotated(address previous, address next, uint256 epoch)` (L123) has no indexed fields, so indexers cannot filter rotations by gateway address.

## Team Response

Acknowledged.

We acknowledge these notes. We fixed two of them in `7fe33e8` and keep the others for compatibility:

- I-04-01: both placement fields stay signed and checked, to keep the EIP-712 schema and the registration ABI.
- I-04-02: fixed. Registration computes the admission domain separator once and reuses it for all three proofs; the signed digests are unchanged.
- I-04-03: the existing custom errors and revert strings stay, so callers' error handling does not change.
- I-04-04: `RecipientUpgradePending` and `RoutingBlocked` stay in the ABI and are documented as legacy.
- I-04-05: the settlement re-checks stay as intentional defensive checks and are documented in the code.
- I-04-06: fixed. `TrustPoly` implements `IRotationTarget`. `GatewayRotated` keeps its layout for current consumers.

# [I-05] Held payments have no exit, and roll-ups are held at ancestors below the payment level

## Severity

Informational

## Location

`TrustPoly.sol#L469-L479`, `TrustPoly.sol#L488-L492`, `TrustPoly.sol#L506-L522`, `TrustPoly.sol#L583-L593`

## Summary

A payment at level L stops at the first ancestor that qualified before the route's first call and still has capacity. If that ancestor is below L, the payment is held. It is released only when that ancestor reaches L, paid for from its separate spendable balance. There is no expiry, no roll-up of a held payment, and no admin path. This applies to roll-ups as well as to designated owners.

The held-payment rule was added during the first engagement's fixes (commit `1edbd52`).

## Description

Holding for the **designated owner** is what we recommended in the first engagement, and the team approved the no-expiry rule.

**Roll-ups are held too.** When the owner is not qualified, or is full, the route moves up the tree. It stops at the first qualified, non-full ancestor (L470, L488-L492) and holds the payment there if that ancestor is below L (L585-L592), however far below L it is. In the audited code (`e21281f`), a roll-up went to an ancestor that had already reached L, and otherwise to dev/fee. TrustPoly's description of the fixes calls holding "for qualified recipients below the payment level" an approved rule; please confirm that it was meant to include roll-ups.

**Held POL is hard to see.** It does not appear in `balanceOf`, `participant()` or `reservedForUpgrade`, only in `heldAmount` and `heldReceipts`. Held receipts also count against the holder's cap (L491), so a holder that never reaches L keeps both the money and the capacity locked.

Measured on `4163e9d`:

- **The team's progression plan** (`test/progression-plan.cjs`, 1,322 signed registrations, every funded upgrade settled after each registration): 84,592 POL is still held at the end, for 11 designated owners at L1-L3 that have no funded upgrade left. All of these are owner holds. The plan's final step, an L7 payment to the founder, never happens on this code, because the planner still models the round-one rule (an unfunded owner is skipped and the payment rolls up).
- **20 random trees** (signed registrations, every possible upgrade settled): 265,594 POL was held during the runs, 49,760 POL (19%) of it at roll-up recipients. At the end, 108,228 POL is still held with no funded upgrade left to release it: 99,520 POL from owner holds and 8,708 POL from roll-up holds.
- **Upper bound:** one qualified participant still at L0 can hold all 256 L7 receipts, 256 × 39,808 POL.

## Impact

POL held for a participant that never reaches the level stays in the contract for good. With roll-ups held, this also hits ancestors that never owned the position. The contract stays solvent; the money is locked, not lost.

## Proof of concept

Copy `TrustPoly.sol` from commit `4163e9d` to `src/TrustPoly.sol`. The tests import the shared harness `test/Base.sol` shown under I-01.

A payer's L2 payment (1,244 POL) has an owner that never qualified, and it is held at an L1 ancestor that is not the owner.

Save the test as `test/I05_HeldRollup.t.sol`.

Run: `forge test --match-path test/I05_HeldRollup.t.sol --use 0.8.24 --optimize --optimizer-runs 200 -vv`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import {Base} from "./Base.sol";

/// A roll-up (owner not qualified) is held at the first qualified ancestor even when that
/// ancestor is below the payment's level. In the audited code (e21281f) it went to an ancestor
/// that had already reached the level, or to dev/fee.
contract I05_HeldRollup is Base {
    function test_I05_rollUpHeldAtLowerLevelAncestor() public {
        uint256 s = reg(1);
        (uint256 o,) = fill(s); // s qualified
        assertTrue(tp.processOneUpgrade(s)); // s -> L1
        uint256 b = reg(o); // o keeps one child: never qualified
        uint256 a = reg(b);
        uint256 p = reg(a);
        (uint256 c0, uint256 c1) = fill(p);
        assertTrue(tp.processOneUpgrade(p)); // p -> L1
        (uint256 g0, uint256 g1) = fill(c0);
        fill(c1);
        fill(g0);
        fill(g1);
        assertTrue(tp.processOneUpgrade(g0)); // pays p (L1 owner)
        assertTrue(tp.processOneUpgrade(g1)); // pays p: p funded for L2
        assertTrue(tp.upgradePending(p));

        (uint256 owner,) = tp.designatedPosition(p, 2);
        assertEq(owner, o);
        assertFalse(tp.isQualified(o));
        assertEq(tp.levelOf(s), 1);

        assertTrue(tp.processOneUpgrade(p)); // p -> L2, 1,244 POL
        assertEq(tp.heldReceipts(s, 2), 1, "held at s, an L1 ancestor that is not the owner");
        assertEq(tp.heldAmount(s, 2), 1244 ether);
    }
}
```

## Recommendation

- Confirm whether holding roll-ups is intended.
- If it is not, hold only for the designated owner, and send a roll-up to the first qualified, non-full ancestor that has already reached L. That is one extra condition in the route loop:

```diff
-            if (cursor == 0 || _canReceive(cursor, route.level, route.qualificationCutoff)) {
+            if (cursor == 0 || (_canReceive(cursor, route.level, route.qualificationCutoff)
+                && (cursor == route.ownerId || participants[cursor].level >= route.level))) {
```

On the PoC scenario this sends the 1,244 POL past the L1 ancestor (to dev/fee there, since no ancestor has reached L2), while an owner hold, as recommended in the first engagement, is unchanged.

- Either way, show held POL in the app, and update `test/progression-plan.cjs` to the held-payment rule before using it as L7 evidence.
- Consider an exit for long-held payments, for example rolling a held payment up if the holder has not reached L after a fixed time.

## Team Response

Acknowledged.

We acknowledge this finding. Holding payments for qualified roll-up recipients with remaining capacity, not only for designated owners, is our approved rule. Holds have no expiry and cannot fund their own unlocking upgrade; they are released when the recipient reaches the payment level by itself. If it never does, the amount and the capacity stay held. Showing held balances in the app and indexing hold and release events are still pending.

# [I-06] Processing order decides whether an owner that is about to qualify is paid

## Severity

Informational

## Location

`TrustPoly.sol#L394-L397`, `TrustPoly.sol#L457-L479`, `TrustPoly.sol#L488-L492`, `TrustPoly.sol#L563-L572`

## Summary

This is the processing-order problem found in the first engagement, but for qualification instead of funding. An owner that is not yet qualified when the payer is processed loses its position for good. `processOneUpgrade` is permissionless, so whoever receives the skipped payment can front-run the owner's qualifying registration.

This behaviour is already present in the commit reviewed in the first engagement (`e21281f`); the fixes did not cause it.

## Description

The first engagement's fix holds a payment for an owner that is qualified but below the level. An owner that is not yet qualified is still skipped (L488-L492), and its position is consumed anyway (L563-L572). Whether the owner counts as qualified depends only on which transaction lands first:

- the payer's `processOneUpgrade`, or
- the registration of the owner's second direct, which qualifies it (L394-L397).

The ancestor that receives the skipped payment, or dev/fee for a fallback, can front-run the qualifying registration with `processOneUpgrade(payer)`.

Example: O has one direct, M. M's child P gets two directs, so P's L1 upgrade (622 POL) is due, and O owns that position.

- **P processed first:** O is skipped and the founder takes the position. O's second direct registers one transaction later. O ends with 65.8 POL, the founder with 687.8 POL.
- **O's second direct registers first:** the 622 POL is held for O and released at O's L1 upgrade. O ends with 687.8 POL, the founder with 65.8 POL.

The audited code `e21281f` gives the same 622 POL swing.

## Impact

O permanently loses one position at level L, worth 311 × 2^L POL (622 POL at L1, up to 39,808 POL at L7). The contract stays solvent; only the recipient changes. The race exists only while both transactions are pending at the same time. Under the team's rules an owner is eligible only once it is qualified, so this is informational.

## Proof of concept

Copy `TrustPoly.sol` from commit `4163e9d` to `src/TrustPoly.sol`. The tests import the shared harness `test/Base.sol` shown under I-01.

Save the test as `test/I06_QualificationRace.t.sol`.

Run: `forge test --match-path test/I06_QualificationRace.t.sol --use 0.8.24 --optimize --optimizer-runs 200 -vv`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import {console2} from "forge-std/console2.sol";
import {Base} from "./Base.sol";

/// The owner's qualification is read when the payer is processed.
/// If the payer is processed before the owner's second direct registers, the owner's
/// position is consumed for good and the payment goes to the next qualified ancestor.
/// processOneUpgrade is permissionless, so that ancestor (or dev/fee) can pick the order.
contract I06_QualificationRace is Base {
    function test_I06_ownerLosesPositionIfPayerProcessedFirst() public {
        (uint256 o,) = fill(1); // founder 1 qualifies
        assertTrue(tp.processOneUpgrade(1)); // founder -> L1 (no owner, fallback)
        uint256 m = reg(o); // O has one direct: unqualified
        uint256 p = reg(m);
        fill(p); // P qualified, 687.8 POL >= 622: L1 upgrade pending
        (uint256 owner,) = tp.designatedPosition(p, 1);
        assertEq(owner, o);
        assertTrue(tp.upgradePending(p));
        assertFalse(tp.isQualified(o));

        uint256 snap = vm.snapshotState();

        // Order A: P processed first (front-run of O's second registration).
        assertTrue(tp.processOneUpgrade(p));
        reg(o); // O qualifies one transaction later
        assertTrue(tp.processOneUpgrade(o)); // O -> L1
        uint256 oA = tp.balanceOf(o) + tp.heldAmount(o, 1);
        uint256 fA = tp.balanceOf(1);
        assertEq(tp.receivedAt(o, 1) + tp.heldReceipts(o, 1), 0, "O got nothing");
        assertEq(tp.receivedAt(1, 1), 1, "founder took O's position");

        vm.revertToState(snap);

        // Order B: O's second direct registers first.
        reg(o);
        assertTrue(tp.processOneUpgrade(p)); // held for O
        assertEq(tp.heldReceipts(o, 1), 1);
        assertTrue(tp.processOneUpgrade(o)); // O -> L1, releases the 622 POL
        uint256 oB = tp.balanceOf(o) + tp.heldAmount(o, 1);
        uint256 fB = tp.balanceOf(1);
        assertEq(tp.receivedAt(o, 1), 1, "O paid");

        console2.log("O balance, order A / order B (POL x10)", oA / 0.1 ether, oB / 0.1 ether);
        console2.log("founder balance, order A / order B (POL x10)", fA / 0.1 ether, fB / 0.1 ether);
        assertEq(oB - oA, 622 ether);
        assertEq(fA - fB, 622 ether);
    }
}
```

**The same race on the audited commit `e21281f`**

Copy `TrustPoly.sol` from commit `e21281f` to `src/TrustPolyBaseline.sol` and rename `contract TrustPoly` to `contract TrustPolyBaseline`. Save the test as `test/I06_QualificationRaceBaseline.t.sol`.

Run: `forge test --match-path test/I06_QualificationRaceBaseline.t.sol --use 0.8.24 --optimize --optimizer-runs 200 -vv`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import {Test, console2} from "forge-std/Test.sol";
import {TrustPolyBaseline} from "../src/TrustPolyBaseline.sol";

/// The same race on the originally audited code (e21281f).
contract I06_QualificationRaceBaseline is Test {
    TrustPolyBaseline tp;
    uint256 n;

    function setUp() public {
        tp = new TrustPolyBaseline(address(0xD3), address(0xFE), address(0xF1), address(0xF2));
    }

    function reg(uint256 sponsor) internal returns (uint256 id) {
        address w = vm.addr(0x100000 + n++);
        vm.deal(w, 362 ether);
        vm.prank(w);
        id = tp.register{value: 362 ether}(sponsor);
    }

    function test_I06_baseline_ownerLosesPositionIfPayerProcessedFirst() public {
        uint256 o = reg(1);
        reg(1); // founder 1 qualifies
        assertTrue(tp.processOneUpgrade(1));
        uint256 m = reg(o);
        uint256 p = reg(m);
        reg(p);
        reg(p); // P's L1 upgrade pending, O unqualified
        (uint256 owner,) = tp.designatedPosition(p, 1);
        assertEq(owner, o);
        assertFalse(tp.isQualified(o));
        uint256 snap = vm.snapshotState();

        assertTrue(tp.processOneUpgrade(p)); // P first
        reg(o);
        tp.processOneUpgrade(o);
        uint256 oA = tp.balanceOf(o);
        uint256 fA = tp.balanceOf(1);
        assertEq(tp.receivedAt(o, 1), 0);

        vm.revertToState(snap);
        reg(o); // O qualifies first
        assertTrue(tp.processOneUpgrade(o)); // audited code: O must reach L1 to be eligible
        assertTrue(tp.processOneUpgrade(p));
        uint256 oB = tp.balanceOf(o);
        uint256 fB = tp.balanceOf(1);
        assertEq(tp.receivedAt(o, 1), 1);
        console2.log("O balance, order A / order B (POL x10)", oA / 0.1 ether, oB / 0.1 ether);
        console2.log("founder balance, order A / order B (POL x10)", fA / 0.1 ether, fB / 0.1 ether);
        assertEq(oB - oA, 622 ether);
        assertEq(fA - fB, 622 ether);
    }
}
```

## Recommendation

Document that the owner must be qualified when the payer is processed, and that anyone can process at any time. Run the processor so that each upgrade is processed in the block where it becomes due, which leaves no window to choose the order.

## Team Response

Acknowledged.

We acknowledge this finding. We keep the approved rule that qualification is fixed at the payer's first processing call. Qualifying after that cutoff cannot change that payment's recipient, and transaction order can still decide who is qualified at the cutoff; prompt processing does not remove that effect.
