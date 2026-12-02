# 配置文件与生效方式

本文补齐首页更新日志涉及的配置项，供运维维护现有站点使用。示例均为**合并到原文件的片段**，不能替换包含数据库、集群、认证等必填项的完整文件。域名、用户和凭据均为占位值；在线权限另见 [Pro/Free 差异](editions.md)。

<a id="paths"></a>
## 文件放在哪里、如何应用

以下路径以当前 CLI 生成的 Compose 为准，相对路径从部署目录计算；自定义挂载或 `SCOW_CONFIG_PATH` 应以实际容器配置为准。

| 宿主机文件 | 容器内路径/用途 | 本文涉及的读取服务 |
| --- | --- | --- |
| `install.yaml` | CLI 的输入，不是应用内的 `mis.yaml` | CLI 将字段转换为 Compose 环境变量、端口和挂载 |
| `config/mis.yaml` | `/etc/scow/mis.yaml` | `mis-server`、`mis-web`；Auth 无 MIS 连接时也有用户规则文件读取路径 |
| `config/common.yaml` | `/etc/scow/common.yaml` | MIS、Portal、Auth 的公共配置，如密码规则和 API 认证 |
| `config/auth.yaml` | `/etc/scow/auth.yaml` | `auth`，如 LDAP 属性映射 |
| `config/portal.yaml` | `/etc/scow/portal.yaml` | `portal-server`、`portal-web` |
| `config/clusters/<集群ID>.yaml` | `/etc/scow/clusters/<集群ID>.yaml` | 集群适配器地址、登录节点及可选代理网关 |
| `config/apps/<应用ID>.yml` | `/etc/scow/apps/<应用ID>.yml` | Portal 读取应用定义；集群专属定义可放 `config/clusters/<集群ID>/apps/`，同名覆盖公共定义 |
| `config/pathWhiteList.txt` | `/etc/scow/pathWhiteList.txt` | Pro 的 `portal-server` 目录白名单 |

配置读取优先级是同名 `.yml` → `.yaml` → `.json`。已有 `mis.yml` 时新增 `mis.yaml` 不会覆盖它，应修改实际被读取的文件，避免保留两份同名配置。

挂载 YAML 多在进程启动时读取。按下表重启受影响服务；在线保存成功的配置按对应章节生效，不要为每次在线保存重启整个平台。

| 改动 | 应用方式（仅列本文配置） |
| --- | --- |
| Free `mis.systemSettings` | 重启 `mis-server`，启动时向 Redis 同步策略；Cookie 名称变更后重新登录，Web 端有效名称缓存最长约 60 秒 |
| SMTP 文件配置 | 重启 `mis-server`；同步更新 `mis-web` 启动时的邮件配置展示时也重启 `mis-web` |
| 用户名规则/公共密码规则 | 重启 `mis-server mis-web portal-web auth`，使文件读取方使用同一份规则 |
| 作业费用精度/最低收费额 | 重启 `mis-server mis-web` |
| LDAP 属性映射 | 重启 `auth` |
| Free 静态下载、预览/编辑大小限制 | 重启 `portal-server portal-web` |
| 应用 YAML | 在管理系统“资源管理 → 应用管理”点击“立刻同步应用”，成功后重新打开应用列表/表单 |
| Compose 环境变量、端口、挂载 | 重建改动的服务；`restart` 不会更新容器环境变量 |

例如只修改挂载的 Free 安全策略时：

```bash
docker compose restart mis-server
```

修改 `install.yaml` 后，先备份现有 Compose，用当前 CLI 生成候选文件并比较，保留原有镜像选择、自定义配置和 override：

```bash
./cli -c ./install.yaml generate -o ./docker-compose.candidate.yml
```

核对并合并候选配置后，在原部署使用的同一套 Compose 文件/项目参数下检查并应用。例如仅修改 `auth` 环境变量：

