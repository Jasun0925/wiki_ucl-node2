# net_ 命名空间

<cite>
**本文档中引用的文件**  
- [net_endpoint.go](file://jsonrpc/net_endpoint.go)
- [server.go](file://network/server.go)
- [chain.go](file://chain/chain.go)
</cite>

## 目录
1. [简介](#简介)
2. [核心功能分析](#核心功能分析)
3. [net_version 方法详解](#net_version-方法详解)
4. [net_listening 方法详解](#net_listening-方法详解)
5. [net_peerCount 方法详解](#net_peercount-方法详解)
6. [网络服务启动逻辑关联](#网络服务启动逻辑关联)
7. [诊断与拓扑发现用途](#诊断与拓扑发现用途)

## 简介
`net_` 命名空间提供了一组用于查询节点网络层信息的 JSON-RPC 接口，主要包括 `net_version`、`net_listening` 和 `net_peerCount` 三个核心方法。这些方法允许外部客户端诊断节点的网络连接状态、获取网络标识信息，并了解当前的对等节点连接情况。该命名空间通过与底层 P2P 网络模块交互来获取实时的网络状态。

## 核心功能分析
`net_` 命名空间的功能由 `jsonrpc/net_endpoint.go` 文件中的 `Net` 结构体实现。它通过依赖注入的方式接收一个 `networkStore` 接口和一个 `chainID`，从而能够查询网络连接数和链的标识信息。其主要功能包括返回当前网络 ID、报告节点监听状态以及统计已连接的对等节点数量。

**Section sources**
- [net_endpoint.go](file://jsonrpc/net_endpoint.go#L4-L31)

## net_version 方法详解
`net_version` 方法返回当前区块链网络的唯一标识符（ID）。该方法的实现直接返回在 `Net` 结构体初始化时注入的 `chainID` 字段值，并将其转换为十进制字符串格式。

此 `chainID` 的来源与 `chain/chain.go` 文件中定义的 `Chain` 结构体紧密相关。`Chain` 结构体代表了整个区块链的配置，其中包含了 `Genesis`（创世块）和 `Params`（参数）等关键信息。`chainID` 通常是在节点启动时，根据加载的创世配置文件（如 `genesis.json`）中的网络参数确定的，是区分不同区块链网络（如主网、测试网）的核心依据。

```mermaid
flowchart TD
A["net_version()"] --> B["返回 chainID"]
B --> C["chainID 来自 Chain 配置"]
C --> D["Chain 结构体 (chain.go)"]
D --> E["Genesis 配置"]
E --> F["创世配置文件"]
```

**Diagram sources**
- [net_endpoint.go](file://jsonrpc/net_endpoint.go#L13-L16)
- [chain.go](file://chain/chain.go#L18-L24)

**Section sources**
- [net_endpoint.go](file://jsonrpc/net_endpoint.go#L13-L16)
- [chain.go](file://chain/chain.go#L18-L24)

## net_listening 方法详解
`net_listening` 方法用于指示客户端是否正在主动监听来自其他节点的网络连接。在当前实现中，该方法**始终返回 `true`**。

这表明该节点默认被视为一个监听节点。其监听状态的判断逻辑与 `network/server.go` 中的 `Server` 结构体实例密切相关。当 `Server.Start()` 方法被调用时，它会初始化 libp2p 主机并绑定到指定的网络地址（如 `/ip4/0.0.0.0/tcp/1478`），此时节点即开始监听。因此，只要网络服务成功启动，`net_listening` 就会返回 `true`，反映了服务实例的运行状态。

**Section sources**
- [net_endpoint.go](file://jsonrpc/net_endpoint.go#L19-L22)
- [server.go](file://network/server.go#L118-L134)

## net_peerCount 方法详解
`net_peerCount` 方法返回当前已连接到该节点的对等节点数量。该方法通过调用其依赖的 `networkStore` 的 `GetPeers()` 方法来获取连接数，并将结果转换为 `uint64` 格式返回。

`GetPeers()` 方法的具体实现位于 `network/server.go` 文件中。`Server` 结构体维护了一个名为 `peers` 的映射（map），该映射存储了所有已建立连接的对等节点信息。`Peers()` 方法会返回这个映射的副本，而 `numPeers()` 方法则直接返回映射的长度，即当前的连接数。`net_peerCount` 正是通过调用 `numPeers()` 来获取准确的对等节点计数。

```mermaid
classDiagram
class Net {
+Version() interface{}, error
+Listening() interface{}, error
+PeerCount() interface{}, error
}
class networkStore {
<<interface>>
+GetPeers() int
}
class Server {
-peers map[peer.ID]*PeerConnInfo
+Peers() []*PeerConnInfo
+numPeers() int64
}
Net --> networkStore : "依赖"
networkStore <|.. Server : "实现"
```

**Diagram sources**
- [net_endpoint.go](file://jsonrpc/net_endpoint.go#L25-L31)
- [server.go](file://network/server.go#L263-L277)

**Section sources**
- [net_endpoint.go](file://jsonrpc/net_endpoint.go#L25-L31)
- [server.go](file://network/server.go#L263-L277)

## 网络服务启动逻辑关联
`net_` 命名空间的功能与 `network/server.go` 中的网络服务启动逻辑紧密集成。`Server` 结构体是 P2P 网络的核心，它在 `Start()` 方法中完成以下关键初始化：
1.  **地址绑定**：根据配置创建并绑定到监听地址。
2.  **身份设置**：生成或加载节点的加密密钥对，形成唯一的节点标识（Peer ID）。
3.  **发现服务**：如果未禁用发现功能，会初始化 `DiscoveryService`，用于在分布式网络中查找和连接其他节点。
4.  **拨号循环**：启动 `runDial()` 协程，持续监控可用的连接槽位，并从拨号队列中取出任务，主动连接其他节点。

`net_listening` 和 `net_peerCount` 的状态直接反映了 `Server` 实例的运行状况。`net_listening` 对应服务的监听状态，而 `net_peerCount` 则是 `Server.peers` 映射的实时快照。

**Section sources**
- [server.go](file://network/server.go#L118-L174)

## 诊断与拓扑发现用途
`net_` 命名空间在诊断节点网络可达性和进行拓扑发现方面具有重要作用：
- **网络可达性诊断**：通过调用 `net_listening` 可以快速确认节点的网络服务是否已成功启动并对外提供服务。如果返回 `false`（在更完善的实现中），则表明节点可能因端口冲突或防火墙问题而无法监听。
- **连接健康度检查**：`net_peerCount` 提供了节点网络连接健康度的直接指标。一个健康的节点应该连接到一定数量的对等节点。如果 `peerCount` 为 0 或过低，可能意味着节点被网络隔离，或者其配置的引导节点（bootnodes）不可用。
- **网络标识验证**：`net_version` 允许客户端验证其连接的节点是否属于预期的区块链网络。这对于防止连接到错误的测试网或恶意网络至关重要。

这些方法共同构成了一个基础的网络诊断工具集，帮助运维人员和开发者监控节点的网络状态，确保其能够正常地参与 P2P 网络的通信和共识。

**Section sources**
- [net_endpoint.go](file://jsonrpc/net_endpoint.go)
- [server.go](file://network/server.go)