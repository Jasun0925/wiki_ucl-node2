# System Service

<cite>
**本文档中引用的文件**   
- [system.proto](file://server/proto/system.proto)
- [system_service.go](file://server/system_service.go)
- [server.go](file://server/server.go)
- [blockchain.go](file://blockchain/blockchain.go)
- [header.go](file://types/header.go)
</cite>

## 目录
1. [简介](#简介)
2. [RPC方法详细说明](#rpc方法详细说明)
3. [流式调用模式](#流式调用模式)
4. [Go客户端示例](#go客户端示例)
5. [服务端处理流程](#服务端处理流程)
6. [应用场景](#应用场景)

## 简介
System Service是ucl-node2节点的核心gRPC服务之一，提供节点状态监控、对等节点管理、区块链数据导出等关键功能。该服务通过gRPC协议暴露多个RPC方法，允许外部系统与区块链节点进行交互，实现节点健康检查、运维管理和数据同步等操作。

**Section sources**
- [system.proto](file://server/proto/system.proto#L1-L100)

## RPC方法详细说明

### GetStatus
获取节点当前状态信息。

**请求消息**: `google.protobuf.Empty`

**响应消息**: `ServerStatus`

| 字段 | 类型 | 描述 | 默认值 |
|------|------|------|--------|
| network | int64 | 网络链ID | 无 |
| genesis | string | 创世区块哈希 | 无 |
| current | Block | 当前区块信息 | 无 |
| p2pAddr | string | P2P网络地址 | 无 |

其中Block消息包含：
- number: int64 - 当前区块高度
- hash: string - 当前区块哈希

**Section sources**
- [system.proto](file://server/proto/system.proto#L12-L29)
- [system_service.go](file://server/system_service.go#L20-L42)

### PeersAdd
添加新的对等节点。

**请求消息**: `PeersAddRequest`

| 字段 | 类型 | 描述 | 默认值 |
|------|------|------|--------|
| id | string | 对等节点的多地址 | 无 |

**响应消息**: `PeersAddResponse`

| 字段 | 类型 | 描述 | 默认值 |
|------|------|------|--------|
| message | string | 操作结果消息 | 无 |

**Section sources**
- [system.proto](file://server/proto/system.proto#L31-L36)
- [system_service.go](file://server/system_service.go#L75-L88)

### PeersList
获取对等节点列表。

**请求消息**: `google.protobuf.Empty`

**响应消息**: `PeersListResponse`

| 字段 | 类型 | 描述 | 默认值 |
|------|------|------|--------|
| peers | repeated Peer | 对等节点列表 | 空列表 |

其中Peer消息包含：
- id: string - 节点ID
- protocols: repeated string - 支持的协议列表
- addrs: repeated string - 网络地址列表

**Section sources**
- [system.proto](file://server/proto/system.proto#L38-L42)
- [system_service.go](file://server/system_service.go#L108-L134)

### PeersStatus
获取特定对等节点的状态信息。

**请求消息**: `PeersStatusRequest`

| 字段 | 类型 | 描述 | 默认值 |
|------|------|------|--------|
| id | string | 对等节点ID | 无 |

**响应消息**: `Peer`

**Section sources**
- [system.proto](file://server/proto/system.proto#L44-L48)
- [system_service.go](file://server/system_service.go#L90-L106)

### BlockByNumber
根据区块高度获取区块数据。

**请求消息**: `BlockByNumberRequest`

| 字段 | 类型 | 描述 | 默认值 |
|------|------|------|--------|
| number | uint64 | 区块高度 | 0 |

**响应消息**: `BlockResponse`

| 字段 | 类型 | 描述 | 默认值 |
|------|------|------|--------|
| data | bytes | 区块的RLP编码数据 | 空字节 |

**Section sources**
- [system.proto](file://server/proto/system.proto#L58-L63)
- [system_service.go](file://server/system_service.go#L136-L154)

### Export
导出指定范围的区块链数据。

**请求消息**: `ExportRequest`

| 字段 | 类型 | 描述 | 默认值 |
|------|------|------|--------|
| from | uint64 | 起始区块高度 | 0 |
| to | uint64 | 结束区块高度 | 0（表示导出到最新区块） |

**响应消息**: `ExportEvent`（流式）

| 字段 | 类型 | 描述 | 默认值 |
|------|------|------|--------|
| from | uint64 | 当前批次起始区块高度 | 无 |
| to | uint64 | 当前批次结束区块高度 | 无 |
| latest | uint64 | 当前链的最新区块高度 | 无 |
| data | bytes | 区块数据（多个区块的RLP编码） | 空字节 |

**Section sources**
- [system.proto](file://server/proto/system.proto#L65-L77)
- [system_service.go](file://server/system_service.go#L156-L246)

## 流式调用模式

### Subscribe
订阅区块链事件流。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Server as "服务端"
participant Blockchain as "区块链"
Client->>Server : 发起Subscribe调用
Server->>Blockchain : 订阅区块链事件
loop 事件循环
Blockchain->>Server : 发送新区块事件
Server->>Client : 通过流发送BlockchainEvent
Client-->>Server : 确认接收
end
Client->>Server : 断开连接
Server->>Blockchain : 取消订阅
```

**Diagram sources**
- [system.proto](file://server/proto/system.proto#L50-L56)
- [system_service.go](file://server/system_service.go#L44-L73)

### Export
分批导出区块链数据的流式调用。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Server as "服务端"
participant Blockchain as "区块链"
Client->>Server : 发送Export请求(from=100, to=200)
Server->>Blockchain : 获取区块100
Blockchain-->>Server : 返回区块数据
Server->>Server : 缓冲区块数据
alt 缓冲区未满
Server->>Blockchain : 获取下一个区块
else 缓冲区已满
Server->>Client : 发送ExportEvent(包含多个区块)
Client-->>Server : 确认接收
Server->>Server : 清空缓冲区
Server->>Blockchain : 继续获取下一个区块
end
loop 继续处理后续区块
Server->>Blockchain : 获取下一个区块
end
Server->>Client : 发送最后一个ExportEvent
Client-->>Server : 断开连接
```

**Diagram sources**
- [system_service.go](file://server/system_service.go#L156-L246)

## Go客户端示例

```go
package main

import (
    "context"
    "log"
    "time"
    
    "google.golang.org/grpc"
    empty "google.golang.org/protobuf/types/known/emptypb"
    pb "path/to/server/proto"
)

func main() {
    // 连接到gRPC服务器
    conn, err := grpc.Dial("localhost:9632", grpc.WithInsecure())
    if err != nil {
        log.Fatalf("无法连接到服务器: %v", err)
    }
    defer conn.Close()
    
    client := pb.NewSystemClient(conn)
    
    // 调用GetStatus
    ctx, cancel := context.WithTimeout(context.Background(), time.Second)
    defer cancel()
    
    status, err := client.GetStatus(ctx, &empty.Empty{})
    if err != nil {
        log.Fatalf("GetStatus调用失败: %v", err)
    }
    
    log.Printf("网络ID: %d", status.Network)
    log.Printf("当前区块: %d (%s)", status.Current.Number, status.Current.Hash)
    log.Printf("P2P地址: %s", status.P2PAddr)
    
    // 调用PeersList
    peersResp, err := client.PeersList(ctx, &empty.Empty{})
    if err != nil {
        log.Fatalf("PeersList调用失败: %v", err)
    }
    
    log.Printf("对等节点数量: %d", len(peersResp.Peers))
    for _, peer := range peersResp.Peers {
        log.Printf("节点ID: %s", peer.Id)
    }
}
```

**Section sources**
- [system_service.go](file://server/system_service.go#L20-L42)
- [system_service.go](file://server/system_service.go#L108-L134)

## 服务端处理流程

### GetStatus处理流程
```mermaid
flowchart TD
A[客户端调用GetStatus] --> B[服务端获取区块链头]
B --> C[获取网络地址信息]
C --> D[构建ServerStatus响应]
D --> E[返回状态信息]
```

**Diagram sources**
- [system_service.go](file://server/system_service.go#L20-L42)

### 错误码返回机制
服务端在处理RPC请求时，会根据不同的错误情况返回相应的错误码：

- **无效参数**: 当请求参数不符合验证规则时，返回`InvalidArgument`错误
- **资源未找到**: 当请求的资源不存在时，返回`NotFound`错误
- **内部错误**: 当服务端处理过程中发生未预期的错误时，返回`Internal`错误
- **连接错误**: 当与底层组件通信失败时，返回`Unavailable`错误

**Section sources**
- [system_service.go](file://server/system_service.go#L136-L154)
- [system_service.go](file://server/system_service.go#L156-L246)

## 应用场景

### 节点监控
System Service的GetStatus方法可用于实时监控节点的运行状态，包括当前区块高度、网络连接情况等关键指标，帮助运维人员及时发现节点异常。

### 健康检查
通过定期调用GetStatus方法，可以实现对节点的健康检查，确保节点正常运行并与其他节点保持同步。

### 运维管理
PeersAdd、PeersList和PeersStatus等方法提供了对等节点管理功能，允许运维人员动态添加、查看和管理对等节点，优化网络拓扑结构。

### 数据同步
Export方法支持批量导出区块链数据，可用于节点间的数据同步、备份恢复等场景，提高数据可靠性和可用性。

**Section sources**
- [system_service.go](file://server/system_service.go#L20-L246)