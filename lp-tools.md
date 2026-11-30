# LP tools

These contracts are deployed on 4663. The app shows each as coming soon until it is switched on.

## Locks and vesting (TesselPositions)

A lock puts a position in its own vault and gives you an NFT for it. Whoever holds the NFT owns the position.

- **Hard lock:** start and end on the same date. Nothing leaves before it, everything after it.
- **Vesting:** between start and end, the unlocked part grows in a straight line, by time.
- Dates can only move later.
- Range pool fees can be collected at any time. Bin pool fees stay in the bins and unlock with them.

## Charters (TesselCharters)

A charter lets an agent key manage one position within limits the owner sets: which actions, a daily cap per token, a bin
band and an expiry. Tokens leaving a charter go to its owner. The owner can revoke and withdraw at any time.

## Credit (TesselCredit)

Fixed-term USDG loans against positions. Terms and limits are in the
[source](https://github.com/TesselDev/tessel-contracts/blob/main/src/TesselCredit.sol).
