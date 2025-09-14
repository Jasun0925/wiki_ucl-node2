# BLS签名机制

<cite>
**本文档中引用的文件**  
- [arithmetic.go](file://bls/arithmetic.go)
- [signature.go](file://bls/signature.go)
- [private.go](file://bls/private.go)
- [public.go](file://bls/public.go)
- [utils.go](file://consensus/polybft/signer/utils.go)
- [consensus_runtime.go](file://consensus/polybft/consensus_runtime.go)
- [extra.go](file://consensus/polybft/extra.go)
- [fsm.go](file://consensus/polybft/fsm.go)
</cite>

## 目录
1. [引言](#引言)
2. [BLS签名基础：椭圆曲线运算](#bls签名基础椭圆曲线运算)
3. [私钥与公钥管理](#私钥与公钥管理)
4. [签名生成与验证逻辑](#签名生成与验证逻辑)
5. [聚合签名机制](#聚合签名机制)
6. [BLS在PolyBFT共识中的应用](#bls在polybft共识中的应用)
7. [性能优势与可扩展性分析](#性能优势与可扩展性分析)
8. [实际应用场景](#实际应用场景)
9. [安全机制与密钥派生](#安全机制与密钥派生)
10. [与传统签名方案的对比](#与传统签名方案的对比)

## 引言
BLS签名机制在ucl-node2中作为PolyBFT共识算法的核心密码学组件，提供了高效、安全的数字签名方案。该机制基于椭圆曲线配对（Pairing-based Cryptography），支持签名聚合和密钥聚合，显著提升了共识效率和网络可扩展性。本文档深入解析BLS签名在ucl-node2中的实现细节，涵盖从底层椭圆曲线运算到上层共识应用的完整技术栈。

## BLS签名基础：椭圆曲线运算
BLS签名的安全性依赖于BN256椭圆曲线上的数学运算。`bls/arithmetic.go`文件实现了核心的椭圆曲线算术，包括点映射、哈希到曲线（hash-to-curve）和模运算。

```mermaid
flowchart TD
Start["哈希消息与域"] --> Expand["expandMsgSHA256XMD"]
Expand --> HashToFp["hashToFpXMDSHA256"]
HashToFp --> MapToPoint["mapToPoint"]
MapToPoint --> Sqrt["sqrt"]
MapToPoint --> MulMod["mulmod"]
MapToPoint --> AddMod["addmod"]
MapToPoint --> InverseMod["inversemod"]
MapToPoint --> Result["返回G1点"]
```

**图源**  
- [arithmetic.go](file://bls/arithmetic.go#L100-L300)

**章节源**  
- [arithmetic.go](file://bls/arithmetic.go#L1-L302)

## 私钥与公钥管理
私钥和公钥的生成与处理是BLS签名的基础。`bls/private.go`和`bls/public.go`分别实现了私钥和公钥的结构体、序列化和反序列化。

### 私钥管理
私钥`PrivateKey`结构体包含一个大整数`s`，代表在椭圆曲线群中的标量。私钥支持从原始字节或十六进制字符串反序列化，并能生成对应的公钥。

```mermaid
classDiagram
class PrivateKey {
+s *big.Int
+NewZeroPrivateKey() *PrivateKey
+UnmarshalPrivateKey(data []byte) (*PrivateKey, error)
+PublicKey() *PublicKey
+Marshal() ([]byte, error)
+Sign(message, domain []byte) (*Signature, error)
}
```

**图源**  
- [private.go](file://bls/private.go#L10-L67)

**章节源**  
- [private.go](file://bls/private.go#L1-L67)

### 公钥管理
公钥`PublicKey`结构体包含一个G2群上的点`g2`。公钥支持Base64编码的序列化，并能与其他公钥进行聚合。

```mermaid
classDiagram
class PublicKey {
+g2 *bn256.G2
+Marshal() []byte
+MarshalText() ([]byte, error)
+UnmarshalText(buf []byte) error
+ToBigInt() [4]*big.Int
+UnmarshalPublicKey(data []byte) (*PublicKey, error)
+UnmarshalPublicKeyFromBigInt(b [4]*big.Int) (*PublicKey, error)
}
class PublicKeys {
+Aggregate() *PublicKey
}
PublicKeys --> PublicKey : "聚合"
```

**图源**  
- [public.go](file://bls/public.go#L1-L125)

**章节源**  
- [public.go](file://bls/public.go#L1-L125)

## 签名生成与验证逻辑
签名的生成与验证是BLS机制的核心功能，实现在`bls/signature.go`文件中。

### 签名生成
签名生成过程首先将消息和域哈希到G1群上的一个点，然后使用私钥对标量进行乘法运算，生成最终的签名点。

```mermaid
sequenceDiagram
participant 私钥 as PrivateKey
participant 签名 as Signature
participant 哈希 as hashToPoint
私钥->>哈希 : Sign(message, domain)
哈希-->>私钥 : G1点
私钥->>签名 : ScalarMult(点, 私钥.s)
签名-->>私钥 : 签名对象
```

**图源**  
- [private.go](file://bls/private.go#L50-L60)
- [arithmetic.go](file://bls/arithmetic.go#L50-L100)

**章节源**  
- [private.go](file://bls/private.go#L50-L60)

### 签名验证
签名验证利用椭圆曲线配对函数，验证签名点、消息点和公钥点之间的配对关系是否成立。

```mermaid
sequenceDiagram
participant 签名 as Signature
participant 验证 as Verify
participant 哈希 as hashToPoint
签名->>哈希 : Verify(pub, message, domain)
哈希-->>签名 : G1点
签名->>验证 : PairingCheck([签名.g1, 消息点], [negG2Point, pub.g2])
验证-->>签名 : 布尔结果
```

**图源**  
- [signature.go](file://bls/signature.go#L15-L30)

**章节源**  
- [signature.go](file://bls/signature.go#L1-L93)

## 聚合签名机制
BLS签名支持将多个签名聚合成一个单一签名，同时支持公钥的聚合验证。

### 签名聚合
多个签名可以通过简单的群加法聚合成一个签名，这在共识中用于聚合多个验证者的投票。

```mermaid
flowchart LR
S1["签名1 (g1)"] --> Agg["AggregatedSignature"]
S2["签名2 (g1)"] --> Agg
S3["签名3 (g1)"] --> Agg
Agg --> Result["聚合签名"]
```

**图源**  
- [signature.go](file://bls/signature.go#L80-L90)

**章节源**  
- [signature.go](file://bls/signature.go#L80-L90)

### 验证聚合
聚合签名的验证通过聚合公钥进行，验证过程与单个签名验证相同，但使用聚合后的公钥。

```mermaid
classDiagram
class Signatures {
+Aggregate() *Signature
}
class Signature {
+VerifyAggregated(publicKeys []*PublicKey, msg, domain []byte) bool
}
Signatures --> Signature : "生成"
Signature --> PublicKey : "聚合验证"
```

**图源**  
- [signature.go](file://bls/signature.go#L35-L45)

**章节源**  
- [signature.go](file://bls/signature.go#L35-L45)

## BLS在PolyBFT共识中的应用
BLS签名在PolyBFT共识中扮演着关键角色，用于区块签名、检查点提交和状态同步。

### 区块签名与验证
在`consensus/polybft/fsm.go`中，`fsm`结构体使用BLS签名验证区块提案和提交。

```mermaid
sequenceDiagram
participant 提案者 as Proposer
participant 验证者 as Validator
participant FSM as fsm
提案者->>FSM : BuildProposal
FSM->>签名 : Sign(提案哈希, DomainCheckpointManager)
验证者->>FSM : Validate
FSM->>签名 : Verify(签名, 公钥, 提案哈希, DomainCheckpointManager)
验证者->>FSM : Insert(提交密封)
FSM->>聚合 : Aggregate(提交密封)
FSM->>区块 : 写入ExtraData
```

**图源**  
- [fsm.go](file://consensus/polybft/fsm.go#L100-L200)
- [extra.go](file://consensus/polybft/extra.go#L150-L200)

**章节源**  
- [fsm.go](file://consensus/polybft/fsm.go#L1-L718)
- [extra.go](file://consensus/polybft/extra.go#L1-L506)

### 检查点管理
检查点管理器使用BLS签名来验证和提交跨链检查点，确保主链和侧链之间的一致性。

```mermaid
classDiagram
class CheckpointManager {
+BuildEventRoot(epoch uint64) (types.Hash, error)
+SubmitCheckpoint(checkpoint *CheckpointData, sig *bls.Signature) error
}
class consensusRuntime {
+checkpointManager CheckpointManager
}
consensusRuntime --> CheckpointManager
```

**图源**  
- [consensus_runtime.go](file://consensus/polybft/consensus_runtime.go#L100-L200)

**章节源**  
- [consensus_runtime.go](file://consensus/polybft/consensus_runtime.go#L1-L1092)

## 性能优势与可扩展性分析
BLS签名通过聚合机制显著提升了共识效率和网络可扩展性。

### 效率提升
- **通信开销**：聚合签名将O(n)的签名数据减少到O(1)，大幅降低网络带宽消耗。
- **验证速度**：单次配对验证替代了n次独立验证，计算复杂度从O(n)降低到O(1)。

### 可扩展性
- **验证者集合**：支持大规模验证者集合的高效验证，适用于去中心化程度高的网络。
- **跨节点通信**：在跨链通信中，聚合签名减少了中继器需要处理的数据量。

## 实际应用场景
### 区块签名聚合
在区块生成过程中，多个验证者的签名被聚合并存储在区块头的ExtraData中。

```go
// [Extra.Committed](file://consensus/polybft/extra.go#L150-L200)
type Signature struct {
	AggregatedSignature []byte
	Bitmap              []byte
}
```

### 阈值签名
通过门限签名机制，确保只有达到法定人数的验证者才能生成有效签名。

```go
// [validatorSet.HasQuorum](file://consensus/polybft/validator/set.go#L100-L150)
func (v *ValidatorSet) HasQuorum(blockNumber uint64, signers map[types.Address]bool) bool
```

## 安全机制与密钥派生
### KOSK签名
为防止恶意密钥攻击（rogue key attack），ucl-node2实现了密钥拥有证明（Proof of Possession, PoP）。

```go
// [MakeKOSKSignature](file://consensus/polybft/signer/utils.go#L30-L60)
func MakeKOSKSignature(privateKey *bls.PrivateKey, address types.Address,
	chainID int64, domain []byte, supernetManagerAddr types.Address) (*bls.Signature, error)
```

**章节源**  
- [utils.go](file://consensus/polybft/signer/utils.go#L1-L60)

### 域分离
使用不同的域（domain）来分离不同用途的签名，防止签名被重用。

```go
// [Domain定义](file://consensus/polybft/signer/utils.go#L15-L25)
const (
	DomainValidatorSetString      = "DOMAIN_CHILD_VALIDATOR_SET"
	DomainCheckpointManagerString = "DOMAIN_CHECKPOINT_MANAGER"
	DomainCommonSigningString     = "DOMAIN_COMMON_SIGNING"
	DomainStateReceiverString     = "DOMAIN_STATE_RECEIVER"
)
```

## 与传统签名方案的对比
| 特性 | BLS签名 | ECDSA签名 |
|------|---------|---------|
| **签名大小** | 固定64字节 | 65字节 |
| **聚合支持** | 支持 | 不支持 |
| **验证速度** | 快（单次配对） | 慢（多次标量乘法） |
| **安全性** | 基于配对 | 基于离散对数 |
| **可扩展性** | 高 | 低 |

**章节源**  
- [signature.go](file://bls/signature.go#L1-L93)
- [crypto/txsigner.go](file://crypto/txsigner.go#L1-L100)