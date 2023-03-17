### How to build on Windows

Windows 64bit (tested with Windows 11)

1. Install git bash for windows. Instructions can be found [here](https://git-scm.com/download/win).

2. Install TDM-GCC for Windows from [here](https://github.com/jmeubank/tdm-gcc/releases/download/v10.3.0-tdm64-2/tdm64-gcc-10.3.0-2.exe).

3. Now to build zwalletcli on Windows. Open Git Bash and clone repo.
```
git clone https://github.com/0chain/zwalletcli.git
cd zwalletcli
make install
```
4. Make a .zcn folder and copy config.yaml file that represents the dStorage network.
```
mkdir $HOME/.zcn
cp network/config.yaml $HOME/.zcn/config.yaml
```
Type ./zwallet and you should see the help list appear!
