# 飞书机器人

默认通过 WebSocket 长连接接收事件 → 执行用户词库 → 回复；可切换 HTTP 回调模式，支持扫码一键创建并配置机器人。

- 版本：3.4.0
- 适配版本：6（引擎词库 API 代次；不一致会提示更新库或引擎）
- 地址：`github.com/cjxpj/nebula-feishu`

## 引入

```n
$引入 飞书机器人$
```

`[广播函数]服务器启动 服务器` 直接在启动时登记面板事件，并按配置 `接入方式` 启动 WebSocket 长连接或注册 HTTP 回调路由 `POST /<访问路径>`。

## 扫码一键配置

打开飞书机器人配置页，点击「扫码配置」，用手机飞书扫描二维码并确认：

- 基于飞书官方一键创建应用（OAuth 2.0 Device Authorization Grant）流程，自动创建机器人应用并写入 `APPID` / 密钥
- 应用自带机器人能力、消息权限与事件订阅配置，默认使用 WebSocket 长连接接收事件
- 扫码确认后自动保存、启用并立即建立连接

## 配置

`private/system/config/飞书.yaml`：

```yaml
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
```

`接入方式`：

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

仅在 `接入方式 = http` 时生效；`ws` 模式下访问回调路径会返回 404。

- `url_verification`：返回 `{"challenge": ...}`，配置了 `验证令牌` 时先校验 token。
- 配置了 `加密密钥` 时：必须带 `x-lark-request-timestamp` / `x-lark-request-nonce` / `x-lark-signature`，校验 `sha256(timestamp + nonce + key + body)`，再用 AES-CBC 解密 `encrypt`。
- 已见过的 `event_id`（或 `message_id`）记入进程临时表，600 秒内重复投递直接应答、不再执行。
- 事件处理异步执行，先应答飞书再跑词库；WS 模式会按帧头 `message_id` 回执 `{"code":200}`，支持大事件分片重组；成功 / 失败都会更新面板状态里的 `eventCount`、`lastEventType`、`lastEventAt`、`lastError`。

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
%robot% %Robot% %机器人%   // 事件 header.app_id，缺省回退配置 APPID
```

## 主动发送

分发链路用 `$创建执行 独立$` 跑账号词库，用装饰器把 `接口` 子包里带 `@$机器人函数$` 的函数指针收进 `f`，再 `$执.注入函数 %f%$` 整表注入：直接按裸名调用，不用建实例；文本可含空格。发送统一复用共享实例，`$设置账号 <APPID>$` 会覆盖后续发送使用的账号（留空恢复配置 APPID）。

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
$设置账号 APPID$
```

`tenant_access_token` 由本库按配置缓存到模块状态表（按 APPID 区分，提前 60 秒续期，获取失败不缓存）。需要显式实例（固定 APPID / 脱离分发）时再用类 `飞书`：`飞:new $飞书$` 后 `$飞.群单发 …$`，方法签名与上面一致；也可用 `$飞.接口根$` 查看当前接口根。

## 面板事件

| 事件 | 说明 |
| --- | --- |
| `feishu_status` | 启用、接入方式、路径、词库、凭据 / 加密 / 验证令牌是否配置，运行期连接态与最近事件 / 错误统计 |
| `feishu_config_get` / `feishu_config_save` | 配置页读取 / 保存（含 `接入方式`），保存后立即重载生效 |
| `feishu_qr_create` | 申请飞书扫码一键创建任务，返回 `device_code` / `url` / `interval` / `expire_in` / `matrix` |
| `feishu_qr_poll` | 轮询扫码结果（`{"device_code":"…"}`），返回 `pending` / `expired` / `denied` / `error` / `created`，`created` 时带 `appid` / `secret` |
| `feishu_bot_send` | 面板主动发送文本或图片（`kind` 为 `group` / 其它，`id` 为目标） |
| `feishu_sandbox_run` | 合成消息执行词库（注入 `f` 函数与完整消息变量，捕获输出与执行错误） |

## 数据目录

```text
private/bot/feishu/                    # 用户词库目录
private/system/config/飞书.yaml        # 飞书库配置
资源/飞书默认词库.n                    # 默认词库模板：首次缺失时自动释放
```

## 子包 / 模块

| 路径 | 说明 |
| --- | --- |
| `配置/main.n` | 数据根、配置读取、默认词库目录 |
| `长连接.n` | WebSocket 长连接：拉取接入地址、protobuf 帧编解码、心跳、回执、分片重组、会话回调 |
| `网络回调.n` | HTTP 回调处理（随主包并入，路由直接传 `%函数@处理%`）：验签、解密、去重、统计、异步分发到 `事件.n` 的 `事件` 函数；`分发事件` 由 HTTP / 长连接共用 |
| `事件.n` | 事件处理（随主包并入）：解析飞书消息类型与 @ 提及、执行词库、按群聊 / 私聊回复 |
| `接口/main.n` | 类 `飞书` 的发送、编辑、卡片、文件、查询接口 |
| `接口/机器人函数.n` | 注入账号词库的私有裸名函数（装饰器收集进 `f`，同目录随 `接口` 自动并入） |
| `状态.n` | 共享模块：调试日志、状态表 / 统计、接入方式 / 在线态与共享实例（库根自动并入，入口文件按 `$引入 @/状态$` 使用） |
| `注册管理面板.n` | 面板事件（同包合并，`main.n` 用函数指针监听）：状态、配置读写、扫码创建 / 轮询、发送与沙箱 |
