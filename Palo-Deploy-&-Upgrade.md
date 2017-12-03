# Palo 部署和升级文档

该文档主要介绍了部署 Palo 所需软硬件环境、建议的部署方式、集群扩容缩容、升级以及集群搭建到运行过程中的常见问题。  
在阅读本文档前，**强烈建议**先阅读 [安装编译文档](https://github.com/baidu/palo/blob/master/docs/admin_guide/install.md)

## 软硬件需求

### 概述

Palo 作为一款开源的 MPP 架构 OLAP 数据库，能够运行在绝大多数主流的商用服务器上。为了能够充分运用 MPP 架构的并发优势，以及 Palo 的高可用特性，我们建议 Palo 的部署遵循以下需求：

#### Linux 操作系统版本需求

| Linux 系统 | 版本 | 
|---|---|
| CentOS | 7.1 及以上 |
| Ubuntu | 16.04 及以上 |

#### 软件需求

| 软件 | 版本 | 
|---|---|
| Java | 1.8 及以上 |
| GCC  | 4.8.2 及以上 |

#### 开发测试环境

| 模块 | CPU | 内存 | 磁盘 | 网络 | 实例数量 |
|---|---|---|---|---|---|
| Frontend | 8核+ | 8GB+ | SSD 或 SATA，10GB+ * | 千兆网卡 | 1 |
| Backend | 8核+ | 16GB+ | SSD 或 SATA，50GB+ * | 千兆网卡 | 1-3 * |

#### 生产环境

| 模块 | CPU | 内存 | 磁盘 | 网络 | 实例数量（最低要求） |
|---|---|---|---|---|---|
| Frontend | 32核+ | 128GB+ | SSD 或 RAID 卡，100GB+ * | 万兆网卡 | 1-5 * |
| Backend | 32核+ | 128GB+ | SSD 或 SATA，100G+ * | 万兆网卡 | 10-100 * |

> 注：  
> 1. FE 的磁盘空间主要用于存储元数据，包括日志和 image。通常从几百 MB 到几个 GB 不等。  
> 2. FE 的实例数量最少 1 个。2 个可以实现读高可用，3个或以上可以实现写高可用。  
> 3. BE 的磁盘空间主要用于存放用户数据，总磁盘空间按用户总数据量 * 3（3副本）计算，然后再预留额外 40% 的空间用作后台 compaction 以及一些中间数据的存放。  
> 4. 一台机器上可以部署多个 BE 实例，但是**只能部署一个 FE**。如果需要 3 副本数据，那么至少需要 3 台机器各部署一个 BE 实例（而不是1台机器部署3个BE实例）  
> 5. 测试环境也可以仅适用一个 BE 进行测试。实际生产环境，BE 实例数量直接决定了整体查询延迟。

* **通常我们建议 10 ~ 100 台左右的机器，来充分发挥 Palo 的性能（其中 3 台部署 FE（HA），剩余的部署 BE）**  
* **当然，Palo的性能与节点数量及配置正相关。在最少4台机器（一台 FE，三台 BE，其中一台 BE 混部一个 Observer FE 提供元数据备份），以及较低配置的情况下，依然可以平稳的运行 Palo。**  
* **不建议 FE 和 BE 混部，可能会造成资源竞争。**

#### Broker 部署

Broker 是用于访问外部数据源（如 hdfs）的进程。通常，在每台机器上部署一个 broker 实例即可。

#### 网络需求

Palo 各个实例直接通过网络进行通讯。以下表格展示了所有需要的端口

| 实例名称 | 端口名称 | 默认端口 | 通讯方向 | 说明 | 
|---|---|---|---| ---|
| BE | be_port | 9060 | FE --> BE | BE 上 thrift server 的端口，用于接收来自 FE 的请求 |
| BE | be\_rpc_port | 9070 | BE <--> BE | BE 之间 rpc 使用的端口 |
| BE | webserver_port | 8040 | BE <--> BE | BE 上的 http server 的端口 |
| BE | heartbeat\_service_port | 9050 | FE --> BE | BE 上心跳服务端口（thrift），用户接收来自 FE 的心跳 |
| FE | http_port * | 8030 | FE <--> FE，用户 |FE 上的 http server 端口 |
| FE | rpc_port | 9020 | BE --> FE, FE <--> FE | FE 上的 thrift server 端口 |
| FE | query_port | 9030 | 用户 | FE 上的 mysql server 端口 |
| FE | edit\_log_port | 9010 | FE <--> FE | FE 上的 bdbje 之间通信用的端口 |
| Broker | broker\_ipc_port | 8000 | FE --> Broker, BE --> Broker | Broker 上的 thrift server，用于接收请求 |

> 注：  
> 1. 当部署多个 FE 实例时，要保证 FE 的 http_port 配置相同。  
> 2. 部署前请确保各个端口在应有方向上的访问权限。

## 集群部署

### 手动部署

手动部署请参阅 [部署文档](https://github.com/baidu/palo/blob/master/docs/admin_guide/install.md)

**注：在生产环境中，所有实例都应使用守护进程启动，以保证进程退出后，会被自动拉起，如 [Supervisor](http://supervisord.org/)。如需使用守护进程启动，需要修改各个 start_xx.sh 脚本，去掉最后的 & 符号**

### Kubernetes 部署
（TODO）

## 扩容缩容

Palo 可以很方便的扩容和缩容 FE、BE、Broker 实例。

### FE 扩容和缩容

用户可以通过 mysql 客户端登陆 Master FE。通过:

```SHOW PROC '/frontends';```

来查看当前 FE 的节点情况。

也可以通过前端页面连接：```http://fe_hostname:fe_http_port/frontend``` 或者 ```http://fe_hostname:fe_http_port/system?path=//frontends``` 来查看 FE 节点的情况。

以上方式，都需要 Palo 的 root 用户权限。

FE 节点的扩容和缩容过程，不影响当前系统运行。

#### 增加 FE 节点

Palo 支持增加两种 FE 节点：Follower 和 Observer。具体说明见：
[Palo 元数据设计文档](https://github.com/baidu/palo/wiki/Metadata-Design)

FE 节点的增加方式同 [部署文档](https://github.com/baidu/palo/blob/master/docs/admin_guide/install.md) 中 **FE 高可用** 一节中的方式相同。

> FE 扩容注意事项：  
> 1. Follower FE（包括 Master）的数量必须为奇数，建议最多部署 3 个组成高可用（HA）模式即可。  
> 2. 当 FE 处于高可用部署时（1个Master，2个Follower），我们建议通过增加 Observer FE 来扩展 FE 的读服务能力。当然也可以继续增加 Follower FE，但几乎是不必要的。  
> 3. 通常一个 FE 节点可以应对 10-20 台 BE 节点。建议总的 FE 节点数量在 10 个以下。而通常 3 个即可满足绝大部分需求。  

#### 删除 FE 节点

使用以下命令删除对应的 FE 节点：

```ALTER SYSTEM DROP FOLLOWER[OBSERVER] "fe_host:edit_log_port";```

> FE 缩容注意事项：  
> 1. 删除 Follower FE 时，确保最终剩余的 Follower（包括 Master）节点为奇数。  
> 2. 当删除一个 FE 后，不能再使用相同的 fe_host:edit_log_port 添加 FE。新的 FE 必须使用新的 ip 或者新的 edit_log_port。

### BE 扩容缩容

用户可以通过 mysql 客户端登陆 Master FE。通过:

```SHOW PROC '/backends';```

来查看当前 BE 的节点情况。

也可以通过前端页面连接：```http://fe_hostname:fe_http_port/backend``` 或者 ```http://fe_hostname:fe_http_port/system?path=//backends``` 来查看 BE 节点的情况。

以上方式，都需要 Palo 的 root 用户权限。

BE 节点的扩容和缩容过程，不影响当前系统运行以及正在执行的任务，并且不会影响当前系统的性能。数据均衡会自动进行。根据集群现有数据量的大小，集群会在几个小时到1天不等的时间内，恢复到负载均衡的状态。集群负载情况，可以参见 **前端页面** 一节中， **system** 小节的 **backends** 介绍。

#### 增加 BE 节点

BE 节点的增加方式同 [安装编译文档](https://github.com/baidu/palo/blob/master/docs/admin_guide/install.md) 中 **多 BE 部署** 一节中的方式相同。

> BE 扩容注意事项：  
> 1. BE 扩容后，Palo 会自动根据负载情况，进行数据均衡，期间不影响使用。

#### 删除 BE 节点

删除 BE 节点有两种方式：DROP 和 DECOMMISSION

DROP 语句如下：

```ALTER SYSTEM DROP BACKEND "be_host:be_heartbeat_service_port";```

**注意：DROP BACKEND 会直接删除该 BE，并且其上的数据将不能再恢复！！！所以我们强烈不推荐使用 DROP BACKEND 这种方式删除 BE 节点。当你使用这个语句时，会有对应的防误操作提示。**

DECOMMISSION 语句如下：

```ALTER SYSTEM DECOMMISSION BACKEND "be_host:be_heartbeat_service_port";```

> DECOMMISSION 命令说明：  
> 1. 该命令用于安全删除 BE 节点。命令下发后，Palo 会尝试将该 BE 上的数据向其他 BE 节点迁移，当所有数据都迁移完成后，Palo 会自动删除该节点。  
> 2. 该命令是一个异步操作。执行后，可以通过 ```SHOW PROC '/backends';``` 看到该 BE 节点的 isDecommission 状态为 true。表示该节点正在进行下线。  
> 3. 该命令**不一定执行成功**。比如剩余 BE 存储空间不足以容纳下线 BE 上的数据，或者剩余机器数量不满足最小副本数时，该命令都无法完成，并且 BE 会一直处于 isDecommission 为 true 的状态。  
> 4. DECOMMISSION 的进度，可以通过 ```SHOW PROC '/backends';``` 中的 TabletNum 查看，如果正在进行，TabletNum 将不断减少。  
> 5. 该操作可以通过:  
> 		```CANCEL ALTER SYSTEM DECOMMISSION BACKEND "be_host:be_heartbeat_service_port";```  
> 	命令取消。取消后，该 BE 上的数据将维持当前剩余的数据量。后续 Palo 重新进行负载均衡

**对于多租户部署环境下，BE 节点的扩容和缩容，请参阅 [多租户设计文档](https://github.com/baidu/palo/wiki/Multi-Tenant)。**

### Broker 扩容缩容

Broker 实例的数量没有硬性要求。通常每台物理机部署一个即可。Broker 的添加和删除可以通过以下命令完成：

```ALTER SYSTEM ADD BROKER broker_name "broker_host:broker_ipc_port";```
```ALTER SYSTEM DROP BROKER broker_name "broker_host:broker_ipc_port";```
```ALTER SYSTEM DROP ALL BROKER broker_name;```

Broker 是无状态的进程，可以随意启停。当然，停止后，正在其上运行的作业会失败，重试即可。

## Palo 升级

Palo 可以通过滚动升级的方式，平滑进行升级。建议按照以下步骤进行安全升级。

> 注：  
> 1. 以下方式均建立在高可用部署的情况下。即数据 3 副本，FE 高可用情况下。  
> 2. 进程是否启动成功的判断，请参阅后面 **常见问题** 章节。

1. 测试 BE 升级正确性
	1. 任意选择一个 BE 节点，部署最新的 palo_be 二进制文件。
	2. 重启 BE 节点，通过 BE 日志 be.INFO，查看是否启动成功。
	3. 如果启动失败，可以先排查原因。如果错误不可恢复，可以直接通过 DROP BACKEND 删除该 BE、清理数据后，使用上一个版本的 palo_be 重新启动 BE。然后重新 ADD BACKEND。（**该方法会导致丢失一个数据副本，请务必确保3副本完整的情况下，执行这个操作！！！**）

2. 测试 FE 元数据兼容性（重要！!元数据兼容性异常很可能导致数据无法恢复！！）
	1. 单独使用新版本部署一个测试用的 FE 进程（比如自己本地的开发机）。
	2. 修改测试用的 FE 的配置文件 fe.conf，将所有端口设置为**与线上不同**。
	3. 在 fe.conf 添加配置：cluster_id=123456
	4. 在 fe.conf 添加配置：metadata\_failure_recovery=true
	5. 拷贝线上环境 Master FE 的元数据目录 palo-meta 到测试环境
	6. 将拷贝到测试环境中的 palo-meta/image/VERSION 文件中的 cluster_id 修改为 123456（即与第3步中相同）
	7. 测试环境的 palo-meta/image/ROLE 文件中的，如果内容为 FOLLOWER，改为 OBSERVER。
	8. 在测试环境中，运行 sh bin/start_fe.sh 启动 FE
	9. 通过 FE 日志 fe.log 观察是否启动成功。
	10. 如果启动成功，运行 sh bin/stop_fe.sh 停止测试环境的 FE 进程。
	11. **以上 2-7 步的目的是防止测试环境的FE启动后，错误连接到线上环境中。**

3. 升级准备
	1. 在