```bash
docker compose config --quiet
docker compose up -d --no-deps --force-recreate auth
```

应用前备份原配置和密钥；恢复时还原原配置，按同样的服务范围重启或重建。不要删除 Redis、数据库或业务卷来“刷新配置”。

<a id="smtp"></a>
## SMTP 与通知队列

Pro 可在线保存、清除和测试 SMTP；Free 由运维维护 `config/mis.yaml`，没有在线保存/清除/测试能力：

```yaml
mail:
  host: smtp.example.org
  port: 465
  secure: true
  user: sender@example.org
  password: "REPLACE_WITH_SMTP_CREDENTIAL"
  from: sender@example.org
  misWebUrl: https://ascow.example.org/mis
```

`host` 为 SMTP 主机，`port` 默认 465，`secure` 默认 `true`；`user`、`password`、`from` 可选，发件地址未填时使用 `user`。需要认证的邮件服务应完整填写凭据。字段是 **`from`，不是旧更新日志中的 `form`**；不用另建 `mail.yaml`。`misWebUrl` 必须填写用户可访问的含协议地址，不能保留默认 localhost；站点设置中的 URL 也应正确，邮件链接优先使用有效站点 URL。

**已有数据库邮件配置优先于 YAML，Free 也保留此读取优先级。** 从已有环境切换配置前，核对设置页有效 SMTP；不能假定修改文件或移除 `mail` 就能覆盖/停用已有配置，也不能通过 Free 的只读页面清除旧值。此类迁移须由运维确认配置来源，不应让用户直接改库。

Pro 的以下字段可合并到同一个 `mail` 对象作为文件默认值；数据库在线配置仍优先。Free 未包含通知合并队列，不要将这些字段写入 Free 作为启用办法。

| Pro `mail` 字段 | 默认值 | 允许范围 |
| --- | ---: | --- |
| `aggregationMinutes` | 5 | 1–1440 整数分钟 |
| `userSendIntervalMinutes` | 1 | 0–1440 整数分钟，0 关闭此间隔 |
| `accountSendIntervalMinutes` | 1 | 0–1440 整数分钟，发件账号发送间隔 |
| `maxAttempts` | 5 | 1–10 整数 |
| `failedRetentionDays` | 30 | 1–90 整数天 |

队列与即时邮件的区别见[通知与邮件](notifications.md)。Free 找回密码仍有收件邮箱和请求 IP 的 60 秒请求冷却，不能将“没有 Pro 共享安全邮件冷却”理解为 Free 没有限流。

<a id="security"></a>
## Free 登录安全、MFA 和会话

当前 Free 的受限在线策略由 **`config/mis.yaml` 顶层 `systemSettings`** 配置。下面启用验证码、失败限制、可选 MFA、信任设备和单会话：

```yaml
systemSettings:
  singleSession: true
  sessionCookieName: SCOW_USER
  captcha:
    enabled: true
  loginFailureLimit:
    enabled: true
    temporaryLockAttempts: 5
    temporaryLockMinutes: 10
    permanentLockAttempts: 10
    textCaptchaAttempts: 3
  mfa:
    enabled: true
    required: false
    allowTrustedDevice: true
```

| 字段 | 类型与约束/默认行为 |
| --- | --- |
| `singleSession` | 布尔值；未配置且无既有站点值时默认 `false` |
| `sessionCookieName` | 字母开头，随后只允许字母、数字、下划线、短横线，最多 64 字符；默认 `SCOW_USER` |
| `captcha.enabled` | 布尔值；无在线/文件配置时 Auth 还可回退 `auth.yaml` 的 `captcha.enabled` |
| `loginFailureLimit.enabled` | 布尔值；默认关闭 |
| `temporaryLockAttempts` / `temporaryLockMinutes` | 大于等于 1 的整数；默认 5 次、10 分钟 |
| `permanentLockAttempts` | 大于等于 0 的整数；默认 10，0 关闭永久锁定，非 0 必须大于临时锁定次数 |
| `textCaptchaAttempts` | 大于等于 1 的整数；默认 3 次 |
| `mfa.enabled` / `required` / `allowTrustedDevice` | 布尔值，默认均 `false`；后两项须在 MFA 开启时才有作用 |

