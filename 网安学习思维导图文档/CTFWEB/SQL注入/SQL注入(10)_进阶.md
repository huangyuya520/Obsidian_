
# PostgreSQL数据库相关sql注入知识点


## 补：PostgreSQL介绍
==**PostgreSQL** 是一款开源的对象-关系型数据库管理系统（ORDBMS），默认监听 **5432** 端口。==在网络安全与 SQL 注入防护领域，它以**严格的 SQL 标准合规性、强类型检查、原生支持堆叠查询**以及**强大的扩展机制**著称：对防御者而言，它的权限颗粒度和强类型校验提供了扎实的底层防线；但一旦因配置不当或高权限运行而遭遇 SQL 注入，其内置的命令执行与文件操作特性也会使危害迅速扩大至操作系统层。



例：

![](20270101_142505.jpg)



### 一、底层架构与逻辑层级

PostgreSQL 采用**多进程架构**（而非 MySQL 的多线程架构）。下图展示了其核心运行结构：主控进程 **Postmaster** 监听连接请求，每接入一个客户端便派生独立的 **Backend Process** 进行处理，多个后端进程共享 **Shared Memory**，并由 **Logging Collector** 等后台工具进程（Utility Processes）统一管理日志（**Log files**）与底层磁盘数据文件（**Data Files**、**Physical Files**）。



==从安全视角看，这一架构带来两个关键特征：==

- **操作系统级强制降权**：PostgreSQL 禁止以 Linux 的 `root` 身份启动，所有 `Backend Process` 默认运行在低权限的系统账号（通常是 `postgres`）下，天然限制了数据库被攻破后的直接 OS 权限。
    
- **严格的逻辑隔离层级**：其数据组织结构为 **Database Cluster（实例） → Database（数据库） → Schema（模式，默认 `public`） → Table / View / Function（对象）**。与 MySQL 不同，PostgreSQL **不支持单连接直接跨库查询**（除非显式安装并授权 `dblink` 或 `postgres_fdw` 外部数据封装扩展），这使得注入攻击的默认影响面被收敛在当前连接的数据库内部。




在信息收集与元数据审计中，核心依赖两套系统视图：

- **`information_schema`**：遵循 ANSI SQL 标准的视图（如 `information_schema.tables`、`information_schema.columns`）。
    
- **`pg_catalog`**：PostgreSQL 原生底层系统目录，包含更丰富的安全元数据，例如 `pg_database`（库列表）、`pg_tables`（表列表）、`pg_roles`（角色与权限）、`pg_shadow`（含密码哈希，仅超级用户可读）以及 `pg_stat_activity`（当前活跃会话与执行语句）。


例：
![](20270101_143020.jpg)









### PostgreSQL数据库中的存储结构和相关表
PostgreSQL 的核心特征在于“==逻辑上强隔离、物理上基于 OID 映射、元数据双轨并存==”。理解它的存储布局与系统表结构，能帮助防御者准确评估 SQL 注入的横向影响范围（Blast Radius）、识别针对原生目录的探测流量，并完成数据库与操作系统层的联动加固。


#### 一、逻辑存储结构：多层级隔离与安全边界

PostgreSQL 的逻辑组织呈严格的四级树状结构：**Database Cluster（数据库集簇） → Database（数据库） → Schema（模式） → Database Objects（表、视图、索引、函数等）**。

- **Database Cluster（数据库集簇 / 实例）**：由单个 PostgreSQL 服务进程统一管理的一组数据库集合，共享同一套全局角色（Role）和表空间（Tablespace）定义。
    
- **Database（数据库）与默认内置库**：每个新建实例默认包含三个数据库：
    
    - `postgres`：默认的管理与连接用数据库。
        
    - `template1`：新建数据库时的默认模板。**安全风险在于**：若高权限攻击者向 `template1` 植入恶意函数或触发器，后续所有新建的业务库都会自动继承该后门。
        
    - `template0`：只读的纯净原始模板，用于恢复或创建不同字符集的新库。
        
    - **天然隔离边界**：客户端每次连接只能绑定到一个具体 Database，原生 SQL **无法直接跨库查询**（不同于 MySQL 的 `db_name.table_name`）。这意味着在未启用 `dblink` 或 `postgres_fdw` 扩展的情况下，SQL 注入默认无法直接读取同实例下的其他业务库数据。
    
- **Schema（模式）与 `search_path`**：Schema 是数据库内部的命名空间，用于逻辑分组。每个库默认包含三个关键模式：存放业务表的 **`public`**、存放原生系统目录的 **`pg_catalog`** 以及存放标准元数据视图的 **`information_schema`**。
    
    - 当 SQL 语句未显式指定模式前缀（如只写 `SELECT * FROM users`）时，引擎按 `search_path` 参数顺序依次查找对象。如果未收紧低权用户对 `public` 模式的创建权限，就可能诱发 **Schema 劫持（特洛伊木马对象攻击）**。
    
- **Tablespace（表空间）**：连接逻辑对象与物理磁盘路径的桥梁，允许管理员将特定数据库或表存放到主数据目录之外的指定挂载点。


例：

![](20270101_143259.jpg)






#### 二、物理存储结构：`$PGDATA` 目录与 OID 映射

在操作系统磁盘上，整个 **database cluster** 对应一个主数据目录 **`$PGDATA/`**（即 `base directory`）。下图展示了其核心物理布局：PostgreSQL 不直接以库名或表名命名磁盘文件，而是为每个数据库和表分配唯一的数字标识符 **OID（Object Identifier）**，并将各数据库存放在 `base/` 下对应的 OID 子目录中（如 `1/(template0)`、`12891/(template1)`、`12896/(postgres)`），每个数据表在磁盘上由对应 OID 的数据文件以及空闲空间映射（free-space maps）与可见性映射（visibility maps）等附属文件组成。


例：
![](Pasted%20image%2020270101143750.png)














































































































































































































