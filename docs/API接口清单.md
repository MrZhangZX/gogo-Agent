# 后端接口清单与 Python 重构兼容约定

迁移说明：前端与可复用资源已复制到本项目；Java 源码链接指向同级 `gogo-agent` 原项目。

整理日期：2026-12-12。依据当前工作目录中的 Java Controller、Service、SSE 发送代码和 React 调用代码静态核对，未运行 Java 后端做联调。本文记录现状，单独列出的改进建议不代表现有实现。

当前共有 **23 个已实现的 HTTP 接口**：认证 3、聊天与会话 8、我的差旅 4、偏好 3、管理员审批 2、智能体调试 2、审批回调 1。前端有 23 个请求封装，其中 22 个对应已实现接口，1 个确认接口尚无后端实现；审批回调不由前端调用。

## 1. 通用约定

### 1.1 地址与数据格式

- 前端后端默认地址：`http://localhost:8080`。可通过 `VITE_API_BASE` 修改。
- `VITE_CLUSTER_URLS` 可配置多个地址；开启集群轮询后，请求可能落到不同实例，暂停会话和登录态不能只存在单进程内存中。
- JSON 请求使用 `Content-Type: application/json`。除 SSE、HTML 和纯文本回调外，响应为 JSON。
- JSON 字段大多使用 camelCase，但偏好键、SSE 事件名及 `ui_type`、`default_value`、`allow_other` 保留现有下划线命名。
- 成功响应**没有统一的 `{code,data,message}` 包装**：列表直接返回数组，详情直接返回对象。
- 时间戳为 Unix 毫秒整数；差旅日期为字符串。不要将时间戳直接改为秒或 ISO 日期。
- 金额通过十进制字符串返回，例如 `"1280.00"`，允许为 `null`；不要自动转换为浮点数。
- ID 按字符串处理。`sessionId` 由前端创建，作为会话 ID 使用；目前没有单独的“创建会话”接口。
- 当前列表接口均未暴露分页参数。

来源：[前端地址配置](../frontend/src/api/config.ts)、[前端类型](../frontend/src/types/index.ts)。

### 1.2 登录与跨域

```http
Authorization: <token>
```

当前前端直接发送 token，**没有 `Bearer ` 前缀**。登录返回的 `tokenName` 当前配置为 `Authorization`，前端实际固定使用 `Authorization` 头。

- 全局拦截器只放行 `/api/auth/login` 和 `OPTIONS`；其他路径都要求登录，包括审批回调。
- 管理员接口额外校验 `user_account.role = ADMIN`。
- token 当前使用 Sa-Token / Redis，配置有效期为 2592000 秒（30 天），允许并发登录且不共享 token。换用 Python 后，是否兼容已有 token 是单独的迁移问题，接口兼容不等于旧登录态自动兼容。
- CORS 当前允许任意 origin、任意请求头，方法为 GET、POST、PUT、DELETE、OPTIONS；暴露 `Authorization` 响应头，不启用凭据模式，预检缓存 3600 秒。
- Python 实现至少需要允许实际前端 origin、`Authorization`、`Content-Type` 和上述方法，OPTIONS 预检应在鉴权之前通过。

来源：[鉴权与 CORS](../../gogo-agent/src/main/java/com/gogo/travel/config/SaTokenConfigure.java)、[登录服务](../../gogo-agent/src/main/java/com/gogo/travel/business/auth/service/AuthService.java)、`src/main/resources/application.yml` 的 `sa-token` 配置。

### 1.3 错误格式

全局异常通常返回对应 HTTP 状态和以下 JSON：

```json
{"code":401,"message":"未登录或登录已过期，请重新登录"}
```

| HTTP 状态 | 当前全局处理 |
|---|---|
| 400 | 参数异常、JSON 格式错误、用户名或密码错误等 |
| 401 | 未登录或 token 过期 |
| 403 | 无权限 |
| 404 | 路径或资源不存在 |
| 405 | 请求方法不支持 |
| 500 | 未处理异常，返回通用提示 |

部分 Controller 直接返回 `{"message":"..."}` 或业务字段，不含 `code`；行程 HTML 接口还有纯文本错误和空响应。详见各接口。SSE 建立后的错误通过流内 `error` 事件发送，不能再依赖修改 HTTP 状态。

