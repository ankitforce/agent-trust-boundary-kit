# Trust Boundary Map

The trust boundary around an agent includes every system that can be influenced by the agent and later trusted by something else.

## Layers

1. Model and prompt
2. Agent runtime and tool harness
3. Workspace files
4. Host tools and local daemons
5. Connected apps and APIs
6. Memory and logs
7. Human approval surface
8. Production systems

## Core Question

For every agent output or write, ask: which system will trust this later, and with what privilege?

## Common Boundary Bridges

- Git configuration, hooks, and metadata
- IDE task files and extensions
- Package-manager scripts
- Virtual environments
- Docker socket and local daemons
- Browser-authenticated sessions
- Calendar and email integrations
- Memory records that become future instructions

## Control Pattern

Inventory writes, identify trusted readers, classify side effects, gate risky invocations, log execution, and patch policy after incidents.
