# Tessel docs

How Tessel works, from the pool up. App: [tessel.family](https://tessel.family).

| Page | Covers |
| --- | --- |
| [Bin pools](bin-pools.md) | Price bins, deposits, withdrawals and limit orders |
| [Range pools](range-pools.md) | One range, ERC-20 shares and the launch fee |
| [Fees](fees.md) | What a swap pays and who receives it |
| [Router](router.md) | How a swap finds and checks its route |
| [LP tools](lp-tools.md) | Locks, charters and credit: deployed, not yet switched on in the app |

## The pieces

```
                 swaps                          registered pools
 trader ──────> TesselRouter ──────────────> bin pools · range pools
                                                      ^
 LP ──── add / remove liquidity ──────────────────────┘
                                                      │ created and listed by
                                                   TesselHub
```

Addresses: [TesselDev/tessel-contracts](https://github.com/TesselDev/tessel-contracts#deployed-on-robinhood-chain-4663). Data: [TesselDev/api](https://github.com/TesselDev/api).

## License

[MIT](LICENSE)
