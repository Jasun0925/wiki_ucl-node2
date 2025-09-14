# JSON-RPC API

<cite>
**本文档中引用的文件**  
- [eth_endpoint.go](file://jsonrpc/eth_endpoint.go)
- [debug_endpoint.go](file://jsonrpc/debug_endpoint.go)
- [net_endpoint.go](file://jsonrpc/net_endpoint.go)
- [web3_endpoint.go](file://jsonrpc/web3_endpoint.go)
- [txpool_endpoint.go](file://jsonrpc/txpool_endpoint.go)
- [bridge_endpoint.go](file://jsonrpc/bridge_endpoint.go)
- [explorer_endpoint.go](file://jsonrpc/explorer_endpoint.go)
- [types.go](file://jsonrpc/types.go)
- [errors.go](file://jsonrpc/errors.go)
</cite>

## 目录
1. [简介](#简介)
2. [命名空间与核心方法](#命名空间与核心方法)
3. [eth_ 命名空间](#eth_-命名空间)
4. [net_ 命名空间](#net_-命名空间)
5. [web3_ 命名空间](#web3_-命名空间)
6. [txpool_ 命名空间](#txpool_-命名空间)
7. [debug_ 命名空间](#debug_-命名空间)
8. [bridge_ 命名空间](#bridge_-命名空间)
9. [explorer_ 命名空间](#explorer_-命名空间)
10. [WebSocket 订阅机制](#websocket-订阅机制)
11. [API 速率限制与批处理](#api-速率限制与批处理)

## 简介
ucl-node2 提供完整的 JSON-RPC 接口，支持 Ethereum 官方标准 API 及扩展功能。本参考文档详细描述 `eth_`、`net_`、`web3_`、`txpool_`、`debug_`、`bridge_` 和 `explorer_` 命名空间下的所有方法。每个方法均提供请求/响应示例、参数说明、返回值结构、错误码及使用示例。重点说明核心交易方法和事件订阅机制。

## 命名空间与核心方法
ucl-node2 实现以下 JSON-RPC 命名空间：

- `eth_`: 核心区块链交互，包括交易、区块、账户查询
- `net_`: 网络状态信息
- `web3_`: 客户端信息与哈希计算
- `txpool_`: 交易池状态查看
- `debug_`: 调试与交易追踪
- `bridge_`: 跨链桥接功能
- `explorer_`: 区块浏览器专用接口

**核心方法使用模式**：
- `eth_sendRawTransaction`: 发送已签名交易（替代 `eth_sendTransaction`）
- `eth_call`: 本地执行合约调用，不改变状态
- `eth_getLogs`: 查询事件日志，支持复杂过滤

## eth_ 命名空间

### eth_chainId
返回当前链ID。

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "eth_chainId",
  "params": [],
  "id": 1
}
```

**响应示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "0x1"
}
```

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_endpoint.go#L135-L140)

### eth_blockNumber
返回当前最新区块高度。

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "eth_blockNumber",
  "params": [],
  "id": 1
}
```

**响应示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "0x12345"
}
```

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_endpoint.go#L188-L198)

### eth_getBalance
查询指定地址在指定区块的余额。

**参数**：
- `address`: 地址（必填）
- `blockNumberOrHash`: 区块标识（可选，默认为最新区块）

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "eth_getBalance",
  "params": ["0x742d35Cc6634C0532925a3b8D4C701E559aCB6D5", "latest"],
  "id": 1
}
```

**响应示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "0x1234567890"
}
```

**可能的错误码**：
- `-32602`: 参数无效

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_endpoint.go#L558-L588)

### eth_getTransactionCount
查询账户在指定区块的nonce值。

**参数**：
- `address`: 地址（必填）
- `blockNumberOrHash`: 区块标识（可选）

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "eth_getTransactionCount",
  "params": ["0x742d35Cc6634C0532925a3b8D4C701E559aCB6D5", "latest"],
  "id": 1
}
```

**响应示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "0x1a"
}
```

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_endpoint.go#L590-L646)

### eth_getBlockByNumber
根据区块高度获取区块信息。

**参数**：
- `blockNumber`: 区块号（如 "latest", "earliest", "pending" 或具体数字）
- `fullTx`: 是否返回完整交易对象（false则返回交易哈希）

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "eth_getBlockByNumber",
  "params": ["latest", true],
  "id": 1
}
```

**响应示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "number": "0x12345",
    "hash": "0x...",
    "parentHash": "0x...",
    "nonce": "0x...",
    "logsBloom": "0x...",
    "transactions": [...]
  }
}
```

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_endpoint.go#L142-L176)

### eth_getTransactionByHash
根据交易哈希查询交易详情。

**参数**：
- `transactionHash`: 交易哈希

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "eth_getTransactionByHash",
  "params": ["0xabc123..."],
  "id": 1
}
```

**响应示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "hash": "0xabc123...",
    "nonce": "0x1a",
    "blockHash": "0x...",
    "blockNumber": "0x12345",
    "transactionIndex": "0x0",
    "from": "0x...",
    "to": "0x...",
    "value": "0x123",
    "gas": "0x5208",
    "gasPrice": "0x12a05f200",
    "input": "0x..."
  }
}
```

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_endpoint.go#L200-L274)

### eth_getTransactionReceipt
根据交易哈希查询交易回执。

**参数**：
- `transactionHash`: 交易哈希

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "eth_getTransactionReceipt",
  "params": ["0xabc123..."],
  "id": 1
}
```

**响应示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "transactionHash": "0xabc123...",
    "transactionIndex": "0x0",
    "blockHash": "0x...",
    "blockNumber": "0x12345",
    "from": "0x...",
    "to": "0x...",
    "cumulativeGasUsed": "0x12345",
    "gasUsed": "0x5208",
    "contractAddress": null,
    "logs": [...],
    "status": "0x1"
  }
}
```

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_endpoint.go#L276-L368)

### eth_sendRawTransaction
发送已签名的原始交易。

**参数**：
- `data`: 16进制编码的RLP序列化交易数据

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "eth_sendRawTransaction",
  "params": ["0xf86c..."],
  "id": 1
}
```

**响应示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "0xabc123..."
}
```

**注意**：`eth_sendTransaction` 方法不被支持，必须使用此方法。

**可能的错误码**：
- `-32602`: 交易解码失败
- `-32603`: 交易验证失败

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_endpoint.go#L178-L186)

### eth_call
在指定区块状态下执行合约调用（只读）。

**参数**：
- `transaction`: 交易对象（from, to, data, gas等）
- `blockNumberOrHash`: 区块标识
- `stateOverride`: 可选的状态覆盖

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "eth_call",
  "params": [
    {
      "from": "0x742d35Cc6634C0532925a3b8D4C701E559aCB6D5",
      "to": "0xContractAddress",
      "data": "0x..."
    },
    "latest"
  ],
  "id": 1
}
```

**响应示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "0x0000000000000000000000000000000000000000000000000000000000000001"
}
```

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_endpoint.go#L418-L556)

### eth_estimateGas
估算执行交易所需的gas量。

**参数**：
- `transaction`: 交易对象
- `blockNumber`: 可选的区块号

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "eth_estimateGas",
  "params": [
    {
      "from": "0x742d35Cc6634C0532925a3b8D4C701E559aCB6D5",
      "to": "0xContractAddress",
      "data": "0x..."
    }
  ],
  "id": 1
}
```

**响应示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "0x5208"
}
```

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_endpoint.go#L458-L556)

### eth_getLogs
根据过滤条件查询事件日志。

**参数**：
- `filter`: 过滤对象（address, topics, fromBlock, toBlock等）

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "eth_getLogs",
  "params": [
    {
      "fromBlock": "0x100",
      "toBlock": "latest",
      "address": "0xContractAddress",
      "topics": ["0xTopicHash"]
    }
  ],
  "id": 1
}
```

**响应示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [
    {
      "address": "0x...",
      "topics": ["0x...", "0x..."],
      "data": "0x...",
      "blockNumber": "0x123",
      "transactionHash": "0x...",
      "transactionIndex": "0x0",
      "blockHash": "0x...",
      "logIndex": "0x0",
      "removed": false
    }
  ]
}
```

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_endpoint.go#L557-L587)

### eth_gasPrice
返回建议的gas价格（当前实现返回0）。

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "eth_gasPrice",
  "params": [],
  "id": 1
}
```

**响应示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "0x0"
}
```

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_endpoint.go#L370-L386)

### eth_syncing
查询节点同步状态。

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "eth_syncing",
  "params": [],
  "id": 1
}
```

**响应示例（正在同步）**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "type": "fast",
    "startingBlock": "0x1",
    "currentBlock": "0x12345",
    "highestBlock": "0x67890"
  }
}
```

**响应示例（未同步）**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": false
}
```

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_endpoint.go#L142-L168)

## net_ 命名空间

### net_version
返回网络ID。

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "net_version",
  "params": [],
  "id": 1
}
```

**响应示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "1"
}
```

**Section sources**
- [net_endpoint.go](file://jsonrpc/net_endpoint.go#L18-L23)

### net_listening
返回节点是否处于监听状态（始终返回true）。

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "net_listening",
  "params": [],
  "id": 1
}
```

**响应示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": true
}
```

**Section sources**
- [net_endpoint.go](file://jsonrpc/net_endpoint.go#L25-L30)

### net_peerCount
返回当前连接的对等节点数量。

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "net_peerCount",
  "params": [],
  "id": 1
}
```

**响应示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "0x5"
}
```

**Section sources**
- [net_endpoint.go](file://jsonrpc/net_endpoint.go#L32-L39)

## web3_ 命名空间

### web3_clientVersion
返回客户端版本信息。

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "web3_clientVersion",
  "params": [],
  "id": 1
}
```

**响应示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "polygon-edge-53105/v1.1.0/linux-amd64/go1.20.0"
}
```

**Section sources**
- [web3_endpoint.go](file://jsonrpc/web3_endpoint.go#L28-L54)

### web3_sha3
返回Keccak-256哈希值。

**参数**：
- `data`: 16进制编码的数据

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "web3_sha3",
  "params": ["0x68656c6c6f20776f726c64"],
  "id": 1
}
```

**响应示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "0x47173285a8d7341e5e972fc677286384f802f8ef42a5ec5f03bbfa254cb01fad"
}
```

**Section sources**
- [web3_endpoint.go](file://jsonrpc/web3_endpoint.go#L56-L63)

## txpool_ 命名空间

### txpool_content
返回交易池中所有交易（包括pending和queued）。

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "txpool_content",
  "params": [],
  "id": 1
}
```

**响应示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "pending": {
      "0x742d35Cc6634C0532925a3b8D4C701E559aCB6D5": {
        "42": { "nonce": "0x2a", "gasPrice": "0x12a05f200", ... }
      }
    },
    "queued": {
      "0x742d35Cc6634C0532925a3b8D4C701E559aCB6D5": {
        "43": { "nonce": "0x2b", "gasPrice": "0x12a05f200", ... }
      }
    }
  }
}
```

**Section sources**
- [txpool_endpoint.go](file://jsonrpc/txpool_endpoint.go#L61-L91)

### txpool_inspect
返回交易池中交易的简要信息。

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "txpool_inspect",
  "params": [],
  "id": 1
}
```

