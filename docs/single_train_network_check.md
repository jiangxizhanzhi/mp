# 单兵训练跨云网络验收

`single_train_network_check.py` 是独立脚本，不修改 BC、MP、CPCloud 代码。默认使用内置的 36 个“2026届研究生”账号，`--count` 可设为 1 到 36，默认 36。预检不会创建训练；加 `--execute` 后通过 BC 正常认证入口启动，每个账号只发一次创建请求。未结束的请求会持续观察数据库关联记录，不会自动重试创建或关闭房间。

使用 `--check-existing` 可独立复查已有训练实例的管理网络，仅读取数据库并发送 ICMP，不调用 HTTP API、不登录、不创建、重启或关闭实例。该模式与 `--execute` 互斥，不需要密码、JWT、平台网关或 OpenSSL。

GitHub 仓库中的脚本位于 `scripts/single_train_network_check.py`，测试位于同目录的 `test_single_train_network_check.py`，本文位于 `docs/single_train_network_check.md`。现场只需下载脚本一个文件，运行参数保持不变。

## 依赖与准备

在能够访问现场跨云网络的 Linux 服务器执行。T4 项目既有脚本已确认现场 root 可直接免密执行 `mysql` 登录 MariaDB；本脚本沿用该方式，只执行只读查询，不需要配置数据库主机、账号、密码，也不需要 PyMySQL。`MYSQL_BIN` 可覆盖 mysql 客户端路径。

脚本面向离线环境，Python 部分只使用标准库，**无需安装任何 Python 第三方包，不运行 pip，不下载依赖**。HTTP 请求使用标准库 `urllib`；原始密码编码调用系统已有的 `openssl`，与平台正常客户端编码一致。

需要 Python 3.7 及以上，以及系统已有的 `mysql`、`ping`、`openssl` 命令。在现场脚本目录先检查：

```bash
python3 --version
command -v python3 mysql ping openssl
```

第二条命令应打印四个可执行文件路径。预检的密码模式只需 Python 和 mysql；实际启动及网络验收需要 ping，原始密码模式还需要 openssl。使用 `--sessions` 或 `--login-password-format client` 时不调用 openssl。`OPENSSL_BIN` 可覆盖 openssl 路径，例如 `export OPENSSL_BIN=/usr/bin/openssl`。脚本直接访问平台网关，不使用终端中的 HTTP 代理配置，不需要服务器连接互联网。

`--check-existing` 只需 Python、mysql 和 ping；沿用同一台现场服务器上的免密只读数据库查询与网络探测能力。

### 账号与认证

默认账号已预置在脚本的 `PRESET_USERNAMES` 中，无需准备 `accounts.json`，也无需传 `--accounts` 或预先准备 JWT。来源是 2026-11-26 的 `diagnostics/all_databases.sql`：通过 `mp_auth_org` → `mp_auth_tenant_user` → `mp_auth_user` 确认组织“2026届研究生”（用户所说的“2026级研究生”），组织 ID 为 `a3ff7af0ec1e429c99f7517ee7e41a91`，恰好 36 个账号，备份中均已启用、已审核且有登录记录。

这 36 个用户名按字母顺序固定，`--count N` 使用前 N 个；首个是 `caoran`，末个是 `zhouzixin`。11 月 4 日与 11 月 26 日备份中的同名账号 ID 不同，因此脚本运行时按固定用户名及组织归属查询当前 ID，不沿用历史 ID。只核对选中的前 N 个账号；如果账号缺失、组织不符、禁用、未审核、无登录记录或已有同模板房间，本批停止，不自动换用其他账号。JSON 报告包含账号 ID 和用户名。

统一原始密码按本次要求预置为 `Axctfoj01`。可用 `--password '其他密码'` 或环境变量 `TRAIN_TEST_PASSWORD` 覆盖，优先级为命令行、环境变量、内置密码。预检不需要密码。正常前端登录使用的编码参数 `B13H089Y` 已作为默认值内置，与前端 `@cyber/helper` 依赖包中的 `encryptPsw` 一致，**正常版本不再需要手动 export TRAIN_LOGIN_DES_KEY**；现场定制过该参数时仍可通过 `TRAIN_LOGIN_DES_KEY` 覆盖。脚本不从数据库或后端私有凭据读取参数。也可使用 `--login-password-format client --password '正常客户端已编码的密码'`，此时不需要 openssl 或编码参数配置。

