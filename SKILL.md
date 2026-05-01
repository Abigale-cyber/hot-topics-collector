---
name: hot-topics-collector
version: 1.0.0
description: "从多个平台抓取热点话题，AI 分析打分，筛选高分内容写入飞书多维表格"
metadata:
  requires:
    bins: ["opencli", "npx"]
  triggers:
    - "抓热点"
    - "每日选题"
    - "热点收集"
    - "收集热点"
    - "抓取热点"
---

# Hot Topics Collector

从 HackerNews、36氪、微博、B站、知乎、小红书、Twitter、公众号等多个平台抓取当日热点话题，经过 AI 分析打分后，将高质量内容写入飞书多维表格。

## 核心关注领域

本 Skill 重点关注以下方向的内容（优先级从高到低）：

1. **OPC 变现**：AI Agent 的商业模式、变现路径、企业级应用案例
2. **OpenClaw**：OpenClaw 生态动态、CLI 工具、开发者实践、合规性
3. **Hermes Agent / Hermes Engineering**：Agent 框架、工程实践、部署运维
4. **AI Agent 生态**：多 Agent 编排、Agent 工具链、Agent 原生应用
5. **大模型前沿**：新模型发布、能力突破、开源动态

与核心关注领域无关的泛科技、泛财经内容应严格过滤，即使热度很高也要低分处理。

## 触发条件

当用户说以下任意内容时触发本 Skill：
- "抓热点"
- "每日选题"
- "热点收集"
- "收集热点"
- "抓取热点"

也可由定时任务自动触发。

## 飞书多维表格配置

数据写入 AI创业联盟知识库中的多维表格，**每周新建一个表格**：

- **BASE_ID:** `JOuGbmztKaX73ws2xPGcmcJQnXb`
- **表格命名规则:** `热点YYYY-Wxx`（如 `热点2026-W17`）
- **Wiki URL:** `https://xcnsr3xisuk6.feishu.cn/wiki/SyJMwoQfTif7hVk3vKVcGyfenDh`

### 每周表格自动管理

每次执行时，按以下逻辑确定 TABLE_ID：

1. 计算当前周号：`TABLE_NAME="热点$(date +%Y-W%V)"`
2. 用 `+table-list --base-token JOuGbmztKaX73ws2xPGcmcJQnXb` 查询已有表格
3. 如果存在名称匹配的表格，使用其 TABLE_ID
4. 如果不存在，用 `+table-create` 创建新表格（带所有字段），获取新 TABLE_ID

```bash
# 创建新表格命令
TABLE_NAME="热点$(date +%Y-W%V)"
npx @larksuite/cli base +table-create \
  --base-token "JOuGbmztKaX73ws2xPGcmcJQnXb" \
  --name "$TABLE_NAME" \
  --fields '[
    {"field_name":"标题","type":"text"},
    {"field_name":"链接","type":"text"},
    {"field_name":"来源平台","type":"select","property":{"options":[{"name":"微博"},{"name":"B站"},{"name":"知乎"},{"name":"HackerNews"},{"name":"36氪"},{"name":"小红书"},{"name":"Twitter"},{"name":"公众号"}]}},
    {"field_name":"全文内容","type":"text"},
    {"field_name":"概要内容输出","type":"text"},
    {"field_name":"金句输出","type":"text"},
    {"field_name":"AI评分","type":"number"},
    {"field_name":"阅读数","type":"number"},
    {"field_name":"发布时间","type":"datetime"},
    {"field_name":"收录日期","type":"datetime"}
  ]'
```

### 字段映射

| 字段名称 | 类型 | 说明 |
|---|---|---|
| 标题 | text | 话题标题 |
| 链接 | text | 原文 URL |
| 来源平台 | select | 限定值: 微博, B站, 知乎, HackerNews, 36氪, 小红书, Twitter, 公众号 |
| 全文内容 | text | 全文或摘要正文 |
| 概要内容输出 | text | AI 生成的 2-3 句概要 |
| 金句输出 | text | AI 提炼的金句（如有） |
| AI评分 | number | 1-10 分 |
| 阅读数 | number | 原文阅读/播放/热度数值 |
| 发布时间 | datetime | 原文发布时间（Unix 毫秒时间戳） |
| 收录日期 | datetime | **当天日期的 Unix 毫秒时间戳**，用于区分每日数据，每次写入时统一填当天 0 点的时间戳 |