来源：[全局异常处理](../../gogo-agent/src/main/java/com/gogo/travel/config/GlobalExceptionHandler.java)。

## 2. 已实现接口总表

表中“登录”指通用 token 鉴权；“管理员”指登录且角色为 ADMIN。路径中的 `{...}` 为字符串路径参数。所有正常成功状态均为 HTTP 200。

| 编号 | 方法 | 路径 | 权限 | 请求体 / 查询参数 | 成功响应 | 前端封装 |
|---|---|---|---|---|---|---|
| AUTH-01 | POST | `/api/auth/login` | 公开 | `{username,password}` | `{token,tokenName}` | `login` |
| AUTH-02 | POST | `/api/auth/logout` | 登录 | 无 | `{message}` | `logout` |
| AUTH-03 | GET | `/api/auth/info` | 登录 | 无 | `{userId,admin}` | `fetchUserInfo` |
| CHAT-01 | POST | `/api/chat/{sessionId}` | 登录 | `{message}` | SSE | `sendChatMessageSSE` |
| CHAT-02 | POST | `/api/chat/{sessionId}/interrupt` | 登录 | 无 | `{interrupted:boolean}` | `interruptAgent` |
| CHAT-03 | POST | `/api/chat/respond` | 登录 | `{sessionId,toolUseId,response}` | SSE | `sendUserResponseSSE` |
| CHAT-04 | GET | `/api/chat/conversations` | 登录 | 无 | `Conversation[]` | `fetchConversations` |
| CHAT-05 | GET | `/api/chat/{sessionId}/messages` | 登录 | 无 | `HistoryMessage[]` | `fetchMessages` |
| CHAT-06 | DELETE | `/api/chat/{sessionId}` | 登录 | 无 | `{"deleted":true}` | `deleteConversation` |
| CHAT-07 | PUT | `/api/chat/{sessionId}/title` | 登录 | `{title}` | `{"updated":true}` | `updateConversationTitle` |
| CHAT-08 | PUT | `/api/chat/{sessionId}/messages/{messageId}/feedback` | 登录 | `{feedback}`，体可省略 | `{"updated":true}` | `updateMessageFeedback` |
| TRAVEL-01 | GET | `/api/my-travel/orders` | 登录 | 无 | `TravelOrderView[]` | `fetchMyTravelOrders` |
| TRAVEL-02 | GET | `/api/my-travel/plan-html/{orderId}` | 登录 | 无 | HTML 文本 | `fetchPlanHtml` |
| TRAVEL-03 | DELETE | `/api/my-travel/bookings/{bookingId}` | 登录 | 无 | `{"deleted":true}` | `deleteBooking` |
| TRAVEL-04 | POST | `/api/my-travel/bookings/{bookingId}/cancel` | 登录 | `{reason?}`，体可省略 | `{cancelled,message}` | `cancelBooking` |
| PREF-01 | GET | `/api/preferences/options` | 登录 | 无 | `PreferenceCategory[]` | `fetchPreferenceOptions` |
| PREF-02 | GET | `/api/preferences` | 登录 | 无 | `{userId,memorySummary?,preferences?}` | `fetchUserPreferences` |
| PREF-03 | POST | `/api/preferences` | 登录 | 偏好键值对象 | `{"saved":true}` | `saveUserPreferences` |
| ADMIN-01 | GET | `/api/admin/approvals` | 管理员 | 可选查询 `status` | `AdminApproval[]` | `fetchApprovals` |
| ADMIN-02 | POST | `/api/admin/approvals/{processInstanceId}/decision` | 管理员 | `{decision,remark?}` | `AdminApproval` | `decideApproval` |
| DEBUG-01 | GET | `/api/debug/agent/list` | 登录 | 无 | `[{name,label}]` | `fetchDebugAgents` |
| DEBUG-02 | POST | `/api/debug/agent/{agentName}` | 登录 | `{sessionId?,message}` | SSE | `sendDebugAgentMessageSSE` |
| CALLBACK-01 | POST | `/api/callback/dingtalk/approval` | 当前全局要求登录 | `{processInstanceId,result,remark?}` | 纯文本 `success` | 无 |

后端入口：[Controller 目录](../../gogo-agent/src/main/java/com/gogo/travel/controller)。前端入口：[API 目录](../frontend/src/api)。

## 3. 认证接口