如需覆盖内置账号，可通过 `--accounts /path/to/accounts.json` 指定自定义账号 ID 数组，或用 `TRAIN_ACCOUNTS_FILE` 指定文件；此时统一密码仍按上述优先级选择。脚本同目录的 `accounts.json` 不再自动读取。例如文件内容：

```json
["test-user-id-001", "test-user-id-002"]
```

若不同测试账号使用不同密码，文件可用 `{"test-user-id-001":"TRAIN_PASSWORD_001"}` 的映射格式，分别读取对应环境变量；显式传入 `--password` 会统一覆盖这些密码。映射模式不使用 `TRAIN_TEST_PASSWORD` 或内置密码作为缺失环境变量的替代值。

内置模式使用固定顺序；自定义账号模式保留按数据库 `mp_auth_user.last_login` 排序选择的行为。两种模式均按用户名排除 `admin`（不按角色表判断），并排除禁用、未审核、无登录记录及已有同模板房间的账号。密码模式下通过平台正常登录入口获取 JWT，校验登录用户及模板访问权限，全部通过后才开始启动。登录失败或出现验证码要求时停止本批，不重试、不绕过认证。实际登录可能更新账号最近登录时间；本批选定后不因更新重新排序。数据库 `password` 为 PBKDF2 摘要，不能直接作为原始密码使用，脚本不读取该字段或 `token_secret`。若已有正常认证会话，仍可使用 `--sessions 文件路径`（JSON 文件内容为账号 ID -> JWT 环境变量名的映射）；该参数与 `--accounts`、`--password` 互斥。

请求头使用精确的 `Content-Type: application/json`，正文仍以 UTF-8 编码。MP 的 `CustomUsernamePasswordAuthenticationFilter` 精确比较完整 Content-Type；旧脚本附加 `charset=utf-8` 会使该实现进入表单解析分支，读取不到 JSON 中的账号密码，返回 `MP-110003`（账号密码不正确）。若使用修正版后仍返回该码，应核对该账号的实际密码、`--password` / `TRAIN_TEST_PASSWORD` 覆盖值及客户端编码参数；`MP-110004` 则表示平台要求验证码，须通过正常登录流程处理。离线 HTTP 回归测试按 MP 的请求头分支规则复现了旧版的 `MP-110003`，并验证修正版能读取账号密码；未据此认定现场密码已验证通过。

## 运行示例

默认使用 `http://127.0.0.1` 作为平台网关（T4 现场历史记录存在 Nginx 监听 80 端口，具体 `/api/mp`、`/api/ojj` 路由仍需现场确认），账号为内置的“2026届研究生”36 人。可通过 `TRAIN_BASE_URL`、`TRAIN_ACCOUNTS_FILE` 覆盖默认值，或者使用 `--base-url`、`--accounts` 显式覆盖。

先预检（密码模式仅查询数据库，不进行登录、不启动）：

```bash
python3 single_train_network_check.py --template-name '实验模板名称'
```

单独复查 `result.md` 中这批前 30 个内置账号的当前已有实例（直接开始网络探测，不加 `--execute`）：

```bash
python3 single_train_network_check.py \
  --template-name '1-12多云环境漏洞利用与权限提升实验' \
  --count 30 --check-existing > network-recheck.json
```

该模式从当前数据库重新关联账号的现有房间、运行场景、VM 和管理地址，不读取 `result.md` 中的旧 IP。若某个账号的房间或场景已被替换，复查的是该账号当前房间；缺失、重复、已删除或未就绪的记录单独标记并跳过，其他就绪账号继续检查，不会补建房间。探测前再次核对房间及场景是否变化，变化时跳过网络探测。使用相同的重复 IP、地址来源和 180 秒网络就绪窗口规则。

`--accounts` 可指定账号 ID 清单并按文件顺序取前 `--count` 个，不需要任何账号认证信息；该模式不要求账号最近登录、启用或审核状态，仍排除 `admin`。`--sessions`、`--password` 不适用于此模式。JSON 中 `mode=CHECK_EXISTING`、`submission=NOT_REQUESTED`；`startup` 及 `summary.startup_*` 表示采集时的当前场景状态，并非本次发起过启动。无房间、未就绪等跳过项计入 `scene_network_not_completed`；全部账号都完成并通过网络检查才返回 `SUCCESS`。

执行全部 36 个账号的批量验收（使用内置密码和正常客户端编码参数）：

```bash
python3 single_train_network_check.py --template-name '实验模板名称' --execute > report.json
```

仅启动固定顺序的前 1 个或前 12 个账号，并可指定其他统一密码：

