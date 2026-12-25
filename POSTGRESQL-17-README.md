# PostgreSQL-17.12使用说明

|编辑日期|文档状态|编辑人员|联系方式|备注|
|:---:|:---:|:---:|:---:|:---:|
|202612171601|初稿|廖磊|liaolei@geostar.com.cn||
|202612212146|1.0|廖磊|liaolei@geostar.com.cn||

## 前言
PostgreSQL-17.x是预编译、预配置软件，已经做了数据库初始化和针对性调优,用户可根据需要开包即用。  

## 目录结构

```
.
├── pgdata -> pgdata_17/
├── pgdata_17						# 数据根目录
│   ├── data						# 数据存放目录
│   ├── data_conf_bak					# 原始配置文件存放目录
│   ├── pg-archive					# 日志归档目录
│   ├── pg-log						# 日志存放目录
│   └── superuser-password				# 超级管理员密码存放文件
├── postgresql17 -> postgresql-17.12-20261217.1.kylin_V10.aarch64
└── postgresql-17.12-20261217.1.kylin_V10.aarch64	# 程序根目录
    ├── bin						# 应用程序目录
    ├── BUILD.md					# 版本说明文件
    ├── include						# 头文件目录
    ├── lib						# postgresql动态链接库文件目录
    ├── lib64						# 依赖库目录
    ├── pg17_manager.sh					# 程序管理入口
    ├── POSTGRESQL-17-README.md				# 说明文件
    ├── scripts						# 常用脚本及工具目录
    └── share						# 其他文件目录

```

## 资源需求

|处理器（core）|内存（GB）|系统磁盘（GB）|数据磁盘（GB）|适应场景|最大连接数|
|:---:|:---:|:---:|:---:|:---:|:---:|
|4|8|>=32|>=128|测试|<=50|
|8|16|>=32|>=256|开发|<=100|
|32|64|>=32|按实际情况分配|生产|<=700|

## 获取安装介质

**联系华中一中心王清获取安装介质。**

```
# postgresql-17.12-20261217.1.kylin_V10.aarch64.tar.xz
# postgresql-主版本号-出包日期.补丁.操作系统版本.架构类型.tar.xz
```

## 启动数据库

```bash
# 使用postgres用户登录操作系统，若不是postgres用户则无法启动程序！！！

# 上传安装介质并解压（务必保证在postgres用户家目录解压）
cd ~
tar Jxvf postgresql-17.12-20261217.1.kylin_V10.aarch64.tar.xz

#进入程序目录
cd ~/postgresql17

# 获取帮助
sh pg17_manager.sh
	#---===SuperUser===---
	#username:postgres
	#password:Super#Geostar,5
	#程序目录=/home/postgres/postgresql17
	#数据目录=/home/postgres/pgdata
	#
	#pg_ctl (PostgreSQL) 17.12.kylin_V10.aarch64
	#pg17_manager.sh_ver=20261217
	#
	#pg_manager.sh是一个用于初始化、启动、停止或控制PostgreSQL服务器的工具.
	#为方便操作，单机版可使用pg_manager.sh脚本直接管理数据库。
	#若需要构建集群可以使用pg_ctl程序直接操作。
	#已经过kylin10.3\UOS20_1070e测试，可在上述操作系统最小化安装系统组件时正常使用。
	#
	#命令格式：sh pg17_manager.sh 参数
	#
	#支持的参数:[start|stop|restart|status|reload]

```

**超级用户“postgres”的密码为“Super#Geostar,5”**  
**启动前务必要添加$PGDATA/pg_hba.conf中的允许条目，否则无法连接数据库！！！**  
**启动前务必要添加$PGDATA/pg_hba.conf中的允许条目，否则无法连接数据库！！！**  
**启动前务必要添加$PGDATA/pg_hba.conf中的允许条目，否则无法连接数据库！！！**  

```
# 主机类型	协议	用户	客户机IP		授权类型

# 信任主机
host		all	all	192.168.100.100/32	trust

# 授权主机
host		all	all	192.168.200.200/32	scram-sha-256

# 拒绝主机
host		all	all	192.168.200.201/32	reject

# 注意：pg_hba.conf文件是从上至下顺序读取每一行，先读到的先匹配。
```

## 构建集群

**本文涉及的集群为原生复制集群，不涉及其他第三方中间件。**  
**需要特别提醒一下，如果虚拟化平台是可控制的情况，不要把两个虚拟机放在一个宿主服务器上。**

### 角色定义
|集群角色|IP地址|
|:---:|:---:|
|主库|172.16.255.128|
|从库|172.16.255.125|
|从库|172.16.255.126|

### 主库配置
主库需要初始化，然后对postgresql.conf、pg_hba.conf和postgresql.auto.conf三个文件进行配置。下面我将给出实际生产环境中的示例，可以直接使用。