### AUTH-01 登录

```json
{"username":"example-user","password":"<用户输入的密码>"}
```

```json
{"token":"<服务端生成的token>","tokenName":"Authorization"}
```

用户名或密码错误当前为 HTTP 400，响应 `{"code":400,"message":"用户名或密码错误"}`。登录后前端再调用 AUTH-03 获取用户 ID 和管理员标记。

### AUTH-02 退出

成功响应 `{"message":"退出成功"}`。服务端销毁登录态；前端即使请求失败也会继续清理本地状态。

### AUTH-03 当前用户

```json
{"userId":"user-example","admin":false}
```

来源：[LoginController](../../gogo-agent/src/main/java/com/gogo/travel/controller/LoginController.java)、[auth.ts](../frontend/src/api/auth.ts)。

## 4. 聊天、会话与反馈

### CHAT-01 发送消息

```http
POST /api/chat/session-example
Content-Type: application/json
Authorization: <token>
```

```json
{"message":"帮我安排一次去上海的出差"}
```

返回 `text/event-stream`，事件见第 9 节。后端保存用户消息并创建或更新会话；新会话默认标题“新对话”，首次用户文本用于生成最多 24 字符的初始标题。当前 Java 对缺失或 null 的 `message` 转为空字符串，并未在 Controller 层严格校验非空。

同一会话的新请求会尝试中断前一轮执行。不能把本接口替换为普通 JSON 一次性响应而期望当前前端继续流式展示。

### CHAT-02 中断

响应示例 `{"interrupted":true}`。`false` 表示未成功中断当前执行，不应仅因布尔值为 false 改成 HTTP 错误。原流可能收到 `interrupted` 事件并结束。

### CHAT-03 回复交互并恢复执行

```json
{
  "sessionId":"session-example",
  "toolUseId":"tool-example",
  "response":{"destination":"上海","departureDate":"2026-12-20"}
}
```

`response` 可为字符串、数组、对象或 null，应保留其 JSON 类型；服务端在恢复工具执行时再将非字符串值序列化。必须关联此前 `user_interaction` 事件的 `toolUseId`。

- 成功继续返回 SSE。
- 会话暂停状态过期或不存在，当前通过 SSE `error` 发送“会话已过期或不存在，请重新开始对话”，随后关闭流，并非直接返回 404。
- 调试智能体的暂停交互也复用本接口恢复。

### CHAT-04、CHAT-05 返回模型

```typescript
interface Conversation {
  id: string;            // 与 sessionId 对应
  title: string;
  createdAt: number;     // 毫秒
  updatedAt: number;     // 毫秒
}

interface HistoryMessage {
  id: string;            // 服务端持久化消息 ID，当前生成形如 msg_<uuid>
  role: 'user' | 'agent' | 'system';
  content: string;
  agentName: string | null;
  timestamp: number;     // 毫秒
  extra: Record<string, unknown>;
  feedback: string | null; // 前端使用 LIKE / DISLIKE / null
  feedbackAt: number;    // 当前服务端即使没有反馈也返回数值，见第 10 节
}
```

会话按最近更新时间倒序，消息按创建时间正序。消息查询验证会话属于当前用户；不存在或无权访问时，当前抛参数异常，返回 HTTP 400。

前端能够从消息 `extra` 读取 `progress`、`thinkingByAgent`、`planTasks`、`travelData`、`timeline`，类型见 [types/index.ts](../frontend/src/types/index.ts)。但当前普通聊天及调试聊天保存 AI 消息时传入的 extra 均为 null，读取结果通常是 `{}`，不能宣称这些快照已经由后端持久化。

### CHAT-06 删除、CHAT-07 改标题

删除为会话及消息的逻辑删除，成功 `{"deleted":true}`；改标题请求 `{"title":"上海出差"}`，成功 `{"updated":true}`。均校验会话所属用户；会话不存在或无权访问当前为 HTTP 400。改标题未单独实施创建标题时的 24 字符截断。

### CHAT-08 点赞、点踩与清空

```json
{"feedback":"LIKE"}
```

前端使用 `LIKE`、`DISLIKE`、null。空请求体、`{"feedback":null}` 均表示清空。当前服务端还把空字符串、字符串 `"null"`、`"CLEAR"` 归为空，并对其他字符串转大写，未严格限制枚举。

