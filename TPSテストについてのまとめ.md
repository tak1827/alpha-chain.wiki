# Overview
TPSテストに関する事項についてのまとめ

## テストケース１: 一つのNodeで実施

### 環境
ブロックチェーンとは別のサーバをプライベートネットワーク内に配置して実施
- ブロックチェーン
  - コード: [alpha-chain@v0.0.2](https://github.com/tak1827/alpha-chain/tree/v0.0.2)
  - サーバ: AWSの[c6a.12xlarge](https://aws.amazon.com/ec2/instance-types/)
- 計測ツール
  - Write: [blockchain-tps-test@feat/ethermint](https://github.com/tak1827/blockchain-tps-test/tree/feat/ethermint)
  - サーバ: AWSの[c6a.4xlarge](https://aws.amazon.com/ec2/instance-types/)

<img width="835" alt="Screenshot 2023-02-27 at 12 25 59" src="https://user-images.githubusercontent.com/9858498/221466608-8cde9b09-be6e-4ff7-9267-d34b458c00ed.png">


### 条件
- 単純な送金トランザクションを実行するものとする
- 4つのアカウントから３並列でトランザクションを送る
  - なお、配列数を増やしてもTPSは向上しない
- 計測時間は60秒間
- 実際にブロックに入ったトランザクション数をカウントすることでTPSを導出

### 結果
TPSは安定的に1000以上を記録

*計測ツール画面*

<img width="611" alt="Screenshot 2023-02-27 at 12 40 41" src="https://user-images.githubusercontent.com/9858498/221467650-52bc32fe-b2b9-418e-aeb4-517a09303d3d.png">

ただし、コンピュータリソースを全く効率的に使えていない。CPUを48個も搭載しているのに、最大で３個分しか使用できていない

*topコマンド画面*

<img width="776" alt="Screenshot 2023-02-27 at 12 37 47" src="https://user-images.githubusercontent.com/9858498/221467877-d3b0e579-a72f-4fdd-ab32-218cd9d1449a.png">


### 結果の考察
- コンセンサスの部分等、並列化できない部分がボトルネックになっているのかもしれない
  - tendermintの実装を要確認
- Linuxがユーザプログラムに何かしらの制約を課している
  - `ulimit`コマンドは`unlimited`
<img width="263" alt="Screenshot 2023-02-27 at 12 47 42" src="https://user-images.githubusercontent.com/9858498/221469235-091dadc6-84fb-4159-b7b8-7b8fdc5b81b7.png">


## デフォルト値から変更した設定

**genesis.json**

- app_state.crisis.constant_fee.denom: stake -> aphoton (denomの変更)
- app_state.gov.deposit_params.min_deposit[0].denom: stake -> aphoton (denomの変更)
- app_state.mint.params.mint_denom: stake -> aphoton (denomの変更)
- consensus_params.block.max_gas: 524288 -> 4294967296 （ガスリミットを増やす）
- app_state.feemarket.params.no_base_fee: false -> true (base feeを徴収しない）
- app_state.gov.voting_params.voting_period: 100800 -> 60 (投票期間を短縮)

**app.toml**
- grpc
  - max-recv-msg-size: 10485760 -> 20971520 (MaxRecvMsgSize defines the max message size in bytes the server can receive.)
  - max-send-msg-size: 2147483647 -> 4294967294 (MaxSendMsgSize defines the max message size in bytes the server can send.)

**client.toml**
- node: "tcp://localhost:26657" -> "tcp://0.0.0.0:26657"

**config.toml**
- rpc
  - laddr: "tcp://127.0.0.1:26657" -> "tcp://0.0.0.0:26657"
- mempool
  - size: 5000 -> 500000 (Maximum number of transactions in the mempool)
  - max_txs_bytes: 1073741824 -> 4294967296 (Limit the total size of all txs in the mempool.)
- p2p
  - send_rate: 5120000 -> 20480000 (Rate at which packets can be sent, in bytes/second)
  - recv_rate: 5120000 -> 20480000 (Rate at which packets can be received, in bytes/second)
- instrumentation
  - prometheus: false -> true (hen true, Prometheus metrics are served under /metrics on)


