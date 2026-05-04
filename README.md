# shared-agentic-layer

Core orchestration, memory, and communication primitives for the SOVEREIGN agent mesh.

## Components

- `orchestrator.py` — SwarmOrchestrator for broadcast/delegate/collect patterns
- `memory.py` — SQLite-backed agent memory (ephemeral + persistent)

## Install

```bash
pip install -e .
```

## Quick Start

```python
from shared_agentic_layer.orchestrator import SwarmOrchestrator
import asyncio

orch = SwarmOrchestrator()
orch.register_agent("alpha", ["recon", "exploit"])
orch.register_handler("recon", lambda p: f"scanning {p.get('target')}")

async def main():
    results = await orch.broadcast("recon", {"target": "10.0.0.1"})
    print(results)

asyncio.run(main())
```