---

## 执行流程

### Step 1: 并行抓取数据

同时发起所有平台的数据抓取。将每个命令放入子 shell 或后台执行，收集全部结果后再合并。**如果某个平台失败，跳过该平台并继续，不要让单个平台失败阻断整个流程。**

#### 1.1 公开平台（无需浏览器）

这两个平台不需要 Browser Bridge，直接执行：

```bash
# HackerNews Top 15
opencli hackernews top --limit 15
# 返回字段: rank, title, score, author, comments, url

# 36氪 新闻 15 条
opencli 36kr news --limit 15
# 返回字段: rank, title, summary, date, url
```

#### 1.2 浏览器平台（需要 Browser Bridge 已连接）

以下平台需要浏览器环境。如果 Browser Bridge 未连接，跳过这些平台并告知用户。

```bash
# 微博热搜 20 条
opencli weibo hot --limit 20
# 返回字段: rank, word, hot_value, category, label, url

# B站热门 20 条
opencli bilibili hot --limit 20
# 返回字段: rank, title, author, play, danmaku

# 知乎热榜 20 条（经常返回空数据，需要优雅处理）
opencli zhihu hot --limit 20
# 返回字段: rank, title, heat, answers
# 警告: 此命令经常返回空结果，如果为空直接跳过，不要报错

# 36氪热门 15 条（与 news 不同接口）
opencli 36kr hot --limit 15
# 返回字段: rank, title, url

# 小红书搜索：用核心关键词分 3 次搜索，每次 5 条
opencli xiaohongshu search "OpenClaw" --limit 5
opencli xiaohongshu search "Hermes Agent" --limit 5
opencli xiaohongshu search "AI Agent 变现" --limit 5
# 返回字段: rank, title, author, likes, published_at, url
# 三次结果合并去重

# Twitter 搜索：用核心关键词分 3 次搜索，每次 5 条
opencli twitter search "OpenClaw Claude CLI" --limit 5
opencli twitter search "Hermes Agent AI" --limit 5
opencli twitter search "OPC AI agent" --limit 5
# 返回字段: id, author, text, created_at, likes, views, url
# 三次结果合并去重
```

#### 1.3 极致了 API（公众号来源，可选）

此数据源需要 API Key，如果用户未提供或请求失败则跳过。

**搜索策略：分 3 次搜索，每次用不同的核心关键词，合并去重。**

```bash
# 搜索 1: OpenClaw 相关
curl -s -X POST "https://www.dajiala.com/fbmain/monitor/v3/kw_search" \
  -H "Content-Type: application/json" \
  -d '{
    "key": "JZL6b3cc7b8b6a78baf",
    "kw": "OpenClaw",
    "sort_type": 1,
    "mode": 3,
    "period": 7,
    "page": 1,
    "page_size": 10
  }'

# 搜索 2: Hermes Agent 相关
curl -s -X POST "https://www.dajiala.com/fbmain/monitor/v3/kw_search" \
  -H "Content-Type: application/json" \
  -d '{
    "key": "JZL6b3cc7b8b6a78baf",
    "kw": "Hermes Agent",
    "sort_type": 1,
    "mode": 3,
    "period": 7,
    "page": 1,
    "page_size": 10
  }'

# 搜索 3: AI Agent 变现/OPC 相关
curl -s -X POST "https://www.dajiala.com/fbmain/monitor/v3/kw_search" \
  -H "Content-Type: application/json" \
  -d '{
    "key": "JZL6b3cc7b8b6a78baf",
    "kw": "AI Agent 变现",
    "sort_type": 1,
    "mode": 3,
    "period": 7,
    "any_kw": "OPC 企业 大模型",
    "page": 1,
    "page_size": 10
  }'
# 返回字段: title, url, content, wx_name, read, praise, publish_time_str
# 来源平台映射为: 公众号
# 参数说明:
#   key: API Key
#   kw: 主搜索关键词
#   sort_type: 1=按时间排序（获取最新内容）
#   mode: 3=精确匹配
#   period: 7=最近7天
#   any_kw: 附加关键词（任意匹配一个即可）
# 每次搜索约消费 0.2-0.4 元，余额可在响应的 remain_money 字段查看
```

三次搜索结果合并去重后统一处理。

如果用户未提供 API Key，跳过此步骤，不要报错中断。

