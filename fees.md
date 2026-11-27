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