```bash
python3 single_train_network_check.py --template-name '实验模板名称' --count 1 --execute > report-1.json
python3 single_train_network_check.py --template-name '实验模板名称' --count 12 --password '其他密码' --execute > report-12.json
```

使用自定义清单（示例文件有两个账号，数量显式设为 2）：

```bash
python3 single_train_network_check.py --template-name '实验模板名称' --accounts ./accounts.json --count 2 --execute > report-custom.json
```

监控进度输出到 stderr，报告输出到 stdout。`--workers` 默认 12，`--startup-timeout` 默认 1800 秒，`--poll-interval` 默认 5 秒，`--ping-count` 默认 3。`--network-timeout` 默认 180 秒，`--network-poll-interval` 默认 5 秒，控制拓扑全部成功后的网络就绪复查。退出码：0（成功或预检通过），1（验收失败），2（预检或运行异常）。实例由平台正常创建，脚本不会自动销毁实例。

## 管理网口径（T4）

- 这里的管理网是服务器所在网络与不同厂商创建的虚拟机互联的网络，**不是 MP 的 `mgmt_ip` 字段**。
- 本地云：使用 `neutron.networks`、`externalnetworks`、`subnets` 定位实际外部网络。历史名称 `oj_ext`（可用 `--external-network` 修改）。使用实际 `neutron.ports` / `ipallocations` 中的固定 IP，按实例资源 ID 或对应 MP 端口资源 ID 关联。
- 外部厂商：按 `CreateHandler.createVirtualMachine` 的写回逻辑使用实例第一个端口（按 `order` 排序）的 IP，并核查 MAC 与厂商网段。当前代码对厂商二/三采取实际地址回读后写回逻辑；部署版本若比源码旧，地址可能缺失或陈旧。脚本只核验 MP 当前记录的地址和所在网段，不能独立证明厂商返回的地址与当前虚拟机完全一致。
- 历史现场网段：厂商一/三 `192.168.141.0/24`，厂商二 `192.168.140.0/24`。如实际现场配置已变，可用 `--vendor-cidr 1=实际CIDR` 等参数覆盖。OpenStack 网段从运行时 Neutron 读取，不使用历史固定网段。
- 同批实例重复 IP、无 IP、网段不匹配、虚拟机节点数量异常、启动失败都不会判为通过。

## 验收条件

1. 模板精确唯一；先用 BC 模板的 `topo_id` 匹配 `mp_cscene_cscene.id`，再用该记录的 `scene_config` 匹配模板插件节点的 `scene`，统计 `virtual_type=4`。综合场景或底层拓扑不存在、已删除时明确报关联错误，不混报成没有虚拟机。
2. 按每批实例的 BC 房间 → 本地场景 → MP 综合场景实例 → MP 运行场景链路跟踪 `event` / `event_status`。`local_scene.mp_scene_id` 匹配 `mp_cscene_cscene_instance.id`，该记录的 `scene` 才是 `mp_scene_scene.id`。初始化完成（`1,4`）仍需等待；成功终态取前端 `getSceneStatus` 使用的组合；综合场景实例或运行场景已删除、失败、超时均不通过。全部成功且在探测前二次核对仍正常，才进入网络探测。
3. 逐个节点核对 MP 生命周期状态与实际管理网地址，向该批实例已知地址发送 ICMP；无地址、地址重复或不属于对应网段时不发送。首轮无 ICMP 应答不立即失败，按批次轮询已分配的同一地址，直到应答或 180 秒网络就绪窗口耗尽。所有节点至少完成首轮探测；已在执行的探测可能略超等待窗口。
4. JSON 汇总每批场景、节点及探测结果。`mp_node_ready` 指 MP 状态正常，不代表虚拟机内的应用完成启动；`REACHABLE` 指 ICMP 已从当前服务器获得应答，不代表完整网络配置、SSH 或业务服务验证成功。`network_attempts` 为实际探测轮数，`network_elapsed_seconds` 为从网络验收开始至最后一次返回的累计时间，`network_timeout=true` 为就绪窗口内始终未应答。至少一个 ICMP 应答即为可达，不代表无丢包，且正常虚拟机可能禁用 ICMP。同批重复 IP 会直接失败，但目前不核验全量其他拓扑或物理网络上的 IP 冲突。`startup_seconds` 为从批量提交开始累计至观测到终态的时间，`create_consume_seconds` 为 MP 记录的实际创建耗时。监控出错后取消尚未发送的请求并保留部分报告（未知状态标 `UNKNOWN`），已经提交的请求不会自动重发或回收。