#### 1.4 错误处理原则

- **每个平台独立容错**：用 `|| true` 或 try/catch 包裹每个命令
- **记录失败平台**：在最终报告里列出哪些平台失败了
- **至少需要 2 个平台成功**：如果成功平台数 < 2，向用户报告异常并询问是否继续
- **知乎特殊处理**：如果返回空数组或只有 header 无数据，视为正常（该平台不稳定），不要重试

### Step 2: 合并去重

将所有平台返回的数据合并为统一格式列表，并执行去重。

#### 统一字段映射

将各平台原始字段映射为内部统一格式：

```
内部格式:
  title:        string   # 标题
  url:          string   # 链接
  platform:     string   # 来源平台（使用飞书表格中 select 的限定值）
  published_at: string   # 发布时间（ISO 8601 格式）
  content:      string   # 全文内容/摘要
  read_count:   number   # 阅读数/播放量/热度值
  extra:        object   # 保留原始数据中的其他字段供参考
```

各平台映射规则：

| 平台 | title | url | published_at | content | read_count |
|---|---|---|---|---|---|
| HackerNews | title | url | 当前时间 | title + " score:" + score + " comments:" + comments | score |
| 36kr news | title | url | date | summary | 0 |
| 36kr hot | title | url | 当前时间 | title | 0 |
| 微博 | word | url | 当前时间 | word + " 热度:" + hot_value + " " + category + " " + label | hot_value |
| B站 | title | "https://search.bilibili.com/all?keyword=" + encodeURIComponent(title) | 当前时间 | title + " author:" + author + " play:" + play + " danmaku:" + danmaku | play |
| 知乎 | title | "https://www.zhihu.com/search?type=content&q=" + encodeURIComponent(title) | 当前时间 | title + " heat:" + heat + " answers:" + answers | heat |
| 小红书 | title | url 改为 /explore/ 格式 | published_at | title + " author:" + author | likes |
| Twitter | text(前100字) | url | created_at | text | views |
| 公众号 | title | url | publish_time_str | content | read |

#### 去重逻辑

1. **URL 去重**：相同 URL 只保留一条
2. **标题相似度去重**：如果两条标题的 Jaccard 相似度 > 0.7，视为重复，保留 read_count 更高的一条
3. **跨平台去重**：同一话题在不同平台出现时，保留 read_count 最高的那条，但可在概要中提及其他平台也有讨论

### Step 3: AI 分析打分

对每条去重后的内容进行 AI 分析，生成评分和摘要。

#### 评分规则（总分 1-10）

**第一步：相关性判断（必须先做）**

每条内容必须先判断是否与核心关注领域相关：
- **高度相关**：直接涉及 OPC、OpenClaw、Hermes Agent/Engineering、AI Agent 变现 → 进入正常评分
- **中度相关**：涉及 AI Agent 工具链、大模型新发布、Agent 原生应用、AI 编程工具动态（GitHub Copilot/Cursor/Codeium 等）、AI 安全/合规、AI 创业融资 → 进入正常评分，但落地场景分上限 4
- **一般相关**：AI 应用实践（非 Agent）、AI 行业动态、开发工具更新、开源项目动态 → 落地场景分上限 3，通常总分 5-6
- **低相关**：纯泛科技、泛财经、纯娱乐、社会新闻、非 AI 技术 → 落地场景分上限 2，通常总分 ≤ 4（直接过滤）

**第二步：两个维度各 1-5 分**

**维度一：落地场景 (1-5)**
| 分数 | 标准 |
|---|---|
| 5 | 有具体可复用的案例、代码、教程或产品（尤其与 OPC/OpenClaw/Hermes 相关） |
| 4 | 提到了具体应用场景并有部分实现细节 |
| 3 | 提到了应用方向但无具体细节 |
| 2 | 泛泛而谈应用前景 |
| 1 | 纯概念/理论/炒作 |

**维度二：技术前沿性 (1-5)**
| 分数 | 标准 |
|---|---|
| 5 | 最新技术发布、突破性研究、首次公布 |
| 4 | 近期技术的深入分析或新应用 |
| 3 | 已有技术的新视角或组合应用 |
| 2 | 常见技术的常规报道 |
| 1 | 过时内容或旧闻 |

**加分项 (+1)：**
如果标题或内容中包含以下关键词，总分额外 +1（最多加 1 分）：
- OPC
- 企业 / 企业级应用 / 变现
- OpenClaw
- Hermes / Hermes Engineering / Hermes Agent