成功 `{"updated":true}`；消息不存在或无权访问当前为 HTTP 400。服务端使用 messageId 校验实际消息所属用户，但未验证 URL 中 sessionId 与消息会话的一致性，迁移事项见第 10 节。

来源：[ChatController](../../gogo-agent/src/main/java/com/gogo/travel/controller/ChatController.java)、[聊天历史服务](../../gogo-agent/src/main/java/com/gogo/travel/business/chat/service/ChatHistoryService.java)、[执行与恢复](../../gogo-agent/src/main/java/com/gogo/travel/agent/service/ChatAgentExecutor.java)、[chat.ts](../frontend/src/api/chat.ts)。

## 5. 我的差旅与预订

### TRAVEL-01 返回模型

只聚合当前用户的差旅单，按创建时间倒序；每单包含最新审批和该用户关联的预订记录。

```typescript
interface TravelOrderView {
  orderId: string;
  destination: string | null;
  departureCity: string | null;
  departureDate: string | null;
  returnDate: string | null;
  purpose: string | null;
  status: string | null;
  statusLabel: string | null;
  createdAt: number | null;
  updatedAt: number | null;
  international: boolean;
  planHtmlUrl: string | null; // 当前存的是 MinIO object key，不保证为可直接访问 URL
  approvalId: string | null;
  approvalStatus: string | null;
  approvalStatusLabel: string | null;
  approvalRemark: string | null;
  approvalSubmitTime: number | null;
  approvalUpdateTime: number | null;
  bookingCount: number;
  bookings: BookingView[];
}

interface BookingView {
  bookingId: string;
  bizType: string | null; // FLIGHT / HOTEL / TRAIN，大写
  bizTypeLabel: string | null;
  title: string | null;
  status: string | null;
  statusLabel: string | null;
  externalStatus: string | null;
  totalAmount: string | null;
  currency: string | null;
  platform: string | null;
  externalOrderNo: string | null;
  paymentStatus: string | null;
  startTime: number | null;
  endTime: number | null;
  bookedAt: number | null;
  orderUrl: string | null; // 按平台生成第三方订单详情 URL，未知平台为 null
}
```

状态枚举：

| 对象 | 当前状态值 |
|---|---|
| 差旅单 | `DRAFT`、`SUBMITTED`、`APPROVED`、`REJECTED`、`COMPLETED`、`CANCELLED` |
| 审批单 | `PENDING`、`APPROVED`、`REJECTED`、`CANCELLED` |
| 预订单 | `CREATED`、`PENDING_PAYMENT`、`PAID`、`CONFIRMED`、`COMPLETED`、`CANCELLED`、`REFUNDED`、`FAILED` |

`statusLabel` 为后端提供的中文显示值，前端直接使用。`international` 当前按目的地关键词和非 CJK 字母做启发式判断，并非完整地理分类。

### TRAVEL-02 行程 HTML

从 MinIO 读取方案，成功返回原始 `text/html`，不是 `{"html":"..."}`。

| 条件 | 当前响应 |
|---|---|
| 差旅单或方案 key 不存在 | 404，空响应 |
| 差旅单不属于当前用户 | 403，纯文本“无权访问该差旅单” |
| 对象读取失败 | 500，纯文本“读取方案失败” |

### TRAVEL-03 删除预订记录

只做内部逻辑删除，不取消第三方订单。不存在或不属于当前用户时返回 404：

```json
{"deleted":false,"message":"预订记录不存在或无权删除"}
```

### TRAVEL-04 取消预订

请求可省略，也可以是 `{}` 或 `{"reason":"行程变更"}`。

```json
{"cancelled":true,"message":"<业务提示>"}
```

业务失败当前统一返回 HTTP 400 和 `{"cancelled":false,"message":"<失败原因>"}`。当前机票、火车票通过第三方 CLI 同步取消；酒店按现有注释及实现仅更新内部状态。迁移时需要继续区分“删除”和“取消”。

来源：[MyTravelController](../../gogo-agent/src/main/java/com/gogo/travel/controller/MyTravelController.java)、[travel.ts](../frontend/src/api/travel.ts)、[预订写入工具](../../gogo-agent/src/main/java/com/gogo/travel/agent/tools/BookingWriteTools.java)。

## 6. 差旅偏好

### PREF-01 选项模型

