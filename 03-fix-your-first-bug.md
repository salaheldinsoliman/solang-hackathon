# Module 3: Fix your first Solang bug

**Goal:** go from a crash on the starter task list to a merged PR with a regression test.

You need Solang built from source (see the [README](README.md)) and Modules 1–2.

## The workflow

### Step 1: Pick and claim

Pick an issue labelled `good first issue` and `sprint`, and comment `/claim`. Each issue names the Sorobench test files that crash and where they crash. A claim lapses after 72 hours with no draft PR.

### Step 2: Get the test files

The crashing files come from the solc test suite, which Solang includes as a git submodule:

```bash
cd solang
git submodule update --init testdata/solidity
ls testdata/solidity/test/libsolidity/semanticTests/tryCatch/
```

### Step 3: Reproduce

```bash
cargo build --release
./target/release/solang compile --target soroban \
  testdata/solidity/test/libsolidity/semanticTests/tryCatch/simple.sol
```

Confirm you see the same panic the issue describes. Add `RUST_BACKTRACE=1` to see the full call stack.

### Step 4: Shrink

Copy the file to `repro.sol`, delete the `// ----` block at the end (that is the test's expected output, not Solidity), then delete code until the crash goes away. Put back the last piece you removed. You want the fewest lines that still crash, often under 10.

### Step 5: Decide: reject or implement

| Reject with a clear error | Implement the feature |
| --- | --- |
| Soroban has no equivalent (inline assembly, `selfdestruct`) or the design is not agreed yet | Soroban can express it and the behaviour is clear |
| A few lines in sema or the Soroban validation pass | Changes in codegen and emit, plus encoding |
| Bounty: $10 | Bounty: $15 + $1 per extra Sorobench file that passes |

When unsure, reject first. A clear error is always better than a crash, and the feature can come later.

### Step 6: Fix

Find where the code should have been stopped (Module 2, "Reading a crash"), and add the check or the missing case there.

### Step 7: Add a regression test

Tests for Soroban live in `tests/soroban_testcases/`. Each file is registered in `tests/soroban_testcases/mod.rs` with a `mod <name>;` line.

- **For a rejection**, compile and check the error message. `tests/soroban_testcases/unsupported_parameters.rs` shows how.
- **For a feature**, build and run the contract with `build_solidity`, then call it with `runtime.invoke_contract(...)`. `tests/soroban_testcases/example_pause.rs` is a short example.

Run only Soroban tests, or only yours:

```bash
cargo test --test soroban
cargo test --test soroban try_catch
```

Before opening the PR, also run `cargo fmt` and `cargo clippy --tests`.

### Step 8: Measure with Sorobench (optional, for feature fixes)

Sorobench pins a Solang commit in its `Cargo.toml`. To test your branch, point it at your checkout, as Solang's CI does:

```bash
git clone https://github.com/Islam-Imad/sorobench
cd sorobench
# in Cargo.toml, replace the git deps with:
#   solang = { path = "../solang", features = ["soroban"] }
#   solang-parser = { path = "../solang/solang-parser" }
# in .cargo/config.toml, set the path to your LLVM 16 directory
cargo build --release
SOROBENCH_CORPUS=../solang/testdata/solidity/test/libsolidity/semanticTests \
  ./target/release/sorobench run-all
```

The report lands in `report/summary.md`. To check one file instead of the whole suite, run `./target/release/sorobench run <path/to/test.sol>`.

### Step 9: Open the PR

Your PR description should include:

- `Fixes #<issue>`
- the minimal reproduction, with output before and after
- the regression test you added
- the Sorobench files that now pass, or now fail with a clear error

## Worked example: reject `try`/`catch` on Soroban

**The crash.** 10 Sorobench files (`tryCatch/simple.sol`, `tryCatch/nested.sol`, …) fail with:

```
not implemented (at src/codegen/targets/polkadot/try_catch.rs:38:9)
```

**Minimal reproduction:**

```solidity
contract C {
    function f(address other) public {
        try I(other).g() {} catch {}
    }
}
interface I { function g() external; }
```

**Why it crashes** (from Module 2): sema accepts the statement on Soroban, codegen sends it to the Polkadot implementation, and that panics for every non-Polkadot target.

**Where to fix it.** `src/sema/statements.rs`, `fn try_catch`, already has a check for Solana:

```rust
if ns.target == Target::Solana {
    diagnostics.push(Diagnostic::error(
        *loc,
        "The try-catch statement is not supported on Solana. ...".to_string(),
    ));
    return Err(());
}
```

**The fix.** Add the same kind of check for Soroban, with a message that tells the user what to do instead. Something like:

```rust
if ns.target == Target::Soroban {
    diagnostics.push(Diagnostic::error(
        *loc,
        "try-catch is not supported on Soroban".to_string(),
    ));
    return Err(());
}
```

Agree on the exact wording with the maintainers in the issue. Whether Soroban should get a real `try`/`catch` later is a separate design question.

**The test.** A new file `tests/soroban_testcases/try_catch.rs`, registered in `mod.rs`, that compiles the reproduction for `Target::Soroban` and asserts exactly one error with that message. Copy the `compile_target` helper from `unsupported_parameters.rs`.

**The result.** 10 Sorobench files move from `CRASH` to a clean compile error. That is a $10 bounty (crash turned into a clear compile error).

## Common mistakes

- **Fixing the symptom.** Wrapping the panic in `if` inside `encoding.rs` hides it. Stop the code earlier, where the user's source location is still known.
- **No test.** PRs without a regression test are not merged.
- **Two fixes in one PR.** Keep one issue per PR. It's faster to review, and each fix earns its own bounty.
- **A wrong message.** "Not supported" with no location helps nobody. Check that the error points at the user's line.

## Check yourself

- What two things must a crash fix PR always include?
- Where would you add a check so the error shows the user's line and column?
- How do you run only your new test?
