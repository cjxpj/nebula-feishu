# 飞书机器人

默认通过 WebSocket 长连接接收事件 → 执行用户词库 → 回复；可切换 HTTP 回调模式，支持多机器人账号与扫码一键创建配置。

- 版本：4.0.3
- 适配版本：7（引擎词库 API 代次；不一致会提示更新库或引擎）
- 地址：`github.com/cjxpj/nebula-feishu`

## 引入

```n
$引入 飞书机器人$
```

`[f]初始化` 登记面板事件；`[广播函数]服务器启动 服务器` 按配置里的全部账号节逐个应用：补齐词库骨架、登记机器人实例，并按各账号 `接入方式` 启动 WebSocket 长连接或注册 HTTP 回调路由 `POST /<访问路径>`。

## 多机器人配置

账号节名是 `飞书` / `飞书2` / `飞书3` / …，位于 `private/system/config/飞书.yaml`：

```yaml
飞书:
  启用: true
  接入方式: ws                # ws（默认长连接） / http（回调地址）
  词库: private/bot/feishu
  访问路径: feishu-bot        # 仅 HTTP 回调使用
  APPID: cli_xxx
  密钥: xxx
  接口地址: https://open.feishu.cn/open-apis   # 可选：自建网关 / 代理
  加密密钥: ""    # Encrypt Key，HTTP 模式事件未加密可留空
  验证令牌: ""    # Verification Token，HTTP 模式留空不校验
  调试打印: false
  备注: ""
飞书2:
  启用: true
  接入方式: ws
  词库: private/bot/feishu2
  访问路径: feishu-bot2
  APPID: cli_yyy
  密钥: yyy
```

| 键 | 含义 |
| --- | --- |
| `启用` | `true` 才处理事件并允许主动发送 |
| `接入方式` | `ws`（默认，长连接接收事件）或 `http`（回调地址） |
| `词库` | 用户词库目录（执行 `dic/*.n` 与外部词库）或单个 `.n` 文件；缺省 `飞书` → `private/bot/feishu`、`飞书2` → `private/bot/feishu2` |
| `访问路径` | HTTP 回调路由路径；缺省 `飞书` → `feishu-bot`、`飞书2` → `feishu-bot2` |
| `APPID` / `密钥` | 应用凭据（换取 `tenant_access_token` 与长连接接入地址） |
| `接口地址` | 飞书开放平台 API 根地址，缺省 `https://open.feishu.cn/open-apis` |
| `加密密钥` | HTTP 回调 Encrypt Key；配置后要求签名并解密 `encrypt` |
| `验证令牌` | HTTP 回调 Verification Token；非空时校验回调 token |
| `调试打印` | 开启后输出收发报文明细 |
| `备注` | 面板展示用备注名 |

每个账号独立维护长连接 / 回调路由、词库目录、事件统计与最近错误状态。面板保存单个账号后立即应用该账号：关闭「启用」会断开该账号的长连接；修改 `APPID` / `密钥` / `接口地址` / `接入方式` 会按需重连或切换路由；只改备注等不会打断其它账号。

只要账号配了 `词库`（或按节名推导出默认目录），启动 / 保存时就会补齐词库骨架：`<词库>/dic` 不存在时创建并写入 `资源/飞书默认词库.n` 的 `dic.n`；词库根目录原本不存在时补空 `admin.txt`。已存在则完全不碰，默认未启用的新账号也能直接打开词库开始写。

点击右上角「添加」后可在「手动填写 / 扫码一键添加」两个标签间切换：扫码会向飞书申请一键创建应用二维码，用手机飞书扫描并确认后自动写入 `APPID` / 密钥、添加账号节并启用（默认 `ws`）；手动填写的新账号默认未启用，可在卡片中开启。

## 扫码一键配置

扫码基于飞书官方一键创建应用（OAuth 2.0 Device Authorization Grant）流程：

- 自动创建机器人应用并写入 `APPID` / 密钥
- 应用自带机器人能力、消息权限与事件订阅配置，默认使用 WebSocket 长连接接收事件
- 扫码确认后自动保存、启用并立即建立连接

## 接入方式

