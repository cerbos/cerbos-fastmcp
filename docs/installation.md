# Installation

cerbos-fastmcp targets Python 3.11+ and FastMCP 4.x (`fastmcp>=4.2,<5`). Install it
alongside your [FastMCP](https://gofastmcp.com/) server:

```bash
pip install cerbos-fastmcp
```

or, with [`uv`](https://github.com/astral-sh/uv):

```bash
uv pip install cerbos-fastmcp
```

The package pulls in the Cerbos Python SDK and FastMCP as dependencies. Make
sure a Cerbos PDP (self-hosted or managed) is reachable over gRPC when the
middleware runs.

For local workflows you will also need the Cerbos CLI so you can launch a PDP
next to your FastMCP server. Follow the installation guide in the
[Cerbos documentation](https://docs.cerbos.dev).

## Compatibility

| cerbos-fastmcp | FastMCP      |
| -------------- | ------------ |
| 0.2.x          | `>=4.2,<5`   |
| 0.1.x          | 2.x          |

FastMCP 4 moved its tool classes and adopted MCP Python SDK v2, so 0.1.x fails to
import with FastMCP 4 (`ModuleNotFoundError: No module named 'fastmcp.tools.tool'`).
Upgrade to 0.2.x, or pin `fastmcp<3` if you need to stay on 0.1.x.
