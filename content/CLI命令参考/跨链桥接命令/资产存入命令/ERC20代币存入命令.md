# ERC20代币存入命令

<cite>
**本文档中引用的文件**
- [deposit_erc20.go](file://command/bridge/deposit/erc20/deposit_erc20.go)
- [txrelayer.go](file://txrelayer/txrelayer.go)
- [utils.go](file://command/rootchain/helper/utils.go)
- [contractsapi.go](file://consensus/polybft/contractsapi/contractsapi.go)
- [artifacts.go](file://consensus/polybft/contractsapi/artifact/artifacts.go)
</cite>

## 目录
1. [简介](#简介)
2. [参数解析与命令初始化](#参数解析与命令初始化)
3. [跨链消息构造与资产锁定](#跨链消息构造与资产锁定)
4. [JSON-RPC交互与交易处理](#json-rpc交互与交易处理)
5. [调用示例与错误处理](#调用示例与错误处理)
6. [PolyBFT共识下的状态同步](#polybft共识下的状态同步)
7. [结论](#结论)

## 简介
本文件详细说明了`deposit_erc20.go`中实现的ERC20代币从源链向目标链存入的完整流程。重点涵盖用户输入参数解析、跨链消息构造、根链智能合约调用以锁定资产、与JSON-RPC接口的交互逻辑（包括交易构建、签名、发送及确认），以及在PolyBFT共识环境下触发的状态同步和Merkle证明生成机制。

## 参数解析与命令初始化

`deposit_erc20.go`文件定义了一个名为`deposit-erc20`的Cobra命令，用于执行ERC20代币的跨链存入操作。该命令通过`GetCommand`函数创建，并注册了多个必需的命令行标志（flags）来接收用户输入。

核心参数通过`depositERC20Params`结构体进行管理，该结构体继承自`common.ERC20BridgeParams`并扩展了`minterKey`字段。`PreRunE`钩子函数`preRunCommand`在命令执行前调用`dp.Validate()`方法，确保所有必需参数（如接收者地址、金额、根链ERC20代币地址、根链谓词地址）均已正确提供。

**Section sources**
- [deposit_erc20.go](file://command/bridge/deposit/erc20/deposit_erc20.go#L1-L50)

## 跨链消息构造与资产锁定

存入流程的核心是与根链上的`RootERC20Predicate`智能合约进行交互。整个过程分为三个关键步骤：

1.  **代币铸造（可选）**：如果目标链上的代币是可铸造的（`ChildChainMintable`），且存入者没有足够的代币，系统会使用`minterKey`调用`helper.CreateMintTxn`函数生成一个铸造交易，为存入者铸造所需数量的代币。
2.  **授权批准**：存入者必须先授权`RootERC20Predicate`合约代表其转移代币。`runCommand`函数调用`helper.CreateApproveERC20Txn`创建一个`approve`交易，将指定数量的代币授权给谓词合约。
3.  **执行存入**：最后，调用`createDepositTxn`函数构造最终的存入交易。该函数使用`contractsapi.DepositToRootERC20PredicateFn`结构体，将`RootToken`（根链代币地址）、`Receiver`（目标链接收者地址）和`Amount`（存入数量）等参数编码为ABI格式的调用数据，并通过`helper.CreateTransaction`创建一个指向谓词合约的以太坊交易。

```mermaid
sequenceDiagram
participant User as 用户
participant CLI as CLI命令
participant Predicate as RootERC20Predicate合约
participant Token as ERC20代币合约
User->>CLI : 输入参数 (接收者, 金额, 代币地址等)
CLI->>CLI : 验证参数
alt 需要铸造
CLI->>Predicate : 使用minterKey调用mint()
end
CLI->>Token : 调用approve()授权谓词合约
Token-->>CLI : 授权成功
CLI->>Predicate : 调用depositTo()执行存入
Predicate-->>CLI : 返回交易收据
```

**Diagram sources**
- [deposit_erc20.go](file://command/bridge/deposit/erc20/deposit_erc20.go#L150-L286)
- [contractsapi.go](file://consensus/polybft/contractsapi/contractsapi.go#L556-L560)
- [utils.go](file://command/rootchain/helper/utils.go#L284-L300)

**Section sources**
- [deposit_erc20.go](file://command/bridge/deposit/erc20/deposit_erc20.go#L150-L286)

## JSON-RPC交互与交易处理

与以太坊节点的交互由`txrelayer`包负责。`runCommand`首先通过`txrelayer.NewTxRelayer`创建一个`TxRelayer`实例，并指定JSON-RPC服务器的地址（`dp.JSONRPCAddr`）。

交易的发送和确认流程如下：
1.  **交易发送**：`TxRelayer.SendTransaction`方法负责发送交易。它会自动获取发送者的nonce和链ID，并根据配置决定使用EIP-1559动态费用交易还是传统的Legacy交易。
2.  **Gas与费用估算**：如果交易中未指定Gas Limit或Gas Price/MaxFeePerGas，`TxRelayer`会调用`eth_estimateGas`和`eth_gasPrice`/`eth_feeHistory`等JSON-RPC方法进行估算，并自动增加一定百分比以确保交易能被顺利打包。
3.  **交易签名**：使用`wallet.NewEIP155Signer`对交易进行签名。
4.  **交易确认**：发送后，`SendTransaction`会调用`waitForReceipt`方法，通过循环调用`eth_getTransactionReceipt`来监听交易收据，直到交易被确认或超时。超时时间和重试次数可通过`WithReceiptTimeout`和`WithNumRetries`选项配置。

```mermaid
flowchart TD
A[开始] --> B["调用 txrelayer.SendTransaction()"]
B --> C{交易类型?}
C --> |EIP-1559| D["设置 MaxFeePerGas 和 MaxPriorityFeePerGas"]
C --> |Legacy| E["设置 GasPrice"]
D --> F["调用 eth_gasPrice / eth_feeHistory"]
E --> F
F --> G["估算 Gas Limit"]
G --> H["获取 Nonce 和 ChainID"]
H --> I["使用私钥签名交易"]
I --> J["调用 eth_sendRawTransaction 发送"]
J --> K["循环调用 eth_getTransactionReceipt"]
K --> L{收到收据?}
L --> |是| M[返回成功]
L --> |否| N{超时?}
N --> |否| K
N --> |是| O[返回超时错误]
```

**Diagram sources**
- [txrelayer.go](file://txrelayer/txrelayer.go#L150-L277)
- [deposit_erc20.go](file://command/bridge/deposit/erc20/deposit_erc20.go#L70-L148)

**Section sources**
- [txrelayer.go](file://txrelayer/txrelayer.go#L150-L277)

## 调用示例与错误处理

### 完整调用示例
```bash
polygon-edge bridge deposit-erc20 \
  --sender-key 0x... \
  --json-rpc http://localhost:8545 \
  --receivers 0x...,0x... \
  --amounts 1000000000000000000,500000000000000000 \
  --root-token 0x... \
  --root-predicate 0x... \
  --child-chain-mintable
```

### 关键配置与策略
-   **最小存入金额**：由业务逻辑决定，代码本身不强制，但需确保金额大于零。
-   **Gas费用估算**：由`txrelayer`自动完成，开发者无需手动指定。
-   **超时重试策略**：`TxRelayer`默认配置了1000次重试，每次间隔50毫秒。可通过`WithNumRetries`和`WithReceiptTimeout`进行调整。

### 常见错误码处理
-   **`failed to initialize tx relayer`**: JSON-RPC地址无效或节点未启动。
-   **`failed to send ... transaction`**: 交易因Gas不足、Nonce错误或余额不足而失败。
-   **`failed to approve root erc 20 predicate`**: `approve`交易执行失败，可能因授权额度不足。
-   **`timeout while waiting for transaction`**: 交易长时间未被确认，可能因网络拥堵或Gas费用过低。

**Section sources**
- [deposit_erc20.go](file://command/bridge/deposit/erc20/deposit_erc20.go#L70-L148)
- [txrelayer.go](file://txrelayer/txrelayer.go#L255-L277)

## PolyBFT共识下的状态同步

当`depositTo`交易在根链上成功执行后，`RootERC20Predicate`合约会触发一个状态同步事件。PolyBFT共识机制中的验证者节点会监听这些事件，并将其打包进新区块。该过程会：
1.  在子链上生成一个包含存入事件数据的**Merkle证明**。
2.  通过共识协议将该证明同步到所有子链节点。
3.  子链上的`ChildERC20Predicate`合约验证Merkle证明的有效性。
4.  验证通过后，在子链上为接收者铸造等量的映射代币，完成资产的跨链映射。

此流程确保了资产锁定和映射的原子性和安全性，是跨链桥的核心机制。

**Section sources**
- [deposit_erc20.go](file://command/bridge/deposit/erc20/deposit_erc20.go#L200-L250)

## 结论
`deposit_erc20.go`实现了一个健壮且完整的ERC20代币跨链存入流程。它通过清晰的参数解析、安全的交易构造、可靠的JSON-RPC交互以及与PolyBFT共识机制的深度集成，确保了资产从根链到子链的安全、高效转移。该命令是Polygon Edge跨链桥功能的关键组成部分。