- `ws`（默认）：向 `/callback/ws/endpoint` 换取连接地址，建立 WebSocket 长连接接收事件；长连接模式仅支持企业自建应用，需要在后台把事件订阅方式设为「使用长连接接收事件」。
- `http`：按 `访问路径` 注册回调路由；后台请求地址填 `http(s)://你的域名/<访问路径>`，订阅「接收消息」事件，群聊另开「接收群聊中@机器人消息事件」权限。

首次启用 / 保存时生成：

```text
private/bot/feishu/
  dic/dic.n      # 默认词库模板（飞书默认词库.n）
  admin.txt      # 管理员 open_id 列表，用 , 分隔
```

词库既可配置为目录（执行 `dic/*.n` 与外部词库），也可配置为单个 `.n` 文件。

## HTTP 回调校验

仅在 `接入方式 = http` 时生效；`ws` 模式的回调路径返回 404。每个账号按自己的 `访问路径` 匹配回调请求，使用自己的 `加密密钥` / `验证令牌` 验签解密。

- `url_verification`：返回 `{"challenge": ...}`，配置了 `验证令牌` 时先校验 token。
- 配置了 `加密密钥` 时：必须带 `x-lark-request-timestamp` / `x-lark-request-nonce` / `x-lark-signature`，校验 `sha256(timestamp + nonce + key + body)`，再用 AES-CBC 解密 `encrypt`。
- 已见过的 `event_id`（或 `message_id`）记入进程临时表，600 秒内重复投递直接应答、不再执行。
- 事件处理异步执行，先应答飞书再跑词库；WS 模式会按帧头 `message_id` 回执 `{"code":200}`，支持大事件分片重组；成功 / 失败都会更新对应账号面板状态里的 `eventCount`、`lastEventType`、`lastEventAt`、`lastError`。

## 消息解析

支持飞书 v2 事件与旧版 `event` 结构。`content` 会自动按 `message_type` 还原为触发词文本：

| 类型 | 还原结果 |
| --- | --- |
| `text` | 正文；`@_user_n` 占位符替换为 `@昵称`，并去掉开头连续的 @提及 |
| `post` | 标题 + 富文本段落（text / a / at / img / media / emotion / code_block / hr） |
| `image` | `[img=<image_key>]` |
| `file` | `[文件=<文件名>]` |
| `audio` / `media` / `sticker` | `[语音]` / `[视频]` / `[表情]` |
| `interactive` / `share_chat` / `share_user` | `[卡片]` / `[群名片]` / `[个人名片]` |

## 用户词库变量

```n
%来源%                    // 群聊 / 私聊
%目标%                    // 回复目标：群聊为 chat_id，私聊为 open_id
%群号%                    // 群 chat_id，私聊为 0
%QQ% %qq%                 // 发送者 open_id
%昵称%                    // 飞书消息事件不含昵称时为空串
%主人%                    // admin.txt 中的 open_id，否则 null
%MsgId% %MessageID% %消息ID%
%消息类型% %聊天类型%
%robot% %Robot% %机器人%   // 事件 header.app_id，缺省回退当前账号配置 APPID
%飞书当前节%              // 当前事件所属账号节（飞书 / 飞书2 …）
```

## 主动发送

分发链路用 `$创建执行 独立$` 跑账号词库，用装饰器把 `接口` 子包里带 `@$机器人函数$` 的函数指针收进 `f`，再 `$执.注入函数 %f%$` 整表注入：直接按裸名调用，不用建实例；文本可含空格。裸名函数、分发链路与面板共用实例表里的当前账号实例（`$机器人键$` 按当前账号节取实例，省略时按执行上下文 / 最近回调 / 默认节）；`$设置账号 <节名 或 APPID>$` 会覆盖后续发送使用的账号（留空恢复按当前上下文）。

