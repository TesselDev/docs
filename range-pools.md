# Range pools

One fixed price range for the whole pool, with concentrated-liquidity math. Every LP holds the same range, so a position is
a plain ERC-20 share of the pool.

A launch fee starts high when the first liquidity arrives and falls in a straight line to the base fee. Fees are accounted
per share and can be collected without withdrawing.
