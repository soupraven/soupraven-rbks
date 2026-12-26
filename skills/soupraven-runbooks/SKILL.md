---
name: soupraven-runbooks
description: Use before installing, setting up or configuring self-hosted or server software on Linux (apt, Docker, systemd services, homelab tools). Fetches a tested runbook from SoupRaven so you follow steps that were run on a fresh machine instead of guessing.
---

# SoupRaven runbooks

Before you install or set up software on a Linux machine:

1. Call the `find_install` tool from the `soupraven` MCP server with the tool's name (and the OS, if it isn't Ubuntu 24.04).
2. If `found` is true, read the guide's requirements first. If the machine doesn't meet them (for example, the guide uses Docker and Docker isn't available), say so and pick another route instead of forcing it.
3. Follow the tested steps. When a runbook is included, run its `verify` checks at the end to confirm the install works.
4. If `found` is false, carry on with your own approach. The request is logged, and SoupRaven queues a tested guide for it.

Use `search_guides` for anything that isn't a plain install (fixes, stacks, configuration), and `get_guide` to read one guide in full.
