# cog-sandbox-mcp

**File tools for an AI agent, locked inside a container.**

An MCP server that gives an agent the usual coding tools (`read`, `write`, `edit`,
`glob`, `grep`) but only inside folders you have authorized. The container has no
network and doesn't run as root, so a confused agent can't reach the rest of your machine.

It can also talk to a [CogOS](https://github.com/myrgic/cogos) kernel, though today only
to read from it ([why](#cogos)).

## Install

You need Docker or Podman. The script builds the image and prints the entry to paste
into your MCP client's `mcp.json`. It doesn't change the client's settings.

```bash
git clone https://github.com/myrgic/cog-sandbox-mcp.git
cd cog-sandbox-mcp
./install/install.sh                      # or: --runtime podman
```

On Windows, use `install\install.ps1`. The entry looks like this
([examples](examples)):

```json
{
  "mcpServers": {
    "cog-sandbox": {
      "command": "docker",
      "args": [
        "run", "--rm", "-i", "--network=none",
        "-v", "/path/to/your/workspaces:/workspace:rw",
        "-e", "COG_SANDBOX_INITIAL_AUTH=my-project",
        "cog-sandbox-mcp:0.6.0"
      ]
    }
  }
}
```

`COG_SANDBOX_INITIAL_AUTH` names the folders, separated by colons, that the agent may
use from the start.

## Tools

| Group | Tools | When |
|---|---|---|
| Files | `read`, `write`, `edit`, `glob`, `grep`, `tree`, `list_directory` | always |
| Duplicates | `hash_file`, `find_duplicates`, `consolidate_duplicates` | always |
| Access | `list_authorized_paths`, `grant_path_access`, `revoke_path_access` | always |
| CogOS | 14 `cogos_*` tools, below | when `COG_OS_BASE_URL` is set |
| Seats | 4 `seat_*` tools, below | when `COG_SANDBOX_SEATS_ENABLED` is set |

### CogOS

> **Mostly not working against a current kernel.** The kernel now asks for a grant on
> most routes, and this bridge can't send one yet. `cogos_status`, `cogos_resolve`,
> `cogos_sessions_list` and `cogos_handoff_list_open` work. Registering a session,
> claiming a handoff and using a bus are refused with a 401. Until that is mended, connect
> your client to [the kernel's own MCP server](https://github.com/myrgic/cogos#connect-claude-code),
> which has sessions and handoffs of its own.

The tools call the kernel over HTTP from the server process, so they need a server with
network access, unlike the container above.

| Tools | What they do |
|---|---|
| `cogos_status` | Is the kernel there? |
| `cogos_emit`, `cogos_events_read` | Write to and read from an event bus. |
| `cogos_resolve` | Fetch what a `cog://` address points at. |
| `cogos_session_register`, `cogos_session_heartbeat`, `cogos_session_end`, `cogos_sessions_list` | Say who is working, and see who else is. |
| `cogos_handoff_offer`, `cogos_handoff_list_open`, `cogos_handoff_claim`, `cogos_handoff_complete` | Offer a task to another session, or take one over. |
| `cogos_channel_join`, `cogos_channel_leave` | Join a text or voice channel. |

[The handoff protocol](docs/HANDOFF_PROTOCOL.md) and
[the bridge's conventions](docs/BRIDGE_PATTERN.md) have the details.

### Seats

A seat is a separate Claude Code with its own home folder, keychain and sign-in, running
in tmux, for trying something without touching your own. `seat_create`, `seat_list`,
`seat_status` and `seat_destroy` manage them.

These run on the host, not in the container, and `seat_create` works on macOS only.
Creating a seat never copies a credential: you attach to it and run `/login` yourself.
Check the banner afterwards: pick your subscription, not a Console account that bills by
use.
Destroying one deletes its home folder and keychain.

## One server for several sessions

By default each client starts its own server over stdio. To share one over HTTP, run it
on the host. The tools still keep to the authorized folders, but there is no container
around them:

```bash
export COG_SANDBOX_ROOT=~/workspaces COG_SANDBOX_INITIAL_AUTH=my-project
MCP_TRANSPORT=http uv run python -m cog_sandbox_mcp
# listening at http://127.0.0.1:7823/mcp
```

## Settings

| Variable | Default | Purpose |
|---|---|---|
| `COG_SANDBOX_ROOT` | `/workspace` in the image | The folder that holds the workspaces |
| `COG_SANDBOX_INITIAL_AUTH` | none, required | Workspaces authorized from the start, separated by colons |
| `COG_OS_BASE_URL` | none | Kernel address; turns on the CogOS tools |
| `COG_SANDBOX_SEATS_ENABLED` | off | Turns on the seat tools |
| `COG_SANDBOX_SEATS_ROOT` | `cog-sandbox-seats`, beside the root | Where seats live |
| `MCP_TRANSPORT` | `stdio` | `http` for one shared server |
| `MCP_HTTP_HOST`, `MCP_HTTP_PORT`, `MCP_HTTP_PATH` | `127.0.0.1`, `7823`, `/mcp` | Where it listens |

## Working on it

```bash
uv run --extra dev --extra evals pytest
```

[CONTRIBUTING.md](CONTRIBUTING.md) · [CHANGELOG.md](CHANGELOG.md)

## License

[MIT](LICENSE)
