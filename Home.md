Welcome to the redis_exporter wiki! @lovesimly
# redis_exporter
## 1.linux搭建go环境
### 1. 下载gogo1.8.3.linux-amd64.tar.gz 解压至/usr/local/go
### 2. 配置环境变量 vi /etc/profile
添加如下:
export GOROOT=/usr/local/go
export GOPATH=$HOME/mygopath
export PATH=$PATH:$GOROOT/bin:$GOPATH/bin
### 3.  刷新环境变量
source /etc/profile
### 4. 验证 go version
成功会显示：go version go1.8.3 linux/amd6
## 2.编译，需要将redis_exporter下vender及exporter下的jar包拷贝到mygopath里
    $ git clone https://github.com/oliver006/redis_exporter.git
    $ cd redis_exporter
    $ go build
    $ ./redis_exporter <flags>
若为虚拟机，主机无法访问，需要关机虚拟机防火墙，也有可能是防火墙没有开启相应端口
总结一下，原来是CentOS7防火墙没有开启端口3032，开启的方法为（老版本或其他linux版请自行百度）：

[plain] view plain copy
[root@localhost sysconfig]# firewall-cmd --permanent --add-port=3032/tcp  
success  
[root@localhost sysconfig]# firewall-cmd --reload  

## 3.redis部署
### cp redis/src/redis-cli /usr/bin
### 修改redis/redis.conf 端口port 6379
### 启动 src/redis-server &
## 