```n
$群单发 chat_id 文本$
$私聊 open_id 文本$
$回复 消息ID 文本$
$编辑 消息ID 新文本$
$撤回 消息ID$
$表情回复 消息ID THUMBSUP$
$上传图片 图片数据$
$发送图片 chat_id image_key$
$私聊图片 open_id image_key$
$回复图片 消息ID image_key$
$图片 消息ID file_key$
$上传文件 路径 类型 名称$
$发送文件 chat_id file_key$
$私聊文件 open_id file_key$
$回复文件 消息ID file_key$
$发送卡片 chat_id 卡片JSON$
$私聊卡片 open_id 卡片JSON$
$回复卡片 消息ID 卡片JSON$
$取消息 消息ID$
$获取群信息 chat_id$
$获取群成员列表 chat_id$
$群列表$
$用户信息 open_id$
$设置账号 飞书2
```

`tenant_access_token` 由本库按 APPID 缓存到模块状态表（提前 60 秒续期，获取失败不缓存）。需要显式实例或固定账号时再用类 `飞书`：

```n
飞:new $飞书 飞书2$
$飞.群单发 chat_id 文本$
```

也可 `飞:new $飞书$` 后 `$飞.设置账号 飞书2$`（或传 APPID），方法签名与上面一致；`$飞.接口根$` 查看当前账号接口根，`$飞.节号$` 查看当前绑定的账号节。

## 面板事件

| 事件 | 说明 |
| --- | --- |
| `feishu_status` | 各账号启用、接入方式、路径、词库、凭据 / 加密 / 验证令牌是否配置、连接态与最近事件 / 错误统计（`instances` 数组） |
| `feishu_reload` | 转发主入口 `重载`（按新配置重新应用账号） |
| `feishu_qr_create` | 申请飞书扫码一键创建任务，返回 `device_code` / `url` / `interval` / `expire_in` / `matrix` |
| `feishu_qr_poll` | 轮询扫码结果（`{"device_code":"…"}`），返回 `pending` / `expired` / `denied` / `error` / `created`，`created` 时带 `appid` / `secret` |
| `feishu_bot_send` | 面板主动发送文本或图片（`section` 指定账号节，省略按当前节；`kind` 为 `group` / 其它，`id` 为目标） |
| `feishu_sandbox_run` | 合成消息执行词库（`section` 指定账号，注入 `f` 函数与完整消息变量，捕获输出与执行错误） |

配置增删改（`get_feishu_list` / `add_feishu` / `save_feishu` / `del_feishu`）由管理面板 `WS/飞书.n` 直接读写 `飞书.yaml` 并调用 `$重载机器人 feishu` 即时生效。

## 数据目录

```text
private/bot/feishu/                    # 默认账号词库目录（飞书2 → private/bot/feishu2）
private/system/config/飞书.yaml        # 飞书账号配置（飞书 / 飞书2 / …）
资源/飞书默认词库.n                    # 默认词库模板：首次缺失时自动释放
```

## 子包 / 模块

| 路径 | 说明 |
| --- | --- |
| `配置/main.n` | 数据根、配置读取、默认词库目录 |
| `长连接.n` | WebSocket 长连接：按账号拉取接入地址、protobuf 帧编解码、心跳、回执、分片重组、会话回调（账号节经连接注入变量传入） |
| `网络回调.n` | HTTP 回调处理（随主包并入，路由直接传 `%函数@处理%`）：按请求路径反查账号节，验签、解密、去重、统计、异步分发到 `事件.n` 的 `事件` 函数；`分发事件` 由 HTTP / 长连接共用 |
| `事件.n` | 事件处理（随主包并入）：解析飞书消息类型与 @ 提及、注入 `%飞书当前节%`、执行账号词库、按群聊 / 私聊用对应账号实例回复 |
| `接口/main.n` | 类 `飞书` 的构造 / 账号绑定、发送、编辑、卡片、文件、查询接口（按账号节读取配置与令牌） |
| `接口/机器人函数.n` | 注入账号词库的私有裸名函数（装饰器收集进 `f`，同目录随 `接口` 自动并入；从实例表取当前账号实例） |
| `状态.n` | 共享模块：配置节 / 访问路径 / 词库推导、调试日志、按账号状态表与统计、实例表（`上线` / `下线` / `机器人键` / `机器人实例`）（库根自动并入，入口文件按 `$引入 @/状态$` 使用） |
| `注册管理面板.n` | 面板事件（同包合并，`main.n` 用函数指针监听）：按账号状态列表、扫码创建 / 轮询、按账号发送与沙箱 |