```
# ============================================================
# postgresql.conf
# 中文注解：按官方功能区块划分；
# 已开启功能：集群、复制槽、归档、审计；
# ============================================================

# ---------- 连接与认证 ----------
listen_addresses = '*'
max_connections = 100
password_encryption = scram-sha-256

# ---------- 资源使用（内存/共享内存） ----------
shared_buffers = 4GB
work_mem = 4MB
maintenance_work_mem = 1GB
dynamic_shared_memory_type = posix
shared_preload_libraries='pgaudit,pg_stat_statements'

# ---------- 预写日志 WAL ----------
wal_buffers = 16MB
checkpoint_completion_target = 0.9
max_wal_size = 1GB
min_wal_size = 80MB
wal_level = replica

# ---------- 归档压缩 ----------
# 使用前需创建归档目录并授权给 postgres 用户：
# mkdir -p /home/postgres/pgdata/pg-archive
# chown postgres:postgres /home/postgres/pgdata/pg-archive
archive_mode = on
archive_command = 'test ! -f /home/postgres/pgdata/pg-archive/%f.gz && gzip -c %p > /home/postgres/pgdata/pg-archive/%f.gz'
restore_command = 'gunzip -c /home/postgres/pgdata/pg-archive/%f.gz > %p'
archive_timeout = 300

# ---------- 复制 ----------
max_wal_senders = 10
wal_keep_size = 16GB

# ---------- 复制槽 ----------
# 一主两从实际需要 2 个物理复制槽，max_replication_slots 留有余量
max_replication_slots = 10
# 防止单台从库长期失联导致主库 pg_wal 被无限撑大
max_slot_wal_keep_size = 32GB

# ---------- 查询优化 ----------
effective_cache_size = 4GB

# ---------- 报告与日志 ----------
log_destination = 'stderr'
logging_collector = on
log_directory = '/home/postgres/pgdata/pg-log'
log_filename = 'postgresql-%Y-%m-%d_%H%M%S.log'
log_file_mode = 0600
log_rotation_age = 1d
log_rotation_size = 16MB
log_truncate_on_rotation = on
log_timezone = 'Asia/Shanghai'
log_min_messages = info
log_line_prefix = '%m %h %u %d %p %a %c '
log_connections = on
log_disconnections = on

# ---------- 客户端连接默认值 ----------
datestyle = 'iso, ymd'
timezone = 'Asia/Shanghai'
lc_messages = 'zh_CN.UTF-8'
lc_monetary = 'zh_CN.UTF-8'
lc_numeric = 'zh_CN.UTF-8'
lc_time = 'zh_CN.UTF-8'
default_text_search_config = 'pg_catalog.simple'

# ---------- 自定义选项（pgaudit） ----------
pgaudit.role='geo_pgaudit'
pgaudit.log_client=on
pgaudit.log_level=info
pgaudit.log_rows = on

```

```
# ============================================================
# pg_hba.conf
# 中文注解：按官方功能区块划分；
# 已开启条目：信任、允许、拒绝、集群复制；
# ============================================================
# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     trust
# IPv4 local connections:
host    all             all             127.0.0.1/32            trust
# IPv6 local connections:
host    all             all             ::1/128                 trust
# Allow replication connections from localhost, by a user with the
# replication privilege.
local   replication     all                                     trust
host    replication     all             127.0.0.1/32            trust
host    replication     all             ::1/128                 trust
#host    all             all             0.0.0.0/0            trust #危险，整个互联网免密码放行

# 拒绝连接
#host    all             all             172.16.33.80/32         reject

# 信任主机
host    all             all             172.16.255.122/32       trust
#host    all             all             172.16.1.15/32          scram-sha-256
host    all             all             172.16.30.184/32        scram-sha-256

# 允许主机
host    all             all             172.16.30.184/32        scram-sha-256
host    all             all             172.16.255.113/32       scram-sha-256
host    all             all             172.16.0.0/16           scram-sha-256

# 集群成员
host        replication   repl_user     172.16.255.125/32	scram-sha-256
host        replication   repl_user     172.16.255.126/32	scram-sha-256

# 拒绝所有
host    all             all             0.0.0.0/0       	reject

```

```
# ============================================================
# postgresql.auto.conf
# 动态配置项
# ============================================================
# Do not edit this file manually!
# It will be overwritten by the ALTER SYSTEM command.
max_connections = '650'
shared_buffers = '16GB'
work_mem = '4MB'
maintenance_work_mem = '1GB'
effective_cache_size = '48GB'
wal_sender_timeout = '0'

```

