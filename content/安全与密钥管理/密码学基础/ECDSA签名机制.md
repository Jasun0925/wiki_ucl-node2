# ECDSA签名机制

<cite>
**本文档中引用的文件**   
- [txsigner.go](file://crypto/txsigner.go)
- [txsigner_eip155.go](file://crypto/txsigner_eip155.go)
- [txsigner_london.go](file://crypto/txsigner_london.go)
- [crypto.go](file://crypto/crypto.go)
- [transaction.go](file://types/transaction.go)
- [params.go](file://chain/params.go)
</cite>

## 目录
1. [引言](#引言)
2. [交易签名核心组件](#交易签名核心组件)
3. [EIP155防重放攻击机制](#eip155防重放攻击机制)
4. [伦敦升级后EIP1559交易签名](#伦敦升级后eip1559交易签名)
5. [交易哈希计算与签名生成](#交易哈希计算与签名生成)
6. [密钥管理与底层加密原语](#密钥管理与底层加密原语)
7. [账户签名与验证示例](#账户签名与验证示例)
8. [v,r,s参数编码规则](#vrss参数编码规则)
9. [ECDSA与BLS的协同关系](#ecdsa与bls的协同关系)
10. [结论](#结论)

## 引言
本文档全面解析ECDSA签名在区块链交易层的应用实现，重点分析不同EIP标准下的签名逻辑差异。基于crypto/txsigner.go分析EIP155防止重放攻击的链ID机制和伦敦升级后EIP1559交易的签名处理。展示交易哈希计算、签名生成与恢复过程的代码实现，并结合crypto/crypto.go中的底层加密原语说明密钥管理方式。

## 交易签名核心组件

ECDSA交易签名系统由多个核心组件构成，包括交易签名器接口、不同EIP标准的实现以及底层加密原语。系统通过NewSigner工厂方法根据网络分叉配置创建相应的签名器实例。

```mermaid
classDiagram
class TxSigner {
<<interface>>
+Hash(tx *Transaction) Hash
+Sender(tx *Transaction) (Address, error)
+SignTx(tx *Transaction, priv *PrivateKey) (*Transaction, error)
}
class FrontierSigner {
-isHomestead bool
+Hash(tx *Transaction) Hash
+Sender(tx *Transaction) (Address, error)
+SignTx(tx *Transaction, priv *PrivateKey) (*Transaction, error)
}
class EIP155Signer {
-chainID uint64
-isHomestead bool
+Hash(tx *Transaction) Hash
+Sender(tx *Transaction) (Address, error)
+SignTx(tx *Transaction, priv *PrivateKey) (*Transaction, error)
}
class LondonSigner {
-chainID uint64
-isHomestead bool
-fallbackSigner TxSigner
+Hash(tx *Transaction) Hash
+Sender(tx *Transaction) (Address, error)
+SignTx(tx *Transaction, priv *PrivateKey) (*Transaction, error)
}
TxSigner <|-- FrontierSigner
TxSigner <|-- EIP155Signer
TxSigner <|-- LondonSigner
EIP155Signer --> FrontierSigner : "继承基础功能"
LondonSigner --> TxSigner : "包含回退签名器"
```

**图示来源**
- [txsigner.go](file://crypto/txsigner.go#L25-L30)
- [txsigner_frontier.go](file://crypto/txsigner_frontier.go#L15-L20)
- [txsigner_eip155.go](file://crypto/txsigner_eip155.go#L15-L20)
- [txsigner_london.go](file://crypto/txsigner_london.go#L15-L20)

**本节来源**
- [txsigner.go](file://crypto/txsigner.go#L25-L122)
- [txsigner_frontier.go](file://crypto/txsigner_frontier.go#L15-L82)
- [txsigner_eip155.go](file://crypto/txsigner_eip155.go#L15-L99)
- [txsigner_london.go](file://crypto/txsigner_london.go#L15-L79)

## EIP155防重放攻击机制

EIP155标准通过引入链ID机制有效防止交易重放攻击。当网络分叉时，同一笔交易在不同链上会产生不同的签名，从而确保交易只能在特定链上执行。

```mermaid
sequenceDiagram
participant 用户 as 用户
participant 签名器 as EIP155Signer
participant 交易 as Transaction
participant 哈希 as Keccak256
用户->>签名器 : 请求签名交易
签名器->>交易 : 构建交易数据结构
交易->>哈希 : 计算交易哈希<br/>包含链ID、nonce、gas等
哈希-->>签名器 : 返回交易哈希
签名器->>签名器 : 使用私钥签名哈希值
签名器->>交易 : 设置v,r,s签名参数
交易-->>用户 : 返回已签名交易
Note over 签名器,交易 : v = chainID * 2 + 35 + {0,1}<br/>确保跨链交易不可重放
```

**图示来源**
- [txsigner_eip155.go](file://crypto/txsigner_eip155.go#L15-L99)
- [txsigner.go](file://crypto/txsigner.go#L80-L122)

**本节来源**
- [txsigner_eip155.go](file://crypto/txsigner_eip155.go#L15-L99)
- [txsigner.go](file://crypto/txsigner.go#L80-L122)

## 伦敦升级后EIP1559交易签名

伦敦升级引入EIP1559交易类型，改变了交易费用机制。LondonSigner实现了对DynamicFeeTx类型交易的支持，同时保持对旧交易类型的兼容性。

```mermaid
flowchart TD
Start([开始签名]) --> 检查类型["检查交易类型"]
检查类型 --> |DynamicFeeTx| 伦敦签名["使用LondonSigner签名"]
检查类型 --> |其他类型| 回退签名["使用回退签名器签名"]
伦敦签名 --> 计算哈希["计算交易哈希<br/>包含type, chainID, nonce等"]
回退签名 --> 计算哈希
计算哈希 --> 生成签名["使用私钥生成签名"]
生成签名 --> 设置参数["设置R,S,V参数"]
设置参数 --> 返回交易["返回已签名交易"]
style 伦敦签名 fill:#f9f,stroke:#333
style 回退签名 fill:#bbf,stroke:#333
```

**图示来源**
- [txsigner_london.go](file://crypto/txsigner_london.go#L15-L79)
- [transaction.go](file://types/transaction.go#L50-L69)

**本节来源**
- [txsigner_london.go](file://crypto/txsigner_london.go#L15-L79)
- [transaction.go](file://types/transaction.go#L50-L69)

## 交易哈希计算与签名生成

交易哈希计算是签名过程的核心步骤，不同交易类型采用不同的哈希计算方式。系统使用Keccak256算法对交易数据进行哈希处理。

```mermaid
flowchart LR
A[交易数据] --> B{交易类型}
B --> |LegacyTx| C["keccak256(RLP(nonce, gasPrice, gas,<br/>to, value, input, chainId, 0, 0))"]
B --> |AccessListsTx| D["keccak256(RLP(type, chainId, nonce,<br/>gasPrice, gas, to, value, input, accessList))"]
B --> |DynamicFeeTx| E["keccak256(RLP(type, chainId, nonce,<br/>gasTipCap, gasFeeCap, gas, to, value, input, accessList))"]
C --> F[交易哈希]
D --> F
E --> F
F --> G[使用私钥签名]
G --> H[生成R,S,V参数]
style C fill:#f9f,stroke:#333
style D fill:#f9f,stroke:#333
style E fill:#f9f,stroke:#333
```

**图示来源**
- [txsigner.go](file://crypto/txsigner.go#L80-L122)
- [transaction.go](file://types/transaction.go#L50-L69)

**本节来源**
- [txsigner.go](file://crypto/txsigner.go#L80-L122)
- [transaction.go](file://types/transaction.go#L50-L69)

## 密钥管理与底层加密原语

系统提供完整的密钥管理功能，包括密钥生成、序列化、反序列化和存储。底层加密原语基于secp256k1椭圆曲线实现ECDSA签名算法。

```mermaid
classDiagram
class CryptoUtils {
+GenerateECDSAKey() (*PrivateKey, error)
+MarshalECDSAPrivateKey(priv *PrivateKey) ([]byte, error)
+ParseECDSAPrivateKey(buf []byte) (*PrivateKey, error)
+Sign(priv *PrivateKey, hash []byte) ([]byte, error)
+Ecrecover(hash, sig []byte) ([]byte, error)
+Keccak256(v ...[]byte) []byte
}
class KeyManagement {
+GenerateOrReadPrivateKey(path string) (*PrivateKey, error)
+GenerateAndEncodeECDSAPrivateKey() (*PrivateKey, []byte, error)
+ReadConsensusKey(manager SecretsManager) (*PrivateKey, error)
}
class Transaction {
+Nonce uint64
+GasPrice *big.Int
+GasTipCap *big.Int
+GasFeeCap *big.Int
+Gas uint64
+To *Address
+Value *big.Int
+Input []byte
+V, R, S *big.Int
+Hash Hash
+From Address
+Type TxType
+ChainID *big.Int
}
CryptoUtils --> KeyManagement : "提供基础加密功能"
KeyManagement --> Transaction : "用于交易签名"
```

**图示来源**
- [crypto.go](file://crypto/crypto.go#L0-L444)
- [transaction.go](file://types/transaction.go#L50-L69)

**本节来源**
- [crypto.go](file://crypto/crypto.go#L0-L444)
- [transaction.go](file://types/transaction.go#L50-L69)

## 账户签名与验证示例

账户签名与验证过程涉及私钥签名和公钥恢复两个主要步骤。系统提供完整的API来实现这些功能。

```mermaid
sequenceDiagram
participant 账户 as 账户
participant 签名器 as 签名器
participant 验证 as 验证模块
participant 区块链 as 区块链网络
账户->>签名器 : 准备交易数据
签名器->>签名器 : 计算交易哈希
签名器->>签名器 : 使用私钥签名
签名器-->>账户 : 返回已签名交易(R,S,V)
账户->>区块链 : 广播交易
区块链->>验证 : 接收交易
验证->>验证 : 使用R,S,V和哈希恢复公钥
验证->>验证 : 计算发送方地址
验证->>验证 : 验证地址与交易匹配
验证-->>区块链 : 验证结果
区块链-->>账户 : 交易确认
Note over 签名器,验证 : v,r,s参数共同构成ECDSA签名<br/>确保交易完整性和真实性
```

**图示来源**
- [crypto.go](file://crypto/crypto.go#L0-L444)
- [txsigner.go](file://crypto/txsigner.go#L25-L122)

**本节来源**
- [crypto.go](file://crypto/crypto.go#L0-L444)
- [txsigner.go](file://crypto/txsigner.go#L25-L122)

## v,r,s参数编码规则

ECDSA签名由三个参数v、r、s组成，每个参数都有特定的编码规则和含义。这些参数共同确保了签名的安全性和有效性。

```mermaid
flowchart TB
A[v参数] --> A1["恢复ID (Recovery ID)"]
A --> A2["用于从签名中恢复公钥"]
A --> A3["EIP155: v = chainID * 2 + 35 + {0,1}"]
A --> A4["Frontier: v = 27 + {0,1}"]
B[r参数] --> B1["签名的R值"]
B --> B2["必须是正整数"]
B --> B3["必须小于secp256k1n"]
B --> B4["Homestead后必须≤secp256k1n/2"]
C[s参数] --> C1["签名的S值"]
C --> C2["必须是正整数"]
C --> C3["必须小于secp256k1n"]
C --> C4["Homestead后必须≤secp256k1n/2"]
D[验证规则] --> D1["r,s不为nil"]
D --> D2["r,s为正整数"]
D --> D3["v为0或1"]
D --> D4["满足Homestead规则"]
style A fill:#f96,stroke:#333
style B fill:#6f9,stroke:#333
style C fill:#96f,stroke:#333
style D fill:#ff6,stroke:#333
```

**图示来源**
- [crypto.go](file://crypto/crypto.go#L50-L80)
- [txsigner.go](file://crypto/txsigner.go#L40-L60)
- [txsigner_eip155.go](file://crypto/txsigner_eip155.go#L70-L90)

**本节来源**
- [crypto.go](file://crypto/crypto.go#L50-L80)
- [txsigner.go](file://crypto/txsigner.go#L40-L60)
- [txsigner_eip155.go](file://crypto/txsigner_eip155.go#L70-L90)

## ECDSA与BLS的协同关系

在区块链系统中，ECDSA和BLS签名算法在不同层级发挥各自优势。ECDSA主要用于交易签名，而BLS则用于共识层的聚合签名。

```mermaid
graph TB
subgraph 应用层
A[用户交易] --> B[ECDSA签名]
B --> C[交易广播]
C --> D[交易验证]
end
subgraph 共识层
E[区块提议] --> F[BLS聚合签名]
F --> G[共识投票]
G --> H[区块确认]
end
subgraph 底层加密
I[secp256k1曲线] --> J[ECDSA]
K[BLS12-381曲线] --> L[BLS]
end
D --> H
J --> B
L --> F
style 应用层 fill:#f9f,stroke:#333
style 共识层 fill:#9ff,stroke:#333
style 底层加密 fill:#ff9,stroke:#333
```

**图示来源**
- [crypto.go](file://crypto/crypto.go#L0-L444)
- [bls/signature.go](file://bls/signature.go#L0-L50)

**本节来源**
- [crypto.go](file://crypto/crypto.go#L0-L444)
- [bls/signature.go](file://bls/signature.go#L0-L50)

## 结论
ECDSA签名机制在区块链交易层扮演着至关重要的角色。通过EIP155的链ID机制有效防止了交易重放攻击，而伦敦升级后的EIP1559交易类型则优化了交易费用机制。系统通过分层设计，将ECDSA用于交易签名，BLS用于共识签名，充分发挥了两种签名算法的优势。完整的密钥管理和加密原语实现确保了系统的安全性和可靠性。