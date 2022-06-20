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
openssl rand -hex 32 | tr -d "\n" > "~/workspace/kiln/jwtsecret"
```

## Teku+Nethermind+mev-boost

### Nethermind

```
wget https://packages.microsoft.com/config/ubuntu/22.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
sudo apt-get update
sudo apt-get install apt-transport-https
sudo apt-get update
sudo apt-get install dotnet-sdk-6.0
```

```
sudo apt-get install libsnappy-dev libc6-dev libc6
sudo ln -s /usr/lib/x86_64-linux-gnu/libdl.so.2 /usr/lib/x86_64-linux-gnu/libdl.so
```

```
git clone --recursive -b kiln https://github.com/NethermindEth/nethermind.git
cd nethermind/src/Nethermind
dotnet build Nethermind.sln -c Release
```