```typescript
interface PreferenceCategory {
  category: string; // flight / hotel / train / general
  label: string;
  icon: string;
  items: {
    key: string;
    label: string;
    type: 'single' | 'multi';
    options: string[];
  }[];
}
type UserPreferences = Record<string, string | string[]>;
```

当前 4 类、18 项，具体可选中文值以接口返回的 `options` 为准：

| 分类 | single（字符串） | multi（字符串数组） |
|---|---|---|
| flight | `flight_cabin`、`flight_seat`、`flight_time`、`flight_direct` | `flight_airline` |
| hotel | `hotel_star`、`hotel_room`、`hotel_floor` | `hotel_brand`、`hotel_location`、`hotel_facilities` |
| train | `train_seat`、`train_time`、`train_position` | 无 |
| general | `transport`、`reimburse_priority`、`schedule_priority` | `meal` |

### PREF-02 读取偏好

```json
{
  "userId":"user-example",
  "memorySummary":"偏好经济舱和靠窗座位",
  "preferences":{"flight_cabin":"经济舱","flight_seat":"靠窗"}
}
```

当前从长期记忆召回自然语言，再经 LLM 转为结构化偏好；无记忆时可能仅返回 `{"userId":"user-example"}`。召回失败时降级省略摘要和偏好；解析失败时可能只返回摘要，不保证 `preferences` 始终存在。

### PREF-03 保存偏好

请求体直接为偏好对象，不再套一层 `preferences`：

```json
{"flight_cabin":"经济舱","hotel_brand":["全季","亚朵"],"meal":["清淡饮食"]}
```

成功返回 `{"saved":true}`。当前将偏好写为长期记忆，未配置记忆服务或写入异常时会记录日志并吞掉错误，仍可能返回 saved=true；这不是可靠的持久化成功证明，见第 10 节。

来源：[PreferenceController](../../gogo-agent/src/main/java/com/gogo/travel/controller/PreferenceController.java)、[preference.ts](../frontend/src/api/preference.ts)。

## 7. 管理员审批

### ADMIN-01 列表

可选 `?status=PENDING`。支持 `PENDING`、`APPROVED`、`REJECTED`、`CANCELLED`，当前大小写不敏感；空或非法值解析为 null，不过滤。按提交时间倒序。

```typescript
interface AdminApproval {
  processInstanceId: string;
  userId: string;
  userName: string | null;
  title: string;
  status: string | null;
  statusLabel: string | null;
  orderId: string | null;
  remark: string | null;
  submitTime: number | null;
  updateTime: number | null;
  form: Record<string, unknown> | string | null;
}
```

`form` 通常包含 `orderId`、`userId`、`purpose`、`destination`、`departureCity`、`departureDate`、`returnDate`。JSON 解析失败时可能返回原始字符串，未填写时为 null。

### ADMIN-02 审批决策

```json
{"decision":"agree","remark":"同意本次出差"}
```

`decision` 为 `agree` 或 `refuse`，当前大小写不敏感；`remark` 可选。成功返回更新后的 AdminApproval，并在事务中同步差旅单状态。当前不会主动向聊天流推送审批结果，用户通过列表刷新或对话查询获取状态。

| 条件 | 当前响应 |
|---|---|
| 非管理员（两个接口） | 403，`{"message":"无权访问后台管理接口"}` |
| decision 非法 | 400，`{"message":"decision 只能为 agree 或 refuse"}` |
| 决策未获得更新记录 | 409，`{"message":"审批单不存在或已被处理"}` |

来源：[AdminApprovalController](../../gogo-agent/src/main/java/com/gogo/travel/controller/AdminApprovalController.java)、[admin.ts](../frontend/src/api/admin.ts)。

## 8. 调试与审批回调

### DEBUG-01 可直连智能体

返回按以下顺序排列的 `{name,label}` 数组：

| name | label |
|---|---|
| QueryRewritingAgent | 问题改写 |
| IntentRecognitionAgent | 意图识别 |
| InfoAgent | 信息查询 |
| ItineraryPlanAgent | 行程规划 |
| ItineraryReviewAgent | 行程审核 |
| ItineraryManageAgent | 行程管理 |

### DEBUG-02 直连对话

```json
{"sessionId":"debug-example","message":"帮我查询上海天气"}
```

