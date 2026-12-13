# Module 5: Build & Teach

**Goal:** port a contract to Solidity on Soroban, or publish a tutorial or video that helps Solidity developers start on Stellar.

| Item | Bounty | Cap |
| --- | --- | --- |
| Soroban example ported and merged | $15 | 2 per person |
| Blog post or written tutorial published | $15 | 2 per person |
| Video tutorial published (10 minutes or longer) | $20 | 1 per person |

Arabic and English are both welcome.

## Part A: Port a contract

Solang already covers 24 of the 25 language-feature examples in [stellar/soroban-examples](https://github.com/stellar/soroban-examples). The last one, `modular_account`, waits on new host functions. The most useful ports now are **common EVM patterns** that Solidity developers would bring to Stellar.

### Ideas

- Escrow with a deadline (`block.timestamp`, `requireAuth()` from buyer and seller)
- Crowdfunding that refunds if the goal is missed
- Token vesting by ledger number (`block.number`)
- Simple voting with one vote per address
- Allowlist with an admin role
- A registry of names to addresses, with `temporary` entries that expire

Comment on the sprint issue before you start, so two people don't port the same thing.

### Steps

1. **Write it.** Start from the closest example in [`examples/soroban/`](https://github.com/hyperledger-solang/solang/tree/main/examples/soroban). Use `requireAuth()` instead of `msg.sender`, and choose a storage type for every state variable (Module 1).
2. **Compile it:** `solang compile --target soroban myexample.sol`.
3. **Test it.** Add `tests/soroban_testcases/example_<name>.rs` that deploys it with `build_solidity` and checks each public function, including one failure case (a call without authorization should fail). Register the file in `tests/soroban_testcases/mod.rs`. `example_pause.rs` is a short model.
4. **Open a PR** that adds the contract to `examples/soroban/` and the test. Explain in 2–3 sentences how it differs from the EVM version.

### Accepted when

- It compiles without warnings.
- Its test passes in CI and covers the main path and one failure.
- It uses Soroban idioms (`requireAuth()`, storage types), not EVM workarounds.

If the compiler crashes or rejects something it should support while you port, report it under Bug Finding too (Module 4).

## Part B: Write a tutorial or blog post

### Topics readers need

- Your first Solidity contract on Stellar: write, compile, deploy to testnet, invoke
- `msg.sender` vs `requireAuth()`: rewriting access control
- Storage types and TTL for Solidity developers
- Porting an ERC-20 to Solang: what changes and why
- Custom accounts in Solidity: `__check_auth` explained
- What I learned fixing my first compiler bug (after a Crash Hunt PR)

### Outline that works

1. **The problem**, in 2–3 sentences: what the reader will be able to do at the end.
2. **Setup:** exact install commands and versions.
3. **The code:** complete, copy-pasteable, compiled with the current Solang.
4. **Run it:** the commands and the output the reader should see.
5. **What's different from the EVM**, and why.
6. **Next steps:** links to Solang docs and the sprint.

### Accepted when

- Every code sample compiles with Solang `main` or the latest release, and you say which.
- It's your own work: no copied docs, no unedited AI text.
- It's published publicly (Medium, dev.to, a personal blog, LinkedIn) and linked in the sprint issue.

## Part C: Record a video

- **10 minutes or longer**, screen recording with your voice. Your face on camera is optional.
- Follow the same outline as Part B. Show the commands running, not just slides.
- Use a readable font size (at least 16 pt in the editor and terminal).
- Publish on YouTube, and put the code in a GitHub repo or gist linked in the description.
- Arabic videos are welcome. English subtitles help them reach more people.

**Accepted when:** it's public, it runs real code against the current Solang, and it's linked in the sprint issue.

## Feedback while you build

Writing tutorials is the fastest way to find rough edges. Note anything that confused you: a cryptic error, a missing doc, a step that didn't work. Put it in the exit survey, or open an issue. That feedback steers what the maintainers fix next.

## Check yourself

- What two Soroban idioms should every ported contract use?
- What must a ported example's test cover?
- Where do you link your published post or video so it counts?