**响应示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "pending": {
      "0x742d35Cc6634C0532925a3b8D4C701E559aCB6D5": {
        "42": "10000000000000000 wei + 21000 gas x 5000000000 wei"
      }
    },
    "queued": {},
    "currentCapacity": 4096,
    "maxCapacity": 4096
  }
}
```

**Section sources**
- [txpool_endpoint.go](file://jsonrpc/txpool_endpoint.go#L93-L127)

### txpool_status
返回交易池中pending和queued交易的数量。

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "txpool_status",
  "params": [],
  "id": 1
}
```

**响应示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "pending": "0xa",
    "queued": "0x0"
  }
}
```

**Section sources**
- [txpool_endpoint.go](file://jsonrpc/txpool_endpoint.go#L129-L159)

## debug_ 命名空间

### debug_traceBlockByNumber
根据区块号追踪区块内所有交易的执行过程。

**参数**：
- `blockNumber`: 区块号
- `config`: 追踪配置（可选）

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "debug_traceBlockByNumber",
  "params": ["0x12345", {"tracer": "callTracer"}],
  "id": 1
}
```

**响应示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [
    { "type": "CALL", "from": "0x...", "to": "0x...", "value": "0x0", "gas": "0x12345", ... },
    ...
  ]
}
```

**可能的错误码**：
- `-32602`: 参数无效
- `-32603`: 执行超时

**Section sources**
- [debug_endpoint.go](file://jsonrpc/debug_endpoint.go#L93-L107)

### debug_traceBlockByHash
根据区块哈希追踪区块内所有交易的执行过程。

**参数**：
- `blockHash`: 区块哈希
- `config`: 追踪配置（可选）

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "debug_traceBlockByHash",
  "params": ["0xabc123...", {"tracer": "callTracer"}],
  "id": 1
}
```

