# Architecture
![image](https://github.com/user-attachments/assets/a2a83d77-64b3-4fef-a71f-ca6ccfc6ae1c)


## 关键组件说明
Entrypoint
- 智能合约，通用 AA 基础设施，应该全局唯一，负责对UserOperation 的处理；

### Bundler
- 负责收集 UserOperation，提供一个 MemPool 管理待处理的 UserOperation；
- 负责验证 UserOperation 的有效性，避免 DoS 攻击；
- 负责打包 UserOperation ，垫付交易费用，组装成传统交易发送到 Entrypoint；Entrypoint 执行完 UserOperation 后，会将UserOperation 的费用支付给 Bundler 指定的 beneficiary address.
- 为用户提供必要的 Json-rpc API。

###  AA Platform
面向开发者提供的 paymaster 业务管理平台。
- 为 AA 钱包应用和  DAPP 开发者提供 paymaster 基础设施，方便开发者为自己的终端用户提供 gas 代付/ token 支付等能力；
- 为开发者提供自定义代付策略的能力；
- 管理账户余额。
- 提供 webhooks 机制，允许开发者在 paymaster 签名 前后验证具体的 UserOperation 是否符合赞助策略。

### Paymaster API
- 为开发者提供使用 paymaster 的API

### Developer SDK
- 为开发者提供构造 UserOperation 的 SDK；
- 为开发者提供访问 Nero Paymaster API 的 SDK；
- 当前只考虑 JS 版 SDK；

### Paymaster & Paymaster template
- 提供官方 paymaster 合约；
- 实现paymaster 模版，支持开发者自定义代付策略（所能支持的能力细节待定）；

### Price service

对于 Token paymaster，需要有一个服务提供 token 与 $NERO 的兑换价格，从而可计算针对一个具体的UserOperation 需要收取多少数量 token。
币价服务主要涉及币价来源问题，因此这个服务需要 jp-team 负责提供。

### 用户侧应用
包含所有面向终端用户的应用，包括 AA Wallet 以及 DAPPs 。
AA Wallet 可以由 Nero 自建，也可以跟第三方 AA 钱包服务商合作，让第三方钱包支持 Nero chain 并集成 Nero 提供的 Bundler 及 paymaster service。

#### AA Wallet 基本功能
- 支持一种或多种登录/权限控制方式，可参考其他竞品 如 Particle ；
- 根据产品定位提供 smart contract wallet；
- 钱包常规功能：receive/send tokens、add token ...
- 社交恢复功能
- 按需提供 gas 代付 及 基于 token 支付费用 的功能
- 提供 SDK 供dapp 连接 wallet 并与 wallet 交互
- 应该支持 dapp 自行构建 UserOperation （包括 paymaster 数据），从而支持 dapp 实现定制化 gas 补贴或支付方式。