返回 SSE，复用聊天事件。`agentName` 必须在上表白名单中，否则发 `error` 事件并关闭流。`sessionId` 缺失或空白时，当前回退为 `debug-{agentName}-{userId}`。调试对话同样保存历史，并支持通过 CHAT-03 恢复用户交互。

当前只有登录校验，没有管理员角色限制。保留还是收紧访问范围应在迁移时明确决定。

### CALLBACK-01 钉钉审批回调

```json
{"processInstanceId":"approval-example","result":"agree","remark":"审批通过"}
```

返回纯文本 `success`。`result` 大小写不敏感，只有 `agree` 被视为通过，其余值当前均视为拒绝；调用审批决策和差旅单状态同步逻辑，非待审批状态按业务服务逻辑处理，不主动推送聊天事件。

该 Controller 标记为待完善。虽然方法没有 `@SaCheckLogin`，全局拦截器仍要求 token；当前也未在此入口实现钉钉签名校验、加解密和 challenge 协议。因此它不是已经完成第三方对接的公开 webhook。

来源：[DebugAgentController](../../gogo-agent/src/main/java/com/gogo/travel/controller/DebugAgentController.java)、[ApprovalCallbackController](../../gogo-agent/src/main/java/com/gogo/travel/controller/ApprovalCallbackController.java)。

## 9. SSE 流式协议

### 9.1 传输与结束规则

聊天、恢复和直连调试均是 **POST + fetch 流读取**，不是浏览器 EventSource 的 GET 请求，也不是 WebSocket。请求头仍带原始 token，响应类型为 `text/event-stream`。

```text
event: message
data: 这是回复的第一行
data: 这是回复的第二行

event: message_id
data: msg_example

event: suggestions
data: ["查看差旅政策","继续规划行程"]

```

- 每个事件以空行结束；文本含换行时使用多行 `data:`，前端将其用换行拼接。
- 事件数据是字符串；仅部分事件的数据为 JSON 文本，不能把所有事件都统一 JSON 包装。
- 前端不依赖统一 `done` 事件或 `[DONE]` 标记，而是读取流结束触发完成回调。
- 当前常规 emitter 超时为 1800000 毫秒（30 分钟）。
- 收到 `user_interaction` 后显示交互卡片，当前流结束但暂停状态需保留，用户回复后通过新的 CHAT-03 请求继续。
- `message_id` 对应实际落库 AI 回复，前端用它替换临时 ID 以支持反馈。
- `progress`、`thinking`、结果卡片不应意外变成最终回答的 `message` 文本。

### 9.2 已有后端发送实现的 12 类事件

| event | data 格式 | 用途与关键字段 |
|---|---|---|
| `message` | 普通文本 | 追加 AI 回复；当前普通聊天主要推送最终文本 |
| `message_id` | 普通字符串 | 真实持久化消息 ID |
| `error` | 普通文本 | 失败提示，发送后关闭流 |
| `interrupted` | 普通文本 | 当前为“已停止生成” |
| `suggestions` | JSON 字符串数组 | 推荐追问 |
| `user_interaction` | JSON 对象 | `toolUseId,question,ui_type,options?,fields?,default_value?,allow_other?` |
| `progress` | JSON 对象 | `type,stepId,agentName,message,toolName?,arguments?,result?` |
| `thinking` | JSON 对象 | `agentName,text?` 或 `agentName,roundStart:"true"` |
| `plan_update` | JSON 对象 | `type:"plan_update",agentName,planName,tasks` |
| `travel_data` | JSON 对象 | `type:"flight"/"hotel"/"train"/"unknown",items` |
| `booking_result` | JSON 对象 | 预订成功和支付卡片，见下文 |
| `plan_html` | JSON 对象 | `type:"plan_html",html,title?` |

当前前端还处理 `agent-switch`（data 为智能体名称文本），但本次扫描未找到后端发送实现。不要把它计为已实现事件。

### 9.3 交互事件与回复值

```json
{
  "toolUseId":"tool-example",
  "question":"请选择出行方式",
  "ui_type":"select",
  "options":["飞机","高铁"],
  "allow_other":true
}
```

