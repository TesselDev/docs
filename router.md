# Router

- Routes are found off chain (direct and two-hop, best output first) and executed on chain.
- The router calls only pools registered in the hub.
- Your minimum output is checked after the last hop; the swap reverts below it.
- The router keeps no tokens between transactions.
