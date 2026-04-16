# Thermal Grid

## Overview
The thermal grid represents the district heating and cooling network, including:

- nodes (connections)
- pipes
- substations
- energy centres

## Connections

### Object: `double_connections[]`

Connections define network nodes where pipes, substations, or energy centres are linked.

| Parameter | Type | Description |
|----------|------|------------|
| `name` | string | Connection identifier. |
| `P0` | array[number] | Node coordinates `[x, y, z]`. |

### Notes

- Connections are topological nodes of the network.
- They are used to connect pipes and components.
- Coordinates define the spatial position of the node.

## Pipes

### Object: `double_pipes[]`

Pipes define the physical links between nodes.

| Parameter | Type | Unit | Description |
|----------|------|------|------------|
| `name` | string | - | Pipe identifier. |
| `path` | array | - | Sequence of 3D points defining the pipe geometry. |
| `D_int` | number | mm | Internal diameter. |
| `thickness` | number | mm | Pipe wall thickness. |
| `ins_lambda` | number | W/(m·K) | Insulation conductivity. |
| `ins_delta` | number | mm | Insulation thickness. |
| `eps` | number | - | Roughness. |
| `K` | number | - | Minor loss coefficient. |

## Network topology

The network is built as a graph:

```text
Connections → Nodes
Pipes       → Edges
```

- Pipes connect nodes through their path definition.
- Substations and energy centres are attached to the network through node coordinates.

## Related objects

- [Substations](Substations)
- [Energy Centres](Energy-Centres)