| ui_type | 当前前端通过 CHAT-03 的 response 提交 |
|---|---|
| `text`、`date` | 当前输入框提交字符串 |
| `number` | 当前输入框通过 `Number(value)` 转为 JSON 数字 |
| `select` | 选中的字符串 |
| `multi_select` | 字符串数组 |
| `confirm` | 字符串 `yes` 或 `no` |
| `form` | 表单字段组成的对象 |
| `tool_confirmation` | 字符串 `approve` 或 `reject`；前端支持该 UI 类型，当前 ask_user 工具声明未列出它 |

`fields` 元素结构：`{name,label,type,placeholder?,required?,options?,min?,max?,step?}`。`default_value` 可以是任意 JSON 值，`allow_other` 为布尔值。注意这些字段使用下划线命名，`toolUseId` 使用 camelCase。

### 9.4 进度、计划与思考

```json
{"type":"tool_call","stepId":"tool_example","agentName":"ItineraryPlanAgent","toolName":"search_flight","message":"查询航班","arguments":"{\"destination\":\"上海\"}"}
```

- `progress.type` 包含 `agent_start`、`agent_done`、`tool_call`、`tool_done`。
- 开始和完成事件使用相同 stepId 更新条目。工具 stepId 当前为 `tool_` 加工具调用 ID，智能体 stepId 为 `agent_` 加名称。
- `arguments` 和 `result` 是可选字符串，而非任意 JSON 对象。
- `thinking.roundStart` 当前是字符串 `"true"`，前端严格按字符串判断，不能直接改成布尔值 true。

```json
{"type":"plan_update","agentName":"ItineraryPlanAgent","planName":"上海出差规划","tasks":[{"idx":0,"name":"查询航班","state":"in_progress"}]}
```

计划任务 state：`todo`、`in_progress`、`done`、`abandoned`；计划清空时 tasks 返回空数组。

### 9.5 搜索、预订和 HTML 卡片

`travel_data` 根据 type 返回不同的 items。字段的完整前端结构以 [types/index.ts](../frontend/src/types/index.ts) 中的 FlightItem、HotelItem、TrainItem 为准，重构时至少保持下表及其嵌套结构：

| type | item 主要字段 |
|---|---|
| flight | `adultPrice`、`journeys[]`（含 `journeyType,segments[],totalDuration`）、可选 `jumpUrl,totalDuration` |
| train | `adultPrice`、`journeys[]`（同上结构）、可选 `jumpUrl` |
| hotel | `name,address,price`，以及可选 `brandName,score,scoreDesc,star,review,mainPic,interestsPoi,detailUrl` |

航班 segment：`depCityName,depStationName,depDateTime,arrCityName,arrStationName,arrDateTime,duration,transportType,marketingTransportNo,seatClassName`；还有可选 `depStationShortName,depTerm,depWeekAbbrName,arrStationShortName,arrTerm,arrWeekAbbrName,marketingTransportName`。火车 segment 使用相同的核心字段。

```json
{
  "type":"booking_result",
  "bizType":"flight",
  "bizTypeLabel":"机票",
  "orderId":"external-order-example",
  "title":"出差机票",
  "amount":"1280.00",
  "currency":"CNY",
  "payUrl":null,
  "statusLabel":"待支付"
}
```

注意：`booking_result.orderId` 当前是**第三方外部订单号**，不是差旅单 orderId，也不是 bookingId。此事件的 bizType 是小写 `flight/hotel/train/unknown`，而“我的差旅”预订列表的 bizType 是大写。金额、币种、支付链接允许 null；标题也可能随记录数据为空。前端要求存在 orderId 才加入时间轴。

```json
{"type":"plan_html","html":"<!doctype html><html><body>行程方案</body></html>","title":"差旅行程方案"}
```

HTML 事件内容与 TRAVEL-02 的直接 HTML 响应是两种不同的传输方式，应分别保留。

来源：[ChatSseNotifier](../../gogo-agent/src/main/java/com/gogo/travel/agent/service/ChatSseNotifier.java)、[ProgressNotifierHook](../../gogo-agent/src/main/java/com/gogo/travel/agent/hook/ProgressNotifierHook.java)、[BookingPersistenceHook](../../gogo-agent/src/main/java/com/gogo/travel/agent/hook/BookingPersistenceHook.java)、[PlanHtmlTools](../../gogo-agent/src/main/java/com/gogo/travel/agent/tools/PlanHtmlTools.java)、[前端事件分发](../frontend/src/components/ChatWindow.tsx)、[交互卡片](../frontend/src/components/UserInteractionCard.tsx)。

