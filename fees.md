# Fees

**Bin pools:** `fee = base + variable`. The base comes from the bin step. The variable part grows with the number of bins
the price crossed recently and falls when the market is quiet.

**Range pools:** the launch fee, then the base fee.

| Limit | Value |
| --- | --- |
| Bin pool fee per swap | at most 10% |
| Range launch fee | at most 10% |
| Protocol share of a fee | set per pool, at most 50%; the rest stays with LPs |

Each pool page shows its current fee, read from the chain.

## Protocol fees: buyback and burn

The protocol share of every pool fee goes to the hub's fee recipient. With buyback and burn that recipient is
`TesselBuyback`:

1. Anyone can pull the waiting protocol fees from registered pools into it.
2. Each amount it spends is split once: a share (at most 50%) to a fixed treasury, the rest swapped to TESSEL through
   Tessel pools.
3. The TESSEL it receives is burned in the same transaction, so the supply goes down.

Tokens can leave it only to the treasury, into a swap back to itself, or to the burn; the owner cannot withdraw. Buys are
made by keepers, with a cap per token and a cooldown between buys, and each buy states a minimum output.

It runs on the test network (46630) for now and comes to 4663 with the TESSEL token.
