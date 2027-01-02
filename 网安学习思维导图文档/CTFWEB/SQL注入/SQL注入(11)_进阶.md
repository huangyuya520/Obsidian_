
# PostgreSQL RCE手法


## 手法一：CVE-2019-9193高权限命令执行
**CVE-2019-9193** 通常被称为 PostgreSQL 的“已认证远程命令执行（RCE）漏洞”，其本质是滥用 PostgreSQL 自 9.3 版本引入的内置功能 **`COPY ... FROM/TO PROGRAM`**。在拥有数据库超级用户（`SUPERUSER`）权限或被授予内置高危角色 `pg_execute_server_program` 的前提下，攻击者可以直接在数据库服务器操作系统上以 PostgreSQL 服务进程账户的身份执行任意系统命令。


>注：需要特别注意的是，**PostgreSQL 官方明确认定这不是安全漏洞，而是一项按预期设计的功能**。但在 Web 安全与 SQL 注入防护视角下，一旦高权限数据库账号凭证泄露，或者应用存在支持执行多语句（堆叠查询）的高权限 SQL 注入，它就会成为从“数据库层失陷”迈向“服务器操作系统 GetShell”最直接的路径之一。


例：
![](20270102_124954.jpg)





### 技术原理与机制

#### 1. 语法与功能来源

PostgreSQL **9.3.0** 新增了将 `COPY` 命令与外部程序管道对接的能力，原本用于 DBA 在服务端直接做数据压缩、格式转换或拉取外部数据源，省去中转临时文件。官方标准语法如下：

例：
```
-- 将外部程序的标准输出读入数据库表
COPY table_name [ ( column_name [, ...] ) ] FROM PROGRAM 'command' [ ... ];

-- 将表或查询结果通过管道送入外部程序的标准输入
COPY { table_name [ ( column_name [, ...] ) ] | ( query ) } TO PROGRAM 'command' [ ... ];
```


- **服务端执行 vs 客户端执行**：SQL 语句中的 `COPY ... PROGRAM` 始终在**数据库服务器本机**执行，调用方是运行 PostgreSQL 服务的操作系统用户（Linux 下通常为 `postgres`）。这与 `psql` 客户端工具中的 `\copy ... PROGRAM` 元命令不同——后者在客户端本机执行。
    
- **非零退出码约束**：外部命令如果以非零状态码退出，该 `COPY` 语句会报错中止。



#### 2. 权限门槛

- ==**PostgreSQL 9.3 – 10.x**==：仅限 **`SUPERUSER`** 执行 `COPY ... PROGRAM`。
    
- ==**PostgreSQL 11.2 及以上**==：官方新增了三个预定义高危角色——`pg_read_server_files`、`pg_write_server_files` 和 **`pg_execute_server_program`**。管理员可以将 `pg_execute_server_program` 授予非超级用户，使其无需完整的 `SUPERUSER` 权限即可通过 `COPY ... PROGRAM` 运行服务端程序。




#### 3. 典型验证方式
见两种触发形态，防御者需要同时关注：

例：
```
-- 形态 A：FROM PROGRAM（常用于带回显读取命令输出，需要建表承接结果）
CREATE TABLE cmd_exec(cmd_output text);
COPY cmd_exec FROM PROGRAM 'id';
SELECT * FROM cmd_exec;
DROP TABLE cmd_exec;

-- 形态 B：TO PROGRAM（无需建表，直接触发命令执行，常用于盲执行或外带）
COPY (SELECT '') TO PROGRAM 'whoami';
```


>安全规则不能只盯着 `CREATE TABLE` 或 `COPY ... FROM PROGRAM`——`COPY ... TO PROGRAM` 同样能直接拉起系统命令


例：
![](20270102_125400.jpg)









## 手法二：UDF命令执行
**UDF（User-Defined Function，用户自定义函数）命令执行**==本质上是滥用数据库合法的 **C 语言扩展加载机制**，将外部共享库（Linux 下的 `.so` 或 Windows 下的 `.dll`）写入目标主机并加载进数据库服务进程空间，从而把 SQL 执行权转化为操作系统命令执行权==。

例：
![](Pasted%20image%2020270102130324.png)




### 一、权限边界与进程架构
理解 UDF 为什么能形成高危 RCE，关键在于看清 PostgreSQL 的进程边界：


例：
![](Pasted%20image%2020270102130428.png)