`systemSettings` 中显式给出的安全模块以及会话字段优先于对应数据库值；未提供的模块/会话字段继续使用既有值或默认值。重启 MIS 后将有效策略同步至 Redis，Auth 使用同一 Redis 的策略。Pro 使用系统设置在线管理这些策略，不能把这个 **Free 专用字段**当作 Pro 配置接口。

首页旧示例 `auth.yaml singleSession: "on"` 虽仍有兼容字段定义，当前实际登录判定读取 MIS 同步的站点策略，不能单靠该旧字段开启。个人 MFA 绑定、认证和删除信任设备在 Free 仍可用，操作见[登录与安全](security.md)。

### MFA 种子和 Auth 到 MIS 的连接

两版当前 CLI 均要求 `install.yaml` 的 `mis.configEncryptSeed` 至少 32 字符。仅在初始化时生成一次并妥善保存：

```yaml
mis:
  configEncryptSeed: "REPLACE_WITH_A_STABLE_RANDOM_SEED_OF_AT_LEAST_32_CHARACTERS"
```

CLI 对种子作 SHA-256，将十六进制摘要放入 **`mis-server` 的 `MIS_CONFIG_ENCRYPT_KEY`**，并在部署 MIS 时给自带 **`auth` 注入 `MIS_SERVER_URL=mis-server:5000`**。这些是 Compose 环境变量，不是 `mis.yaml` 字段。不要直接把种子原文当作既有环境的加密 key；手工 Compose 须保留现有有效 key，升级和重启都不能重新随机生成。

若启用了 `common.yaml` 的 `scowApi.auth.token`，Auth 用户规则 RPC 会使用 `SCOW_API_AUTH_TOKEN`，未设环境变量时回退读取该文件 token；各服务须使用匹配配置。这里不需要另造 `JWT_KEY`。变更实际 Compose 环境变量后只重建相关服务；MIS 加密 key 关系到已有 MFA 数据，不能将换 key 当作修复登录的办法。

<a id="users"></a>
## 用户名、密码与 LDAP 单位映射

Free 用户名规则位于 `config/mis.yaml`：

```yaml
createUser:
  builtin:
    userIdPattern:
      regex: '^[a-z][a-z0-9_]{2,39}$'
      errorMessage:
        i18n:
          default: "用户名须为3至40位，以小写字母开头，只含小写字母、数字和下划线"
          zh_cn: "用户名须为3至40位，以小写字母开头，只含小写字母、数字和下划线"
```

这是示例限制，不是内置默认长度。未配置规则时内置创建默认为 `^[a-z][a-z0-9_]*$`。旧 `createUser.userIdPattern` 已废弃；新规则优先使用 `createUser.builtin.userIdPattern`。使用内置创建还须 `createUser.enabled: true`、`type: builtin`（均为默认值）且认证服务支持创建。

密码规则属于 **`config/common.yaml`**，不是 `auth.yaml` 或 `mis.yaml` 的 `passwordPattern`：

```yaml
passwordPattern:
  regex: '^(?=.*[A-Za-z])(?=.*[0-9])(?=.*[!@#$%]).{12,64}$'
  errorMessage: "密码须为12至64位，包含字母、数字和 !@#$% 中至少一个符号"
```

正则与提示必须一致，先检查合法/非法样例。用户名和密码规则均是字符串正则加字符串或 `i18n` 提示，不能将 Pro 表单的预设选项直接当 YAML 字段。两版已有数据库用户规则都优先于文件；Pro 可在线清除覆盖恢复 YAML，Free 不能在线保存或清除，须先确认有效来源。规则用于之后的创建和改密，不会批量修改已有身份。

