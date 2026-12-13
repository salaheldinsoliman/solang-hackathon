# Module 2: Inside Solang

**Goal:** given a crash message, know which part of the compiler to open.

## 1. The pipeline

Solang turns a `.sol` file into a Soroban `.wasm` file in 5 stages:

```
 source.sol
    │
    ▼
 1. Parse            solang-parser/          text → syntax tree (pt::*)
    │
    ▼
 2. Semantic         src/sema/               names, types, target checks → AST (ast::*)
    analysis
    │
    ▼
 3. Codegen          src/codegen/            AST → control-flow-graph IR (CFG)
    │                src/codegen/targets/soroban/   Soroban-specific lowering
    ▼
 4. Emit             src/emit/               CFG → LLVM IR, host function calls
    │                src/emit/soroban/              Soroban-specific emit, contract spec
    ▼
 5. LLVM             (Solang's LLVM 16)      optimise → Wasm
    │
    ▼
 source.wasm
```

### Stage 1: Parse (`solang-parser/`)

Turns text into a parse tree. It knows nothing about targets. Bugs here are rare.

### Stage 2: Semantic analysis (`src/sema/`)

Resolves every name and type, checks the rules of Solidity, and reports errors with source locations. **This is where unsupported features should be rejected**, because here the compiler still knows the line and column the user wrote.

Key files:

- `src/sema/statements.rs`: statements (`if`, loops, `try`/`catch`, …)
- `src/sema/expression/`: expressions, calls, literals
- `src/sema/builtin.rs`: builtins, each with the targets it supports (`target: vec![Target::Soroban]`)
- `src/sema/types.rs`: type resolution

The current target is `ns.target`. Target-specific checks look like `if ns.target == Target::Soroban { … }`.

### Stage 3: Codegen (`src/codegen/`)

Lowers the AST to a **CFG**: basic blocks of simple instructions (`Instr::SetStorage`, `Instr::Call`, …). Common lowering lives in `src/codegen/`. Each target plugs in through the `TargetCodegen` trait, and Soroban's code is in `src/codegen/targets/soroban/`:

| File | What it does |
| --- | --- |
| `dispatch.rs` | Builds the exported entry point for each public function: decode arguments, call, encode returns |
| `encoding.rs` | Converts Solidity values to and from Soroban `Val`s at the contract boundary |
| `arrays.rs`, `bytes.rs`, `map.rs` | Arrays, bytes and mappings backed by host objects |
| `storage_path.rs` | Storage keys for nested struct fields and array elements |
| `events.rs` | `emit` → `contract_event` |
| `mod.rs` | Glue, plus a validation pass (`validate_abi_types`, `validate_unsupported_codegen_paths`) that reports unsupported types as errors before emit |

### Stage 4: Emit (`src/emit/`)

Turns the CFG into LLVM IR. `src/emit/soroban/target.rs` implements storage, builtins and host calls for Soroban. `src/emit/soroban/mod.rs` writes the contract spec (`contractspecv0`).

### Stage 5: LLVM

LLVM optimises the IR and produces Wasm. If Solang hands it invalid IR, LLVM aborts with an assertion. That is always a Solang bug.

## 2. Looking inside

Two `--emit` flags show the intermediate stages:

```bash
solang compile --target soroban --emit cfg x.sol       # the CFG after codegen
solang compile --target soroban --emit llvm-ir x.sol   # the LLVM IR after emit
```

Use `--emit cfg` to see how a statement was lowered. Use `--emit llvm-ir` when LLVM complains.

## 3. Reading a crash

A compiler must never crash. It should either compile the code correctly, or reject it with a clear error. The crash message tells you which stage failed:

| Crash message contains | Stage | Usual meaning | Usual fix |
| --- | --- | --- | --- |
| `src/sema/…` | Semantic analysis | A case sema did not expect | Handle the case in sema |
| `not supported by the Soroban encoder` / `decoder` (`codegen/targets/soroban/encoding.rs`) | Codegen | A type crossed the contract boundary that Soroban cannot encode | Reject the type earlier with a clear error, or add encoding |
| `this Soroban builtin is not supported` / `storage subscript is not supported` (`emit/soroban/target.rs`) | Emit | Sema accepted a builtin or storage operation Soroban lacks | Reject in sema for Soroban, or implement it |
| `codegen/targets/polkadot/…` while compiling for Soroban | Codegen | Soroban fell into another target's code path | Route to a Soroban path, or reject in sema |
| `called Option::unwrap() on a None value`, `entered unreachable code` | Wherever the file says | An assumption broke | Find the missing case |
| `llvm/lib/IR/…`, `killed by signal 6` | Emit → LLVM | Solang produced invalid LLVM IR | Compare the emitted call with the declaration in `--emit llvm-ir` |
| Stack overflow | Usually sema or codegen | Endless recursion, often on a struct that contains itself | Guard the recursion |

Rule of thumb: **if Soroban cannot do something, the fix is a clear error in sema or in the Soroban validation pass**, not a panic later on.

## 4. A real example: `try`/`catch`

Sorobench shows 10 tests crashing with:

```
not implemented (at src/codegen/targets/polkadot/try_catch.rs:38:9)
```

Follow it through the stages:

1. **Sema** (`src/sema/statements.rs`, `fn try_catch`) already rejects `try`/`catch` on **Solana** with a clear error. It has no check for Soroban, so the statement passes.
2. **Codegen** (`src/codegen/statements.rs`) sends every `Statement::TryCatch` to `targets::polkadot::try_catch::try_catch`.
3. That function begins with `if !ns.target.is_polkadot() { unimplemented!() }`, so the Soroban build panics.

The fix belongs in stage 2. Module 3 walks through it.

## Exercises

1. Compile `examples/soroban/hello_world.sol` with `--emit cfg` and find the block that builds the returned array.
2. Open `src/sema/builtin.rs` and find 3 builtins that exist only on Soroban.
3. Take one crash from the starter task list and say which stage it comes from and why.

## Check yourself

- Why is sema the best place to reject an unsupported feature?
- Which file builds the exported entry point of a public function?
- An LLVM assertion fires. Whose bug is it, and which `--emit` flag helps?
