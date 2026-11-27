# Bin pools

Each bin holds one price:

```
price = (1 + binStep) ^ (id - 2^23)
```

A swap inside a bin trades at exactly that price until the bin runs out and the swap moves to the next one. Only the active
bin holds both tokens: bins above it hold the X token, bins below hold the Y token. You choose which bins to fill and how
much goes in each (spot, curve or bid-ask shape).

- A deposit into a bin is proportional to what the bin already holds, so it cannot be used as a free swap.
- On the first deposit into a bin, 1,000 shares are locked for good, so a bin cannot be emptied to a broken share price.
- Withdraw any time, from any bins, in any share amount.

## Limit orders

1. Put one token in a single bin away from the active bin.
2. When the price crosses that bin, swaps convert it into the other token at the bin's price.
3. Withdraw the bin to take the filled side. Before it fills, withdrawing cancels the order.

The bin earns swap fees while it fills. If the price comes back before you withdraw, the bin converts back.
