# 安装节点与矿机

## 1.安装矿机

###  1.0 切换到root用户

sudo -i



### 1.1 docker 安装

sudo apt-get install docker.io



### 1.2 下载QuarkSwap安装包

wget http://tcpswap.network/tcpswap-mining-scripts/main.zip
​


### 1.3 安装unzip

sudo apt-get install wget unzip



### 1.4 解压安装包

unzip main.zip


​
### 1.5 去解压路径

cd tcpswap-mining-scripts


​
### 1.6 授权脚本安装

sudo chmod +x install.sh



### 1.7 执行脚本拉取docker上Quear源并启动

sudo ./install.sh



### 1.8 创建docker文件

sudo touch /etc/docker/daemon.json



### 1.9 设置docker加速

sudo vim /etc/docker/daemon.json

 { "registry-mirrors":["https://docker.mirrors.ustc.edu.cn"] }



### 2.0 重新加载服务配置文件
sudo  systemctl daemon-reload



### 2.1 重启docker

sudo   systemctl restart docker



### 2.2 启动

echo ${pawd}|sudo -S tcpswap install



拉取镜像成功，需要输入节点名称，和本机局域网ip地址，波卡助记词。
若没有提示输入，则需要输入命令

tcpswap config set

手动开始添加输入

## 2.节点命令

注意：使用节点命令时需要在root用户下使用

### 使用 status 命令运行 

sudo tcpswap start

### 查看运行情况

sudo tcpswap status

### 查看矿机日志

sudo tcpswap log phost

### 查看矿机配置

sudo tcpswap config show

访问下面网页: 


![img](file:///C:\Users\LT\AppData\Local\Temp\ksohtml29036\wps12.jpg)

注意：打开页面，需要安装本地节点，不然页面空白（提示：集群挖矿，所有矿机,IP设置不同，助记词一致即可）

矿机节点可以连接到同一个node节点。也就是助记词可以相同，安装node节点的机器ip地址可以相同。

点击链接，输入币安链地址，设置质押地址

使用查看矿机日志命令出现确认块


页面出现启动节点中矿机列表，等待爆块和提交高度，如果有余额出现，代表已经开始爆块

点出块提现按钮，转移可用余额

## 3.关于质押的说明
Vl1算法对应的质押要求是500个qua，如果账户下属矿机数量是X，那么就要质押账户就要有500*X个TCP_ERC20,如果质押的TCP_ERC20不足则爆不了块。

由于现在是测试网所以不需要质押。

## 4.如何只装矿机phost
#1.0 运行

tcpswap  config  set

设置node name（用户自定义），

矿机的本机局域网ip,  

助记词MENEMONIC,

已经安装好的node节点的ip地址。

### 1.2 运行

tcpswap  start  phost




## 5.更新矿机

### 1.0 运行更新命令
tcpswap update

### 1.2 运行
tcpswap  start  phost

or

sudo tcpswap start
