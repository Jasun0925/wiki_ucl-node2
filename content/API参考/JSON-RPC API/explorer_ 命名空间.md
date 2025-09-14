# explorer_ 命名空间

<cite>
**本文档中引用的文件**  
- [explorer_endpoint.go](file://jsonrpc/explorer_endpoint.go)
- [api_storage.go](file://features/api_storage/api_storage.go)
- [api_data.go](file://features/api_storage/api_data.go)
- [storage.go](file://features/block-tx-postgres-copy/storage.go)
- [block_storage.go](file://features/block-tx-postgres-copy/block_storage.go)
- [tx_storage.go](file://features/block-tx-postgres-copy/tx_storage.go)
- [postgres_init.go](file://features/block-tx-postgres-copy/postgres_init.go)
- [init_chain_db.sql](file://db/scripts/init_chain_db.sql)
</cite>

## 目录
1. [简介](#简介)
2. [核心功能与接口](#核心功能与接口)
3. [PostgreSQL 扩展机制](#postgresql-扩展机制)
4. [数据库表结构设计](#数据库表结构设计)
5. [索引优化策略](#索引优化策略)
6. [与标准 eth_ 方法的对比](#与标准-eth_-方法的对比)
7. [前端构建最佳实践](#前端构建最佳实践)
8. [高级应用场景](#高级应用场景)
9. [结论](#结论)

## 简介
`explorer_` 命名空间为区块链浏览器提供了一组专用的 JSON-RPC 查询接口，旨在实现高效的历史数据检索。与依赖慢速状态遍历的传统方法不同，该命名空间通过集成 PostgreSQL 扩展（`features/block-tx-postgres-copy`）将区块和交易数据持久化到关系型数据库中，从而显著提升查询性能。这些接口专为支持区块浏览器的复杂查询需求而设计，适用于分页展示、交易趋势分析和用户行为模式挖掘等高级场景。

**Section sources**
- [explorer_endpoint.go](file://jsonrpc/explorer_endpoint.go)

## 核心功能与接口
`explorer_` 命名空间提供了一系列针对区块浏览器优化的查询方法，这些方法通过 `Explorer` 结构体在 `explorer_endpoint.go` 中实现。所有接口均返回结构化的响应数据，便于前端直接渲染。

### 接口列表
- **`explorer_getBlockList`**: 分页获取区块列表，可选择仅返回包含特定交易的区块。
- **`explorer_getBlockDetail`**: 获取指定区块的详细信息。
- **`explorer_getLineData`**: 获取用于绘制交易量时间序列图表的数据，支持“天”和“小时”两种粒度。
- **`explorer_getTransactionList`**: 分页获取交易列表，支持按发送方、接收方和交易哈希进行过滤。
- **`explorer_getTransactionByHash`**: 通过交易哈希获取单个交易的详细信息（便捷方法）。
- **`explorer_getBlockTransactionCount`**: 获取指定区块中特定类型交易的数量。

这些接口的请求和响应数据结构在 `api_data.go` 中定义，确保了类型安全和清晰的 API 合同。

**Section sources**
- [explorer_endpoint.go](file://jsonrpc/explorer_endpoint.go#L40-L160)
- [api_data.go](file://features/api_storage/api_data.go#L1-L118)

## PostgreSQL 扩展机制
`explorer_` 命名空间的高性能源于其对 `features/block-tx-postgres-copy` 功能模块的深度集成。该模块在区块链节点运行时，将区块和交易数据实时写入 PostgreSQL 数据库，从而将复杂的链上数据查询转换为高效的 SQL 查询。

### 数据流与架构
```mermaid
flowchart TD
A[区块链节点] --> |实时写入| B[PostgreSQL 数据库]
B --> C[explorer_ API]
C --> D[区块浏览器前端]
D --> |查询请求| C
C --> |SQL 查询| B
B --> |返回结果| C
C --> |JSON-RPC 响应| D
```

**Diagram sources**
- [storage.go](file://features/block-tx-postgres-copy/storage.go#L1-L358)
- [postgres_init.go](file://features/block-tx-postgres-copy/postgres_init.go#L1-L82)

### 核心组件
- **`InitPostgres`**: 在节点启动时初始化与 PostgreSQL 的连接，并加载配置。
- **`PostgresStorage`**: 实现 `Storage` 接口，负责协调区块和交易的写入与读取。
- **`WriteBlockAndTransactions`**: 批量写入区块及其所有交易，使用数据库事务保证原子性。
- **`GetDBConn`**: 提供全局的数据库连接实例，供 `api_storage` 模块使用。

此机制避免了在每次查询时遍历庞大的状态数据库，将查询延迟从秒级降低到毫秒级。

**Section sources**
- [storage.go](file://features/block-tx-postgres-copy/storage.go)
- [postgres_init.go](file://features/block-tx-postgres-copy/postgres_init.go)

## 数据库表结构设计
`explorer_` 功能依赖于精心设计的 PostgreSQL 数据库模式，主要包含 `chain.blocks` 和 `chain.transactions` 两个核心表。该设计遵循了区块链数据的固有结构，并针对查询模式进行了优化。

### 表结构说明
```mermaid
erDiagram
chain.blocks {
VARCHAR(66) hash PK
BIGINT number
VARCHAR(66) parent_hash
VARCHAR(50) nonce
BYTEA logs_bloom
VARCHAR(66) transactions_root
VARCHAR(66) state_root
VARCHAR(66) receipts_root
VARCHAR(50) miner
BIGINT difficulty
BIGINT total_difficulty
TEXT extra_data
BIGINT size
BIGINT gas_limit
BIGINT gas_used
BIGINT timestamp
VARCHAR(66) mix_hash
BIGINT base_fee
TIMESTAMP created_at
}
chain.transactions {
VARCHAR(66) hash PK
VARCHAR(66) block_hash FK
BIGINT block_number
VARCHAR(50) from_address
VARCHAR(50) to_address
NUMERIC(78, 0) value
BIGINT nonce
BIGINT gas_limit
NUMERIC(78, 0) gas_price
NUMERIC(78, 0) gas_fee_cap
NUMERIC(78, 0) gas_tip_cap
TEXT data
VARCHAR(10) data_method
SMALLINT type
VARCHAR(50) chain_id
VARCHAR(10) status
TIMESTAMP created_at
TIMESTAMP updated_at
}
chain.blocks ||--o{ chain.transactions : "1:N"
```

**Diagram sources**
- [init_chain_db.sql](file://db/scripts/init_chain_db.sql#L15-L86)

### 设计原理
- **Schema 隔离**: 使用 `chain` 模式将区块链数据与其他数据隔离，提高组织性和安全性。
- **数据类型选择**: 
  - 使用 `VARCHAR(66)` 存储哈希值（如 `0x` + 32字节的十六进制表示）。
  - 使用 `BYTEA` 存储 `logs_bloom`，避免了文本编码问题。
  - 使用 `NUMERIC(78, 0)` 存储大整数（如 `value`, `gas_price`），确保精度。
  - 使用 `TEXT` 存储二进制数据（如 `data` 字段），以十六进制字符串形式存储。
- **`data_method` 字段**: 这是性能优化的关键。在写入交易时，从 `data` 字段的前10个字符（即方法签名）提取并存储到 `data_method` 列中。这使得后续可以通过简单的 `WHERE data_method IN (...)` 条件来过滤特定类型的交易（如 `transfer`, `mint`），而无需解析整个 `data` 字段。
- **状态管理**: `transactions` 表中的 `status` 字段（`pending`, `selected`）清晰地反映了交易的生命周期。

**Section sources**
- [init_chain_db.sql](file://db/scripts/init_chain_db.sql)
- [tx_storage.go](file://features/block-tx-postgres-copy/tx_storage.go#L100-L150)

## 索引优化策略
为了支撑 `explorer_` 接口的高性能查询，数据库表上建立了多个精心设计的索引。这些索引直接针对常见的查询模式，是实现快速响应的核心。

### 关键索引
- **`idx_blocks_number_desc`**: 在 `blocks.number` 上创建的降序索引。这是 `explorer_getBlockList` 接口的基础，使得按区块高度倒序分页查询变得极其高效。
- **`idx_transactions_block_number`**: 在 `transactions.block_number` 上的索引。用于快速查找属于某个区块的所有交易。
- **`idx_transactions_from_address` 和 `idx_transactions_to_address`**: 分别在发送方和接收方地址上的索引。这是实现 `explorer_getTransactionList` 按地址过滤功能的关键。
- **`idx_transactions_data_method`**: 在 `data_method` 上的索引。使得通过方法签名（如 `0xa9059cbb`）筛选交易变得非常快速。
- **`idx_transactions_sort`**: 复合索引 `(block_number DESC, created_at DESC)`。用于优化交易列表的排序和分页查询。
- **`idx_transactions_hash_lookup`**: 在 `hash` 上使用 HASH 的索引。对于通过交易哈希进行的点查询（`explorer_getTransactionByHash`）提供了最佳性能。

这些索引策略确保了即使在数据量巨大的情况下，`explorer_` 接口也能保持低延迟。

**Section sources**
- [init_chain_db.sql](file://db/scripts/init_chain_db.sql#L60-L80)

## 与标准 eth_ 方法的对比
`explorer_` 命名空间与标准的 `eth_` 命名空间在性能和数据粒度上存在显著差异。

| 特性 | `explorer_` 命名空间 | `eth_` 命名空间 |
| :--- | :--- | :--- |
| **数据源** | PostgreSQL 关系型数据库 | 内置的 LevelDB/RocksDB 状态数据库 |
| **查询性能** | 极快（毫秒级），得益于 SQL 优化和索引 | 较慢（秒级），依赖于状态遍历和反序列化 |
| **数据粒度** | 专为历史数据分析设计，提供聚合数据（如 `GetLineData`）和丰富的过滤选项 | 侧重于当前状态和单个区块/交易的精确数据 |
| **适用场景** | 区块浏览器、数据分析、趋势监控 | 钱包应用、DApp 交互、合约调用 |
| **数据新鲜度** | 几乎实时，与区块确认同步 | 实时，直接从最新区块头获取 |

简而言之，`eth_` 方法是“通用型”接口，而 `explorer_` 方法是为“分析型”工作负载量身定制的专用接口。

**Section sources**
- [explorer_endpoint.go](file://jsonrpc/explorer_endpoint.go)
- [api_storage.go](file://features/api_storage/api_storage.go)

## 前端构建最佳实践
在使用 `explorer_` 接口构建区块浏览器前端时，应遵循以下最佳实践以获得最佳用户体验。

### 分页查询
- **使用 `explorer_getBlockList` 和 `explorer_getTransactionList`**: 这两个接口都支持 `page` 和 `pageSize` 参数，是实现分页的基础。
- **设置合理的 `pageSize`**: 避免一次性请求过多数据。建议区块列表 `pageSize` 为 10-20，交易列表为 50-100。
- **利用 `maxBlockNumber`**: 在 `getBlockList` 中使用 `maxBlockNumber` 可以实现“加载更多旧区块”的功能。

### 缓存机制
- **客户端缓存**: 对于不常变化的数据（如已确认区块的详情），在前端使用内存缓存（如 `Map` 或 `WeakMap`）或 `localStorage` 进行缓存，避免重复请求。
- **服务端缓存**: 考虑在 API 层（如使用 Redis）缓存高频查询的结果，例如最近 24 小时的交易量统计（`GetLineData`）。
- **缓存失效**: 当接收到新的区块通知时，应使相关缓存（如最新区块列表）失效，以保证数据的实时性。

### 错误处理
- **优雅降级**: 当 `explorer_` 接口因数据库问题暂时不可用时，可以回退到较慢的 `eth_` 接口作为备用方案。
- **用户提示**: 对于查询失败，应向用户提供清晰的错误信息，而不是静默失败。

**Section sources**
- [api_storage.go](file://features/api_storage/api_storage.go#L20-L200)

## 高级应用场景
`explorer_` 命名空间的强大查询能力使其适用于超越基本区块浏览器的高级分析场景。

### 交易趋势分析
通过 `explorer_getLineData` 接口，可以轻松生成交易量随时间变化的图表。结合 `data_method` 过滤，可以分析特定类型交易（如代币转账 `transfer` 或铸币 `mint`）的趋势，帮助识别市场活动的热点。

### 用户行为模式挖掘
利用 `explorer_getTransactionList` 按地址查询的功能，可以构建用户画像。例如：
- 分析一个地址的交易频率、交易对手和交易金额分布。
- 识别“大户”地址或高频交易机器人。
- 追踪特定代币（通过 `data_method`）的流动路径。

### 安全监控
- **异常检测**: 监控特定合约地址的交易量突增，可能预示着攻击或漏洞利用。
- **黑名单监控**: 实时查询已知恶意地址的交易记录。

这些场景充分利用了 `explorer_` 接口的高效过滤和聚合能力。

**Section sources**
- [api_storage.go](file://features/api_storage/api_storage.go#L250-L350)

## 结论
`explorer_` 命名空间通过将区块链数据与 PostgreSQL 数据库深度集成，为构建高性能的区块链浏览器和数据分析工具提供了一个强大的解决方案。其核心优势在于利用关系型数据库的索引和查询优化能力，将原本昂贵的链上数据遍历操作转化为高效的 SQL 查询。通过理解其背后的 `block-tx-postgres-copy` 扩展机制、数据库表结构和索引策略，开发者可以充分利用 `explorer_` 接口，构建出响应迅速、功能丰富的前端应用，并深入挖掘区块链数据的价值。