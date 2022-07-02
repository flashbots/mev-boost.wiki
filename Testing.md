All of these steps are for Ubuntu 22.04.

We will add instructions for more consensus clients as they complete the Builder API implementation. Look at the [consensus clients implementation status](https://github.com/flashbots/mev-boost#consensus-clients-implementation-status).

`mev-boost` is independent of the execution client. You can run anyone.

If you want to contribute with guides and testing, please [open an issue](https://github.com/flashbots/mev-boost/issues).

Let's start...

Make a workspace directory:

```
mkdir -p ~/workspace/
```

```
sudo apt install git
```

Get the testnet configuration:

```
git clone https://github.com/eth-clients/merge-testnets.git
```

Generate a secret:

```
openssl rand -hex 32 | tr -d "\n" > ~/workspace/secret
```

# Kiln

References:
- https://notes.ethereum.org/@launchpad/kiln

```
mkdir -p ~/workspace/kiln
cd ~/workspace/kiln
```

## Teku+Nethermind+mev-boost

Last verified: 2022-07-02

### Nethermind

Install dotnet:

```
wget https://packages.microsoft.com/config/ubuntu/22.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
sudo apt update
sudo apt install apt-transport-https
sudo apt update
sudo apt install dotnet-sdk-6.0
```

Install development libraries:

```
sudo apt install libsnappy-dev libc6-dev libc6
sudo ln -s /usr/lib/x86_64-linux-gnu/libdl.so.2 /usr/lib/x86_64-linux-gnu/libdl.so
```

Get the source code and compile:

```
cd ~/workspace/kiln
git clone --recursive -b kiln https://github.com/NethermindEth/nethermind
cd nethermind/src/Nethermind
dotnet build Nethermind.sln -c Release
```

Run:

```
cd Nethermind.Runner
dotnet run -c Release -- --config kiln --JsonRpc.Host=0.0.0.0 --JsonRpc.JwtSecretFile=~/workspace/secret
```

Make sure that you have opened the TCP and UDP port 30303.

### Teku

Install java:

```
sudo apt install default-jre
```

Get the source code and compile:

```
cd ~/workspace/kiln
git clone https://github.com/ConsenSys/teku
cd teku
./gradlew installDist
```

TODO Run validator and beacon

### mev-boost

Install go:

```
wget https://go.dev/dl/go1.18.3.linux-amd64.tar.gz
sudo rm -rf /usr/local/go 
sudo tar -C /usr/local -xzf go1.18.3.linux-amd64.tar.gz
export PATH=$PATH:/usr/local/go/bin
```

Install development tools:

```
sudo apt install make gcc
```

Get the source code and compile:

```
cd ~/workspace/kiln
git clone https://github.com/flashbots/mev-boost
cd mev-boost
make build
```