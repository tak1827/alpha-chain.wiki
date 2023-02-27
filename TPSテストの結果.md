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
  - max-recv-msg-size: 10485760 -> 20971520
  - max-send-msg-size: 2147483647 -> 4294967294

**client.toml**
- node: "tcp://localhost:26657" -> "tcp://0.0.0.0:26657"

**config.toml**
- rpc
  - laddr: "tcp://127.0.0.1:26657" -> "tcp://0.0.0.0:26657"
- mempool
  - size: 5000 -> 500000
  - max_txs_bytes: 1073741824 -> 4294967296
- p2p
  - send_rate: 5120000 -> 20480000
  - recv_rate: 5120000 -> 20480000
- instrumentation
  - prometheus: false -> true


