# CLI命令参考

<cite>
**本文档中引用的文件**  
- [root.go](file://command/root/root.go)
- [server.go](file://command/server/server.go)
- [peers.go](file://command/peers/peers.go)
- [ibft.go](file://command/ibft/ibft.go)
- [secrets.go](file://command/secrets/secrets.go)
- [bridge.go](file://command/bridge/bridge.go)
- [rootchain.go](file://command/rootchain/rootchain.go)
</cite>

## 目录
1. [简介](#简介)
2. [根命令结构](#根命令结构)
3. [server命令（节点启动）](#server命令节点启动)
4. [peers命令（节点连接管理）](#peers命令节点连接管理)
5. [ibft命令（IBFT共识操作）](#ibft命令ibft共识操作)
6. [secrets命令（密钥管理）](#secrets命令密钥管理)
7. [bridge命令（跨链桥接）](#bridge命令跨链桥接)
8. [rootchain命令（根链操作）](#rootchain命令根链操作)
9. [安全注意事项](#安全注意事项)

## 简介
本参考文档为ucl-node2的CLI命令提供权威说明，涵盖所有核心子命令模块。文档基于代码逻辑逐个解析`root.go`中注册的各个子命令，包括`server`、`peers`、`ibft`、`secrets`、`bridge`和`rootchain`等。每个命令均提供完整的语法格式、参数说明、输出结果及使用示例，并特别强调高危操作的安全风险。

## 根命令结构
ucl-node2的CLI命令体系以`root`命令为入口，通过Cobra框架组织多个子命令模块。根命令初始化并注册所有功能模块，形成统一的命令行接口。

**Section sources**
- [root.go](file://command/root/root.go#L38-L72)

## server命令（节点启动）
`server`命令用于启动Polygon Edge客户端实例，集成所有核心模块并启动区块链服务。

### 语法格式
```bash
server [flags]
```

### 参数说明
- `--data-dir`: 节点数据存储目录
- `--genesis`: 初始区块配置文件路径
- `--libp2p`: libp2p网络监听地址
- `--grpc`: gRPC服务监听地址
- `--jsonrpc`: JSON-RPC服务监听地址
- `--seal`: 是否启用区块密封功能
- `--config`: 配置文件路径（支持JSON/HCL/YAML）

### 输出结果
成功启动后输出节点运行状态信息，包括网络ID、共识机制、监听地址等。

### 使用示例
```bash
server --data-dir ./data --genesis ./genesis.json --grpc :10000 --jsonrpc :8545
```

**Section sources**
- [server.go](file://command/server/server.go#L305-L337)

## peers命令（节点连接管理）
`peers`命令提供对网络对等节点的管理功能，支持查看状态、列出连接和添加新节点。

### 子命令
- `peers status`: 查看当前节点连接状态
- `peers list`: 列出所有已连接的对等节点
- `peers add`: 添加新的对等节点

### 参数说明
- `--grpc-address`: 指定目标节点的gRPC地址

### 使用示例
```bash
peers add --grpc-address 127.0.0.1:10000 --peer-address /ip4/192.168.1.100/tcp/1478/p2p/...
```

**Section sources**
- [peers.go](file://command/peers/peers.go#L0-L33)

## ibft命令（IBFT共识操作）
`ibft`命令用于与IBFT共识机制交互，支持查看状态、快照、提议验证者变更等操作。

### 子命令
- `ibft status`: 查看IBFT共识状态
- `ibft snapshot`: 获取当前共识快照
- `ibft propose`: 提议添加或移除验证者
- `ibft candidates`: 查看候选验证者列表
- `ibft switch`: 切换共识机制
- `ibft quorum`: 查看法定人数信息

### 参数说明
- `--grpc-address`: 指定节点gRPC地址
- `--vote`: 投票类型（add/remove）
- `--address`: 验证者地址

### 使用示例
```bash
ibft propose --grpc-address 127.0.0.1:10000 --address 0x... --vote add
```

**Section sources**
- [ibft.go](file://command/ibft/ibft.go#L0-L42)

## secrets命令（密钥管理）
`secrets`命令用于管理节点密钥材料，包括初始化、生成和输出公钥信息。

### 子命令
- `secrets init`: 初始化密钥存储
- `secrets generate`: 生成新的密钥对
- `secrets output`: 输出公钥数据

### 参数说明
- `--data-dir`: 数据目录路径
- `--config`: SecretsManager配置文件路径
- `--insecure`: 是否使用不安全的本地存储

### 使用示例
```bash
secrets generate --data-dir ./data --insecure
```

**Section sources**
- [secrets.go](file://command/secrets/secrets.go#L0-L33)

## bridge命令（跨链桥接）
`bridge`命令提供跨链桥接功能，支持资产在不同链间转移。

### 子命令
- `bridge deposit-erc20`: 存入ERC-20代币
- `bridge deposit-erc721`: 存入ERC-721代币
- `bridge deposit-erc1155`: 存入ERC-1155代币
- `bridge withdraw-erc20`: 提取ERC-20代币
- `bridge withdraw-erc721`: 提取ERC-721代币
- `bridge withdraw-erc1155`: 提取ERC-1155代币
- `bridge exit`: 执行退出流程
- `bridge mint`: 铸造代币

### 参数说明
- `--json-rpc`: 根链JSON-RPC端点
- `--sender-key`: 发送方私钥
- `--amount`: 转移金额
- `--token`: 代币地址

### 使用示例
```bash
bridge deposit-erc20 --json-rpc http://localhost:8545 --sender-key 0x... --amount 100 --token 0x...
```

**Section sources**
- [bridge.go](file://command/bridge/bridge.go#L0-L47)

## rootchain命令（根链操作）
`rootchain`命令用于管理和操作根链基础设施。

### 子命令
- `rootchain server`: 启动根链客户端
- `rootchain deploy`: 部署根链合约
- `rootchain fund`: 为地址注资
- `rootchain premine`: 预挖矿配置

### 参数说明
- `--no-console`: 使用官方Geth镜像而非控制台分支
- `--image`: 自定义Docker镜像
- `--network`: 网络名称

### 使用示例
```bash
rootchain server --no-console
```

**Section sources**
- [rootchain.go](file://command/rootchain/rootchain.go#L0-L31)

## 安全注意事项
以下操作属于高危操作，需谨慎执行：

### init和secrets generate命令
- **风险**: 生成新的密钥对会覆盖现有密钥材料，可能导致无法访问已有资产
- **建议**: 
  - 在执行前备份现有密钥文件
  - 确认数据目录路径正确
  - 生产环境避免使用`--insecure`标志
  - 使用安全的密钥存储方案（如Hashicorp Vault）

### IBFT验证者变更
- **风险**: 错误的验证者变更提议可能导致网络分裂或共识失败
- **建议**:
  - 确保提议的地址格式正确
  - 验证目标节点已准备好加入网络
  - 在测试网络中先行验证操作流程

### 跨链资产转移
- **风险**: 资产转移不可逆，错误的目标地址将导致资产永久丢失
- **建议**:
  - 仔细验证所有地址参数
  - 先进行小额测试转移
  - 确认桥接合约已正确部署

**Section sources**
- [secrets.go](file://command/secrets/secrets.go#L0-L33)
- [ibft.go](file://command/ibft/ibft.go#L0-L42)
- [bridge.go](file://command/bridge/bridge.go#L0-L47)