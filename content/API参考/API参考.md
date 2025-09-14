# API参考

<cite>
**本文档中引用的文件**  
- [eth_endpoint.go](file://jsonrpc/eth_endpoint.go)
- [net_endpoint.go](file://jsonrpc/net_endpoint.go)
- [web3_endpoint.go](file://jsonrpc/web3_endpoint.go)
- [debug_endpoint.go](file://jsonrpc/debug_endpoint.go)
- [bridge_endpoint.go](file://jsonrpc/bridge_endpoint.go)
- [types.go](file://jsonrpc/types.go)
- [errors.go](file://jsonrpc/errors.go)
- [system.proto](file://server/proto/system.proto)
- [ibft_operator.proto](file://consensus/ibft/proto/ibft_operator.proto)
</cite>

## 目录
1. [简介](#简介)
2. [JSON-RPC API](#json-rpc-api)
3. [WebSocket订阅机制](#websocket订阅机制)
4. [gRPC服务接口](#grpc服务接口)
5. [调用示例](#调用示例)
6. [API版本控制与向后兼容性](#api版本控制与向后兼容性)

## 简介
ucl-node2 提供了全面的外部接口，支持通过 JSON-RPC 和 gRPC 进行交互。本 API 参考文档详细描述了所有公开暴露的接口，包括以太坊兼容的 JSON-RPC 方法、WebSocket 实时订阅机制以及基于 Protobuf 定义的 gRPC 服务。开发者可以利用这些接口查询区块链状态、发送交易、监听事件、调试执行过程，并与共识层和系统服务进行交互。

## JSON-RPC API

ucl-node2 实现了以太坊标准的 JSON-RPC 接口，兼容大部分 `eth_*`、`net_*`、`web3_*` 和 `debug_*` 方法，同时扩展了特定功能如桥接支持。

### eth\_ 命名空间

#### eth_blockNumber
获取当前链的最新区块高度。

- **请求格式**: `{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}`
- **参数类型**: 无
- **返回值结构**: `argUint64` (十六进制字符串表示的区块号)
- **错误码**: 
  - `-32603`: 内部错误

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_endpoint.go#L138-L145)

#### eth_sendRawTransaction
发送已签名的原始交易。

- **请求格式**: `{"jsonrpc":"2.0","method":"eth_sendRawTransaction","params":["0x..."],"id":1}`
- **参数类型**: `argBytes` (RLP 编码的交易十六进制字符串)
- **返回值结构**: `string` (交易哈希)
- **错误码**: 
  - `-32602`: 参数无效
  - `-32603`: 内部错误

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_sendRawTransaction#L147-L162)

#### eth_getTransactionByHash
根据交易哈希查询交易详情。

- **请求格式**: `{"jsonrpc":"2.0","method":"eth_getTransactionByHash","params":["0x..."],"id":1}`
- **参数类型**: `types.Hash` (交易哈希)
- **返回值结构**: `transaction` 对象，包含 `nonce`, `gasPrice`, `gas`, `to`, `value`, `input`, `v`, `r`, `s`, `hash`, `from`, `blockHash`, `blockNumber`, `transactionIndex` 等字段。
- **错误码**: 
  - `-32603`: 内部错误

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_getTransactionByHash#L164-L230)

#### eth_getTransactionReceipt
根据交易哈希查询交易回执。

- **请求格式**: `{"jsonrpc":"2.0","method":"eth_getTransactionReceipt","params":["0x..."],"id":1}`
- **参数类型**: `types.Hash` (交易哈希)
- **返回值结构**: `receipt` 对象，包含 `root`, `cumulativeGasUsed`, `logsBloom`, `logs`, `status`, `transactionHash`, `transactionIndex`, `blockHash`, `blockNumber`, `gasUsed`, `contractAddress` 等字段。
- **错误码**: 
  - `-32603`: 内部错误

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_getTransactionReceipt#L232-L298)

#### eth_getBalance
查询指定地址在特定区块时的余额。

- **请求格式**: `{"jsonrpc":"2.0","method":"eth_getBalance","params":["0x...","latest"],"id":1}`
- **参数类型**: `address` (地址), `BlockNumberOrHash` (区块标识)
- **返回值结构**: `argBig` (十六进制字符串表示的余额)
- **错误码**: 
  - `-32602`: 参数无效
  - `-32603`: 内部错误

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_getBalance#L388-L407)

#### eth_getTransactionCount
查询指定地址在特定区块时的 nonce 值。

- **请求格式**: `{"jsonrpc":"2.0","method":"eth_getTransactionCount","params":["0x...","latest"],"id":1}`
- **参数类型**: `address` (地址), `BlockNumberOrHash` (区块标识)
- **返回值结构**: `argUint64` (十六进制字符串表示的 nonce)
- **错误码**: 
  - `-32602`: 参数无效
  - `-32603`: 内部错误

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_getTransactionCount#L409-L441)

#### eth_call
在指定区块状态下执行一个本地调用（不改变状态）。

- **请求格式**: `{"jsonrpc":"2.0","method":"eth_call","params":[{"to":"0x...","data":"0x..."},"latest"],"id":1}`
- **参数类型**: `txnArgs` (交易参数), `BlockNumberOrHash` (区块标识), `stateOverride` (可选的状态覆盖)
- **返回值结构**: `argBytes` (调用返回的数据)
- **错误码**: 
  - `-32602`: 参数无效
  - `-32603`: 执行失败或内部错误

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_call#L328-L374)

#### eth_estimateGas
估算执行一笔交易所需的 gas。

- **请求格式**: `{"jsonrpc":"2.0","method":"eth_estimateGas","params":[{"to":"0x...","data":"0x..."}],"id":1}`
- **参数类型**: `txnArgs` (交易参数), `BlockNumber` (可选的区块号)
- **返回值结构**: `argUint64` (估算的 gas 上限)
- **错误码**: 
  - `-32602`: 参数无效
  - `-32603`: 执行失败或内部错误

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_estimateGas#L376-L592)

#### eth_gasPrice
获取建议的 gas 价格。

- **请求格式**: `{"jsonrpc":"2.0","method":"eth_gasPrice","params":[],"id":1}`
- **参数类型**: 无
- **返回值结构**: `argUint64` (当前 gas 价格，ucl-node2 中固定返回 0)
- **错误码**: 
  - `-32603`: 内部错误

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_gasPrice#L310-L317)

#### eth_getBlockByNumber / eth_getBlockByHash
根据区块号或哈希查询区块信息。

- **请求格式**: `{"jsonrpc":"2.0","method":"eth_getBlockByNumber","params":["0x1",true],"id":1}`
- **参数类型**: `BlockNumber` 或 `types.Hash`, `bool` (是否返回完整交易)
- **返回值结构**: `block` 对象，包含 `parentHash`, `miner`, `stateRoot`, `transactionsRoot`, `receiptsRoot`, `number`, `gasLimit`, `gasUsed`, `timestamp`, `transactions` (交易列表或哈希列表) 等字段。
- **错误码**: 
  - `-32602`: 参数无效
  - `-32603`: 内部错误

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_getBlockByNumber#L104-L122)
- [eth_endpoint.go](file://jsonrpc/eth_getBlockByHash#L124-L136)

#### eth_getLogs
根据过滤条件查询日志。

- **请求格式**: `{"jsonrpc":"2.0","method":"eth_getLogs","params":[{"address":"0x...","topics":["0x..."]}],"id":1}`
- **参数类型**: `LogQuery` (包含 address, topics, fromBlock, toBlock 等字段)
- **返回值结构**: `[]*Log` (日志条目数组)
- **错误码**: 
  - `-32602`: 参数无效
  - `-32603`: 内部错误

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_getLogs#L380-L386)

#### eth_chainId
获取链的 ID。

- **请求格式**: `{"jsonrpc":"2.0","method":"eth_chainId","params":[],"id":1}`
- **参数类型**: 无
- **返回值结构**: `argUint64` (链 ID)
- **错误码**: 无

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_chainId#L90-L93)

#### eth_syncing
查询节点同步状态。

- **请求格式**: `{"jsonrpc":"2.0","method":"eth_syncing","params":[],"id":1}`
- **参数类型**: 无
- **返回值结构**: `false` (未同步) 或 `progression` 对象 (同步中)
- **错误码**: 无

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_syncing#L95-L102)

### net\_ 命名空间

#### net_version
获取网络 ID。

- **请求格式**: `{"jsonrpc":"2.0","method":"net_version","params":[],"id":1}`
- **参数类型**: 无
- **返回值结构**: `string` (网络 ID)
- **错误码**: 无

**Section sources**
- [net_endpoint.go](file://jsonrpc/net_version#L18-L21)

#### net_peerCount
获取当前连接的对等节点数量。

- **请求格式**: `{"jsonrpc":"2.0","method":"net_peerCount","params":[],"id":1}`
- **参数类型**: 无
- **返回值结构**: `argUint64` (节点数量)
- **错误码**: 无

**Section sources**
- [net_endpoint.go](file://jsonrpc/net_peerCount#L28-L31)

#### net_listening
检查节点是否正在监听网络连接。

- **请求格式**: `{"jsonrpc":"2.0","method":"net_listening","params":[],"id":1}`
- **参数类型**: 无
- **返回值结构**: `true`
- **错误码**: 无

**Section sources**
- [net_endpoint.go](file://jsonrpc/net_listening#L23-L26)

### web3\_ 命名空间

#### web3_clientVersion
获取客户端版本信息。

- **请求格式**: `{"jsonrpc":"2.0","method":"web3_clientVersion","params":[],"id":1}`
- **参数类型**: 无
- **返回值结构**: `string` (客户端版本字符串)
- **错误码**: 无

**Section sources**
- [web3_endpoint.go](file://jsonrpc/web3_clientVersion#L27-L44)

#### web3_sha3
计算 Keccak-256 哈希。

- **请求格式**: `{"jsonrpc":"2.0","method":"web3_sha3","params":["0x68656c6c6f"],"id":1}`
- **参数类型**: `argBytes` (输入数据)
- **返回值结构**: `argBytes` (Keccak-256 哈希值)
- **错误码**: 无

**Section sources**
- [web3_endpoint.go](file://jsonrpc/web3_sha3#L46-L50)

### debug\_ 命名空间

#### debug_traceBlockByNumber / debug_traceBlockByHash
对指定区块内的所有交易进行追踪。

- **请求格式**: `{"jsonrpc":"2.0","method":"debug_traceBlockByNumber","params":["0x1",{}],"id":1}`
- **参数类型**: `BlockNumber` 或 `types.Hash`, `TraceConfig` (追踪配置)
- **返回值结构**: `[]interface{}` (每个交易的追踪结果数组)
- **错误码**: 
  - `-32602`: 参数无效
  - `-32603`: 内部错误或执行超时
  - `genesis is not traceable`: 无法追踪创世区块

**Section sources**
- [debug_endpoint.go](file://jsonrpc/debug_traceBlockByNumber#L75-L87)
- [debug_endpoint.go](file://jsonrpc/debug_traceBlockByHash#L89-L101)

#### debug_traceTransaction
对指定交易进行追踪。

- **请求格式**: `{"jsonrpc":"2.0","method":"debug_traceTransaction","params":["0x...",{}],"id":1}`
- **参数类型**: `types.Hash` (交易哈希), `TraceConfig` (追踪配置)
- **返回值结构**: `interface{}` (追踪结果)
- **错误码**: 
  - `-32602`: 参数无效
  - `-32603`: 内部错误或执行超时
  - `genesis is not traceable`: 无法追踪创世区块

**Section sources**
- [debug_endpoint.go](file://jsonrpc/debug_traceTransaction#L103-L123)

#### debug_traceCall
在指定区块状态下执行一次本地调用并进行追踪。

- **请求格式**: `{"jsonrpc":"2.0","method":"debug_traceCall","params":[{"to":"0x...","data":"0x..."},"latest",{}],"id":1}`
- **参数类型**: `txnArgs` (调用参数), `BlockNumberOrHash` (区块标识), `TraceConfig` (追踪配置)
- **返回值结构**: `interface{}` (追踪结果)
- **错误码**: 
  - `-32602`: 参数无效
  - `-32603`: 内部错误或执行超时

**Section sources**
- [debug_endpoint.go](file://jsonrpc/debug_traceCall#L125-L148)

### bridge\_ 命名空间

#### bridge_generateExitProof
为指定的退出事件生成证明。

- **请求格式**: `{"jsonrpc":"2.0","method":"bridge_generateExitProof","params":["0x1"],"id":1}`
- **参数类型**: `argUint64` (exit ID)
- **返回值结构**: `types.Proof` (证明数据)
- **错误码**: 
  - `-32603`: 内部错误

**Section sources**
- [bridge_endpoint.go](file://jsonrpc/bridge_generateExitProof#L17-L20)

#### bridge_getStateSyncProof
获取状态同步的证明。

- **请求格式**: `{"jsonrpc":"2.0","method":"bridge_getStateSyncProof","params":["0x1"],"id":1}`
- **参数类型**: `argUint64` (stateSync ID)
- **返回值结构**: `types.Proof` (证明数据)
- **错误码**: 
  - `-32603`: 内部错误

**Section sources**
- [bridge_endpoint.go](file://jsonrpc/bridge_getStateSyncProof#L22-L26)

## WebSocket订阅机制

ucl-node2 支持通过 WebSocket 订阅实时事件。

### 订阅 newHeads
监听新区块的产生。

- **使用方式**:
  1.  建立 WebSocket 连接。
  2.  发送订阅请求: `{"jsonrpc":"2.0","method":"eth_subscribe","params":["newHeads"],"id":1}`
  3.  成功后，服务器将为每个新生成的区块推送 `block` 对象。
  4.  可通过 `eth_unsubscribe` 取消订阅。

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_endpoint.go) (通过 `FilterManager` 实现)

### 订阅 logs
监听符合特定条件的智能合约日志。

- **使用方式**:
  1.  建立 WebSocket 连接。
  2.  发送订阅请求: `{"jsonrpc":"2.0","method":"eth_subscribe","params":["logs", {"address": "0x...", "topics": ["0x..."]}],"id":1}`
  3.  成功后，服务器将为每个匹配的日志推送 `Log` 对象。
  4.  可通过 `eth_unsubscribe` 取消订阅。

**Section sources**
- [eth_endpoint.go](file://jsonrpc/eth_endpoint.go) (通过 `FilterManager` 实现)

## gRPC服务接口

ucl-node2 提供了基于 Protobuf 的 gRPC 服务，定义在 `.proto` 文件中。

### system.proto 服务
位于 `server/proto/system.proto`，定义了系统级操作。

- **服务名称**: `System`
- **主要方法**:
  - `ServerInfo`: 获取服务器信息。
  - `ServerStatus`: 获取服务器状态。
  - `Close`: 关闭服务器。
- **消息结构**: 定义了 `ServerInfoRequest`, `ServerInfoResponse`, `ServerStatusRequest`, `ServerStatusResponse` 等消息。
- **使用场景**: 用于监控节点健康状况、获取元数据和执行管理操作。

**Section sources**
- [system.proto](file://server/proto/system.proto)

### ibft_operator.proto 服务
位于 `consensus/ibft/proto/ibft_operator.proto`，定义了 IBFT 共识相关的操作。

- **服务名称**: `IbftOperator`
- **主要方法**:
  - `GetSnapshot`: 获取当前共识快照。
  - `GetValidators`: 获取当前验证者列表。
  - `Propose`: 提出候选验证者变更。
  - `Status`: 获取共识状态。
- **消息结构**: 定义了 `SnapshotRequest`, `SnapshotResponse`, `ValidatorSet`, `Proposal` 等消息。
- **使用场景**: 用于管理和监控 IBFT 共识协议的运行状态，如查看验证者、提出节点变更等。

**Section sources**
- [ibft_operator.proto](file://consensus/ibft/proto/ibft_operator.proto)

## 调用示例

### 使用 curl 调用 JSON-RPC
```bash
# 获取最新区块号
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' -H "Content-Type: application/json" http://localhost:10002

# 发送原始交易
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_sendRawTransaction","params":["0xf8..."],"id":1}' -H "Content-Type: application/json" http://localhost:10002
```

### 使用 JavaScript 调用
```javascript
// 使用 web3.js
const Web3 = require('web3');
const web3 = new Web3('http://localhost:10002');

// 获取余额
web3.eth.getBalance("0x...").then(console.log);

// 发送交易 (需要外部签名)
const tx = {
  from: '0x...',
  to: '0x...',
  value: '0x1'
};
web3.eth.sendSignedTransaction('0x' + rlpEncodedSignedTx).then(console.log);
```

## API版本控制与向后兼容性
ucl-node2 致力于保持 API 的向后兼容性。JSON-RPC 接口遵循以太坊标准，确保与现有工具和库的兼容性。对于 gRPC 接口，任何破坏性变更都将通过增加主版本号来标识。建议开发者使用稳定版本的客户端库，并关注官方发布的版本更新日志以了解潜在的变更。