## 10. 已发现的不一致与迁移决策

这些项目是代码核对结果，不应混入“已实现且正常”的协议清单。

| 项目 | 当前情况 | Python 重构时的处理方向 |
|---|---|---|
| 确认接口缺失 | 前端 chat.ts 导出 `confirmSensitiveToolSSE`，请求 `POST /api/chat/{sessionId}/confirm`、体 `{decision:"approve"/"reject"}` 并期待 SSE；后端没有对应路由，本次未找到该函数的调用方 | 标记为未实现；当前交互卡片确认通过 `/api/chat/respond` 提交。决定补齐独立接口还是移除遗留封装 |
| 智能体切换事件 | 前端处理 `agent-switch`，后端未找到发送方 | 如有切换展示需求，明确实现事件来源；否则保留为前端兼容处理 |
| 钉钉回调 | 全局 token 鉴权未豁免，入口未完成第三方验签与加解密 | 单独设计 webhook 身份校验和回调协议，不能仅去掉登录校验后直接公开 |
| SSE 思考轮次 | roundStart 为字符串 `"true"` | 保持字符串或同步修改前端判断 |
| 消息反馈时间 | feedbackAt 为空时，toEpochMilli 回退为当前时间，导致无反馈消息也带数值时间 | 明确是否改为 null；若修改，同时调整前端类型与预期 |
| 历史扩展信息 | 前端能恢复 extra 中的进度与卡片，后端当前写入 null | 如要刷新后保留完整时间轴，需补持久化与结构约定 |
| 反馈校验 | 未严格限制反馈枚举；没有校验 URL sessionId 与消息实际会话一致 | 新实现校验所属用户、会话关系和允许的反馈值 |
| 聊天操作归属校验 | 历史读取/删除/改名有用户归属校验；发送、打断、恢复入口未见同等显式校验 | 结合会话存储补齐归属校验，不只验证 token 有效 |
| 偏好保存结果 | 异常被吞掉，saved=true 可能未写入长期记忆 | 明确真实成功与失败语义，避免沿用误报成功 |
| 审批过滤与回调 result | 非法 status 不过滤；回调非 agree 值都视为拒绝 | 先确认业务期望，再决定严格校验和相应错误码 |
| 参数验证 | 多数 DTO 无字段级校验，部分缺失字段被接受或晚些才报错 | 区分前端正常请求约定与旧实现的宽松行为，不把未校验写成严格契约 |
| 错误包装 | 全局错误、Controller 业务错误、HTML 错误格式不同 | 首轮兼容现有前端读取方式，再决定是否统一 |
| Python 路由匹配 | `/api/chat/respond` 与 `/api/chat/{sessionId}` 都是 POST | 对按注册顺序匹配的路由器，先注册 respond 等静态路由，避免被动态路由截获 |
| 身份存储迁移 | 前端持久化 token；Java 使用 Sa-Token / Redis | 明确是否复用旧 token，或迁移后要求重新登录；不用仅靠替换 JWT 自动假设兼容 |

## 11. 兼容验收清单

以下是后续 Python 实现的建议验收项，本次仅整理文档，尚未执行这些联调。

- 登录、当前用户、退出均按现有 token 头工作；未登录返回 401，非管理员访问审批返回 403。
- 所有第 2 节路由逐一对应，成功列表不增加包装层；检查毫秒时间戳、金额字符串和 null 值。
- 前端地址为 5173 时，跨域预检通过；后端端口变化只通过 VITE_API_BASE 或集群地址配置切换。
- 普通对话、错误、中断、交互暂停与恢复均能完成；POST 流式响应正确逐段发送并在合适时机关闭。
- SSE 的 12 类事件名称、文本/JSON 区别、字段大小写及字符串 roundStart 保持一致。
- 服务端 message_id 与历史消息 ID 一致；点赞、点踩和清空命中真实消息。
- 历史会话、差旅列表、预订删除/取消、HTML 方案和偏好回显可用，且不同用户数据隔离。
- 审批决策与差旅状态在同一事务中更新；重复处理行为和 409 语义明确。
- 缺失的确认路由、调试访问范围、回调认证和旧 token 兼容有明确决策，不以空实现冒充完成。

