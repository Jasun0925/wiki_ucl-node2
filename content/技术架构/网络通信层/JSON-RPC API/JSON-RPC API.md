# JSON-RPC API

<cite>
**本文档引用的文件**
- [jsonrpc.go](file://jsonrpc/jsonrpc.go)
- [dispatcher.go](file://jsonrpc/dispatcher.go)
- [eth_endpoint.go](file://jsonrpc/eth_endpoint.go)
- [net_endpoint.go](file://jsonrpc/net_endpoint.go)
- [web3_endpoint.go](file://jsonrpc/web3_endpoint.go)
- [types.go](file://jsonrpc/types.go)
- [errors.go](file://jsonrpc/errors.go)
- [filter_manager.go](file://jsonrpc/filter_manager.go)
- [query.go](file://jsonrpc/query.go)
</cite>

## 目录
1. [简介](#简介)
2. [核心架构](#核心架构)
3. [请求分发机制](#请求分发机制)
4. [端点处理器实现](#端点处理器实现)
5. [内部组件交互](#内部组件交互)
6. [请求/响应示例](#请求响应示例)
7. [安全防护措施](#安全防护措施)
8. [错误处理与验证](#错误处理与验证)
9. [WebSocket与过滤器管理](#websocket与过滤器管理)
10. [结论](#结论)

## 简介

本文档全面文档化了基于 `jsonrpc/jsonrpc.go` 的 JSON-RPC 接口实现。该实现为区块链节点提供了标准的 JSON-RPC 2.0 接口，允许客户端通过 HTTP 或 WebSocket 协议与节点进行交互。系统的核心是请求分发器（dispatcher），它负责将不同命名空间（如 `eth`, `net`, `web3`）的 RPC 调用路由到相应的端点处理器。每个处理器（如 `eth_endpoint.go`）实现了特定功能，包括交易查询、区块获取和网络状态监控。本系统与内部组件（如交易池和区块链管理器）紧密集成，确保了请求的高效处理和响应。

**Section sources**
- [jsonrpc.go](file://jsonrpc/jsonrpc.go#L1-L347)

## 核心架构

JSON-RPC 子系统采用分层架构，由服务器、分发器和端点处理器组成。`JSONRPC` 结构体是顶层服务器，负责监听 HTTP 和 WebSocket 连接。它将接收到的请求体传递给 `Dispatcher`，后者根据方法名进行路由。`Dispatcher` 通过反射机制注册并调用各个端点（`Eth`, `Net`, `Web3` 等）的处理函数。这种设计实现了请求处理的解耦，使得添加新的命名空间和方法变得简单而灵活。

```mermaid
graph TB
subgraph "客户端"
Client[HTTP/WebSocket 客户端]
end
subgraph "JSON-RPC 服务器"
JSONRPC[JSONRPC]
Dispatcher[Dispatcher]
FilterManager[FilterManager]
end
subgraph "端点处理器"
Eth[Eth]
Net[Net]
Web3[Web3]
TxPool[TxPool]
Debug[Debug]
end
subgraph "内部组件"
Blockchain[区块链管理器]
TxPoolInternal[交易池]
StateDB[状态数据库]
end
Client --> JSONRPC
JSONRPC --> Dispatcher
Dispatcher --> Eth
Dispatcher --> Net
Dispatcher --> Web3
Dispatcher --> TxPool
Dispatcher --> FilterManager
Eth --> Blockchain
Eth --> TxPoolInternal
Eth --> StateDB
Net --> Blockchain
Web3 --> Blockchain
TxPool --> TxPoolInternal
```

**Diagram sources**
- [jsonrpc.go](file://jsonrpc/jsonrpc.go#L1-L347)
- [dispatcher.go](file://jsonrpc/dispatcher.go#L1-L588)

**Section sources**
- [jsonrpc.go](file://jsonrpc/jsonrpc.go#L1-L347)
- [dispatcher.go](file://jsonrpc/dispatcher.go#L1-L588)

## 请求分发机制

请求分发器（`Dispatcher`）是整个 JSON-RPC 系统的核心路由引擎。当 `JSONRPC` 服务器接收到一个请求时，它会调用 `Dispatcher.Handle` 方法。分发器首先解析请求体，提取出 `method` 字段（如 `eth_getBalance`）。然后，它使用 `getFnHandler` 方法将方法名按第一个下划线分割，得到命名空间（`eth`）和具体方法（`getBalance`）。分发器通过一个 `serviceMap` 映射来查找对应的 `serviceData`，该映射在 `registerEndpoints` 初始化时被填充。找到服务后，分发器再从 `funcMap` 中查找具体的方法处理函数 `funcData`。最后，分发器使用 Go 的反射机制调用该函数，并将结果封装成 JSON-RPC 响应。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant JSONRPC as "JSONRPC"
participant Dispatcher as "Dispatcher"
participant Eth as "Eth"
Client->>JSONRPC : POST / HTTP/1.1<br/>{"jsonrpc" : "2.0","method" : "eth_getBalance",...}
JSONRPC->>Dispatcher : Handle(reqBody)
Dispatcher->>Dispatcher : getFnHandler("eth_getBalance")
Dispatcher->>Dispatcher : 分割 : service="eth", method="getBalance"
Dispatcher->>Dispatcher : 查找 serviceMap["eth"]
Dispatcher->>Dispatcher : 查找 funcMap["getBalance"]
Dispatcher->>Eth : 通过反射调用 GetBalance(...)
Eth-->>Dispatcher : 返回余额
Dispatcher-->>JSONRPC : 返回响应字节
JSONRPC-->>Client : HTTP 200 OK<br/>{"jsonrpc" : "2.0","result" : "0x...",...}
```

**Diagram sources**
- [dispatcher.go](file://jsonrpc/dispatcher.go#L1-L588)

**Section sources**
- [dispatcher.go](file://jsonrpc/dispatcher.go#L1-L588)

## 端点处理器实现

### Eth 端点

`Eth` 端点是功能最丰富的处理器，实现了以太坊 JSON-RPC 规范中的大部分方法。它通过 `ethStore` 接口与区块链、交易池和状态数据库交互。关键方法包括：
- **`GetBalance`**: 查询账户余额。它首先根据 `BlockNumberOrHash` 参数获取指定区块的头，然后使用该区块的状态根从状态数据库中读取账户信息。
- **`SendRawTransaction`**: 发送原始交易。它将十六进制编码的交易数据反序列化为 `types.Transaction` 对象，然后将其提交到交易池。
- **`GetTransactionByHash`**: 根据哈希查询交易。它首先在交易池中查找待处理的交易，如果未找到，则通过 `ReadTxLookup` 在区块链中查找已打包的交易。
- **`EstimateGas`**: 估算交易所需的 Gas。它使用二分查找算法，在指定的 Gas 上限内找到能成功执行交易的最小 Gas 值。

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_endpoint.go#L1-L873)

### Net 端点

`Net` 端点提供与网络相关的状态信息。其实现非常简洁，主要依赖 `networkStore` 接口。
- **`Version`**: 返回网络 ID（即链 ID）。
- **`PeerCount`**: 返回当前连接的对等节点数量。

**Section sources**
- [net_endpoint.go](file://jsonrpc/net_endpoint.go#L1-L32)

### Web3 端点

`Web3` 端点提供客户端自身的信息。
- **`ClientVersion`**: 返回客户端的版本信息，格式为 `chainName/version/os-arch/goVersion`。
- **`Sha3`**: 计算 Keccak-256 哈希值。

**Section sources**
- [web3_endpoint.go](file://jsonrpc/web3_endpoint.go#L1-L45)

## 内部组件交互

JSON-RPC 处理器通过定义良好的接口与内部组件进行交互，确保了低耦合和高内聚。
- **与交易池交互**: `ethTxPoolStore` 接口允许 `Eth` 端点将新交易添加到池中（`AddTx`），查询待处理交易（`GetPendingTx`），以及获取账户的下一个 Nonce。
- **与区块链交互**: `ethBlockchainStore` 接口提供了获取区块头、区块体、交易收据和应用交易（`ApplyTxn`）的能力。`ApplyTxn` 方法对于 `eth_call` 和 `eth_estimateGas` 至关重要，因为它可以在不修改实际状态的情况下模拟交易执行。
- **与状态数据库交互**: `ethStateStore` 接口用于查询账户状态（`GetAccount`）、合约存储（`GetStorage`）和合约代码（`GetCode`）。
- **与过滤器管理器交互**: `Eth` 端点通过 `filterManager` 创建和管理日志、区块和待处理交易的过滤器。

```mermaid
classDiagram
class JSONRPCStore {
<<interface>>
}
class ethStore {
<<interface>>
}
class networkStore {
<<interface>>
}
class ethTxPoolStore {
<<interface>>
}
class ethStateStore {
<<interface>>
}
class ethBlockchainStore {
<<interface>>
}
class ethFilter {
<<interface>>
}
class Eth {
-logger hclog.Logger
-store ethStore
-chainID uint64
-filterManager *FilterManager
-priceLimit uint64
}
class Net {
-store networkStore
-chainID uint64
}
class Web3 {
-chainName string
}
class Dispatcher {
-logger hclog.Logger
-serviceMap map[string]*serviceData
-filterManager *FilterManager
-endpoints endpoints
-params *dispatcherParams
}
JSONRPCStore <|-- ethStore
JSONRPCStore <|-- networkStore
ethStore <|-- ethTxPoolStore
ethStore <|-- ethStateStore
ethStore <|-- ethBlockchainStore
ethStore <|-- ethFilter
ethStore <|-- gasprice.GasStore
Eth o-- ethStore : "使用"
Net o-- networkStore : "使用"
Dispatcher o-- ethStore : "通过 store"
Dispatcher o-- networkStore : "通过 store"
Dispatcher o-- ethTxPoolStore : "通过 store"
Dispatcher o-- ethStateStore : "通过 store"
Dispatcher o-- ethBlockchainStore : "通过 store"
Dispatcher o-- ethFilter : "通过 store"
Dispatcher o-- filterManager : "拥有"
Dispatcher o-- endpoints : "拥有"
```

**Diagram sources**
- [eth_endpoint.go](file://jsonrpc/eth_endpoint.go#L1-L873)
- [net_endpoint.go](file://jsonrpc/net_endpoint.go#L1-L32)
- [web3_endpoint.go](file://jsonrpc/web3_endpoint.go#L1-L45)
- [dispatcher.go](file://jsonrpc/dispatcher.go#L1-L588)

## 请求/响应示例

以下是一些常用 RPC 方法的请求和响应示例。

### eth_getBalance

**请求**:
```json
{
  "jsonrpc": "2.0",
  "method": "eth_getBalance",
  "params": ["0x742d35Cc6634C0532925a3b8D4C0cD11790F17Fc", "latest"],
  "id": 1
}
```

**响应**:
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "0x12a05f200"
}
```

### eth_sendRawTransaction

**请求**:
```json
{
  "jsonrpc": "2.0",
  "method": "eth_sendRawTransaction",
  "params": ["0xf86c808504a817c80082520894742d35cc6634c0532925a3b8d4c0cd11790f17fc880de0b6b3a76400008025a028efc26f9a989cf8d84d9a917336915654298498259875b34367889a5785a028efc26f9a989cf8d84d9a917336915654298498259875b34367889a5785"],
  "id": 2
}
```

**响应**:
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": "0xa4b9eb6c591f8989f39999999999999999999999999999999999999999999999"
}
```

### eth_blockNumber

**请求**:
```json
{
  "jsonrpc": "2.0",
  "method": "eth_blockNumber",
  "params": [],
  "id": 3
}
```

**响应**:
```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": "0x1b4"
}
```

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_endpoint.go#L1-L873)
- [types.go](file://jsonrpc/types.go#L1-L423)

## 安全防护措施

该 JSON-RPC 实现包含多项安全防护措施，以防止滥用和潜在的攻击。
- **速率限制**: `throttling.go` 文件实现了速率限制功能，可以限制来自单个 IP 地址的请求频率，防止 DDoS 攻击。
- **输入验证**: 系统对所有输入参数进行严格的验证。例如，`decodeToHex` 函数确保十六进制字符串格式正确，`GetNumericBlockNumber` 确保区块编号是有效的。`dispatcherParams` 中的 `jsonRPCBatchLengthLimit` 限制了批量请求的最大长度，防止资源耗尽。
- **权限控制**: 某些敏感方法（如 `eth_sendTransaction`）被明确拒绝，强制用户使用 `eth_sendRawTransaction`，这要求用户在外部管理自己的私钥，从而提高了安全性。
- **CORS 配置**: 服务器通过中间件配置了 CORS（跨域资源共享），默认允许所有来源的请求（`Access-Control-Allow-Origin: *`），这在生产环境中应根据需要进行限制。

**Section sources**
- [dispatcher.go](file://jsonrpc/dispatcher.go#L1-L588)
- [throttling.go](file://jsonrpc/throttling.go)
- [types.go](file://jsonrpc/types.go#L1-L423)

## 错误处理与验证

错误处理是 JSON-RPC 实现的关键部分。系统定义了 `Error` 接口和多种具体的错误类型，如 `invalidRequestError`, `invalidParamsError`, `methodNotFoundError` 和 `internalError`。这些错误类型都实现了 `ErrorCode()` 方法，返回符合 JSON-RPC 2.0 规范的标准错误码（如 -32600, -32602, -32601, -32603）。

在 `handleReq` 方法中，分发器捕获处理函数的返回值。如果第二个返回值（error）不为 nil，分发器会记录日志，并将错误信息封装到响应中。对于 `eth_call` 等方法，如果 EVM 执行过程中发生 `revert`，系统会尝试使用 `abi.UnpackRevertError` 解析出具体的错误信息，提供更有价值的调试信息。

**Section sources**
- [errors.go](file://jsonrpc/errors.go#L1-L105)
- [dispatcher.go](file://jsonrpc/dispatcher.go#L1-L588)
- [eth_endpoint.go](file://jsonrpc/eth_endpoint.go#L1-L873)

## WebSocket与过滤器管理

系统支持 WebSocket 连接，用于实现事件订阅功能（`eth_subscribe`）。`FilterManager` 是管理所有过滤器的核心组件。它通过 `blockStream` 和 `timeouts` 堆来高效地管理区块头和过滤器的超时。

当客户端通过 `eth_subscribe` 创建一个订阅时，`FilterManager` 会创建一个相应的过滤器（如 `blockFilter`, `logFilter`），并将其与 WebSocket 连接关联。`FilterManager.Run()` 启动一个工作循环，监听来自区块链和交易池的事件。当新事件发生时，`dispatchEvent` 会通知所有相关的过滤器，过滤器将更新存储在内部。对于 WebSocket 连接，更新会立即通过 `sendUpdates` 方法推送。对于轮询连接，客户端需要调用 `eth_getFilterChanges` 来获取自上次调用以来的更新。

```mermaid
flowchart TD
Start([客户端连接]) --> Subscribe["eth_subscribe('newHeads')"]
Subscribe --> CreateFilter["FilterManager.NewBlockFilter(ws)"]
CreateFilter --> AddToMap["filters[id] = blockFilter"]
AddToMap --> SetFilterID["ws.SetFilterID(id)"]
SetFilterID --> ListenEvents["FilterManager 监听区块链事件"]
ListenEvents --> NewBlock["收到新区块事件"]
NewBlock --> ProcessEvent["FilterManager.processBlockEvent()"]
ProcessEvent --> UpdateBlockStream["blockStream.push(header)"]
UpdateBlockStream --> NotifyFilter["blockFilter.takeBlockUpdates()"]
NotifyFilter --> SendWS["blockFilter.sendUpdates()"]
SendWS --> PushMessage["通过 WebSocket 推送消息"]
PushMessage --> End([客户端收到新区块通知])
ListenEvents --> Timeout["过滤器超时"]
Timeout --> RemoveFilter["FilterManager.removeFilterByID(id)"]
RemoveFilter --> Cleanup["从 filters 和 timeouts 中移除"]
Cleanup --> EndCleanup([过滤器被清理])
```

**Diagram sources**
- [filter_manager.go](file://jsonrpc/filter_manager.go#L1-L982)
- [dispatcher.go](file://jsonrpc/dispatcher.go#L1-L588)

**Section sources**
- [filter_manager.go](file://jsonrpc/filter_manager.go#L1-L982)
- [dispatcher.go](file://jsonrpc/dispatcher.go#L1-L588)

## 结论

本文档详细分析了 `ucl-node2` 项目中 JSON-RPC 接口的实现。该实现设计精良，通过分发器模式实现了请求的灵活路由，通过接口隔离了与内部组件的依赖，通过过滤器管理器支持了高效的事件订阅。系统具备完整的错误处理、输入验证和安全防护机制，能够稳定、安全地为外部客户端提供区块链数据查询和交互服务。其模块化的设计也为未来扩展新的 RPC 方法和命名空间提供了便利。