允许账户管理员创建不存在的用户时，实际字段在 `mis.yaml` 的 `addUserToAccount.accountAdmin`：

```yaml
addUserToAccount:
  accountAdmin:
    allowed: true
    createUserIfNotExist: true
```

两项默认均为 `true`，仍受角色范围、创建开关及认证服务能力约束。

LDAP 单位字段合并到已有 **`config/auth.yaml` 的 `ldap.attrs`**，保持正确缩进，保留其他 LDAP 配置：

```yaml
ldap:
  attrs:
    uid: uid
    name: cn
    mail: mail
    affiliation: description
```

`affiliation` 是可选的 LDAP 属性名，应与目录实际 schema 和写入权限匹配；添加映射不会自动给已有用户补单位数据。两版均适用，修改后重启 `auth`。

<a id="billing"></a>
## 计费精度与冻结费用

Free 在 `config/mis.yaml` 设置启动精度；Pro 此处作为文件初始/回退值，已有在线精度优先：

```yaml
jobChargeDecimalPrecision: 3
jobMinCharge: 0.001
```

`jobChargeDecimalPrecision` 只接受 **2、3、4**，默认 2。`jobMinCharge` 默认 0.01；正单价时须至少达到 `10^(-精度)`，例如精度 3 不可设为 0.0001，零单价不因此产生最低扣费。两项更改后重启 `mis-server mis-web`。Pro 单价表单的 0–4 位选择与该配置不同，Free 没有同一在线单价精度选项。

冻结费用刷新周期在两版均可在线设置，默认 **60 分钟**，范围 **1–1440 整数分钟**。后台按分钟检查是否达到周期；当前未提供 `mis.yaml frozenFee.enabled` 一类启用字段，不要把结束作业同步周期当作冻结刷新周期。冻结费用为正且不在账户白名单时，`余额 − 冻结费用 <= 有效封锁阈值` 会触发封锁并尝试取消该账户运行/排队作业。阈值来源与处理步骤见[计费与账户额度](billing.md)。

<a id="files"></a>
## 上传、静态下载与目录白名单

站点名称、URL、安全提示和上传扩展名黑名单在 **Pro/Free 均可由平台管理员在线保存**。黑名单按 `.exe` 形式逐项填写，服务端会去空白、转小写并去重；默认含 `.exe .bat .cmd .vbs .ps1 .dll .ocx .jsp .asp .aspx .py .lua .go`。保存后同步策略，不需要在 Free 发明一个上传黑名单 YAML 字段。网关上传大小另由 `install.yaml gateway.uploadFileSizeLimit` 控制，默认 `1G`，见下文 HTTPS/CLI 映射。

Free 下载策略在 `config/portal.yaml`，名单都是逗号分隔的**字符串**。默认 `enable: true`；关闭全局下载、只开放部分身份可用[版本差异中的示例](editions.md)。全局允许并排除特定用户/账户的例子：

```yaml
file:
  preview:
    limitSize: 50m
  edit:
    limitSize: 1m
  download:
    enable: true
    disableAccounts: "restricted1,restricted2"
    disableUsers: "user1,user2"
```

`enable: false` 时用 `enableAccounts`、`enableUsers` 作为例外；`true` 时用 `disableAccounts`、`disableUsers` 排除，任一对应账户或用户匹配即可影响权限。账户查询失败时拒绝下载。预览/编辑限制默认分别为 `50m`、`1m`，不授予下载权；修改后重启 `portal-server portal-web`。

Pro 目录白名单由管理页面维护，也对应宿主机 `config/pathWhiteList.txt`，每行一个绝对路径，空行和以 `#` 开头的行忽略。已有文件内容修改有监控加载；若运维通过替换/重命名文件更新，重启 `portal-server` 以重新建立监控。**Free 未提供同一目录白名单功能，不能靠添加该文件获得 Pro 功能。**

