# Perp DEX

An experimental perpetual-futures exchange program for Solana, written in Rust with the Anchor framework.

The project explores a hybrid execution model in which orders can be matched against other users or filled through a constant-product automated market maker (AMM). It also includes SPL-token collateral vaults, program-derived user and market accounts, and a simple program-owned price oracle.

## What is implemented

- Global protocol state initialization
- Perpetual market and collateral-vault initialization
- User accounts with fixed-size order and position arrays
- SPL-token deposits and withdrawals
- Long and short order placement
- Limit and market order representations
- Direct maker/taker matching
- Constant-product AMM quote calculation and execution
- Oracle initialization and authority-controlled price updates
- Checked arithmetic and custom program errors in several critical paths

## Architecture

The on-chain program is organized into three main layers:

```text
programs/perp-dex/src/
├── lib.rs                 Program entry points
├── instructions/          Account validation and instruction handlers
│   ├── init_state.rs
│   ├── init_market.rs
│   ├── init_user.rs
│   ├── init_oracle.rs
│   ├── deposit.rs
│   ├── withdraw.rs
│   ├── place_order.rs
│   ├── fill_order.rs
│   └── fill_methods.rs
├── states/                Persistent protocol data structures
│   ├── state.rs
│   ├── market.rs
│   ├── user.rs
│   ├── position.rs
│   ├── order.rs
│   ├── amm.rs
│   └── oracle.rs
└── utils/                 Constants, constraints, math, and errors
```

### Core accounts

- `State` stores the administrator, protocol signer PDA, fee configuration, and market/user counters.
- `PerpMarket` stores market-level risk parameters and embedded AMM state.
- `User` stores authority, collateral, up to 16 orders, and up to 8 market positions.
- `Oracle` stores the configured market price, update authority, confidence interval, and deviation limit.
- The market vault is an SPL token account controlled by the protocol signer PDA.

### PDA seeds

| Account | Seeds |
| --- | --- |
| Global state | `drift_state` |
| Protocol signer | `drift_signer` |
| User | `user`, user authority, account ID |
| Market | `perp_market`, market index |
| Market vault | `perp_market_vault`, market index |
| Oracle | `oracle`, market index |

The `drift_*` seed names are retained from the current source code and do not imply an association with another protocol.

## Instruction flow

### Protocol setup

1. Call `initialize_state(perp_fee)` to create global state and derive the protocol signer.
2. Call `initialize_oracle(...)` for a market price account.
3. Call `initialize_market(params)` to create the market, initialize its AMM reserves, and create its collateral vault.

Markets must be created sequentially: the requested market index must equal `state.no_of_markets`.

### User flow

1. Call `initialize_user(account_id)` to create a user PDA.
2. Call `deposit(market_index, amount)` to transfer collateral into the market vault.
3. Call `place_order(params)` to add an order to the user's fixed-size order array.
4. Call `fill_order(order_id)` to attempt maker matching and/or an AMM fill.
5. Call `withdraw(market_index, amount)` to return collateral from the vault.

`fill_order(None)` targets the user's most recently assigned order ID.

## Order execution

Orders contain a market index, direction, type, base amount, price, leverage, fill totals, and status. The current limits are:

- Maximum leverage: `100`
- Minimum leverage: `1`
- Minimum base order amount: `1`
- Maximum open-order slots per user: `16`
- Maximum position slots per user: `8`
- Maximum market index: `255`

The fill controller gathers eligible opposite-side limit orders, sorts them by price, compares them with AMM liquidity, and builds a sequence of fulfillment methods:

- `Match`: fill against another user's order at the maker price.
- `AMM`: calculate a quote from the market reserves and update the reserves.

Order fill amounts and statuses are updated by the matching helpers. The current implementation does not complete the corresponding position, collateral, fee, or PnL accounting.

## Development setup

### Prerequisites

Install the following tools before building locally:

- Rust and Cargo
- Solana CLI
- Anchor CLI compatible with Anchor `0.31.x`
- Node.js and Yarn

Verify the installations:

```bash
rustc --version
cargo --version
solana --version
anchor --version
node --version
yarn --version
```

### Install dependencies

```bash
yarn install
```

### Configure local Solana

```bash
solana config set --url localhost
solana-test-validator
```

Keep the validator running in a separate terminal. The default wallet configured in `Anchor.toml` is `~/.config/solana/id.json`.

### Build and deploy

```bash
anchor build
anchor deploy
```

Before deploying, make the program ID consistent in both locations:

- `declare_id!(...)` in `programs/perp-dex/src/lib.rs`
- `[programs.localnet]` in `Anchor.toml`

They currently differ by one character and must be corrected for a successful deployment.

### Tests and formatting

```bash
anchor test
yarn lint
yarn lint:fix
```

The existing TypeScript test is only a scaffold and calls an `initialize()` instruction that no longer exists. Update it to use `initializeState(...)` and provide the required accounts before relying on `anchor test`.

## Current limitations

The following items should be treated as blockers for production use:

- Position base/quote balances, realized PnL, and collateral are not updated after fills.
- Funding-rate settlement is not implemented.
- Liquidation logic and health calculations are not implemented.
- Withdrawals do not enforce margin requirements or account health.
- Trading fees are stored in state but are not charged during execution.
- AMM execution supports only one reserve-update direction and needs symmetric long/short handling.
- Partial maker fills may be followed by an AMM fill using the original order amount instead of the remaining amount.
- Bid/ask pricing and limit-price comparisons require correctness review.
- In-memory `PerpMarketMap` and `UserMap` mutations are not persisted back to their source accounts.
- Completed orders do not consistently decrement aggregate open-order and bid/ask counters.
- Account-space constants and nested Anchor discriminators need verification.
- Oracle freshness and confidence values are stored but are not enforced during trading.
- Administrative authorization is incomplete on some initialization paths.
- The test suite does not currently exercise the public instruction interface.

## Recommended next steps

1. Fix program-ID configuration and make the project build cleanly.
2. Replace the stale test with state, market, user, deposit, order, and withdrawal integration tests.
3. Correct AMM directionality, remaining-amount fills, and limit-price enforcement.
4. Implement atomic position, collateral, fee, and PnL accounting for every fill.
5. Add margin health, funding, liquidation, oracle-freshness, and withdrawal checks.
6. Review account ownership, signer constraints, serialization, and allocated sizes.
7. Add property-based arithmetic tests and obtain an independent security audit.

## License

The package metadata declares the project under the ISC license. Add a root `LICENSE` file before distributing the project so the license terms are explicit.
