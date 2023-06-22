### Windows Installation

1. Download the latest windows zwalletcli archive `zwallet-windows.zip` release from [here](https://github.com/0chain/zwalletcli/releases/latest).

2. Extract the executable `zwallet.exe` from `zwallet-windows.zip`.

3. Make a .zcn folder and copy [config.yaml](https://github.com/0chain/zwalletcli/blob/staging/network/config.yaml) file by running the commands below inside Mingw64 shell. Install Mingw64 shell for Windows from [here](https://github.com/msys2/msys2-installer/releases/download/2023-05-26/msys2-x86_64-20230526.exe). 

```
mkdir $HOME/.zcn
cp network/config.yaml $HOME/.zcn/config.yaml
```

4. Now run the executable `zwallet.exe` in Windows Command Prompt and you should see the help list appear!

### Linux Installation

1. Download the latest linux zwalletcli archive release from [here](https://github.com/0chain/zwalletcli/releases/latest).

2. Then extract the archive you just downloaded:

```
tar -xzf zwallet-linux.tar.gz
```

3. Make a .zcn folder and copy [config.yaml](https://github.com/0chain/zwalletcli/blob/staging/network/config.yaml) file by running the commands below inside terminal.
```
mkdir $HOME/.zcn
cp network/config.yaml $HOME/.zcn/config.yaml
```
4. To run the executable type

```
./zwallet
```

On successful installation you will see a help section.

### macOS Installation

1. Download the latest mac zwalletcli archive release from [here](https://github.com/0chain/zwalletcli/releases/latest).

2. Then extract the archive :

```
tar -xzf zwallet-macos.tar.gz
```

3. Make a .zcn folder and copy [config.yaml](https://github.com/0chain/zwalletcli/blob/staging/network/config.yaml) file by running the commands below inside terminal.

```
mkdir $HOME/.zcn
cp network/config.yaml $HOME/.zcn/config.yaml
```

4. To run the executable type

```
./zwallet
```

On successful installation you will see a help section.