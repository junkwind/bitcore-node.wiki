Welcome to the bitcore-node wiki!

# インストール手順
```
cd ~
sudo apt-get update
sudo apt-get install -y nodejs npm curl git libzmq3-dev libdb++-dev libboost-all-dev libevent-dev libssl-dev
sudo npm cache clean
sudo npm install n -g
sudo n 6.9.4
sudo apt-get purge -y nodejs npm
npm install --unsafe-perm junkwind/bitcore-node#master-dongri
./node_modules/dongricore-node/bin/dongricore-node create insight
cd insight  
../node_modules/dongricore-node/bin/dongricore-node install junkwind/insight-api-monacoin#master-dongri
../node_modules/dongricore-node/bin/dongricore-node install junkwind/insight-ui-monacoin#master-dongri
vi data/dongri.conf
```
  
# 設定ファイル例
```
server=1
whitelist=127.0.0.1
txindex=1
addressindex=1
timestampindex=1
spentindex=1
zmqpubrawtx=tcp://127.0.0.1:28332
zmqpubhashblock=tcp://127.0.0.1:28332
rpcallowip=127.0.0.1/24
rpcuser=bitcoin
rpcpassword=local321
rpcport=8332
port=9402
debug=1
gen=0
```
  
# 使用ポート
* dongrid -> 9402
* insight -> 3001
  
# 実行手順
```
cd insight
./node_modules/dongricore-node/bin/dongricore-node start
```