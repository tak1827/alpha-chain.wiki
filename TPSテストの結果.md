### デフォルト値から変更した設定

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