```sql
-- 启动主库后使用管理工具连接主库，创建复制槽。

-- 创建复制用户
CREATE 
	ROLE 
		repl_user 
	WITH REPLICATION LOGIN PASSWORD 
		'你的复杂密码';

-- 创建复制槽
SELECT 
	pg_create_physical_replication_slot('standby_125_slot');

SELECT 
	pg_create_physical_replication_slot('standby_126_slot');

-- 查询复制槽是否激活
SELECT 
	slot_name, 
	slot_type, 
	active 
FROM 
	pg_replication_slots;

-- 查询特定复制槽是否激活
SELECT 
	slot_name, 
	active, 
	restart_lsn 
FROM 
	pg_replication_slots 
WHERE 
	slot_name = 'standby_125_slot';

SELECT 
	slot_name, 
	active, 
	restart_lsn 
FROM 
	pg_replication_slots 
WHERE 
	slot_name = 'standby_126_slot';
```

### 配置从库

```bash
# 172.16.255.125全量同步主库数据
pg_basebackup \
-h 172.16.255.128 \
-U repl_user \
-D /home/postgres/pgdata/data \
-Fp \
-Xs \
-P \
-R \
-S standby_125_slot

# 完成同步后启动从库
cd ~/postgresql17/
sh pg17_manager.sh start

```

```bash
# 172.16.255.126全量同步主库数据
pg_basebackup \
-h 172.16.255.128 \
-U repl_user \
-D /home/postgres/pgdata/data \
-Fp \
-Xs \
-P \
-R \
-S standby_126_slot

# 完成同步后启动从库
cd ~/postgresql17/
sh pg17_manager.sh start

```

## postgresql基础语句

```bash
# ============================================
# 如果你不想使用作者初始化好的实例，也可以自行初始化。
# 代价是无法使用pg17_manager.sh工具管理数据库。
# ============================================

# 初始化数据库
initdb \
-D /home/postgres/pgdata/data \
--no-data-checksums \
--encoding=UTF8 \
--locale=zh_CN.UTF-8 \
-A scram-sha-256 \
-W
```

```sql
-- 创建数据
CREATE DATABASE gisdb
ENCODING 'UTF8'
LC_COLLATE 'zh_CN.UTF8'
LC_CTYPE 'zh_CN.UTF8'
TEMPLATE template0;

-- 核心基础（必须第一个）
CREATE EXTENSION IF NOT EXISTS postgis;

-- 栅格扩展（需要编译时 --with-gdal）
CREATE EXTENSION IF NOT EXISTS postgis_raster;

-- 拓扑扩展
CREATE EXTENSION IF NOT EXISTS postgis_topology;

-- 3D / SFCGAL 几何（编译开启SFCGAL才存在）
CREATE EXTENSION IF NOT EXISTS postgis_sfcgal;

-- 地址标准化（address_standardizer）
CREATE EXTENSION IF NOT EXISTS address_standardizer;
CREATE EXTENSION IF NOT EXISTS address_standardizer_data_us;

-- 检验
SELECT postgis_full_version();
SELECT ST_AsText(ST_Point(114.31,30.59));

-- 查看当前数据库已安装的所有扩展
SELECT 
	extname, 
	extversion, 
	extnamespace::regnamespace 
AS 
	schema
FROM 
	pg_extension
ORDER BY 
	extname;

-- 判断扩展是否有可用的新版本
SELECT
    e.extname,
    e.extversion AS installed_version,
    d.default_version AS available_version,
    CASE
        WHEN e.extversion <> d.default_version THEN '需要更新'
        ELSE '已是默认版本'
    END AS status
FROM pg_extension e
JOIN pg_available_extensions d
  ON e.extname = d.name
ORDER BY e.extname;

-- 让 PostgreSQL 直接生成更新语句
SELECT 'ALTER EXTENSION ' || e.extname || ' UPDATE;'
FROM pg_extension e
JOIN pg_available_extensions d
  ON e.extname = d.name
WHERE e.extversion <> d.default_version;

-- 更新对应扩展
ALTER EXTENSION postgis UPDATE;
ALTER EXTENSION postgis_raster UPDATE;
ALTER EXTENSION postgis_sfcgal UPDATE;

-- 创建复制槽
SELECT pg_create_physical_replication_slot('standby_126_slot');

-- 查询复制槽是否激活
SELECT slot_name, slot_type, active FROM pg_replication_slots;

-- 查询特定复制槽是否激活
SELECT slot_name, active, restart_lsn FROM pg_replication_slots WHERE slot_name = 'standby_126_slot';

-- 查看所有数据库大小
SELECT
  datname,
  pg_size_pretty(pg_database_size(datname)) AS size
FROM pg_database
ORDER BY pg_database_size(datname) DESC;

-- 查看当前库各表的大小和估算行数
SELECT
  schemaname,
  relname AS table_name,
  n_live_tup AS estimated_rows,
  pg_size_pretty(pg_total_relation_size(relid)) AS total_size
FROM pg_stat_user_tables
ORDER BY pg_total_relation_size(relid) DESC;

```

file end
