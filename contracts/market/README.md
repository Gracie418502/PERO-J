# MarketContract

Prediction-market betting contract for PERO-J.

## Responsibilities

| Function | Description |
|---|---|
| `create_market` | Create a new market, returns `market_id: u64` |
| `place_bet` | Escrow tokens on YES or NO for a given `market_id` |
| `submit_outcome` | Oracle submits the final outcome after `ends_at` |
| `challenge_outcome` | Challenger posts a bond to dispute the oracle |
| `expire_council_dispute` | Admin resolves dispute; returns or forfeits bond |
| `expire_market` | Marks a market Expired when no oracle ever submitted |
| `claim` | Winner withdraws payout (2 % fee withheld) |
| `refund` | Bettor recoups stake from an Expired market |
| `get_market` | Fetch full market state by `market_id` |
| `get_market_bettors` | List all bettor addresses for a market |
| `required_bond` | Minimum bond to challenge a market |
| `get_odds` | Parimutuel odds as `(total_pool, winning_pool)` |
| `get_pool` | Total escrowed tokens (YES pool + NO pool) |
| `market_count` | Number of markets ever created |

## Separation of concerns

`MarketContract` is the **single authority** for all prediction-market state,
token escrow, and odds calculation.

`ExplorerContract` (`contracts/explorer`) handles only ABI registry and decoded
event log. It has no `place_bet`, `get_odds`, `get_pool`, or `MarketPool`
entry points and never will — keeping those concerns in the wrong contract
would bloat the explorer WASM, confuse oracle integrations, and prevent clean
invariant testing.

## Balance-conservation invariant

After every state transition:

```
token.balance(market_contract)
  == Σ unclaimed YES/NO pools across all Open/OutcomeSubmitted/Disputed markets
   + Σ escrowed challenge bonds
   + Σ accumulated protocol fees
```

This invariant is verified by the fuzz harness in `contracts/market/fuzz/`.

## Testing

```sh
# Unit tests
cargo test

# Invariant fuzz suite (1 000+ randomised sequences, no nightly required)
cargo test --manifest-path fuzz/Cargo.toml

# libFuzzer (nightly + cargo-fuzz)
cargo fuzz run market_lifecycle -- -max_total_time=60
```
