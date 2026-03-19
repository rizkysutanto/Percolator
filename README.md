<p align="center">
  <img src="https://cdn.prod.website-files.com/69082c5061a39922df8ed3b6/69bb865b3c8d048ce9fce96e_HCRswPXbEAEwp0v.jpg" alt="Percolator Banner" width="100%" />
</p>

<p align="center">
  <img src="https://cdn.prod.website-files.com/69082c5061a39922df8ed3b6/69bb865df27184f76fbacb49_ChatGPT%20Image%20Mar%2019%2C%202026%2C%2005_09_54%20AM%20(1).png" alt="Percolator" width="120" />
</p>

<h1 align="center">Percolator</h1>

<p align="center">
  <strong>A formally verified perpetual futures risk engine. The predictable alternative to ADL.</strong>
</p>

<p align="center">
  <a href="https://x.com/toly"><img src="https://img.shields.io/badge/%40toly-verified-1DA1F2?style=flat-square&logo=x&logoColor=white" alt="@toly verified" /></a>
  <a href="https://github.com/aeyakovenko"><img src="https://img.shields.io/badge/aeyakovenko-verified-181717?style=flat-square&logo=github&logoColor=white" alt="aeyakovenko verified" /></a>
  <a href="https://github.com/percolatorlabs"><img src="https://img.shields.io/badge/percolatorlabs-verified-181717?style=flat-square&logo=github&logoColor=white" alt="percolatorlabs verified" /></a>
  <img src="https://img.shields.io/badge/Solana_Team-verified-9945FF?style=flat-square&logo=solana&logoColor=white" alt="Solana Team verified" />
  <img src="https://img.shields.io/badge/Rust-stable-DEA584?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/Kani-158_proofs-4CAF50?style=flat-square" alt="Kani Proofs" />
  <img src="https://img.shields.io/badge/License-Apache_2.0-blue?style=flat-square" alt="Apache 2.0" />
</p>

<p align="center">
  <code>Contract Address: C8iBPXcLZ9MgSAo2SD7izyzPiYRcsrGuD2NcnmWjBAGS</code>
</p>

<p align="center">
  <a href="https://bags.fm/launch/C8iBPXcLZ9MgSAo2SD7izyzPiYRcsrGuD2NcnmWjBAGS"><img src="https://img.shields.io/badge/%24PERCOLATOR-Buy_on_Bags-F5C842?style=for-the-badge" alt="$PERCOLATOR" /></a>
</p>

<p align="center">
  <a href="https://percolatorlabs.com"><strong>percolatorlabs.com</strong></a> -- COMING SOON
</p>

---

## Abstract

Every perpetual futures exchange faces the same unsolved problem: when the vault is stressed and a trader wants to withdraw profit, who gets paid?

The industry answer is **ADL** -- auto-deleveraging. When insurance is depleted, the exchange force-closes profitable positions without consent, picks counterparties by ranking, and leaves traders with deleted positions they have to manually re-enter. It works. It is also unpredictable, opaque, and destructive.

Percolator replaces ADL with two mechanisms grounded in proportional equity math:

- **H** (the global coverage ratio) -- determines what fraction of profit is actually backed by vault reserves. Every profitable account sees the same ratio. No rankings. No queue. No first-come advantage.
- **A/K** (lazy side indices) -- distributes deficit from bankrupt liquidations across the opposing side in O(1) per account. No global scans. No sequential dependencies. Markets always recover.

The result is a risk engine where no user can withdraw more value than exists, no user is singled out for forced closure, flat accounts always keep their deposits, and markets deterministically return to healthy state without admin intervention.

158 formal proofs. Zero admin recovery paths. One invariant:

> **Withdrawable value can never exceed backed capital.**

---

## How It Works

### The Claim Hierarchy

Percolator separates every account balance into two classes of claim with strict seniority:

```
+------------------------------------------------------------------+
|                         VAULT (V)                                |
|                                                                  |
|  +---------------------------+  +-----------------------------+  |
|  |     CAPITAL (Senior)      |  |     INSURANCE FUND (I)      |  |
|  |                           |  |                             |  |
|  |  - Deposited collateral   |  |  - Protocol safety buffer   |  |
|  |  - Always withdrawable    |  |  - Absorbs losses first     |  |
|  |  - Protected principal    |  |  - Rebuilt from fees         |  |
|  +---------------------------+  +-----------------------------+  |
|                                                                  |
|  +------------------------------------------------------------+  |
|  |              PROFIT (Junior IOU)                            |  |
|  |                                                             |  |
|  |  - Unrealized gains from open positions                     |  |
|  |  - Backed by Residual = max(0, V - C_tot - I)              |  |
|  |  - Scaled by global coverage ratio h                        |  |
|  |  - Must mature through time-gated warmup before withdrawal  |  |
|  |  - Self-healing: h rises as system stress decreases          |  |
|  +------------------------------------------------------------+  |
+------------------------------------------------------------------+
```

