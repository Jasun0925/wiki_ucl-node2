# gRPC API

<cite>
**本文档中引用的文件**  
- [system.proto](file://server/proto/system.proto)
- [operator.proto](file://txpool/proto/operator.proto)
- [ibft_operator.proto](file://consensus/ibft/proto/ibft_operator.proto)
- [system_service.go](file://server/system_service.go)
- [validate.proto](file://validate/validate.proto)
</cite>

## 目录
1. [简介](#简介)
2. [gRPC服务概览](#grpc服务概览)
3. [SystemService 服务](#systemservice-服务)
4. [TxnPoolOperator 服务](#txnpooloperator-服务)
5. [IbftOperator 服务](#ibftoperator-服务)
6. [Protocol Buffer 消息结构](#protocol-buffer-消息结构)
7. [客户端调用示例](#客户端调用示例)
8. [gRPC 配置与安全](#grpc-配置与安全)
9. [gRPC 与 JSON-RPC 对比](#grpc-与-json-rpc-对比)
10. [附录](#附录)

## 简介
本参考文档详细描述了 ucl-node2 节点的 gRPC API 接口，涵盖基于 `system.proto` 和 `operator.proto` 定义的核心服务。文档说明了每个 gRPC 服务（如 `SystemService`、`TxnPoolOperator`）及其 RPC 方法的请求与响应消息、流式调用模式、消息字段定义及语义。同时提供 Go 和 Python 客户端调用示例，展示如何建立安全连接、处理流式响应和错误。此外，还说明了 gRPC 端口配置、TLS 支持和认证机制，并对比了 gRPC 与 JSON-RPC 在性能和功能上的差异，以指导开发者选择合适的接口。

## gRPC服务概览
ucl-node2 提供多个 gRPC 服务，用于与节点进行高效、类型安全的通信。主要服务包括：

- **SystemService**：提供节点状态、对等节点管理、区块链事件订阅和区块导出功能。
- **TxnPoolOperator**：用于查询交易池状态、添加交易和订阅交易池事件。
- **IbftOperator**：用于管理 IBFT 共识机制的验证者快照、候选节点和状态。

这些服务通过 Protocol Buffer 定义，支持双向流式通信，适用于高吞吐量和低延迟的应用场景。

## SystemService 服务
`SystemService` 是 ucl-node2 的核心 gRPC 服务，提供节点管理与区块链数据访问功能。

### GetStatus 方法
获取节点当前状态。

- **请求消息**：`google.protobuf.Empty`
- **响应消息**：`ServerStatus`
- **调用模式**：一元调用（Unary）

**Section sources**
- [system.proto](file://server/proto/system.proto#L12)
- [system_service.go](file://server/system_service.go#L28)

### PeersAdd 方法
添加新的对等节点。

- **请求消息**：`PeersAddRequest`
- **响应消息**：`PeersAddResponse`
- **调用模式**：一元调用（Unary）
- **参数验证**：`id` 字段必须符合 libp2p 地址格式（正则：`^\/[A-Za-z0-9._~-]+(\/[A-Za-z0-9._~-]+)*$`）

**Section sources**
- [system.proto](file://server/proto/system.proto#L15)
- [system_service.go](file://server/system_service.go#L78)

### PeersList 方法
获取对等节点列表。

- **请求消息**：`google.protobuf.Empty`
- **响应消息**：`PeersListResponse`
- **调用模式**：一元调用（Unary）

**Section sources**
- [system.proto](file://server/proto/system.proto#L18)
- [system_service.go](file://server/system_service.go#L114)

### PeersStatus 方法
获取指定对等节点的信息。

- **请求消息**：`PeersStatusRequest`
- **响应消息**：`Peer`
- **调用模式**：一元调用（Unary）
- **参数验证**：`id` 字段必须为非空字符串（正则：`^[A-Za-z0-9]{1,}$`）

**Section sources**
- [system.proto](file://server/proto/system.proto#L21)
- [system_service.go](file://server/system_service.go#L98)

### Subscribe 方法
订阅区块链事件（如新区块添加或移除）。

- **请求消息**：`google.protobuf.Empty`
- **响应消息**：`stream BlockchainEvent`
- **调用模式**：服务器流式（Server Streaming）

**Section sources**
- [system.proto](file://server/proto/system.proto#L24)
- [system_service.go](file://server/system_service.go#L58)

### BlockByNumber 方法
根据区块高度获取区块数据。

- **请求消息**：`BlockByNumberRequest`
- **响应消息**：`BlockResponse`
- **调用模式**：一元调用（Unary）

**Section sources**
- [system.proto](file://server/proto/system.proto#L27)
- [system_service.go](file://server/system_service.go#L148)

### Export 方法
导出指定范围的区块链数据。

- **请求消息**：`ExportRequest`
- **响应消息**：`stream ExportEvent`
- **调用模式**：服务器流式（Server Streaming）
- **流式优化**：使用缓冲写入，最大负载为 512KB，避免单次消息过大。

**Section sources**
- [system.proto](file://server/proto/system.proto#L30)
- [system_service.go](file://server/system_service.go#L165)

## TxnPoolOperator 服务
`TxnPoolOperator` 服务用于与交易池交互。

### Status 方法
获取交易池当前状态。

- **请求消息**：`google.protobuf.Empty`
- **响应消息**：`TxnPoolStatusResp`
- **调用模式**：一元调用（Unary）

**Section sources**
- [operator.proto](file://txpool/proto/operator.proto#L11)

### AddTxn 方法
向交易池添加本地交易。

- **请求消息**：`AddTxnReq`
- **响应消息**：`AddTxnResp`
- **调用模式**：一元调用（Unary）
- **参数验证**：
  - `raw`：必须为非空 `Any` 类型
  - `from`：可选，但若提供，必须为有效的以太坊地址（正则：`^0x[a-fA-F0-9]{40}$`）

**Section sources**
- [operator.proto](file://txpool/proto/operator.proto#L14)

### Subscribe 方法
订阅交易池事件（如交易添加、提升、丢弃等）。

- **请求消息**：`SubscribeRequest`
- **响应消息**：`stream TxPoolEvent`
- **调用模式**：服务器流式（Server Streaming）
- **事件类型**：`ADDED`, `ENQUEUED`, `PROMOTED`, `DROPPED`, `DEMOTED`, `PRUNED_PROMOTED`, `PRUNED_ENQUEUED`

**Section sources**
- [operator.proto](file://txpool/proto/operator.proto#L17)

## IbftOperator 服务
`IbftOperator` 服务用于管理 IBFT 共识机制。

### GetSnapshot 方法
获取指定区块高度的验证者快照。

- **请求消息**：`SnapshotReq`
- **响应消息**：`Snapshot`
- **调用模式**：一元调用（Unary）

**Section sources**
- [ibft_operator.proto](file://consensus/ibft/proto/ibft_operator.proto#L8)

### Propose 方法
提出新的验证者候选。

- **请求消息**：`Candidate`
- **响应消息**：`google.protobuf.Empty`
- **调用模式**：一元调用（Unary）

**Section sources**
- [ibft_operator.proto](file://consensus/ibft/proto/ibft_operator.proto#L9)

### Candidates 方法
获取当前候选验证者列表。

- **请求消息**：`google.protobuf.Empty`
- **响应消息**：`CandidatesResp`
- **调用模式**：一元调用（Unary）

**Section sources**
- [ibft_operator.proto](file://consensus/ibft/proto/ibft_operator.proto#L10)

### Status 方法
获取 IBFT 共识状态。

- **请求消息**：`google.protobuf.Empty`
- **响应消息**：`IbftStatusResp`
- **调用模式**：一元调用（Unary）

**Section sources**
- [ibft_operator.proto](file://consensus/ibft/proto/ibft_operator.proto#L11)

## Protocol Buffer 消息结构
本节详细说明关键消息的字段定义、数据类型和语义。

### ServerStatus 消息
表示节点状态。

- `network` (`int64`)：链 ID
- `genesis` (`string`)：创世块哈希
- `current` (`Block`)：当前区块信息
- `p2pAddr` (`string`)：P2P 网络地址

**Section sources**
- [system.proto](file://server/proto/system.proto#L34)

### Peer 消息
表示对等节点信息。

- `id` (`string`)：节点 ID
- `protocols` (`repeated string`)：支持的协议列表
- `addrs` (`repeated string`)：网络地址列表

**Section sources**
- [system.proto](file://server/proto/system.proto#L47)

### TxPoolEvent 消息
表示交易池事件。

- `type` (`EventType`)：事件类型
- `txHash` (`string`)：交易哈希

**Section sources**
- [operator.proto](file://txpool/proto/operator.proto#L62)

### Snapshot 消息
表示 IBFT 验证者快照。

- `validators` (`repeated Validator`)：验证者列表
- `number` (`uint64`)：快照对应的区块高度
- `hash` (`string`)：区块哈希
- `votes` (`repeated Vote`)：投票信息

**Section sources**
- [ibft_operator.proto](file://consensus/ibft/proto/ibft_operator.proto#L20)

## 客户端调用示例
以下示例展示如何使用 Go 和 Python 客户端调用 gRPC 服务。

### Go 客户端示例
```go
conn, err := grpc.Dial("localhost:9632", grpc.WithTransportCredentials(credentials.NewTLS(&tls.Config{})))
if err != nil {
    log.Fatal(err)
}
defer conn.Close()

client := proto.NewSystemClient(conn)
status, err := client.GetStatus(context.Background(), &empty.Empty{})
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Network: %d, Current Block: %d\n", status.Network, status.Current.Number)
```

### Python 客户端示例
```python
import grpc
import system_pb2
import system_pb2_grpc

channel = grpc.secure_channel('localhost:9632', grpc.ssl_channel_credentials())
stub = system_pb2_grpc.SystemStub(channel)
status = stub.GetStatus(system_pb2.Empty())
print(f"Network: {status.network}, Current Block: {status.current.number}")
```

**Section sources**
- [system.proto](file://server/proto/system.proto)
- [system_service.go](file://server/system_service.go)

## gRPC 配置与安全
### 端口配置
gRPC 服务默认在端口 `9632` 上监听。可通过配置文件 `node.config.yaml` 修改。

### TLS 支持
gRPC 通信支持 TLS 加密。需在服务器端配置证书，并在客户端使用 `ssl_channel_credentials` 建立安全连接。

### 认证机制
当前接口未实现应用层认证，依赖网络层安全（如 TLS 和防火墙）。建议在生产环境中结合外部认证服务使用。

**Section sources**
- [app/node.config.yaml](file://app/node.config.yaml)

## gRPC 与 JSON-RPC 对比
| 特性 | gRPC | JSON-RPC |
|------|------|---------|
| **协议** | HTTP/2 | HTTP/1.1 |
| **数据格式** | Protocol Buffer（二进制） | JSON（文本） |
| **性能** | 高（低延迟、高吞吐） | 中等 |
| **流式支持** | 支持（客户端、服务器、双向流） | 不支持 |
| **类型安全** | 强（编译时检查） | 弱（运行时解析） |
| **语言支持** | 多语言（Go、Python、Java 等） | 广泛 |
| **调试** | 需要工具（如 grpcurl） | 易于调试（文本格式） |

**建议**：
- 使用 **gRPC** 进行高性能、低延迟的内部服务通信或批量数据导出。
- 使用 **JSON-RPC** 进行外部 API 集成或调试。

**Section sources**
- [jsonrpc/jsonrpc.go](file://jsonrpc/jsonrpc.go)

## 附录
### validate.proto 说明
`validate.proto` 文件定义了字段验证规则，用于在运行时验证 gRPC 请求消息的合法性。例如，`PeersAddRequest.id` 字段使用 `(validate.rules).string.pattern` 确保输入为有效的 libp2p 地址。

**Section sources**
- [validate/validate.proto](file://validate/validate.proto)