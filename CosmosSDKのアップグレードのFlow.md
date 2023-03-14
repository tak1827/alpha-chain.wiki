# Overview
CosmosSDKのNodenのバージョンをアップグレードするFlowについて解説します。


## 事前準備
事前準備として[cosmovisor](https://docs.cosmos.network/main/tooling/cosmovisor)をinstallします
```sh
# Githubからクローンします
git clone git@github.com:cosmos/cosmos-sdk.git
cd cosmos-sdk/cosmovisor

# v0.46.7を使います
# これ以前のバージョンだと`init`コマンドが使えないので注意が必要です
git checkout v0.46.7

# buildします
make cosmovisor

# 実行パスにコピー
cp cosmovisor/cosmovisor ~/go/bin/cosmovisor
```

## 1. 新バージョンの用意
1. 新バージョンの開発
    - アップグレードする新バージョンのソフトウェアを用意します。Githubにタグ付けでCommitするのがbetterです。
2. checksum
    - ビルドした新バージョンの`checksum`値を計算しておく
    - 後続の処理で必要
```sh
# mac
shasum -a 256 ./build/alphachaind

# linux
sha256sum ./build/alphachaind
```
3. Releaseに追加
    - GithubのReleaseを作成し、開発したソフトウェアのbuildしたバイナリファイルを添付します。


## 2. cosmovisorの起動
```sh
# 環境変数のExport
export DAEMON_NAME=alphachaind # daemonの名前
export DAEMON_HOME=$HOME/.chaindata # daemonのホームディレクトリ
export DAEMON_RESTART_AFTER_UPGRADE=true # アップグレード後にdaemonを自動で再起動
export DAEMON_ALLOW_DOWNLOAD_BINARIES=true # バイナリを自動でダウンロード

# フォルダを作成
mkdir -p $DAEMON_HOME/cosmovisor/genesis/bin

# 旧バージョンをbuild
make build

# 旧バージョンをコピー
cp ./build/alphachaind $DAEMON_HOME/cosmovisor/genesis/bin

# 起動
cosmovisor run start --json-rpc.api eth,txpool,personal,net,debug,web3,miner --api.enable --evm.tracer=json --trace --home ./.chaindata
```

## 3. ソフトウェアアップグレード
1. Proposalを作る
    - ソフトウェアアップグレードを行うProposalを提出する
```sh
# proposalを作る
alphachaind tx gov submit-legacy-proposal software-upgrade cosmovisor-test \
  --title=cosmovisor-test-1 \ # upgradeのタイトル
  --description='cosmovisor test upgrade' \ # upgradeの詳細
  --upgrade-height=50 \ # upgradeされるBlock高さ
  --upgrade-info='{"binaries":{"darwin/arm64":"https://github.com/tak1827/alpha-chain/releases/download/v0.0.3/alphachaind?checksum=sha256:6023f93e5def2c076b7ddf0bedb7d0e6d466005cfcd27e1d4b38d671f9f68dc8"}}' \ # 新バージョンのバイナリダウンロード先
  --deposit=10000000aphoton \ # upgradeのdeposit
  --gas=300000 --from=valkey --keyring-backend=test --yes --home=$CHAIN_HOME --chain-id=$CHAIN_ID --trace --sequence=1

# proposalを確認
alphachaind query gov proposals
```
2. Vote
    - Proposalに投票する
```sh
# 投票
alphachaind tx gov vote 1 yes --from=valkey --keyring-backend=test --yes --home=$CHAIN_HOME --chain-id=$CHAIN_ID --sequence=2

# 投票の確認
alphachaind query gov votes 1
```
3. アップグレード
    - 指定のブロック高さに到達したら自動で新バージョンのバイナリがダウンロードされ、Nodeが再起動する
```sh
# 投票結果の確認
alphachaind query gov tally 1
```

## 参考
- [Example: SimApp Upgrade](https://docs.cosmos.network/main/tooling/cosmovisor#example-simapp-upgrade)