在 PostgreSQL 的多进程模型中，`Postmaster` 负责监听连接并为每个客户端请求派生独立的 **`Backend Process`**（后端工作进程）。所有 SQL 解析、查询执行以及 `LANGUAGE C` 动态库加载都直接运行在 `Backend Process` 的内存地址空间内，而非某个受限沙箱中。一旦共享库被加载，其中的原生 C 代码不仅拥有读取或破坏 **`Shared Memory`**（共享内存）与 **`Data Files`**（数据文件）的能力，还能直接以运行数据库服务的操作系统账户（Linux 下常见为 `postgres`）身份调用系统 API。

从前置条件来看，该手法通常需要同时满足以下要素：

- **超级用户权限**：PostgreSQL 的权限模型将 `C` 定义为不受信任语言（Untrusted Language），默认仅超级用户（Superuser）可以执行 `CREATE FUNCTION ... LANGUAGE C`。即使在 PostgreSQL 11 及以上版本中被授予了 `pg_write_server_files` 等文件写入内置角色，没有超级用户权限也通常无法注册 C 函数。
    
- **多语句执行能力**：注册函数属于 DDL 语句（`CREATE FUNCTION`），在 SQL 注入场景下一般需要驱动或应用层允许堆叠查询（Stacked Queries，通过分号 `;` 执行多条语句）。
    
- **可写且允许加载执行的路径**：服务端需存在 `postgres` 进程可写的目录（如未配置特殊限制时的 `/tmp`），且文件系统挂载选项未启用 `noexec`。






### 二、核心技术机制拆解


#### 1. 大对象（Large Object）的文件写入机制

与 MySQL 常用 `INTO DUMPFILE` 直接写二进制不同，PostgreSQL 在历史和常见实践中多借助**大对象**机制将二进制数据先存入数据库、再导出到服务器磁盘：

- **数据分片存储**：大对象通过唯一整数 OID 标识，底层按页切分（通常每页 2KB，即 `LOBLKSIZE`）保存在系统表 `pg_largeobject` 中。
    
- **接口演进**：早期或部分宽松环境中常看到直接向 `pg_largeobject` 插入解码后字节的 SQL（如搭配 `decode(..., 'hex')` 或 `'base64'`）；在 PostgreSQL 9.4 及后续版本中，更规范的写入方式是调用内置函数 `lo_create(oid)` 创建对象，再分段调用 `lo_put(oid, offset, data)`（或结合 `lo_open`、`lowrite`）写入字节，以规避单条 SQL 长度上限或对系统表的直接写入限制。
    
- **文件落地与清理**：最后调用 `lo_export(oid, '/path/to/library.so')` 将二进制内容从数据库完整导出到操作系统路径。导出完成后，攻击行为也常伴随 `lo_unlink(oid)` 删除大对象记录以降低残留特征。


#### 2. `CREATE FUNCTION` 与动态库校验（`PG_MODULE_MAGIC`）

文件落地后，注册阶段对应的典型 SQL 语法结构如下（此处使用占位名称说明语法特征）：

例：
```
CREATE OR REPLACE FUNCTION example_udf(text)
RETURNS text
AS '/path/to/example.so', 'example_udf'
LANGUAGE C STRICT;
```


这个阶段有两个关键的技术细节：

- **路径控制与 `$libdir`**：PostgreSQL 正常扩展一般放在 `dynamic_library_path` 指向的目录（以 `$libdir/...` 引用）。但超级用户可以直接向 `AS` 子句传入绝对路径，绕过默认库目录限制。
    
- **ABI 与 Magic Block 校验**：自 PostgreSQL 8.2 起，官方要求所有 C 扩展动态库包含 `PG_MODULE_MAGIC;` 宏（位于 `fmgr.h` 中），用于在加载时向数据库声明编译时的主版本号、指针宽度及其他 ABI 参数。如果编译环境与目标服务器不匹配（例如跨主版本如 PG 13 与 PG 15 混用，或 CPU 架构不同），`dlopen()`/`LoadLibrary()` 后的校验会直接报错并拒绝加载。同时，PostgreSQL 10 之后通常要求采用 V1 函数调用约定（`PG_FUNCTION_INFO_V1`）。


一旦注册成功并通过 `SELECT example_udf('...')` 触发调用，该动态库里的导出符号（若内部调用了 `system()`、`popen()` 等标准库函数）便会完成从 SQL 到 OS 命令的执行跨越。

































例：

![](20270102_130732.jpg)














































































































































