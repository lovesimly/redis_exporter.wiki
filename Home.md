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
## 3.redis部署
### cp redis/src/redis-cli /usr/bin
### 修改redis/redis.conf 端口port 6379
### 启动 src/redis-server &