**Section sources**
- [debug_endpoint.go](file://jsonrpc/debug_endpoint.go#L109-L123)

### debug_traceTransaction
追踪指定交易的执行过程。

**参数**：
- `transactionHash`: 交易哈希
- `config`: 追踪配置（可选）

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "debug_traceTransaction",
  "params": ["0xabc123...", {"tracer": "callTracer"}],
  "id": 1
}
```

**Section sources**
- [debug_endpoint.go](file://jsonrpc/debug_endpoint.go#L125-L148)

### debug_traceCall
在指定区块状态下执行一次调用并追踪执行过程。

**参数**：
- `transaction`: 交易对象
- `blockNumberOrHash`: 区块标识
- `config`: 追踪配置（可选）

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "debug_traceCall",
  "params": [
    {
      "from": "0x742d35Cc6634C0532925a3b8D4C701E559aCB6D5",
      "to": "0xContractAddress",
      "data": "0x..."
    },
    "latest",
    {"tracer": "callTracer"}
  ],
  "id": 1
}
```

**Section sources**
- [debug_endpoint.go](file://jsonrpc/debug_endpoint.go#L150-L173)

## bridge_ 命名空间

### bridge_generateExitProof
为指定的退出事件生成证明。

**参数**：
- `exitID`: 退出事件ID

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "bridge_generateExitProof",
  "params": [42],
  "id": 1
}
```

**响应示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "exitID": "0x2a",
    "blockNumber": "0x12345",
    "proof": ["0x...", "0x..."]
  }
}
```

