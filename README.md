# 🖥️ Kisama Global Server Status Board | 全局服务器状态监控看板

这是一个轻量级、高性能且具备工业级高可用容灾能力的分布式服务器状态监控大屏系统。系统专为穿透复杂网络沙箱环境而设计，支持 **Active-Standby 顺位备用链路高可用心跳探测**，完美解决在浏览器 HTTPS 环境下调度非 HTTPS 资产节点时触发的 `Mixed Content`（混合内容拦截）安全死锁。

系统外观采用精心调校的 **高级极简复古暖纸科技风 (Minimalist Tech Light Theme)**。容器由温润的暖纸色系打造，配合高对比度的金属灰蓝到雾白过渡的立体物理渐变背景，极具质感，优雅护眼。

---

## 📂 项目文件架构

整个系统由三个核心文件紧密闭环互锁组成，部署于您的公共或私有状态监控网站根目录下：

```text
├── your-status-website/
│   ├── index.html          # 前端响应式大屏主控端 (Vue 3 独立架构)
│   ├── sync.php            # 数据落地接收端 (负责对接主集群控制端安全上报)
│   ├── status.php          # 多功能数据读取分流路由器 (前端大屏的专向数据源)
│   ├── nodes_status.json   # 【自动生成】物理落地存储：资产基础名录
│   └── proxylist.txt       # 【自动生成】物理落地存储：中转代理站点池名录
```

---

## 🛠️ 文件功能详细剖析

### 1. `sync.php` —— 数据同步安全接收端
* **核心定位**：上游中央主控制端（如前端面板中的 `Setting.vue` 组件）的发布同步终点站。
* **业务流控**：
  * **消灭预检请求**：为了完美兼容免费虚拟主机（如 ByetHost 等）网关层对 `OPTIONS` 探路请求的粗暴拦截与广告注入，该接口特意设计为接收 `text/plain` 简单请求包，绕过浏览器 `OPTIONS` 预检，实现 100% 稳定上报落地。
  * **多维度复合解构**：不仅能够存储常规的主机资产名录，还能提取并解析当前整个集群录入的全部中转代理节点。
  * **高并发文件安全锁**：在落盘写入时使用 `LOCK_EX`（排他性独占锁），彻底阻断多线程并发写入时可能引发的文件截断、碎块或数据损坏灾难。
  * **视觉洗白**：自动附加 `JSON_UNESCAPED_SLASHES` 标志，移除 JSON 串中默认生成的正斜杠转义符（`\/`），使生成的 `.json` 落地文件保持绝对干净可读。

### 2. `status.php` —— 多功能数据分流读取路由器
* **核心定位**：前端展示大屏的综合数据网关。
* **业务流控**：
  * **原子化双路复用**：利用 URL 请求参数完成敏捷路由分流。默认访问时，向大屏前端吐出资产名单；当附加 `?proxy=1` 参数时，瞬间切换为代理池发布口。
  * **高性能共享锁**：读取数据时强加 `LOCK_SH`（共享锁）。当外界数千名访客同时刷新状态大屏时，共享锁可保护数据文件不与写入线程产生竞争死锁，确保高并发下的系统稳定。
  * **数据清洗**：自动清洗 `proxylist.txt` 每行文本的首尾隐形空格，自动跳过潜在的空行。