**最终得分 = 落地场景 + 技术前沿性 + 加分项**，上限 10 分。

#### AI 输出格式

对每条内容，AI 需要生成：

```json
{
  "落地场景分": 4,
  "技术前沿性分": 3,
  "加分": 1,
  "总分": 8,
  "概要内容输出": "2-3 句话概括核心内容，突出与 AI/大模型/企业应用的相关性",
  "金句输出": "提炼最有价值的一句话，如果内容没有金句则留空字符串",
  "评分理由": "简要说明评分依据（供自己参考，不写入表格）"
}
```

#### 批量处理

- 可以将多条内容合并为一个 prompt 批量打分以提高效率
- 建议每批 5-10 条
- 每条内容的原始标题 + content 作为输入
- 确保评分一致性：同一批内相似内容得分应相近

### Step 4: 筛选并写入飞书多维表格

#### 筛选条件

**只写入总分 >= 6 的内容。** 低于 6 分的内容丢弃。

#### 写入命令

批量写入所有符合条件的记录（单条命令）：

```bash
# 获取当天 0 点的时间戳作为收录日期
TODAY_MS=$(python3 -c "from datetime import date; print(int(date.today().strftime('%s'))*1000)")

npx @larksuite/cli base +record-batch-create \
  --base-token JOuGbmztKaX73ws2xPGcmcJQnXb \
  --table-id tblg7WFiBwY2C0Sy \
  --json '{
    "fields": ["标题", "链接", "来源平台", "全文内容", "概要内容输出", "金句输出", "AI评分", "阅读数", "发布时间", "收录日期"],
    "rows": [
      ["<title>", "<url>", "<platform>", "<content>", "<ai_summary>", "<golden_quote>", <score>, <read_count>, <unix_timestamp_ms>, TODAY_MS],
      ["<title2>", "<url2>", ...]
    ]
  }'
```

**重要：`收录日期` 字段每条记录都填当天 0 点的时间戳**，用于后续按日期筛选和分组查看每日数据。

#### 写入注意事项

1. **字段名必须使用中文**（上表中"字段名称"列的值），不要使用字段 ID
2. **来源平台** 值必须是以下之一：微博, B站, 知乎, HackerNews, 36氪, 小红书, Twitter, 公众号
3. **发布时间** 使用 Unix 毫秒时间戳（数字类型）
4. **收录日期** 使用当天 0 点的 Unix 毫秒时间戳（数字类型），所有同批次记录填同一个值
5. **全文内容** 中如果有双引号或换行符，需要转义

#### 如果批量写入失败，退回逐条写入

```bash
npx @larksuite/cli base +record-batch-create --base-token JOuGbmztKaX73ws2xPGcmcJQnXb --table-id tblg7WFiBwY2C0Sy --json '<single_record_json>' || echo "FAILED: <title>"
```

单条失败不影响后续写入，记录成功和失败数量在最终报告中汇总。

记录成功和失败的数量，在最终报告中汇总。

### Step 5: 生成 HTML 报告

在当前工作目录生成一个 HTML 格式的当日热点报告。

#### 报告文件

- 文件名格式：`hot-topics-report-YYYY-MM-DD.html`
- 生成在工作目录中

