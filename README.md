# Solang × Soroban Sprint: Study Material

This material takes you from "I write Solidity" to "I merged a fix into a compiler". Each module takes about 1 hour.

Start with the [hackathon tracks](00-tracks.md) (what you can work on and the bounties), then read the modules for your track.

| # | Module | Read it if you plan to join | Time |
| --- | --- | --- | --- |
| 1 | [Soroban for Solidity developers](01-soroban-for-solidity-developers.md) | Any track | 1 h |
| 2 | [Inside Solang](02-inside-solang.md) | Crash Hunt, Bug Finding | 1 h |
| 3 | [Fix your first Solang bug](03-fix-your-first-bug.md) | Crash Hunt | 1.5 h, hands-on |
| 4 | [Finding compiler bugs](04-finding-compiler-bugs.md) | Bug Finding | 1 h |
| 5 | [Build & Teach](05-build-and-teach.md) | Build & Teach | 1 h |

## Suggested paths

- **Crash Hunt:** 1 → 2 → 3
- **Bug Finding:** 1 → 2 → 4
- **Build & Teach:** 1 → 5

## Before the kickoff

Set this up before Dec 17 so the workshop time goes to learning, not installing:

1. **Rust** (stable) via [rustup](https://rustup.rs).
2. **Solang's LLVM 16 build.** Download the one for your platform from [solang-llvm releases](https://github.com/hyperledger-solang/solang-llvm/releases/tag/llvm16-0) and add its `bin/` to your `PATH`. On a Mac:

   ```bash
   tar Jxf llvm16.0-mac-arm.tar.xz        # or llvm16.0-mac-intel.tar.xz
   xattr -rd com.apple.quarantine llvm16.0
   export PATH=$(pwd)/llvm16.0/bin:$PATH
   ```

3. **Solang from source:**

   ```bash
   git clone https://github.com/hyperledger-solang/solang
   cd solang
   cargo build --release
   ./target/release/solang --version
   ```

4. **Optional, for deploying to testnet:** the [Stellar CLI](https://developers.stellar.org/docs/tools/cli).

Only want to write Solidity (Build & Teach)? Install Solang with `brew install hyperledger/solang/solang` on a Mac, and skip steps 2–3.

## Reference links

- [Solang Soroban support matrix](https://github.com/hyperledger-solang/solang/blob/main/docs/targets/soroban_support_matrix.rst): what works today
- [Soroban language compatibility](https://github.com/hyperledger-solang/solang/blob/main/docs/targets/soroban_language_compatibility.rst): how Solidity changes on Soroban
- [Solang and Rust SDK differences](https://github.com/hyperledger-solang/solang/blob/main/docs/targets/soroban_rust_sdk_differences.rst): storage layout
- [Stellar smart contract docs](https://developers.stellar.org/docs/build/smart-contracts/overview)
- [Sorobench](https://github.com/Islam-Imad/sorobench): the solc test suite run against Solang on Soroban