**Section sources**
- [bridge_endpoint.go](file://jsonrpc/bridge_endpoint.go#L18-L23)

### bridge_getStateSyncProof
获取状态同步证明。

**参数**：
- `stateSyncID`: 状态同步ID

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "bridge_getStateSyncProof",
  "params": [100],
  "id": 1
}
```

**Section sources**
- [bridge_endpoint.go](file://jsonrpc/bridge_endpoint.go#L25-L30)

## explorer_ 命名空间

### explorer_getBlockList
获取分页的区块列表。

**参数**：
- `page`: 页码（可选，默认1）
- `pageSize`: 每页数量（可选，默认10）

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "explorer_getBlockList",
  "params": [{"page": 1, "pageSize": 5}],
  "id": 1
}
```

**响应示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "code": "200",
    "message": "Success",
    "data": {
      "list": [
        { "blockNumber": "12345", "txn": 2, "timestamp": 1640995200 },
        ...
      ],
      "total": 1000
    }
  }
}
```

**Section sources**
- [explorer_endpoint.go](file://jsonrpc/explorer_endpoint.go#L28-L42)

### explorer_getBlockDetail
获取指定区块的详细信息。

**参数**：
- `blockNumber`: 区块号

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "explorer_getBlockDetail",
  "params": [{"blockNumber": "12345"}],
  "id": 1
}
```

