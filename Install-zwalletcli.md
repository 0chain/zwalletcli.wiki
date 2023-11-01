
* [Linux Installation](get-started.md#linux-installation)
* [macOS Installation](get-started.md#macos-installation)
* [Windows Installation](get-started.md#windows-installation)
* [Building zwalletcli from source ](get-started.md#building-zwallet)

### Linux Installation

1. Open terminal and download the latest linux zwalletcli archive release[.](https://github.com/0chain/zwalletcli/releases/latest)

```
curl -LO https://github.com/0chain/zwalletcli/releases/download/v1.10.0/zwallet-macos.tar.gz
```

2. Extract the downloaded archive to a specified directory using the command below.

```
sudo tar -xzf zwallet-linux.tar.gz --directory /usr/local/bin
```

&#x20;3\.  Provide execution privileges to the executable.

```
chmod +x /usr/local/bin/zwallet
```

4\.   Navigate to the extracted directory path.&#x20;

```
cd /usr/local/bin
```

5. Run the zwallet executable by using the command below.

```
./zwallet
```

On successful installation you will see a help section:

```
Use Zwallet to store, send and execute smart contract on 0Chain platform.
                        Complete documentation is available at https://0chain.net

Usage:
  zwallet [command]

Available Commands:
  auth-register             Register an authorizer manually
  auth-sc-delete            Deletes an authorizer to token bridge SC manually
  auth-sc-register          Register an authorizer to token bridge SC manually
  
Use "zwallet [command] --help" for more information about a command.
```

&#x20; 6\. [Configure zwallet network](get-started.md#configure-zwallet-network)

&#x20; 7\. [Create wallet](get-started.md#creating-a-wallet)

### Windows Installation

1. Download the latest windows zwalletcli archive release from [here](https://github.com/0chain/zwalletcli/releases/latest).
2. Extract the executable from archive `zwallet-windows.zip`
3. Run the executable `zwallet.exe` in windows command prompt.
4. On successful installation you will see a help section similar to response below  :&#x20;

```
Use Zwallet to store, send and execute smart contract on 0chain platform.
                        
Usage:
  zwallet [command]

Available Commands:
  auth-register             Register an authorizer manually
  auth-sc-delete            Deletes an authorizer to token bridge SC manually
  auth-sc-register          Register an authorizer to token bridge SC manually

```

**Note:** The above response is shortened for formatting purposes. \
5\. [Configure zwallet network](get-started.md#configure-zwallet-network)

6\. [Create wallet](get-started.md#creating-a-wallet)

### macOS Installation

1. Open terminal and download the latest mac zwalletcli archive release[.](https://github.com/0chain/zwalletcli/releases/latest)

```
curl -LO https://github.com/0chain/zwalletcli/releases/download/v1.10.0/zwallet-macos.tar.gz
```

2. Extract the downloaded archive to a specified directory using the command below:

```
sudo tar -xzf zwallet-macos.tar.gz --directory /usr/local/bin
```

3. &#x20;Provide execution privileges to the executable.

```
chmod +x /usr/local/bin/zwallet
```

4. Navigate to extracted directory path .

```
cd /usr/local/bin
```

5. Run the zwallet executable using the command below.

```
./zwallet
```

On successful installation you will see a help section similar to response below :&#x20;

<pre><code><strong>Use Zwallet to store, send and execute smart contract on 0Chain platform.
</strong>            
Usage:
  zwallet [command]

Available Commands:
  auth-register             Register an authorizer manually
  auth-sc-delete            Deletes an authorizer to token bridge SC manually
  auth-sc-register          Register an authorizer to token bridge SC manually
</code></pre>

**Note:** The above response is shortened for formatting purposes.&#x20;

&#x20; 6\. [Configure zwallet network](get-started.md#configure-zwallet-network)

&#x20; 7\. [Create Wallet](get-started.md#creating-a-wallet)