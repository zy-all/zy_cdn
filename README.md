# ZYCDN 部署文档

## 目录

- [系统架构](#系统架构)
- [一、主控端部署](#一主控端部署)
  - [一键部署（推荐）](#一键部署推荐)
  - [手动部署](#手动部署)
  - [配置文件说明](#主控端配置文件)
- [二、边缘节点部署](#二边缘节点部署)
  - [一键部署（推荐）](#一键部署推荐-1)
  - [手动部署](#手动部署-1)
- [三、服务管理](#三服务管理)
- [四、常见问题](#四常见问题)

---

## 系统架构

```
┌─────────────────────────────────────────────────────────────────────────┐
│                            ZYCDN 系统架构                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   ┌─────────────────────────── 主控端 ───────────────────────────┐      │
│   │                                                               │      │
│   │  ┌────────────┐   ┌────────────┐   ┌────────────┐            │      │
│   │  │ 后端 API   │   │gRPC Server │   │ DNS 同步   │            │      │
│   │  │ Port:8080  │   │ Port:50051 │   │            │            │      │
│   │  └─────┬──────┘   └─────┬──────┘   └────────────┘            │      │
│   │        │                │                                     │      │
│   │        ▼                ▼                                     │      │
│   │  ┌────────────┐   ┌────────────┐                             │      │
│   │  │ PostgreSQL │   │ ClickHouse │                             │      │
│   │  │ Port:5432  │   │ Port:9000  │                             │      │
│   │  └────────────┘   └────────────┘                             │      │
│   └───────────────────────────────────────────────────────────────┘      │
│                                    │                                     │
│                                    │ gRPC                                │
│                                    ▼                                     │
│   ┌─────────────────────────── 边缘节点 ──────────────────────────┐      │
│   │                                                               │      │
│   │  ┌────────────┐   ┌────────────┐                             │      │
│   │  │gRPC Client │   │ Edge Node  │                             │      │
│   │  │  (配置同步) │──▶│ Port:80/443│                             │      │
│   │  └────────────┘   └────────────┘                             │      │
│   └───────────────────────────────────────────────────────────────┘      │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 组件说明

| 组件 | 说明 | 默认端口 |
|------|------|---------|
| **后端 API** | 管理后台服务，提供 Web UI 和 REST API | 8080 |
| **gRPC Server** | 配置分发服务，与边缘节点通信 | 50051 |
| **DNS 同步** | DNS 记录同步服务 | - |
| **gRPC Client** | 边缘节点配置同步客户端 | - |
| **Edge Node** | 边缘代理节点，基于 Traefik | 80/443 |
| **PostgreSQL** | 主数据库 | 5432 |
| **ClickHouse** | 日志数据库 | 9000 |

---

## 一、主控端部署

### 一键部署（推荐）

```bash
curl -fsSL https://gitee.com/zy_release/zhiyun-external/releases/download/v0.0.1/install-master.sh | bash -s -- \
  --install-db \
  --pg-host 127.0.0.1 \
  --pg-port 5432 \
  --pg-database zycdn \
  --pg-user zycdn \
  --pg-password <PostgreSQL密码> \
  --ch-host 127.0.0.1 \
  --ch-tcp-port 9000 \
  --ch-http-port 8123 \
  --ch-database logs \
  --ch-user zycdn \
  --ch-password <ClickHouse密码> \
  --api-port 8080 \
  --grpc-port 50051 \
  --grpc-http-port 8081 \
  --backend-license-server https://license.opscloud.top:8081 \
  --backend-license-key <后端授权密钥> \
  --grpc-license-server https://license.opscloud.top:8081 \
  --grpc-license-key <gRPC授权密钥>
```

#### 参数说明

| 参数 | 必需 | 说明 | 默认值 |
|------|------|------|--------|
| `--install-db` | 否 | 安装数据库（PostgreSQL + ClickHouse） | - |
| `--pg-host` | 否 | PostgreSQL 主机地址 | 127.0.0.1 |
| `--pg-port` | 否 | PostgreSQL 端口 | 5432 |
| `--pg-database` | 否 | PostgreSQL 数据库名 | zycdn |
| `--pg-user` | 否 | PostgreSQL 用户名 | zycdn |
| `--pg-password` | 否 | PostgreSQL 密码 | 自动生成 |
| `--ch-host` | 否 | ClickHouse 主机地址 | 127.0.0.1 |
| `--ch-tcp-port` | 否 | ClickHouse TCP 端口 | 9000 |
| `--ch-http-port` | 否 | ClickHouse HTTP 端口 | 8123 |
| `--ch-database` | 否 | ClickHouse 数据库名 | logs |
| `--ch-user` | 否 | ClickHouse 用户名 | zycdn |
| `--ch-password` | 否 | ClickHouse 密码 | 自动生成 |
| `--api-port` | 否 | 后端 API 服务端口 | 8080 |
| `--grpc-port` | 否 | gRPC 服务端口 | 50051 |
| `--grpc-http-port` | 否 | gRPC HTTP 服务端口 | 8081 |
| `--backend-license-server` | **是** | 后端授权服务器地址 | - |
| `--backend-license-key` | **是** | 后端授权密钥 | - |
| `--grpc-license-server` | **是** | gRPC 授权服务器地址 | - |
| `--grpc-license-key` | **是** | gRPC 授权密钥 | - |

---

### 手动部署

#### 1. 安装数据库

**Ubuntu/Debian:**
```bash
# PostgreSQL
sudo apt-get update
sudo apt-get install -y postgresql-16 postgresql-contrib-16
sudo systemctl enable postgresql
sudo systemctl start postgresql

# 创建数据库和用户
sudo -u postgres psql -c "CREATE DATABASE zycdn;"
sudo -u postgres psql -c "CREATE USER zycdn WITH PASSWORD 'your_password';"
sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE zycdn TO zycdn;"
sudo -u postgres psql -c "ALTER DATABASE zycdn OWNER TO zycdn;"

# ClickHouse
curl -fsSL 'https://packages.clickhouse.com/rpm/lts/repodata/repomd.xml.key' | sudo gpg --dearmor -o /usr/share/keyrings/clickhouse-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main" | sudo tee /etc/apt/sources.list.d/clickhouse.list
sudo apt-get update
sudo apt-get install -y clickhouse-server clickhouse-client
sudo systemctl enable clickhouse-server
sudo systemctl start clickhouse-server

# 创建数据库
clickhouse-client -q "CREATE DATABASE IF NOT EXISTS logs;"
```

**CentOS/RHEL/Rocky:**
```bash
# PostgreSQL
sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-$(rpm -E %{rhel})-x86_64/pgdg-redhat-repo-latest.noarch.rpm
sudo dnf -qy module disable postgresql
sudo dnf install -y postgresql16-server postgresql16-contrib
sudo /usr/pgsql-16/bin/postgresql-16-setup initdb
sudo systemctl enable postgresql-16
sudo systemctl start postgresql-16

# ClickHouse
sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://packages.clickhouse.com/rpm/clickhouse.repo
sudo yum install -y clickhouse-server clickhouse-client
sudo systemctl enable clickhouse-server
sudo systemctl start clickhouse-server
```

#### 2. 下载二进制文件

```bash
# 创建安装目录
INSTALL_DIR="/opt/zycdn"
mkdir -p $INSTALL_DIR/logs

# 检测系统架构
ARCH=$(uname -m)
[ "$ARCH" = "x86_64" ] && ARCH="amd64"
[ "$ARCH" = "aarch64" ] && ARCH="arm64"

# 下载文件
DOWNLOAD_URL="https://gitee.com/zy_release/zhiyun-external/releases/download/v0.0.1"
curl -fsSL "$DOWNLOAD_URL/zy_cdn_backend-linux-$ARCH" -o $INSTALL_DIR/zy_cdn_backend
curl -fsSL "$DOWNLOAD_URL/grpc_server-linux-$ARCH" -o $INSTALL_DIR/grpc_server
curl -fsSL "$DOWNLOAD_URL/dns_sync-linux-$ARCH" -o $INSTALL_DIR/dns_sync
curl -fsSL "$DOWNLOAD_URL/web.zip" -o /tmp/web.zip

# 设置执行权限
chmod +x $INSTALL_DIR/zy_cdn_backend
chmod +x $INSTALL_DIR/grpc_server
chmod +x $INSTALL_DIR/dns_sync

# 解压前端文件
unzip -o /tmp/web.zip -d $INSTALL_DIR/
mv $INSTALL_DIR/web $INSTALL_DIR/dist 2>/dev/null || true
```

#### 3. 创建配置文件

```bash
cat > $INSTALL_DIR/config.yaml << 'EOF'
# 参考下方"主控端配置文件"章节
EOF
```

#### 4. 安装 Supervisor

```bash
# Ubuntu/Debian
sudo apt-get install -y supervisor

# CentOS/RHEL
sudo yum install -y epel-release supervisor

sudo systemctl enable supervisord
sudo systemctl start supervisord
```

#### 5. 配置 Supervisor 服务

```bash
# 创建后端服务配置
cat > /etc/supervisor/conf.d/zycdn-backend.conf << EOF
[program:zycdn-backend]
command=/opt/zycdn/zy_cdn_backend --license-server <授权服务器> --license-key <授权密钥>
directory=/opt/zycdn
user=root
autostart=true
autorestart=true
stdout_logfile=/opt/zycdn/logs/backend.log
redirect_stderr=true
EOF

# 创建 gRPC Server 配置
cat > /etc/supervisor/conf.d/zycdn-grpc-server.conf << EOF
[program:zycdn-grpc-server]
command=/opt/zycdn/grpc_server --port 50051 --http-port 8081 --license-server <授权服务器> --license-key <授权密钥>
directory=/opt/zycdn
user=root
autostart=true
autorestart=true
stdout_logfile=/opt/zycdn/logs/grpc-server.log
redirect_stderr=true
EOF

# 创建 DNS 同步服务配置
cat > /etc/supervisor/conf.d/zycdn-dns-sync.conf << EOF
[program:zycdn-dns-sync]
command=/opt/zycdn/dns_sync
directory=/opt/zycdn
user=root
autostart=true
autorestart=true
stdout_logfile=/opt/zycdn/logs/dns-sync.log
redirect_stderr=true
EOF

# 创建服务组
cat > /etc/supervisor/conf.d/zycdn-group.conf << EOF
[group:zycdn-master]
programs=zycdn-backend,zycdn-grpc-server,zycdn-dns-sync
priority=999
EOF

# 重载并启动
supervisorctl reread
supervisorctl update
supervisorctl start zycdn-master:*
```

---

### 主控端配置文件

配置文件路径: `/opt/zycdn/config.yaml`

```yaml
system:
  env: production                # 环境: dev/test/production
  port: 8080                     # API 服务端口
  db-type: pgsql                 # 数据库类型
  log-level: info                # 日志级别: debug/info/warn/error

database:
  type: pgsql                    # 数据库类型
  host: 127.0.0.1                # PostgreSQL 主机
  port: "5432"                   # PostgreSQL 端口
  config:                        # 额外配置
  db-name: zycdn                 # 数据库名
  username: zycdn                # 用户名
  password: <your_password>      # 密码
  max-idle-conn: 50              # 最大空闲连接数
  max-open-conn: 200             # 最大打开连接数
  log-mode: info                 # SQL 日志级别
  log-zap: true                  # 使用 zap 日志

# ClickHouse 日志数据库配置
clickhouse:
  host: 127.0.0.1                # ClickHouse 主机
  port: 9000                     # ClickHouse TCP 端口
  database: logs                 # 数据库名
  username: zycdn                # 用户名
  password: <your_password>      # 密码
  max-idle-conn: 10              # 最大空闲连接数
  max-open-conn: 50              # 最大打开连接数
  max-lifetime: 3600             # 连接最大生存时间（秒）
  dial-timeout: 10               # 连接超时（秒）
  read-timeout: 30               # 读取超时（秒）
  write-timeout: 30              # 写入超时（秒）
  compress: true                 # 启用压缩
  debug: false                   # 调试模式

jwt:
  signing-key: <random_32_chars> # JWT 签名密钥（32位随机字符串）
  expires-time: 7200             # Token 过期时间（秒）
  buffer-time: 3600              # Token 缓冲时间（秒）

# SSO 单点登录配置
sso:
  token-secret: <random_32_chars>  # SSO Token 密钥
  token-expire-minutes: 5          # Token 过期时间（分钟）

# Portal 门户系统对接配置
portal:
  api-key: <random_64_chars>       # Portal API 密钥（64位随机字符串）
```

---

## 二、边缘节点部署

### 一键部署（推荐）

```bash
curl -fsSL https://gitee.com/zy_release/zhiyun-external/releases/download/v0.0.1/install-edge.sh | bash -s -- \
  --license-server https://license.opscloud.top:8081 \
  --grpc-client-key <gRPC客户端授权密钥> \
  --edge-key <边缘节点授权密钥> \
  --grpc-server <主控端IP>:50051 \
  --group "分组名称"
```

#### 参数说明

| 参数 | 必需 | 说明 | 默认值 |
|------|------|------|--------|
| `--license-server` | **是** | 授权服务器地址 | - |
| `--grpc-client-key` | **是** | gRPC 客户端授权密钥 | - |
| `--edge-key` | **是** | 边缘节点授权密钥 | - |
| `--grpc-server` | **是** | gRPC 服务端地址（主控端） | - |
| `--group` | 否 | 节点分组名称 | 空 |
| `--ips` | 否 | 多 IP 地址列表（逗号分隔） | - |
| `--install-dir` | 否 | 安装目录 | /opt/zycdn/edge |

---

### 手动部署

#### 1. 下载二进制文件

```bash
# 创建安装目录
INSTALL_DIR="/opt/zycdn/edge"
mkdir -p $INSTALL_DIR/logs
mkdir -p $INSTALL_DIR/certs

# 检测系统架构
ARCH=$(uname -m)
[ "$ARCH" = "x86_64" ] && ARCH="amd64"
[ "$ARCH" = "aarch64" ] && ARCH="arm64"

# 下载文件
DOWNLOAD_URL="https://gitee.com/zy_release/zhiyun-external/releases/download/v0.0.1"
curl -fsSL "$DOWNLOAD_URL/grpc_client-linux-$ARCH" -o $INSTALL_DIR/zycdn-grpc-client
curl -fsSL "$DOWNLOAD_URL/edge_node-linux-$ARCH" -o $INSTALL_DIR/zycdn-edge
curl -fsSL "$DOWNLOAD_URL/ddos_protection.o" -o $INSTALL_DIR/ddos_protection.o
curl -fsSL "$DOWNLOAD_URL/blackwhitelist.o" -o $INSTALL_DIR/blackwhitelist.o

# 设置执行权限
chmod +x $INSTALL_DIR/zycdn-grpc-client
chmod +x $INSTALL_DIR/zycdn-edge
```

#### 2. 写入 CA 证书

```bash
cat > $INSTALL_DIR/certs/license-ca.crt << 'EOF'
-----BEGIN CERTIFICATE-----
MIIB0TCCAXigAwIBAgIQeWckEfpD6CpXG08M0XuPQDAKBggqhkjOPQQDAjA4MQsw
CQYDVQQGEwJDTjEOMAwGA1UEChMFWllDRE4xGTAXBgNVBAMTEFpZQ0ROIExpY2Vu
c2UgQ0EwHhcNMjUxMjA1MDMxMTQ4WhcNMzUxMjA1MDMxMTQ4WjA4MQswCQYDVQQG
EwJDTjEOMAwGA1UEChMFWllDRE4xGTAXBgNVBAMTEFpZQ0ROIExpY2Vuc2UgQ0Ew
WTATBgcqhkjOPQIBBggqhkjOPQMBBwNCAATIb/O3faBqhHvRNEDwjqwmsOuz2CSu
eOHyQCeYOpE+XnLoQspszp3wQjVrPfzuxQqR9WhcgMrt6qb6L+5a3a6no2QwYjAO
BgNVHQ8BAf8EBAMCAYYwHQYDVR0lBBYwFAYIKwYBBQUHAwEGCCsGAQUFBwMCMBIG
A1UdEwEB/wQIMAYBAf8CAQEwHQYDVR0OBBYEFAw1LYQsxJVPQQWftLaWeAr1hTks
MAoGCCqGSM49BAMCA0cAMEQCIEMBH8UICUF9eKFsoSKdXx7MXyICfNHgm7CihRMT
rqYvAiBYR2pwq5El/7rCSZvfZfgmZF6Ut4VBfM7ykhx2FHJoCg==
-----END CERTIFICATE-----
EOF
chmod 644 $INSTALL_DIR/certs/license-ca.crt
```

#### 3. 激活授权

```bash
cd $INSTALL_DIR

# 激活 gRPC 客户端
./zycdn-grpc-client \
  --license-server <授权服务器> \
  --license-key <gRPC客户端密钥> \
  --addr <主控端IP>:50051

# 激活边缘节点
./zycdn-edge \
  --license-server <授权服务器> \
  --license-key <边缘节点密钥> \
  --activate
```

#### 4. 安装 Supervisor

```bash
# Ubuntu/Debian
sudo apt-get install -y supervisor

# CentOS/RHEL
sudo yum install -y epel-release supervisor

sudo systemctl enable supervisord
sudo systemctl start supervisord
```

#### 5. 配置 Supervisor 服务

```bash
INSTALL_DIR="/opt/zycdn/edge"
GRPC_SERVER="<主控端IP>:50051"
LICENSE_SERVER="<授权服务器>"
LICENSE_KEY="<授权密钥>"
NODE_GROUP="<分组名称>"

# gRPC 客户端配置
cat > /etc/supervisor/conf.d/zycdn-grpc-client.conf << EOF
[program:zycdn-grpc-client]
command=$INSTALL_DIR/zycdn-grpc-client --addr $GRPC_SERVER --group "$NODE_GROUP" --license-server $LICENSE_SERVER --license-key $LICENSE_KEY
directory=$INSTALL_DIR
user=root
autostart=true
autorestart=true
stdout_logfile=$INSTALL_DIR/logs/grpc-client.log
redirect_stderr=true
EOF

# Edge 边缘节点配置
cat > /etc/supervisor/conf.d/zycdn-edge.conf << EOF
[program:zycdn-edge]
command=$INSTALL_DIR/zycdn-edge --license-server $LICENSE_SERVER --license-key $LICENSE_KEY
directory=$INSTALL_DIR
user=root
autostart=true
autorestart=true
stdout_logfile=$INSTALL_DIR/logs/edge.log
redirect_stderr=true
EOF

# 创建服务组
cat > /etc/supervisor/conf.d/zycdn-group.conf << EOF
[group:zycdn]
programs=zycdn-edge,zycdn-grpc-client
priority=999
EOF

# 重载并启动
supervisorctl reread
supervisorctl update
supervisorctl start zycdn:*
```

---

## 三、服务管理

### 主控端

```bash
# 查看状态
supervisorctl status zycdn-master:*

# 启动服务
supervisorctl start zycdn-master:*

# 停止服务
supervisorctl stop zycdn-master:*

# 重启服务
supervisorctl restart zycdn-master:*

# 查看日志
tail -f /opt/zycdn/logs/backend.log
tail -f /opt/zycdn/logs/grpc-server.log
tail -f /opt/zycdn/logs/dns-sync.log
```

### 边缘节点

```bash
# 查看状态
supervisorctl status zycdn:*

# 启动服务
supervisorctl start zycdn:*

# 停止服务
supervisorctl stop zycdn:*

# 重启服务
supervisorctl restart zycdn:*

# 查看日志
tail -f /opt/zycdn/edge/logs/edge.log
tail -f /opt/zycdn/edge/logs/grpc-client.log
```

---

## 四、常见问题

### 1. 授权验证失败

```bash
# 检查网络连接
curl -v https://license.opscloud.top:8081

# 检查 CA 证书
ls -la /opt/zycdn/certs/license-ca.crt
```

### 2. 数据库连接失败

```bash
# 测试 PostgreSQL 连接
psql -h 127.0.0.1 -U zycdn -d zycdn

# 测试 ClickHouse 连接
clickhouse-client -h 127.0.0.1 -d logs -q "SELECT 1"
```

### 3. 服务启动失败

```bash
# 查看详细日志
supervisorctl tail -f zycdn-master:zycdn-backend

# 检查端口占用
netstat -tlnp | grep -E '8080|50051|8081'
```

### 4. 边缘节点无法连接主控端

```bash
# 检查 gRPC 端口连通性
nc -zv <主控端IP> 50051

# 检查防火墙
firewall-cmd --list-ports
iptables -L -n
```

### 5. 性能优化

```bash
# 调整系统限制
cat >> /etc/security/limits.conf << EOF
* soft nofile 1048576
* hard nofile 1048576
EOF

# 调整内核参数
cat >> /etc/sysctl.conf << EOF
net.core.somaxconn = 65535
net.ipv4.tcp_max_syn_backlog = 65535
net.ipv4.ip_local_port_range = 1024 65535
net.ipv4.tcp_tw_reuse = 1
EOF
sysctl -p
```

---

## 安装目录结构

### 主控端 `/opt/zycdn/`

```
/opt/zycdn/
├── zy_cdn_backend     # 后端 API 服务
├── grpc_server        # gRPC 服务端
├── dns_sync           # DNS 同步服务
├── config.yaml        # 配置文件
├── certs/             # 证书目录
│   └── license-ca.crt
├── dist/              # 前端静态文件
└── logs/              # 日志目录
    ├── backend.log
    ├── grpc-server.log
    └── dns-sync.log
```

### 边缘节点 `/opt/zycdn/edge/`

```
/opt/zycdn/edge/
├── zycdn-grpc-client  # gRPC 客户端
├── zycdn-edge         # 边缘节点
├── ddos_protection.o  # eBPF 防护模块
├── blackwhitelist.o   # eBPF 黑白名单模块
├── license.ini        # 授权配置（自动生成）
├── certs/             # 证书目录
│   └── license-ca.crt
└── logs/              # 日志目录
    ├── edge.log
    └── grpc-client.log
```

---

**文档版本**: 2.0  
**更新日期**: 2024-12-10
