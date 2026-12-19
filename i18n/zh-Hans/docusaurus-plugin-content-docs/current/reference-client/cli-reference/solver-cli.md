---
sidebar_label: Solver
title: Solver CLI
slug: /reference-client/cli-reference/solver-cli
---

The Solver service accepts JSON-RPC over TLS on port 8667 by default (`solver.rpc_port` in `config.yaml`). HTTP endpoints are documented on [Solver RPC](/reference-client/rpc-reference/solver-rpc). From the shell, call `chia rpc solver <method> '<json>'` like other services (see [RPC overview](/reference-client/rpc-reference/rpc)).

Sources: [`chia/cmds/solver.py`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/cmds/solver.py), [`chia/cmds/solver_funcs.py`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/cmds/solver_funcs.py), [`chia/solver/solver_rpc_api.py`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/solver/solver_rpc_api.py).

## Reference

## `chia solver get_state`

Functionality: Return runtime state from the Solver service over the CLI helper (same data as `chia rpc solver get_state`).

Usage: `chia solver get_state [OPTIONS]`

Options:

| Short Command | Long Command        | Type    | Required | Description                                                                                                                                                                   |
| :------------ | :------------------ | :------ | :------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `-sp`         | `--solver-rpc-port` | INTEGER | False    | Set the port where the Solver is hosting the RPC interface. See `rpc_port` under `solver` in `config.yaml` (default 8667). |
| `-h`          | `--help`            | None    | False    | Show a help message and exit.                                                                                                                                 |

<details><summary>Example</summary>

````mdx-code-block
```bash
chia solver get_state
chia solver get_state -sp 8667
```
````

Response:

[`get_state`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/cmds/solver_funcs.py) prints the RPC client's response with `json.dumps(response, indent=2)`. The keys come from [`SolverRpcApi.get_state`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/solver/solver_rpc_api.py) plus the `success` flag the RPC server adds to every response:

````mdx-code-block
```json
{
  "started": true,
  "success": true
}
```
````

On failure (for example when the Solver is not running or the TLS connection fails) the command prints `Failed to get solver state: <error>` with the exception message instead of JSON.

</details>

The same data is available over raw RPC with `chia rpc solver get_state '{}'`; see [`get_state`](/reference-client/rpc-reference/solver-rpc#get_state) on the Solver RPC page and the Windows quoting notes on the [RPC overview](/reference-client/rpc-reference/rpc).

## Farmer integration

- CLI: [`chia farm connect-solver`](/reference-client/cli-reference/farmer-cli#chia-farm-connect-solver)
- RPC: `connect_to_solver` on [Farmer RPC](/reference-client/rpc-reference/farmer-rpc)
- Config: `chia configure --set-solver-peer` and `farmer.solver_peers` (see the configure section on the [CLI overview](/reference-client/cli-reference/cli))

## Related

- [CLI overview](/reference-client/cli-reference/cli)
- [Farmer CLI](/reference-client/cli-reference/farmer-cli)
- [Solver RPC](/reference-client/rpc-reference/solver-rpc)
- [RPC overview](/reference-client/rpc-reference/rpc)