Pro 下载审批需要 `mis-server` 连接 Portal RPC：

```yaml
services:
  mis-server:
    environment:
      PORTAL_SERVER_URL: "portal-server:5000"
```

当前 Pro CLI 在同时部署 Portal 时自动注入该地址；当前 Free CLI 不生成这一审批前置，也不提供审批流程。手工配置变更后重建 `mis-server`。Pro 可选环境变量 `DOWNLOAD_APPROVAL_MAX_FILE_SIZE_BYTES`、`DOWNLOAD_APPROVAL_STREAM_TIMEOUT_MS` 默认分别为 100 GiB（字节数）和 6 小时（毫秒数），不要将单位填反；摘要由 Portal 文件 RPC 计算，安装 xxhash 命令本身不是启用审批的充分条件。

<a id="https"></a>
## HTTPS、网关超时与 CLI 映射

两版当前 CLI 的 `install.yaml` 片段：

```yaml
port: 443
gateway:
  protocol: https
  allowedServerName: ascow.example.org
  uploadFileSizeLimit: 1G
  proxyReadTimeout: 36000s
  https:
    enabled: true
    port: 443
    certPath: ./ssl/fullchain.pem
    keyPath: ./ssl/privkey.pem
    redirectHttpToHttps: false
    hsts: false
    hstsMaxAge: "31536000"
```

顶层 `port` 是宿主机端口，`gateway.https.port` 是容器监听端口；证书路径相对 Compose 所在目录。`proxyReadTimeout` 默认 `60s`，示例延长交互式会话等待；它不能代替作业时限或登录有效期。

| CLI 字段 | 生成的服务配置 |
| --- | --- |
| `gateway.https.enabled/port` | `gateway` 的 `HTTPS_ENABLED/HTTPS_PORT` 及端口映射 |
| `certPath/keyPath` | 只读挂载到 `/etc/scow/ssl/fullchain.pem`、`/etc/scow/ssl/privkey.pem`，并设置 `HTTPS_CERT_PATH/HTTPS_KEY_PATH` |
| `redirectHttpToHttps` | `HTTPS_REDIRECT_HTTP_TO_HTTPS`；若要从宿主机 HTTP 入口访问，还须配置 `gateway.https.httpPort` 映射到容器 80 |
| `hsts/hstsMaxAge` | `HTTPS_HSTS_ENABLED/HTTPS_HSTS_MAX_AGE` |
| `gateway.allowedServerName` | `ALLOWED_SERVER_NAME` 和 CLI 生成的 `DEFAULT_SERVER_BLOCK`；默认 `_`，不应复制旧日志里的站点域名 |
| `gateway.proxyReadTimeout` | `gateway` 的 `PROXY_READ_TIMEOUT` |
| `gateway.uploadFileSizeLimit` | `gateway`、`portal-web`（启用 AI 时还包括 `ai`）的 `CLIENT_MAX_BODY_SIZE` |
| `gateway.https.enabled` 为 true | Web 的 `PROTOCOL=https`；否则使用 `gateway.protocol` |

合并生成结果后，按实际改动重建 `gateway portal-web mis-web`，启用 AI 时同步重建受影响的 `ai`。Auth 当前通过可信反向代理的转发头识别外部协议/主机，核对 HTTPS 入口、转发头和回调域名；当前配置定义未读取旧日志中的 `PUBLIC_ORIGIN`，不能仅添加该环境变量就认为修好了认证地址。若同时改变 Auth 环境变量或回调域名配置，再重建或重启 `auth`。仅更换同一路径的证书内容时重启 `gateway` 重新加载即可。

<a id="proxy"></a>
## 独立代理网关与签名密钥

只有启用集群 `proxyGateway` 时才需要独立代理网关配置。将以下片段合并到已有 `config/clusters/<集群ID>.yaml`：

```yaml
proxyGateway:
  url: http://proxy.example.org:8080
  autoSetupNginx: true
```

