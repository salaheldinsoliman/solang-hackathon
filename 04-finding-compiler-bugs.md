# Module 4: Finding compiler bugs

**Goal:** find a new crash or miscompile in Solang's Soroban target, and report it so a maintainer can confirm it in 5 minutes.

## 1. What counts as a bug

| Kind | What you see | Bounty |
| --- | --- | --- |
| **Miscompile** | The contract compiles and runs, but returns the wrong value or changes the wrong state | $10 |
| **Crash** | The compiler panics, hits an LLVM assertion, or overflows its stack, instead of compiling or giving an error | $3 |

Track 2 pays up to $30 per person. These are **not** bugs:

- A clear compile error for a feature the [support matrix](https://github.com/hyperledger-solang/solang/blob/main/docs/targets/soroban_support_matrix.rst) lists as unsupported.
- A behaviour the [compatibility page](https://github.com/hyperledger-solang/solang/blob/main/docs/targets/soroban_language_compatibility.rst) documents as different on Soroban, such as `requireAuth()` instead of `msg.sender`.
- A crash already listed in the Sorobench report or in an open issue.

Miscompiles are worth more because they are dangerous: a user deploys the contract and never finds out.

## 2. Where bugs hide

Most bugs sit where two supported features meet and nobody tested the pair. Try combinations such as:

- **Integer widths at their limits:** `uint8`, `int24`, `uint40` near overflow, in storage, in structs, in arrays, as arguments. Small integers keep their declared width inside the contract but travel at 32/64/128/256 bits, so look at the boundary.
- **Nested data in storage:** structs inside structs, arrays of structs, mappings to structs with array fields, then `push`, `pop`, `delete`.
- **Values crossing the contract boundary:** structs with `bytes` fields, arrays of structs, multiple return values that include arrays.
- **Events:** 4 indexed topics, indexed `bytes`, events emitted from inherited contracts.
- **Inheritance and modifiers:** a modifier on an inherited public function, `virtual` and `override` across 3 levels.
- **Conversions:** `bytesN` ↔ integers, `int` ↔ `uint`, enum ↔ integer, with constants and with variables.
- **Constant folding:** the same expression written with literals and with variables should give the same result.

## 3. Three ways to search

### By hand (start here)

Write a contract of 10–30 lines that combines 2 features from the list above, then compile it:

```bash
solang compile --target soroban test.sol
```

A crash is a finding. If it compiles, check it behaves correctly (next section).

### Checking behaviour

A miscompile only shows when the contract runs. Choose one way to run it:

- **Stellar CLI on testnet or a local network:** deploy the `.wasm`, then call it:

  ```bash
  stellar contract invoke --id <CONTRACT_ID> --source-account alice --network testnet -- <function> --<arg> <value>
  ```

- **Solang's test harness:** write a small Rust test in `tests/soroban_testcases/` with `build_solidity` and `runtime.invoke_contract` (see Module 3, step 7).
- **Differential testing with antlion** (below): compare against the same logic written in Rust.

Compare the result with what Solidity on the EVM would return. When unsure, run the same code in Remix on the EVM.

### Differential testing with antlion

[antlion](https://github.com/aryanbaranwal001/antlion) compiles the same contract twice, once from Solidity with Solang and once from Rust with the Soroban SDK, then compares return values, Wasm size and cost. A different return value suggests a miscompile.

A contract pair is a directory:

```
<pair>/
  sdk/
    Cargo.toml        # cdylib crate depending on soroban-sdk
    src/lib.rs
  solang/
    <pair>.sol        # file named after the directory
```

Functions that do the same thing must have the same name on both sides. Then:

```bash
antlion --build path/to/<pair>
antlion --compare <pair> --report returns
antlion --compare <pair> --report all
```

### Fuzzing (advanced)

[solang-fuzz](https://github.com/salaheldinsoliman/fuzzer) is an AFL++ harness that mutates Solidity code with a tree-sitter grammar. It found 25 crashes in 2026 Q2. Setup takes time: you need AFL++, `afl-ts`, `cargo-afl` and tree-sitter 0.25+. The seed corpus is in a private repository and available on request. Set `FUZZ_TARGET=soroban` to fuzz the Soroban target. Only worth it if you already know AFL++.

## 4. Before you report

1. **Shrink it.** Delete code until the bug disappears, then put back the last piece. Aim for under 30 lines. Reports over 30 lines are not accepted.
2. **Check it's new.** Search [open issues](https://github.com/hyperledger-solang/solang/issues) for the panic message, and check the starter task list. Only the first report of a bug scores.
3. **Check it's on `main`.** Pull, rebuild, and reproduce again. It may already be fixed.

## 5. The report

Open an issue with this template:

```markdown
### Solang version
`solang --version` output, or commit SHA

### Target
soroban

### Minimal reproduction (30 lines or fewer)
Paste the contract in a solidity code block.

### Command
solang compile --target soroban repro.sol

### Expected
Compiles / clear error / returns X

### Actual
Panic message, LLVM assertion, or wrong value (and how you observed it)

### Found with
hand / antlion / solang-fuzz / sorobench
```

For a miscompile, also say how you ran it (CLI command or test code) and what the EVM returns for the same code.

## Check yourself

- Why is a miscompile worth more than a crash?
- A feature gives a clean "not supported on Soroban" error. Is that a bug?
- What three checks do you do before opening a report?
