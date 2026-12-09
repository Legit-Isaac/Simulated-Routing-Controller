# Project 3: Routing, Convergence, and Observability

Project 3 implements a small routing-controller simulation. The controller receives topology changes, calculates shortest paths, builds forwarding tables, and publishes a complete new routing state.

## What the project does

The routing pipeline is:

```text
Topology event
    ↓
Update the network graph
    ↓
Run shortest-path calculations
    ↓
Build forwarding tables
    ↓
Publish one complete routing snapshot
    ↓
Record timing and audit information
```

For example, if a link fails, the project updates the topology and calculates alternate paths. A router can then forward traffic using the new next hops instead of continuing to use the failed link.

This project is a centralized simulation of routing behavior. It demonstrates routing, forwarding, convergence, coherent publication, and observability; it is not a complete implementation of OSPF, BGP, ARP, or IP packet transmission.

## Main responsibilities

### `RoutingController.handle(...)`

This method coordinates a topology update:

1. Accepts the event timestamp.
2. Initializes the graph or applies the topology change.
3. Captures one consistent topology snapshot.
4. Runs the supplied shortest-path algorithm for every router.
5. Builds a forwarding table for every router.
6. Publishes the new tables together as one forwarding snapshot.
7. Records computation and publication timestamps.
8. Returns an audit record describing the update.

The old forwarding state should remain visible until the entire replacement state has been computed. This prevents readers from observing a mixture of old and new routes.

### `ForwardingTableBuilder.build(...)`

This method converts one router's shortest-path result into forwarding entries.

Each destination receives an entry containing:

- the destination router;
- the total path cost;
- the first next hop;
- an indication of whether the destination is reachable.

The source router has a zero-cost local route. If a destination cannot be reached, its entry is marked unreachable. For a reachable destination, the builder follows predecessor information backward until it finds the first hop from the source.

## Important routing concepts

- **Routing** calculates paths from topology information.
- **Forwarding** uses the installed table to choose the next hop for packets.
- **Convergence** occurs when routers have installed routing state that matches the current topology.
- **Shortest-path computation** finds the least-cost route from each source to every destination.
- **Next hop** is the first router a packet should be sent to, not necessarily the final destination.
- **Forwarding snapshot** is a complete set of forwarding tables published as one consistent state.
- **Generation** identifies the published routing state and increases after a successful update.
- **Audit data** records when the topology event was accepted, when computation started and finished, and when the new state was published.

## Topology changes

The controller supports both initial setup and later changes, such as:

- adding a link;
- removing a link;
- changing a link cost;
- partitioning part of the network;
- restoring a failed link.

After a change, affected routes may use a different next hop, become more expensive, or become unreachable. A later recovery event should allow routes to return to the lower-cost path when that path is available again.

## Consistency and stale computations

The controller publishes only a completed route set. It should not replace individual destinations one at a time because a reader could see an invalid mixture, such as the new route to one destination combined with the old route to another.

Topology changes may arrive while a calculation is running. A computation based on an older topology snapshot can still be mathematically correct for that old snapshot but stale for the current network. Implementations should associate computed results with the topology version or generation they used and avoid publishing a result that no longer matches the latest topology.

## Testing

The project can be checked with the supplied Java and Python test tools:

```bash
javac cpe.java ForwardingTests.java
java ForwardingTests

python3 TopologySimulator.py
```

The exact compile or run command may depend on the course harness and the Java version installed on the machine. The tests should cover normal routing, link failures, partitions, recovery, rejected events, timestamp/audit behavior, and coherent forwarding snapshots.

## Expected behavior

A correct implementation should:

- calculate routes from the current topology;
- use the shortest path cost;
- select the correct first hop;
- represent unreachable destinations explicitly;
- handle large path costs without integer overflow;
- publish a complete forwarding state atomically or coherently;
- preserve the old state if an update is rejected;
- record meaningful event, computation, and publication times;
- avoid publishing results computed from stale topology data.

## Files

Typical project files include:

| File | Purpose |
| --- | --- |
| `cpe.java` | Routing controller, forwarding-table builder, graph model, and supporting classes |
| `ForwardingTests.java` | Java tests for forwarding-table behavior |
| `TopologySimulator.py` | Scenario-based tests for topology changes and convergence |
| `P3 Prompt.pdf` | Assignment requirements and constraints |
| `P3 Overview.pdf` | Project background and expected design |

## Summary

Project 3 models the part of a router that reacts to topology changes. It takes a network graph as input and produces consistent, observable forwarding tables as output. The central design goal is to ensure that routing updates are correct, complete, and published in a way that prevents partially updated forwarding state from being observed.