Capital is always senior. Profit is always junior. This ordering is never violated.

---

### H: The Global Coverage Ratio

A single ratio determines what fraction of all outstanding profit is real:

```rust
/// Core coverage computation (src/engine.rs)
fn compute_h(vault: u128, capital_total: u128, insurance: u128, pnl_pos_total: u256) -> Ratio {
    let residual = vault.saturating_sub(capital_total).saturating_sub(insurance);
    let residual = u256::from(residual);

    if pnl_pos_total == 0 {
        return Ratio::ONE;
    }

    // h = min(Residual, PNL_pos_tot) / PNL_pos_tot
    let numerator = residual.min(pnl_pos_total);
    Ratio { num: numerator, den: pnl_pos_total }
}
```

When the system is fully collateralized, `h = 1` and every dollar of profit is backed. When stressed, `h < 1` and all profitable accounts share the same proportional haircut:

```
effective_pnl(i) = floor(max(PNL_i, 0) * h)
```

No account is privileged. The floor rounding is conservative -- the sum of all effective PnL never exceeds what exists in the vault.

---

### Withdrawal Window

Profit does not become withdrawable instantly. It must mature through a bounded warmup process:

```rust
/// Warmup conversion: profit -> withdrawable capital
fn compute_warmup_payout(
    warmable_amount: u128,
    h_num: u256,
    h_den: u256,
    elapsed: u64,
    warmup_slope: u128,
) -> u128 {
    let warmup_cap = saturating_mul_u256_u64(warmup_slope.into(), elapsed);
    let amount = warmable_amount.min(warmup_cap.try_into().unwrap_or(u128::MAX));
    floor_div(amount as u256 * h_num, h_den) as u128
}
```

If the system is stressed, `h` falls and less profit converts. If losses settle or buffers recover, `h` rises. Self-healing. No admin action required.

---

### A/K: Lazy Side Indices

When a leveraged account goes bankrupt, traditional ADL picks specific counterparties and force-closes them. Percolator replaces this with two global coefficients per side:

```rust
struct SideState {
    a: u256,            // Position scaling coefficient (dimensionless, scaled by ADL_ONE)
    k: i256,            // Cumulative PnL index (quote atomic units per base)
    oi_effective_q: u256,
    epoch: u32,
    phase: SidePhase,   // Normal | DrainOnly | ResetPending
}

fn effective_position(account: &Account, side: &SideState) -> i256 {
    floor_div(account.basis_pos_q * side.a, account.a_snapshot * POS_SCALE)
}

fn pnl_delta(account: &Account, side: &SideState) -> i256 {
    let k_diff = side.k - account.k_snapshot;
    floor_div(account.basis_pos_q.abs() * k_diff, account.a_snapshot * POS_SCALE)
}
```

When a liquidation reduces OI, `A` decreases -- every account on that side shrinks by the same ratio. When a deficit is socialized, `K` shifts -- every account absorbs the same per-unit loss. O(1) per account. Order-independent.

---

### Deterministic Recovery

```
                    A < MIN_A
Normal ───────────────────────────> DrainOnly
   ^                                    |
   |                                    |  OI reaches 0
   |                                    v
   |                               ResetPending
   |                                    |
   +────────────────────────────────────+
         All stale accounts settled
         A reset to ADL_ONE, epoch++
```

No admin intervention. No governance vote. The state machine always makes progress.

---

## Formal Verification

