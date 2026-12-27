<p align="center">
  <img src="https://raw.githubusercontent.com/DuanTranHuy/andvari/main/docs/assets/logo.svg" alt="andvari" width="320">
</p>

# andvari

[![Build Status](https://github.com/DuanTranHuy/andvari/actions/workflows/ci.yml/badge.svg)](https://github.com/DuanTranHuy/andvari/actions)
[![crates.io](https://img.shields.io/crates/v/andvari.svg)](https://crates.io/crates/andvari)
[![Documentation](https://docs.rs/andvari/badge.svg)](https://docs.rs/andvari)

This crate is the account ledger of a spot exchange. It keeps what each account is free to spend,
and follows the events of the chain that holds the money.

It does not match orders. That is the job of
[`clob-engine-core`](https://github.com/DuanTranHuy/clob-core), and `Fused` runs the two together.

The name is from Norse myth: Andvari is the dwarf who guards a hoard of gold.

## [Change log](https://github.com/DuanTranHuy/andvari/blob/main/CHANGELOG.md)

## Features

- **Balances:** an order takes its money out of the free balance, and what the matcher gives back
  returns to it. Amounts are checked integers.
- **Same result everywhere:** the same records give the same state hash on any machine. The ledger
  reads no clock, does no I/O, and uses no randomness.
- **Nonces:** a signed request works once, so nobody can send it again.
- **Trading keys:** an account can let another key trade for it, and take that back.
- **Withdrawals:** if the free balance is too small, the ledger asks the matcher to cancel orders
  until the money is there.
- **Freeze:** while the chain has the exchange frozen, nothing trades. Unfreezing drops every
  order and takes the balances from the chain.
- **Fused:** the ledger and the matcher in one process, on one journal.
- **Snapshots:** save the state, load it after a restart, and apply the records that came later.
- **Settlement:** `observe` feeds each applied record to the `BatchBuilder` of `clob-engine-core`.
- No `unsafe` code and no async.

It needs Rust 1.88 or later.

## Usage

Add it to your project, with the matcher and its types:

```sh
cargo add andvari clob-engine-core clob-primitives
```

Then give the ledger records, one after another:

```rust
use andvari::{Input, Ledger, LedgerError, Record};
use clob_engine_core::AccountId;
use clob_primitives::AssetKind;

fn main() -> Result<(), LedgerError> {
    let who = AccountId([1; 20]);
    let mut ledger = Ledger::default();
    ledger.apply(&Record {
        seq: 1,
        timestamp: 1_000,
        input: Input::Deposited { who, asset: AssetKind::Native, amount: 70 },
    })?;
    assert_eq!(ledger.available(&who, AssetKind::Native), 70);
    Ok(())
}
```

`Ledger` alone matches nothing. To see a market open and a trade happen with `Fused`, run the
example:

```sh
git clone https://github.com/DuanTranHuy/andvari
cd andvari
cargo run --example first_trade
```

## Before you use it for real money

- **Check every input first.** The ledger trusts what it is given. Verify signatures, and send a
  deposit only once the money has really arrived.
- **Put all inputs in one order.** `seq` goes up by one and `timestamp` never goes back.
- **Save the record, then apply it, then answer the user.** After a crash the saved records bring
  the state back.
- **An error is fatal.** Stop applying records and alert. After a late error a `Fused` refuses
  everything: go back to the last good snapshot.
- **Use the time in milliseconds as the nonce.** Random numbers do not work.
- **Keep the configuration the same.** A different one gives a different state from the same
  records.

The [documentation](https://docs.rs/andvari) covers running it in a service, nonces, restarts, and
reading the chain again.

## License

Licensed under the [Apache License, Version 2.0](https://github.com/DuanTranHuy/andvari/blob/main/LICENSE).