#### 报告内容结构

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>每日热点报告 YYYY-MM-DD</title>
  <style>
    /* 简洁的阅读样式 */
    body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; max-width: 900px; margin: 0 auto; padding: 20px; background: #f8f9fa; }
    .header { text-align: center; padding: 30px 0; border-bottom: 2px solid #e9ecef; margin-bottom: 30px; }
    .stats { display: flex; justify-content: center; gap: 30px; margin: 20px 0; }
    .stat { text-align: center; }
    .stat-number { font-size: 2em; font-weight: bold; color: #0366d6; }
    .stat-label { color: #586069; font-size: 0.9em; }
    .item { background: white; border-radius: 8px; padding: 20px; margin-bottom: 15px; box-shadow: 0 1px 3px rgba(0,0,0,0.1); }
    .item-header { display: flex; justify-content: space-between; align-items: center; }
    .title { font-size: 1.2em; font-weight: 600; color: #24292e; }
    .title a { color: #0366d6; text-decoration: none; }
    .score { background: #28a745; color: white; padding: 3px 10px; border-radius: 12px; font-size: 0.9em; font-weight: bold; }
    .score.medium { background: #ffc107; color: #333; }
    .meta { color: #586069; font-size: 0.85em; margin-top: 5px; }
    .summary { margin-top: 10px; color: #24292e; line-height: 1.6; }
    .quote { margin-top: 8px; padding: 8px 15px; border-left: 3px solid #0366d6; background: #f1f8ff; color: #24292e; font-style: italic; }
    .platform-tag { display: inline-block; padding: 2px 8px; border-radius: 4px; font-size: 0.8em; margin-right: 5px; }
    .platform-weibo { background: #ff4500; color: white; }
    .platform-bilibili { background: #fb7299; color: white; }
    .platform-zhihu { background: #0084ff; color: white; }
    .platform-hackernews { background: #ff6600; color: white; }
    .platform-36kr { background: #0099ff; color: white; }
    .platform-xiaohongshu { background: #fe2c55; color: white; }
    .platform-twitter { background: #1da1f2; color: white; }
    .platform-gongzhonghao { background: #07c160; color: white; }
    .platform-errors { background: #f8f9fa; border-radius: 8px; padding: 15px; margin-top: 20px; border: 1px solid #e9ecef; }
  </style>
</head>
<body>
  <div class="header">
    <h1>每日热点报告</h1>
    <p>YYYY-MM-DD</p>
    <div class="stats">
      <div class="stat"><div class="stat-number">N</div><div class="stat-label">总抓取</div></div>
      <div class="stat"><div class="stat-number">N</div><div class="stat-label">去重后</div></div>
      <div class="stat"><div class="stat-number">N</div><div class="stat-label">高分收录</div></div>
      <div class="stat"><div class="stat-number">N</div><div class="stat-label">写入成功</div></div>
    </div>
  </div>

  <!-- 按评分降序排列所有收录内容 -->
  <div class="item">
    <div class="item-header">
      <div class="title"><a href="URL">标题</a></div>
      <div class="score">8分</div>
    </div>
    <div class="meta">
      <span class="platform-tag platform-xxx">来源平台</span>
      <span>阅读数: N</span> | <span>发布时间</span>
    </div>
    <div class="summary">概要内容输出</div>
    <div class="quote">金句输出（如有）</div>
  </div>

  <!-- 如果有平台失败，在底部列出 -->
  <div class="platform-errors">
    <h3>平台抓取状态</h3>
    <ul>
      <li>HackerNews - 成功 (15条)</li>
      <li>微博 - 成功 (20条)</li>
      <li>知乎 - 空结果 (已跳过)</li>
      <li>xxx - 失败: 错误信息</li>
    </ul>
  </div>
</body>
</html>
```

### Step 6: 飞书群消息推送

将当日热点 Top5 摘要通过飞书 CLI 以机器人身份推送到指定群聊。

#### 发送命令

```bash
npx @larksuite/cli im +messages-send \
  --chat-id "oc_5957da1b76ad64aa9b037eebb2899999" \
  --as bot \
  --markdown "<markdown_content>"
```

#### 消息格式（方案一：列表式）

```
📰 **每日热点 Top5** | YYYY-MM-DD
━━━━━━━━━━━━━━━━━━

**1️⃣【N分】标题**
🔗 [来源平台 阅读数](url)
> 概要内容输出

**2️⃣【N分】标题**
🔗 [来源平台 阅读数](url)
> 概要内容输出

...（Top 5，按评分降序）

━━━━━━━━━━━━━━━━━━
📊 今日收录 N 条 | [查看飞书表格](https://xcnsr3xisuk6.feishu.cn/wiki/SyJMwoQfTif7hVk3vKVcGyfenDh?table=tblg7WFiBwY2C0Sy&view=vew6oUVxHP)
```

#### 注意事项

- 如果发送失败，可降级使用 `npx @larksuite/cli im +messages-send --chat-id "oc_5957da1b76ad64aa9b037eebb2899999" --as bot --markdown "<content>"`
- 只展示 Top 5 高分内容，避免消息过长

### Step 7: 完成

执行完毕后，向用户输出以下汇总信息：

```
--- 热点收集完成 ---

抓取统计:
- 成功平台: HackerNews(15), 微博(20), B站(18), ...
- 失败/跳过平台: 知乎(空结果), ...
- 总抓取条数: XX
- 去重后条数: XX

AI 评分统计:
- 评分 >= 8 (优质): XX 条
- 评分 6-7 (可用): XX 条
- 评分 < 6 (过滤): XX 条

飞书写入:
- 成功: XX 条
- 失败: XX 条

报告已生成: hot-topics-report-YYYY-MM-DD.html
知识库表格已更新: https://xcnsr3xisuk6.feishu.cn/wiki/SyJMwoQfTif7hVk3vKVcGyfenDh?table=tblg7WFiBwY2C0Sy&view=vew6oUVxHP
```

---

## 关键词自定义

用户可以在触发时指定额外的搜索关键词或评分加分项。例如：

- "抓热点，关键词加上 RAG 和向量数据库" — 小红书和 Twitter 搜索会追加这些关键词
- "抓热点，重点关注企业级应用" — 加分项关键词追加 "企业级应用"
- "抓热点，只看 HackerNews 和 Twitter" — 只抓取指定平台

默认配置如无特别指定，使用以下值：
- 小红书搜索词（3次）: `"OpenClaw"`, `"Hermes Agent"`, `"AI Agent 变现"`，每次 5 条
- Twitter 搜索词（3次）: `"OpenClaw Claude CLI"`, `"Hermes Agent AI"`, `"OPC AI agent"`，每次 5 条
- 极致了搜索词（3次）: `"OpenClaw"`, `"Hermes Agent"`, `"AI Agent 变现"`，每次 10 条
- 加分关键词: `OPC, 企业/企业级应用/变现, OpenClaw, Hermes/Hermes Engineering/Hermes Agent`

---

## 平台执行参考

### 哪些平台需要 Browser Bridge

| 平台 | 需要 Browser Bridge | 命令 |
|---|---|---|
| HackerNews | 否 | `opencli hackernews top --limit 15` |
| 36kr news | 否 | `opencli 36kr news --limit 15` |
| 微博 | 是 | `opencli weibo hot --limit 20` |
| B站 | 是 | `opencli bilibili hot --limit 20` |
| 知乎 | 是 | `opencli zhihu hot --limit 20` |
| 36kr hot | 是 | `opencli 36kr hot --limit 15` |
| 小红书 | 是 | `opencli xiaohongshu search "OpenClaw" --limit 5` + 2次其他关键词 |
| Twitter | 是 | `opencli twitter search "OpenClaw Claude CLI" --limit 5` + 2次其他关键词 |
| 公众号 | 否 (API) | curl POST 到极致了 API（3次搜索合并） |

### 并行策略

1. **第一波（并行）**：公开平台（HackerNews, 36kr news）+ 极致了 API
2. **第二波（并行）**：所有浏览器平台（微博, B站, 知乎, 36kr hot, 小红书, Twitter）
3. 两波可以同时发起，不需要等第一波完成再发起第二波
4. 所有结果收集完毕后进入 Step 2 合并去重

---

## 常见问题处理

### Q: 知乎返回空结果怎么办？
A: 直接跳过，这是正常现象。在报告中标注"知乎 - 空结果 (已跳过)"。不要重试。

### Q: Browser Bridge 未连接怎么办？
A: 跳过所有需要浏览器的平台（微博, B站, 知乎, 36kr hot, 小红书, Twitter），只抓取公开平台（HackerNews, 36kr news）和极致了 API。告知用户连接 Browser Bridge 可获取更多平台数据。

### Q: 飞书写入报错怎么办？
A: 检查字段名是否为中文、来源平台值是否在限定范围内、时间戳格式是否正确。单条失败记录错误信息并继续写入下一条。

### Q: 某条内容没有 URL 怎么办？
A: 如果平台返回的数据中没有 URL，用搜索链接替代：
- B站: `https://search.bilibili.com/all?keyword=<encodeURIComponent(title)>`
- 知乎: `https://www.zhihu.com/search?type=content&q=<encodeURIComponent(title)>`
- 如果连标题都没有，丢弃该条数据

### Q: 极致了 API Key 从哪里获取？
A: 用户需要自行提供。如果用户未提供 API Key，跳过公众号数据源。不要因为没有 Key 而中断流程。

### Q: 评分时如何保持一致性？
A: 批量打分时，先对前 3 条单独打分建立基准，然后后续内容参照基准评分。同类内容分差不应超过 1 分。