Percolator is verified using [Kani](https://github.com/model-checking/kani), a Rust model checker that proves properties hold for all possible inputs, not just test cases.

```
+------------------------------------------------------------------+
|                    158 FORMAL PROOFS                              |
|                                                                  |
|  11 Inductive proofs     Conservation invariants hold across     |
|                          arbitrary state transitions             |
|                                                                  |
|  145 Strong proofs       Bounded verification over full input    |
|                          domains (prices, positions, funding)    |
|                                                                  |
|  2 Unit proofs           Concrete scenario validation            |
|                                                                  |
+------------------------------------------------------------------+
|                                                                  |
|  Properties verified:                                            |
|                                                                  |
|  [x] Conservation     V >= C_tot + I at all times                |
|  [x] Principal        Flat accounts never lose deposits          |
|  [x] No-teleport      Claims cannot move between accounts       |
|  [x] Isolation         Independent accounts cannot interfere     |
|  [x] Liveness          Recovery completes without global scans   |
|  [x] No-mint           Rounding never creates positive claims    |
|  [x] Overflow          All arithmetic is checked or saturating   |
|                                                                  |
+------------------------------------------------------------------+
```

```bash
cargo install --locked kani-verifier
cargo kani setup
cargo kani
```

---

## Percolator vs ADL

| | ADL (Industry Standard) | Percolator |
|---|---|---|
| **Trigger** | Insurance fund depleted | Continuous via coverage ratio `h` |
| **Mechanism** | Force-close profitable positions | Scale profit extraction proportionally |
| **Selection** | Ranked queue (profit/leverage) | No selection -- all accounts equal |
| **User experience** | Position deleted without consent | Withdrawable amount adjusted |
| **Recovery** | Manual re-entry at worse price | Automatic as `h` recovers |
| **Complexity** | O(n) queue scan | O(1) per account |
| **Flat accounts** | May be affected by cascade | Always protected |
| **Market recovery** | Requires manual restart | Deterministic three-phase reset |
| **Formal guarantees** | None standard | 158 Kani proofs |

---

## Concrete Examples

### Fully Solvent

```
Vault:          1,000,000 USDC
Capital Total:    700,000 USDC
Insurance:        150,000 USDC
PNL Positive:     120,000 USDC

Residual = 1,000,000 - 700,000 - 150,000 = 150,000
h = min(150,000, 120,000) / 120,000 = 1.0

Every dollar of profit is fully backed and withdrawable after warmup.
```

### Stressed

```
Vault:            500,000 USDC
Capital Total:    400,000 USDC
Insurance:         50,000 USDC
PNL Positive:     200,000 USDC

Residual = 500,000 - 400,000 - 50,000 = 50,000
h = min(50,000, 200,000) / 200,000 = 0.25

Each dollar of profit is backed by 25 cents.
Trader A (80k PNL) can extract at most 20,000.
Trader B (40k PNL) can extract at most 10,000.
Same ratio. No preference. Capital untouched.
```

---

## Security Properties

| # | Property | Guarantee |
|---|----------|-----------|
| 1 | Protected principal | Flat accounts never lose deposits from another account's insolvency |
| 2 | Explicit ADL | All position reduction operates through public protocol state |
| 3 | Oracle manipulation safety | Profits from short-lived oracle distortion are time-gated by warmup |
| 4 | Profit-first haircuts | Junior claims absorb loss before senior capital |
| 5 | Conservation | Withdrawable claims never exceed vault tokens |
| 6 | Liveness | No global scan, no admin recovery, no prefix dependency |
| 7 | No zombie poisoning | Non-interacting accounts cannot collapse `h` for all users |
| 8 | A/K exactness | All economic quantities use formally equivalent event-segmented math |
| 9 | No hidden protocol MM | Protocol never internalizes user flow against undisclosed inventory |
| 10 | Defined recovery | Deterministic recovery from precision stress |
| 11 | No sequential dependency | Same-epoch settlement is fully local |

---

## Type System

```rust
const POS_SCALE: u256 = 1 << 64;
const ADL_ONE: u256   = 1 << 96;
const MAX_ORACLE_PRICE: u64 = (1 << 56) - 1;
const MAX_POSITION_ABS_Q: u256 = ((1u256 << 40) - 1) * POS_SCALE;
const MAX_FUNDING_DT: u64 = (1 << 16) - 1;

struct Capital(u128);       // Senior -- always withdrawable
struct Profit(u128);        // Junior -- scaled by h, time-gated
struct Insurance(u128);     // Protocol buffer -- absorbs loss first

type PnL = i256;
type PositionQ = i256;

struct Ratio { num: u256, den: u256 }
```

---

## Architecture

```
                              Oracle Feed
                                  |
                                  v
+------------------------------------------------------------------+
|                        PERCOLATOR ENGINE                         |
|                                                                  |
|  +------------------+  +------------------+  +----------------+  |
|  |   H Subsystem    |  |  A/K Subsystem   |  |   Warmup       |  |
|  |                  |  |                  |  |   Pipeline      |  |
|  |  Coverage ratio  |  |  Lazy position   |  |                |  |
|  |  computation     |  |  scaling         |  |  Time-gated    |  |
|  |                  |  |                  |  |  profit-to-     |  |
|  |  Profit scaling  |  |  Deficit         |  |  capital        |  |
|  |                  |  |  socialization   |  |  conversion     |  |
|  |  Exit fairness   |  |                  |  |                |  |
|  +--------+---------+  |  O(1) per-acct   |  |  Bounded by h  |  |
|           |             |  settlement      |  |                |  |
|           |             +--------+---------+  +--------+-------+  |
|           v                      v                     v          |
|  +---------------------------------------------------------------+|
|  |                    VAULT STATE                                ||
|  |  V: u128  |  C_tot: u128  |  I: u128  |  PNL_pos_tot: u256   ||
|  |  sides: [SideState; 2]  |  accounts: Map<Id, Account>         ||
|  +---------------------------------------------------------------+|
+------------------------------------------------------------------+
         |                    |                    |
         v                    v                    v
   Deposit/Withdraw      Trade/Liquidate      Mark/Funding
```

---

## Quick Start

```bash
git clone https://github.com/percolatorlabs/Percolator.git
cd Percolator
cargo build --release
cargo test
cargo install --locked kani-verifier
cargo kani setup
cargo kani
```

---

## Project Structure

```
Percolator/
  src/
    engine.rs           Core risk engine implementation
    types.rs            Amount types, scaling constants, Ratio
    side.rs             A/K side state and phase transitions
    account.rs          Per-account position, PnL, warmup state
    liquidation.rs      Bankruptcy detection and deficit distribution
    warmup.rs           Time-gated profit-to-capital conversion
    math.rs             Checked arithmetic, floor_div, ceil_div
    lib.rs              Public API surface
  tests/
    conservation.rs     Vault conservation invariant tests
    principal.rs        Protected principal property tests
    side_reset.rs       DrainOnly/ResetPending/Normal cycle tests
    warmup.rs           Warmup pipeline and h-scaling tests
    integration.rs      Multi-account scenario simulations
  scripts/
    run_kani.sh         Full Kani verification runner
  spec.md              Normative specification (v10.5)
  audit.md             Security audit notes
  Cargo.toml
  LICENSE              Apache-2.0
```

---

## Bags Hackathon

<p align="center">
  <a href="https://bags.fm/hackathon">
    <img src="https://cdn.prod.website-files.com/69082c5061a39922df8ed3b6/69b890e3d8a9d85211b0b160_HCx_bWaXcAAyC4s.jpg" alt="Bags Hackathon" width="720" />
  </a>
</p>

Percolator is competing in **[The Bags Hackathon](https://bags.fm/hackathon)** -- $4,000,000 in funding for developers building real infrastructure.

We are honored to show support for **[@bagsapp](https://x.com/bagsapp)** and to compete alongside builders across the Solana ecosystem for the prize. The Bags team has built something meaningful for developers -- a launchpad that removes barriers and puts capital directly in the hands of people shipping real products.

A portion of all donations received through this project will be directed to the **Solana Foundation** charity initiatives, supporting open-source development and ecosystem growth.

- **$1M in grants** distributed to 100 teams shipping real products with real traction
- **$3M Bags Fund** for ongoing builder support with capital, distribution, and infrastructure
- Winners selected on onchain performance, app usage, and growth trajectory
- Applications reviewed on a rolling basis

**[Apply now](https://bags.fm/hackathon)** to join the first cohort.

---

## References

- Tarun Chitra, *Autodeleveraging: Impossibilities and Optimization*, arXiv:2512.01112, 2025. [arxiv.org/abs/2512.01112](https://arxiv.org/abs/2512.01112)
- Solana Foundation. [solana.org](https://solana.org)

---

## License

Apache-2.0. Fork it, test it, break it, send bug reports.

---

<p align="center">
  <sub>Built by <a href="https://github.com/aeyakovenko">aeyakovenko</a> at <a href="https://github.com/percolatorlabs">Percolator Labs</a>.</sub><br/>
  <sub>Follow development at <a href="https://x.com/toly">@toly</a>.</sub><br/>
  <sub>A predictable alternative to ADL. No rankings. No queue. No forced closure. Just math.</sub>
</p>
