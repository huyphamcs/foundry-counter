# Foundry Counter

A simple Counter smart contract project built with Foundry, demonstrating basic contract deployment, testing, and interaction.

## About Foundry

**Foundry is a blazing fast, portable and modular toolkit for Ethereum application development written in Rust.**

Foundry consists of:

- **Forge**: Ethereum testing framework (like Truffle, Hardhat and DappTools).
- **Cast**: Swiss army knife for interacting with EVM smart contracts, sending transactions and getting chain data.
- **Anvil**: Local Ethereum node, akin to Ganache, Hardhat Network.
- **Chisel**: Fast, utilitarian, and verbose solidity REPL.

## Installation

The easiest way is to install foundryup:

```bash
curl -L https://foundry.paradigm.xyz | bash
```

Foundry up includes forge, cast, anvil, and chisel. What are they?

| Tool | What it enables |
| --- | --- |
| [**`forge`**](https://getfoundry.sh/forge/overview) | Build, test, debug, deploy and verify smart contracts |
| [**`anvil`**](https://getfoundry.sh/anvil/overview) | Run a local Ethereum development node with forking capabilities |
| [**`cast`**](https://getfoundry.sh/cast/overview) | Interact with contracts, send transactions, and retrieve chain data |
| [**`chisel`**](https://getfoundry.sh/chisel/overview) | Fast Solidity REPL for rapid prototyping and debugging |

## Getting Started

In this section, we learn how to create the project, how to deploy, and call the functions. Take the Counter contract as the example.

```bash
foundry init foundry-counter
cd foundry-counter
```

The project should look like this:

We consider 3 main folders: `script`, `src`, and `test`. In general, `src` is where we write the main logic of the contract, `test` is where we test our logic, and `script` is one of the methods to deploy. There are 2 kinds of deploying: via CLI and via scripts.

### The Counter Contract

```solidity
// SPDX-License-Identifier: UNLICENSED
pragma solidity ^0.8.13;

contract Counter {
    uint256 public number;

    function setNumber(uint256 newNumber) public {
        number = newNumber;
    }

    function increment() public {
        number++;
    }
}
```

## Usage

### Build

```bash
forge build
```

### Test

```bash
forge test
```

### Format

```bash
forge fmt
```

### Gas Snapshots

```bash
forge snapshot
```

### Anvil (Local Blockchain)

To deploy, as we know that, we have to deploy this contract on blockchain. So, we can deploy to Ethereum testnet (Sepolia is an example), or we can deploy to the local blockchain using anvil.

Let's start the local blockchain using anvil:

```bash
anvil
```

Assume that we take the account at index 0 to be the owner of this contract. The general format of the forge script command when we deploy:

```bash
forge script <SCRIPT_FILE_LOCATION> --rpc-url <RPC_URL> --private-key <YOUR_PRIVATE_KEY>
```

The contract address: `0x5FbDB2315678afecb367f032d93F642f64180aa3`

### Interacting with Contracts using Cast

Now let's call the transaction. 2 ways to call a function: `cast call` and `cast send`

| **Feature** | **`cast call`** | **`cast send`** |
| --- | --- | --- |
| **Purpose** | Read data from the blockchain; view state variables or return values. | Send a transaction to change the state of a smart contract. |
| **State Change** | No state change. | Modifies the state of the smart contract. |
| **Transaction Fee** | No gas fee is required because it doesn't change state. | A gas fee is required because it creates a transaction. |
| **Function Type** | Used for `view` or `pure` functions. | Used for functions that modify storage (e.g., `set`, `transfer`, `mint`). |
| **Example** | `cast call <contract_address> "number()"` to get the value of a `number()` function. | `cast send <contract_address> "setNumber(uint256)" 10` to change a variable. |

As the above definition, both functions will be used with `cast send` because they change something in the blockchain (in this situation is the global storage variable "number")

The general structure of the cast send command:

```bash
cast send <CONTRACT_ADDRESS> <FUNCTION_HEADER> <ARGS_LIST> --private-key <YOUR_PRIVATE_KEY>
```

So, in the local blockchain, to call the functions, we use this command:

```bash
# For the setNumber() command
cast send 0x5FbDB2315678afecb367f032d93F642f64180aa3 "setNumber(uint256)" 100 --private-key 0xdbda1821b80551c9d65939329250298aa3472ba22feea921c0cf5d620ea67b97
```

### Deploy to Testnet

- Sepolia RPC URL: https://0xrpc.io/sep (get more here: https://chainlist.org/chain/11155111)
- Etherscan API: Get it here: https://docs.etherscan.io/getting-an-api-key

First, create a `.env` file in the root level of the project. The `.env` example file:

```bash
SEPOLIA_RPC_URL=<your_rpc_url>
PRIVATE_KEY=<your_private_key>
ETHERSCAN_API_KEY=<your_etherscan_api_key>
```

Deploy:

```bash
forge script script/Counter.s.sol --rpc-url $SEPOLIA_RPC_URL --private-key $PRIVATE_KEY --broadcast --verify
```

The deployed contract on Sepolia testnet: `0x4709313Cb3E6C47b50DE5DaAF81B66AF9108298B`

Check out here: https://sepolia.etherscan.io/address/0x4709313cb3e6c47b50de5daaf81b66af9108298b#code

### Deploy (General)

```bash
forge script script/Counter.s.sol:CounterScript --rpc-url <your_rpc_url> --private-key <your_private_key>
```

### Cast

```bash
cast <subcommand>
```

### Help

```bash
forge --help
anvil --help
cast --help
```

## Project Structure

```
foundry-counter/
├── src/          # Source contracts
├── test/         # Test files
├── script/       # Deployment scripts
├── lib/          # Dependencies
└── out/          # Build artifacts
```

## Documentation

- [Foundry Book](https://book.getfoundry.sh/)
- [Foundry Documentation](https://getfoundry.sh/)

## License

UNLICENSED