`autoSetupNginx` 默认 `false`。开启后 Portal Server 启动时通过 root SSH 在代理节点写 `/etc/nginx/conf.d/scow-portal-proxy-gateway.conf`，执行 Nginx 配置检查及 reload；代理节点须已有 Nginx 和所需权限。自动生成配置前还须在 **`portal-server`** 的 Compose 环境变量提供：

```yaml
services:
  portal-server:
    environment:
      PROXY_GATEWAY_AUTH_URL: "https://ascow.example.org/api/proxyGatewayAuthorization"
      PROXY_GATEWAY_TRUSTED_WEB_IPS: "192.0.2.10/32"
```

授权 URL 指向 Portal Web 的 `/api/proxyGatewayAuthorization`，有门户 base path 时加上该前缀。远程回调必须为可信 HTTPS，只有 `http://127.0.0.1` 允许 HTTP；不能带账号密码、查询参数或 fragment。来源名单是逗号分隔的 IPv4/CIDR，应填写**代理节点实际看到的 Portal Web 来源地址**，示例保留地址必须替换。缺失或无效时生成拒绝转发的配置，不要开放任意来源规避校验。

这些环境变量并非 CLI 自动注入项；手工合并后重建 `portal-server`。集群 YAML 的 `proxyGateway` 同时供门户读取，修改它时也重启 `portal-web`；手工维护 Nginx 的环境须自行应用同等授权检查。代理节点须能访问回调 URL并信任其证书，Portal/适配器须支持对应资源和端口授权能力。

Pro/Free 的 Portal Web 代理授权使用 **`PROXY_TARGET_SECRET`** 签名。标准容器启动器会自动创建并复用 `/etc/scow/.portal-secrets/proxy-target-secret`（宿主机 `config/.portal-secrets/proxy-target-secret`），然后让本容器所有 worker 共用；目录权限要求 0700、文件 0600、所有者为启动用户。正常 CLI 挂载下无需手动填写该环境变量，应保留并备份该私有目录。

使用只读配置挂载、自定义启动器或多个 Portal Web 实例时，须预先解决密钥存储/共享；可显式设置至少 32 字节的固定 `PROXY_TARGET_SECRET`，各签发/校验实例必须一致，变更后重建 `portal-web`。不要每个 worker 随机生成，也不要公开私有目录。当前独立网关校验的是请求签名，源码未提供 `SCOW_GATEWAY_PROXY_AUTH_TOKEN` 配置项，不应把它当作上述密钥或 API token 的替代品。

<a id="apps"></a>
## 应用定义与适配器依赖

两版应用可见性均配置在已有 `config/apps/<应用ID>.yml` 的 `visible`，`public` 必须是字符串 `"yes"`/`"no"`，四种名单均为逗号分隔字符串：

```yaml
visible:
  public: "no"
  allow_accounts: "research,teaching"
  allow_users: "user1,user2"
```

`"no"` 时用户或任一账户命中允许名单即可见；`"yes"` 时改用 `ban_accounts`、`ban_users`，任一命中即隐藏。未设 `visible` 默认可见；收藏不会绕过可见性或资源权限。

交互式表单的文件和目录属性分别用 `file`、`dir`，示例合并到已有 `attributes`：

```yaml
attributes:
  - type: file
    name: input
    label: 输入文件
    required: true
    placeholder: /home/user1/input.dat
  - type: dir
    name: workdir
    label: 工作目录
    required: true
```

修改应用 YAML 后由平台管理员执行“立刻同步应用”，清除应用缓存，再核对新表单和可见范围；**重启 Portal 容器不会自动清除 Redis 中的应用配置缓存**。已有应用的必填 `name`、`type` 及对应 `web`/`vnc`/`slurm` 定义仍须保留。最长运行时间的小时/天是提交表单单位选择，不是新增的 YAML 属性类型。
