# Module 1: Soroban for Solidity developers

**Goal:** know what changes when a Solidity contract runs on Soroban instead of the EVM, and write one that compiles with Solang.

## 1. Host and guest

On the EVM, your contract is bytecode that runs inside the EVM interpreter. Everything, including storage and hashing, is an opcode.

On Soroban, your contract is a **Wasm module** (the *guest*). It runs inside the **Soroban host**, which owns everything important: storage, cryptography, authorization, events and calls to other contracts. The guest asks the host to do these things by calling **host functions**.

Values cross between guest and host as a **`Val`**, a 64-bit tagged value:

- **Small values** (`bool`, `u32`, `i32`, small integers, short symbols) fit inside the `Val` itself.
- **Everything else** (`u128`, `u256`, strings, bytes, vectors, maps, addresses) lives in the host. The guest only holds a **handle** to it.

This matters for you because a Solidity `string` or `uint256[]` on Soroban is a host object, and reading or changing it is a host call. Background: [Host and Guest](https://developers.stellar.org/docs/learn/fundamentals/contract-development/environment-concepts#host-and-guest).

## 2. What changes from the EVM

| On the EVM | On Soroban | In Solang |
| --- | --- | --- |
| Bytecode | Wasm module; public functions are Wasm exports | `solang compile --target soroban x.sol` writes `x.wasm` |
| ABI JSON | Contract spec inside the Wasm (`contractspecv0` section) | Generated for you; the Stellar CLI reads it |
| `msg.sender` checks | The host checks that an address authorized the call | `addr.requireAuth()`; `msg.sender` is not supported |
| Storage slots, live forever | 3 storage types, and entries expire unless their TTL is extended | `persistent` (default), `temporary`, `instance`; `extendTtl`, `extendInstanceTtl` |
| `payable`, `msg.value`, `.transfer` | No native coin inside contracts; tokens are contracts | Not supported |
| `new C()` | Upload the Wasm once, then deploy by its hash | `deployContract(wasm_hash, salt, ...args)` |
| Upgrades via proxies | The contract can replace its own Wasm | `updateCurrentContractWasm(new_wasm_hash)` |
| Events with up to 3 indexed topics | `indexed` fields become topics (max 4), the rest is data | `emit` works as in Solidity |
| Any integer width | Wire types are 32, 64, 128 and 256 bits | `uint8` etc. keep their width inside the contract and travel as the next wire width |
| Inline assembly, `selfdestruct` | No equivalent | Not supported |
| Long function names, many parameters | Function names are symbols of at most 32 characters | Keep public names short |

## 3. Authorization instead of `msg.sender`

EVM style:

```solidity
function set(uint256 value) public {
    require(msg.sender == owner, "Only owner");
    ...
}
```

Soroban style with Solang:

```solidity
contract auth {
    address public owner;
    uint64 public counter;

    constructor(address _owner) {
        owner = _owner;
    }

    function increment() public returns (uint64) {
        owner.requireAuth();          // the host checks owner's signature
        counter = counter + 1;
        return counter;
    }
}
```

`requireAuth()` asks the host to check that `owner` signed this call. Nobody "sends" a call in the EVM sense. The caller passes the addresses that must authorize, and the host verifies them.

Related builtins:

- `addr.requireAuthForArgs(...)` authorizes only a specific argument list.
- `auth.authAsCurrContract(...)` lets your contract authorize calls it makes to other contracts on its own behalf.
- **Custom accounts:** a contract with a `__check_auth(...)` function decides itself what counts as a valid signature. Examples: `simple_account.sol`, `multisig_1_of_n_account.sol`.

## 4. Storage types and TTL

Soroban storage entries have a **time to live** (TTL), measured in ledgers. When it runs out, the entry is no longer available until it is restored, and temporary entries are deleted. Contracts extend TTLs for data they need to keep alive.

```solidity
contract ttl_storage {
    uint64 public persistent pCount = 11;   // long-lived, restorable
    uint64 temporary tCount = 7;            // cheap, deleted when it expires
    uint64 instance iCount = 3;             // shares the contract instance's TTL

    function extend_persistent_ttl() public view returns (int64) {
        return pCount.extendTtl(1000, 5000);
    }

    function extendInstanceTtl() public view returns (int64) {
        return extendInstanceTtl(2000, 10000);
    }
}
```

A variable with no storage keyword is `persistent`. Use `instance` for small values every call needs (admin, config), `persistent` for user data, and `temporary` for things that can disappear (nonces, short-lived offers). Read more in [choosing the right storage](https://developers.stellar.org/docs/build/guides/storage/choosing-the-right-storage).

Solang lays out storage in its own way. It does not use EVM slot packing, and it does not copy the Rust SDK's layout. Don't assume a Rust contract can read a Solang contract's raw storage.

## 5. A full contract: the token

Open [`examples/soroban/token.sol`](https://github.com/hyperledger-solang/solang/blob/main/examples/soroban/token.sol). Look for these differences from an ERC-20:

- Balances are `int128`, as in Stellar's token interface.
- `transfer(from, to, amount)` takes `from` as an argument and calls `from.requireAuth()`. There is no `msg.sender`.
- `mint` checks `admin.requireAuth()`.

## Exercises

1. **Compile.** Run `solang compile --target soroban examples/soroban/token.sol` and confirm `token.wasm` appears.
2. **Deploy (optional).** With the Stellar CLI set up for testnet:

   ```bash
   stellar contract deploy --source-account alice --wasm token.wasm --network testnet \
     -- --_admin alice --_name SolangToken --_symbol SOLT --_decimals 18
   ```

3. **Port.** Take an Ownable-style EVM contract you know, replace every `msg.sender` check with `requireAuth()`, choose a storage type for each state variable, and compile it.
4. **Break it on purpose.** Add `msg.value`, `selfdestruct` or inline assembly. Did you get a clear error, or a crash? A crash is a Bug Finding report (Module 4).

## Check yourself

- Why does reading a `string` cost a host call on Soroban?
- What replaces `require(msg.sender == owner)`?
- Which storage type would you use for a contract's admin address, and why?
- What happens to a `temporary` entry when its TTL runs out?
