These are raw notes to set up a testing infrastructure for the Kiln network. Currently, consensus clients are implementing the mev-boost API, so it is not possible to test the workflow end-to-end yet. We will update the notes as work progresses.

# Secret

Generate one secret for each pair of consensus+execution clients.

```
openssl rand -hex 32 | tr -d "\n" > "/home/ubuntu/jwtsecret"
```

# Geth

```
sudo apt install git make gcc 
wget https://go.dev/dl/go1.18.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.18.linux-amd64.tar.gz 
export PATH=$PATH:/usr/local/go/bin
echo 'PATH="$PATH:/usr/local/go/bin"' >> ~/.profile
git clone -b merge-kiln-v2 https://github.com/MariusVanDerWijden/go-ethereum.git
cd go-ethereum 
make geth
sudo cp ./build/bin/geth /usr/local/bin

sudo mkdir /var/lib/goethereum
sudo chown ubuntu:ubuntu /var/lib/goethereum/

cp ~/merge-testnets/kiln/genesis.json /var/lib/goethereum/

geth init /var/lib/goethereum/genesis.json --datadir /var/lib/goethereum

cat > geth.service <<EOF
[Unit]
Description=Go Ethereum Client - Geth (1337802)
After=network.target
Wants=network.target

[Service]
User=ubuntu
Group=ubuntu
Type=simple
Restart=always
RestartSec=5
TimeoutStopSec=180
ExecStart=/usr/local/bin/geth \\
    --syncmode=full \\
    --datadir /var/lib/goethereum \\
    --metrics \\
    --metrics.expensive \\
    --pprof \\
    --networkid=1337802 \\
    --http \\
    --http.api="engine,eth,web3,net,debug" \\
    --ws \\
    --ws.api="engine,eth,web3,net,debug" \\
    --http.corsdomain "*" \\
    --http.addr "0.0.0.0" \\
    --authrpc.jwtsecret=/home/ubuntu/jwtsecret \\
    --override.terminaltotaldifficulty 20000000000000 \\
    --bootnodes "enode://c354db99124f0faf677ff0e75c3cbbd568b2febc186af664e0c51ac435609badedc67a18a63adb64dacc1780a28dcefebfc29b83fd1a3f4aa3c0eb161364cf94@164.92.130.5:30303"

[Install]
WantedBy=default.target
EOF

sudo mv geth.service /etc/systemd/system/

sudo systemctl daemon-reload
sudo systemctl start geth.service
sudo systemctl status geth.service
```

# Nethermind

```
wget https://packages.microsoft.com/config/ubuntu/20.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
sudo apt-get update
sudo apt-get install dotnet-sdk-6.0 dotnet-runtime-6.0 libsnappy-dev libc6-dev libc6
git clone --recursive -b kiln https://github.com/NethermindEth/nethermind.git
cd nethermind/src/Nethermind
dotnet build Nethermind.sln -c Release
```

# Prysm

```
wget https://go.dev/dl/go1.18.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.18.linux-amd64.tar.gz
export PATH=$PATH:/usr/local/go/bin
echo 'PATH="$PATH:/usr/local/go/bin"' >> ~/.profile
go install github.com/bazelbuild/bazelisk@latest
sudo apt install gcc g++
git clone -b kiln https://github.com/prysmaticlabs/prysm.git
cd prysm/
~/go/bin/bazelisk build //beacon-chain:beacon-chain

cat > prysm.service <<EOF
[Unit]
Description=Prysm Ethereum Client
After=network.target
Wants=network.target

[Service]
User=ubuntu
Group=ubuntu
Type=simple
Restart=always
RestartSec=5
TimeoutStopSec=180
WorkingDirectory=/home/ubuntu/prysm
ExecStart=bazel run //beacon-chain -- \\
  --genesis-state /home/ubuntu/merge-testnets/kiln/genesis.ssz \\
  --datadir /var/lib/prysm  \\
  --execution-provider=http://localhost:8551  \\
  --chain-config-file=/home/ubuntu/merge-testnets/kiln/config.yaml \\
  --bootstrap-node=enr:-Iq4QMCTfIMXnow27baRUb35Q8iiFHSIDBJh6hQM5Axohhf4b6Kr_cOCu0htQ5WvVqKvFgY28893DHAg8gnBAXsAVqmGAX53x8JggmlkgnY0gmlwhLKAlv6Jc2VjcDI1NmsxoQK6S-Cii_KmfFdUJL2TANL3ksaKUnNXvTCv1tLwXs0QgIN1ZHCCIyk
  --jwt-secret=/home/ubuntu/jwtsecret \\
  --accept-terms-of-use

[Install]
WantedBy=default.target
EOF

sudo mv prysm.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl start prysm.service
sudo systemctl status prysm.service
```

# Lighthouse

```
curl https://sh.rustup.rs -sSf | sh -s -- -y
source $HOME/.cargo/env
sudo apt install cmake libclang-dev g++
git clone -b unstable https://github.com/sigp/lighthouse.git
cd lighthouse
make
sudo cp ~/.cargo/bin/lighthouse /usr/local/bin/
```

# Nimbus

```
git clone --branch=kiln-dev-auth https://github.com/status-im/nimbus-eth2.git
cd nimbus-eth2
make update OVERRIDE=1
make nimbus_beacon_node

sudo cp build/nimbus_beacon_node /usr/local/bin

sudo mkdir /var/lib/nimbus
sudo chown ubuntu:ubuntu /var/lib/nimbus

cat > nimbus.service <<EOF
[Unit]
Description=Nimbus Ethereum Client
After=network.target
Wants=network.target

[Service]
User=ubuntu
Group=ubuntu
Type=simple
Restart=always
RestartSec=5
TimeoutStopSec=180
ExecStart=/usr/local/bin/nimbus_beacon_node \\
  --network=/home/ubuntu/merge-testnets/kiln \\
  --web3-url=ws://127.0.0.1:8551 \\
  --rest \\
  --metrics \\
  --log-level=DEBUG \\
  --terminal-total-difficulty-override=20000000000000 \\
  --jwt-secret="/home/ubuntu/jwtsecret"

[Install]
WantedBy=default.target
EOF

sudo mv nimbus.service /etc/systemd/system/

sudo systemctl daemon-reload
sudo systemctl start nimbus.service
sudo systemctl status nimbus.service
```