节点和端口的不同 `scene_element` 字段不能混用：云插件节点表的 `scene_element` 匹配基础节点表的 `node_id`；基础端口表的 `scene_element` 则匹配基础节点表自身的 `id`，查询端口时需要先关联基础节点表，再取 `node_id` 对应本批 VM。云插件端口表的 `scene_element_port` 匹配基础端口表的 `port_id`。各关联同时限定 `scene`。旧版将基础端口表的 `scene_element` 当成 `node_id`，会使厂商节点统一显示 `EXTERNAL_ADDRESS_MISSING`（没有发起网络探测），也会漏掉通过 MP 端口映射取得的本地地址。JSON 报告的 `cscene_instance_id` 保留 BC 关联的综合场景实例 ID，`scene_id` 使用实际运行场景 ID。

## 流程伪代码

```text
读取参数（数量 1 到 36，默认 36）
未指定自定义账号或会话文件时：
    取内置“2026届研究生”固定用户名的前 N 个，按组织查询当前 ID
    选择统一密码（命令行 > 环境变量 > 内置密码）
否则读取指定账号或会话清单
通过现场 mysql 只读查询：
    精确查找模板；统计模板 VM 数量；确认外部网络；核对本批账号条件
如果仅预检：
    输出待测试账号数量和模板节点数，不登录、不启动，结束
通过正常账号认证取得会话并验证模板权限
如果任何选中账号认证失败：
    不创建训练，结束
并发提交本批训练创建请求（默认 12 个工作线程，每账号只提交一次）
同时每 5 秒查询本批房间 → BC 本地场景 → MP 综合场景实例 → MP 运行场景：
    初始化完成仍继续等待
    记录 MP 成功、失败、删除和未知状态
    直到本批全部终态或达到超时时间
如果监控异常：
    取消尚未发送的请求，输出已有的部分报告，结束
如果存在失败或超时，或再次核对时实例已改变：
    全批网络检查标记跳过，输出启动报告，结束
对于本批各成功场景：
    找出 VM 节点，按实际提供方获取服务器可达网络地址
    若缺少地址、地址歧义或本批 IP 重复：标记失败，不探测
    否则仅检查此次实例所分配地址的 ICMP 可达性
    在网络就绪窗口内只复查尚未应答的已分配地址（默认 180 秒）
    结合 MP 节点生命周期状态、节点数量判定场景结果
输出账号/房间/场景/节点对应关系与汇总报告
```

## 验证范围

源码依据：BC `SingleRoomController` / `SingleRoomServiceImpl`，MP `BaseCloudPluginSceneElementModel.VirtualType` / `CreateHandler` / `HandlerCommon`，前端 `scene-websocket.js`，历史备份 `diagnostics/all_databases.sql` 与 `mp-project-session-history.md`。36 个内置用户名及组织归属已与 11 月 26 日备份核对；该备份不能证明当前账号状态或给定密码仍然有效。当前开发机没有 mysql 客户端，现场服务器无法直连。尚未验证真实接口、现场 mysql 连接、部署版本以及现场 ICMP。

使用 `-S` 禁止加载第三方 site-packages 后运行测试，验证脚本没有 Python 第三方包依赖；密码密文与原实现的空串、边界长度、中文测试向量逐字节一致。标准库 HTTP 已通过本机回环接口验证登录、会话校验、模板权限、创建请求、禁止重定向、不重试 POST 和错误信息处理。其余测试覆盖内置账号解析、1 到 36 的数量限制、固定顺序、密码覆盖、数据库 CLI 输入输出、批量状态及地址识别，不访问真实服务器：

```bash
# 在仓库 scripts 目录中运行
cd scripts
python3 -S -m unittest -v test_single_train_network_check.py
```

关联回归测试使用标准库 SQLite 实际执行脚本的查询（仅转换参数占位符），刻意区分综合场景、底层拓扑、综合场景实例、运行场景以及节点/端口记录 ID 和拓扑 ID，覆盖缺失/已删除映射、状态查询、跨场景隔离、本地 Neutron 地址、端口映射地址及厂商首端口地址。这些离线测试不能替代现场 MariaDB、真实启动与网络验收。

已有实例模式的测试覆盖 30 个账号/90 个节点、不调用登录或创建接口、账号 ID 清单无需认证信息、房间缺失/重复、场景已删除/未就绪/探测前被替换，以及命令行互斥和无网关/密码配置运行；同时保留原批量创建和预检模式的回归测试。