**Section sources**
- [explorer_endpoint.go](file://jsonrpc/explorer_endpoint.go#L44-L60)

### explorer_getLineData
获取交易量时间序列数据。

**参数**：
- `type`: 数据类型（"day" 或 "hour"）

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "explorer_getLineData",
  "params": [{"type": "day"}],
  "id": 1
}
```

**Section sources**
- [explorer_endpoint.go](file://jsonrpc/explorer_endpoint.go#L62-L78)

### explorer_getTransactionList
获取分页的交易列表。

**参数**：
- `page`: 页码
- `pageSize`: 每页数量
- `from`: 发送方地址（可选）
- `to`: 接收方地址（可选）
- `hash`: 交易哈希（可选）

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "explorer_getTransactionList",
  "params": [{"page": 1, "pageSize": 10, "from": "0x..."}],
  "id": 1
}
```

**Section sources**
- [explorer_endpoint.go](file://jsonrpc/explorer_endpoint.go#L80-L104)

### explorer_getTransactionByHash
根据交易哈希获取交易详情（便捷方法）。

**参数**：
- `hash`: 交易哈希

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "explorer_getTransactionByHash",
  "params": ["0xabc123..."],
  "id": 1
}
```

**Section sources**
- [explorer_endpoint.go](file://jsonrpc/explorer_endpoint.go#L106-L128)

### explorer_getBlockTransactionCount
获取指定区块中的交易数量。

**参数**：
- `blockNumber`: 区块号

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "method": "explorer_getBlockTransactionCount",
  "params": ["12345"],
  "id": 1
}
```

**Section sources**
- [explorer_endpoint.go](file://jsonrpc/explorer_endpoint.go#L130-L162)

## WebSocket 订阅机制
ucl-node2 支持通过 WebSocket 订阅实时事件。

### 订阅建立
使用 `eth_subscribe` 方法建立订阅。

**请求示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "eth_subscribe",
  "params": ["newHeads"]
}
```

### 支持的订阅类型
- `newHeads`: 新区块头部
- `logs`: 事件日志
- `pendingTransactions`: 待处理交易

### 订阅管理
- **取消订阅**：使用 `eth_unsubscribe` 方法，传入订阅ID
- **订阅ID**：`eth_subscribe` 返回的字符串ID

**取消订阅示例**：
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "eth_unsubscribe",
  "params": ["0xabc123..."]
}
```

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_endpoint.go)
- [filter_manager.go](file://jsonrpc/filter_manager.go)

## API 速率限制与批处理
ucl-node2 实施API速率限制以保护节点资源。

### 速率限制策略
- **debug_ 命名空间**：受速率限制保护，防止资源耗尽
- **其他命名空间**：根据节点配置可能有限制
- **默认限制**：可通过配置调整

### 请求批处理
支持JSON-RPC 2.0批处理，允许单个请求中包含多个方法调用。

**批处理请求示例**：
```json
[
  {
    "jsonrpc": "2.0",
    "id": 1,
    "method": "eth_blockNumber",
    "params": []
  },
  {
    "jsonrpc": "2.0",
    "id": 2,
    "method": "net_peerCount",
    "params": []
  }
]
```

**批处理响应示例**：
```json
[
  {
    "jsonrpc": "2.0",
    "id": 1,
    "result": "0x12345"
  },
  {
    "jsonrpc": "2.0",
    "id": 2,
    "result": "0x5"
  }
]
```

**Section sources**
- [throttling.go](file://jsonrpc/throttling.go)
- [dispatcher.go](file://jsonrpc/dispatcher.go)