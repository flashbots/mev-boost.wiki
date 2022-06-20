All of these steps are for Ubuntu 22.04.

```
sudo apt install git
```

# Kiln

```
mkdir -p ~/workspace/kiln
cd ~/workspace/kiln
```

```
openssl rand -hex 32 | tr -d "\n" > ~/workspace/kiln/jwtsecret
```

## Teku+Nethermind+mev-boost

### Nethermind

```
wget https://packages.microsoft.com/config/ubuntu/22.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
sudo apt update
sudo apt install apt-transport-https
sudo apt update
sudo apt install dotnet-sdk-6.0
```

```
sudo apt install libsnappy-dev libc6-dev libc6
sudo ln -s /usr/lib/x86_64-linux-gnu/libdl.so.2 /usr/lib/x86_64-linux-gnu/libdl.so
```

```
cd ~/workspace/kiln
git clone --recursive -b kiln https://github.com/NethermindEth/nethermind.git
cd nethermind/src/Nethermind
dotnet build Nethermind.sln -c Release
```

### Teku

```
sudo apt install default-jre
```

```
cd ~/workspace/kiln
git clone https://github.com/ConsenSys/teku.git
cd teku
./gradlew installDist
```