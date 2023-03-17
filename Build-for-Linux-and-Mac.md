### How to install Go on Linux, Mac, Windows
    https://go.dev/doc/install

#### Using apt on Ubuntu18+ 
    sudo apt update
    sudo apt install build-essentials
    sudo apt install git
#### Using yum on RHEL7+ e.g. Centos 7
    yum update -y
    yum install -y openssl-devel
    yum groupinstall -y "Development Tools"
    yum install -y git
    yum install -y wget
    yum install -y make
    yum install -y g++
### How to build zwalletcli on Linux
    git clone https://github.com/0chain/zwalletcli.git
    cd zwalletcli
    make install

Make a .zcn folder and copy config.yaml file that represents the dStorage network. 

    mkdir $HOME/.zcn
    cp network/config.yaml $HOME/.zcn/config.yaml

Type ./zwallet and you should see the help list appear!