### 3. `index.html` —— 极简暖纸科技大屏主控端
* **核心定位**：全功能 Vue 3 核心驱动的单页响应式看板。
* **核心黑幕黑科技**：
  * **协议自适应补全**：若在配置名单中录入了纯 IP 或未加协议前缀的裸端口（如 `1.1.1.1:3000`），初始化探测时会自动补充 `http://` 前缀，彻底熔断了浏览器将其误判为相对路径而向大屏服务器自身滥发无效重定向请求的漏洞。
  * **顺位主备链高可用 (Active-Standby HA Failover)**：启动时严格遵循 `proxylist.txt` 里的从上到下的行排序锁定中转代理，池内各站点的探针**并行发出**、结果仍按名录行序取顺位最高的存活站点（不会被快但顺位低的备站抢跑）。探针超时阀值为 12 秒——海外中转冷连接的 TLS 握手实测就要 2.0~4.4 秒，整段探针 2.8~6.3 秒，旧版 3 秒阀值会把完好可用的中转站整批误判为失联。后台每隔 60 秒重新切脉一次，主中转失联即无感顺延到备站；探针失败会在控制台保留具体原因（`AbortError` 超时 / CORS 拒绝 / 非 2xx 状态码），不再一律印成"失联"。
  * **全自动智能路由分流**：
    * 检测到节点为 `https://` 通道：优先直连，零中转开销；一旦直连被浏览器安全策略拒绝（如证书失效 `ERR_CERT_AUTHORITY_INVALID`、自签名证书），自动熔断直连并立刻改走中转链路重试。熔断记录以节点 id + 时刻写入浏览器 `localStorage`（`kisama_direct_blocked`），刷新页面后不再重复撞坏证书；每条熔断满 6 小时自动失效，届时重新给一次直连机会，站长修复证书后即无感恢复直连。
      * 说明：网页 JS 无法预读别站点的证书（自签名/过期/宕机/CORS 拒绝一律表现为 `TypeError: Failed to fetch`），因此策略为「直连失败一次即长期记住并改走中转」，而非事前判定。要做到**从不**向已知异常证书的节点发起直连，只能由控制端（Python 侧可真正校验证书）判定后随节点名录下发标记，本大屏暂未采用该方案。
    * **反代节点（`#` 语法）刚性直连**：域名形如 `网关主机#目标主机/路径前缀` 的条目本身已挂在反向代理后面（`#` 后的主机通过 `x-target-host` 请求头分发回源），这类节点**一律直连、永不套中转**：中转只会多一跳拖慢速度，且中转站的 `Access-Control-Allow-Headers` 不放行 `x-target-host`，实测预检直接被拦死。它们即使直连失败也不改走中转、不写入熔断名单，只如实报错。
    * 检测到节点为 `http://` 通道（含纯 IP、裸端口这类被自动补全为明文的条目）：自适应套入锁定的主中转代理，组装成 `${activeProxy}/kisamaproxy/${nodeUrl}` 安全密道，穿透 Mixed Content 拦截层。
    * **失败归因不再张冠李戴**：只有"这一枪确实打在直连请求上"的失败才会触发熔断直连+改走中转。走中转失败的节点（上游宕机时中转站返回的 502/500 错误响应不带 `Access-Control-Allow-Origin`，在浏览器里表现为 CORS 报错）原样抛出真实错误，不会被扣上"直连被浏览器拒绝"的日志，也不会污染 `localStorage` 熔断名单。
    * **明文刚性拦截**：大屏自身运行在 HTTPS 下时，`buildRequestUrl` 绝不返回 `http://` 绝对地址。代理池全线阵亡时明文节点不会"平滑回落直连"，而是直接抛错置为离线，并在悬浮提示中说明「中转池暂无可用站点：明文(http://)节点在 HTTPS 页面禁止直连，等待中转链路恢复后自动重连」。这样彻底杜绝浏览器控制台的 `Mixed Content` 拦截刷屏，也避免站点被判定存在混合内容降级风险。仅当页面本身跑在非 HTTPS（本地 `file://` 或 http 部署）时才保留明文直连回落。
      * 注意：判定"中转池是否可用"的探针必须是真实穿透回源的 2xx，若探针阀值过短会误判全池失联，从而触发上面的明文禁直连分支让所有明文节点集体转离线——排障时先看控制台的 `[HA Failover]` 具体原因。
  * **高级可视化与算力聚合**：
    * 硬件计量条（CPU、内存、磁盘）伴随占用率弹性变色（<40% 环保绿，40%-79% 正常蓝，>=80% 警戒红）。
    * 内存与磁盘空间刚性补全 `已用大小 / 总大小 (百分比)` 统合展示。
    * 实时追踪节点 IP，集成国家地理定位渲染，自动规避内网私有 IP 并为外网资产打上对应的 **FlagCDN 国家超清国旗徽章**。
    * 提供多维度四维基准排序（名称、CPU、RAM、Disk）和三态状态筛选（显示全部、仅是在线、仅是离线）。
    * **表格明细拓宽布局**：在节点名称后新增专属的 **「操作系统」** 与 **「CPU 架构」** 展示列，数据排布极具工业美感。
    * **失联坚守**：主机断连时，不使用任何难看的占位符或替代文字，而是保留精美的整体仪表盘框架，将数据刚性归 `0`（或 `-` 缺省），确保页面线条绝对整齐。

---

## 📡 接口与参数使用规约

### 1. 资产数据同步接口（供中央控制端调用）
* **请求路径**：`http://your-domain.com/sync.php?token={鉴权密钥}`
* **请求方法**：`POST`
* **推荐 Content-Type**：`text/plain; charset=utf-8`
* **大信封复合载荷 Payload 结构示例**：
```json
{
  "nodes": [
    {
      "id": "9e3e7bdb-4bf4-4439-8ae1-4eb61c191c27",
      "name": "香港高防核心节点",
      "domain": "[https://kaifa.gbjs.indevs.in](https://kaifa.gbjs.indevs.in)"
    },
    {
      "id": "8a2b3c4d-5e6f-7a8b-9c0d-1e2f3a4b5c6d",
      "name": "内网穿透备用测试机",
      "domain": "[http://192.168.1.100:30001](http://192.168.1.100:30001)"
    }
  ],
  "proxies": [
    "[https://kproxy-main.services.indevs.in](https://kproxy-main.services.indevs.in)",
    "[https://kproxy-backup.services.indevs.in](https://kproxy-backup.services.indevs.in)"
  ]
}
```
* **状态回执响应**：
```json
{
  "status": "success",
  "message": "资产名录与高可用中转站点池已成功同步发布上线。",
  "nodes_count": 2,
  "proxies_count": 2
}
```

### 2. 节点资产名单获取接口（供大屏主控端调用）
* **请求路径**：`http://your-domain.com/status.php`
* **请求方法**：`GET`
* **状态回执响应**：
```json
[
  {
    "id": "9e3e7bdb-4bf4-4439-8ae1-4eb61c191c27",
    "name": "香港高防核心节点",
    "domain": "[https://kaifa.gbjs.indevs.in](https://kaifa.gbjs.indevs.in)"
  },
  {
    "id": "8a2b3c4d-5e6f-7a8b-9c0d-1e2f3a4b5c6d",
    "name": "内网穿透备用测试机",
    "domain": "[http://192.168.1.100:30001](http://192.168.1.100:30001)"
  }
]
```

### 3. 高可用中转代理池获取接口（供大屏主控端调用）
* **请求路径**：`http://your-domain.com/status.php?proxy=1` (附加 `proxy` 任意非空参数即可)
* **请求方法**：`GET`
* **状态回执响应**：
```json
[
  "[https://kproxy-main.services.indevs.in](https://kproxy-main.services.indevs.in)",
  "[https://kproxy-backup.services.indevs.in](https://kproxy-backup.services.indevs.in)"
]
```

---

## 🚀 生产环境冷部署指南

1. **上调 PHP 文件上传阀值与跨域处理**：
   如果您的主机带有 Apache 或网关，建议在网站根目录的 `.htaccess` 文件中注入跨域白名单与上传包体积放行标志（可有效防止部分免费主机的跨域发疯）：
   ```apache
   <IfModule mod_headers.c>
       Header set Access-Control-Allow-Origin "*"
       Header set Access-Control-Allow-Methods "POST, GET, OPTIONS"
       Header set Access-Control-Allow-Headers "Content-Type, Authorization"
   </IfModule>
   ```

2. **配置 Token**：
   使用Update Sync Token Hash工作流来输入你的专属TOKEN，来构建安全的同步后端。

3. **高可用自动对齐**：
   部署完成后，在控制端点击一次“立即同步”或“保存生效”。控制端会将本地的所有中转池与资产进行联合上报。此时，大屏会秒级加载，并自动根据主备顺序选出首选代理。整套高可用状态监控大屏系统至此全线完美闭环！

---

## 🔐 0.5.6 协议自适应支持（Kisama Agent ≥ 0.5.6）

大屏内置 `KisamaCrypto` 协议层（`index.html` 内独立 `<script id="kisama-crypto">` 块），按 [docs/API.MD 第十二节](https://github.com/liveqte/Kisama_agent) 的「客户端判定规则」实现版本自适应解密，**同时完全兼容旧版代理与旧版匿名链路**：

* **响应加密分流**：`/api/baseinfo` 恒为 ECIES（密钥分发握手）；其余端点按代理版本号数字前缀判定——`≥ 0.5.6` 用 baseinfo 下发的 `session_key` 做 AES-256-GCM 解密，`< 0.5.6` 全端点 ECIES（旧版代理天然兼容，无需任何配置）。
* **可选认证链路**：节点条目支持可选 `auth` 字段（tempkey 风格：`ecdsa` 为 ECDSA P-256 私钥 PEM，`ecies` 为 secp256k1 私钥 hex，二者取自 `GET /api/tempkey` 响应）。配置后该节点走「ECDSA 签名 + 端到端解密」加密链路；**未配置的节点保持匿名明文轮询，新旧代理通用，行为与升级前完全一致**。
* **协议模式解码**：`x-encrypted: true` → 加密响应，按版本走解密；`plain` → PHP 生产明文认证模式；`false` 与头缺失 → 明文 JSON 直接解析。中转链路（kisamaproxy）剥离响应头时自动启用 Base64 密文启发式兜底识别。
  * 说明：大屏**不**再对「DEBUG 模式」作任何断言（旧版曾按 `false` 打 ⚠️ 徽标，已移除）。原因是浏览器侧只能对未配密钥的节点发匿名请求，而实测多台生产节点（如 `0.4.8-go` / `0.4.9-go` / `0.4.8-php`）对匿名 `baseinfo` 同样回 `x-encrypted: false`——第十节明确「旧版本 agent 的 `false` 不可信，生产模式对匿名 baseinfo 回 `false` 属实现缺陷」，继续判定会把生产节点误报成认证豁免。真正可靠的模式核验需带合法签名的请求，由控制端脚本完成。
* **明确报错**（第十二节兼容性要求）：解密失败、缺少节点密钥、401 签名被拒等均以悬浮提示呈现具体原因（如「session_key 解密失败: 会话密钥已轮换或代理与面板版本未成对升级」），不再出现模糊的 JSON 解析错误。
* **会话密钥自愈**：tempkey 过期触发代理端 `session_key` 轮换时，解密失败会自动失效握手缓存并重新握手，无需刷新页面。
* **版本徽标**：卡片与表格均展示节点代理版本号（如 `0.5.6-python`），悬浮可查看该节点当前采用的解密策略与链路形态。

### 节点 auth 字段配置示例（`status.php` 返回的节点数组）

```json
{
  "id": "9e3e7bdb-4bf4-4439-8ae1-4eb61c191c27",
  "name": "香港高防核心节点",
  "domain": "https://kaifa.gbjs.indevs.in",
  "auth": {
    "ecdsa": "-----BEGIN PRIVATE KEY-----\nMIGHAgEAMBMGByqGSM49...\n-----END PRIVATE KEY-----",
    "ecies": "3f9a0b2c4d5e6f78...（64 位 hex）"
  }
}
```

> ⚠️ **安全提示**：`auth` 密钥会随节点名单公开展示（`status.php` 无鉴权可读），务必使用 `/api/tempkey` 签发的**临时密钥对**而非静态控制密钥，并注意其 `ttl` 生命周期；大屏每 5 分钟自动刷新 baseinfo，临时密钥过期后该节点会自动转为离线并给出提示。
```