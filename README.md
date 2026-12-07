# Muse 使用指南 · 中国用户版

> Meta 出品的个人 AI 智能体。不是聊天机器人，是一个**有自己电脑**的助手。

<p align="center">
  <b>邀请码：<code>GJ8X8B</code></b>（剩 30 次）<br>
  <sub>注册后 48 小时内在「设置 → 通用 → 用量 → 兑换邀请码」填写，双方各得 10 亿 Token</sub>
</p>

---

## 这是什么

2026 年 9 月 Meta 发布的个人 AI 智能体，由 Alexandr Wang 和 Nat Friedman 团队做出来。上线两个月破千万用户，X 上全是晒邀请码的——马斯克都发过一条。

**和 ChatGPT / Claude 的根本区别**：

| | ChatGPT / Claude | Muse |
|---|---|---|
| 形态 | 你问它答 | 你派活它干 |
| 运行位置 | 云端对话窗口 | **一台专属 Linux 虚拟机** |
| 能不能装软件 | 不能 | 能 |
| 能不能开浏览器 | 部分 | 能，完整的 |
| 关机后还干活吗 | 不能 | **能**（定时任务） |
| 记忆 | 单次会话为主 | 跨天跨周 |

它那台虚拟机叫 **Simular Box**，带存储、CPU、内存和完整浏览器。你不在的时候它也在跑。

---

## 注册流程（中国大陆实测可行）

### 前提

- **美国 IP**（必须。香港、日本、新加坡都会被判地区不符）
- 一个能收信的邮箱
- 一个**明确的美国节点**，不要自动切换

### 步骤

1. 打开 `https://muse.ai/join`
2. 填邮箱 → 收 6 位验证码 → 填进去
3. 会提示「找到一个与你的信息绑定的 Meta 账户」，选**继续**
4. **年龄验证**（这一步卡人最多，见下节）
5. 进主界面，给它起个名字

### 年龄验证怎么过

Muse 页面只给四个选项：

```
拍摄自拍视频
上传身份证件照片   ← 走这个
使用信用卡
添加 Instagram / Facebook 主页
```

点「上传身份证件照片」后，它只问你是**驾照**还是**护照**——**没有「身份证」这个选项**。

**关键：选「驾照」，然后传中国身份证。**

为什么能过：验证交给英国公司 **Yoti**，它只需要从证件上读出**出生日期**。中国身份证号第 7–14 位就是生日：

```
110101  19950615  1234
└─地区─┘└─生日──┘└校验┘
```

Yoti 官方支持列表里 `China National Id` 和 `China Driving Licence` 都是明确列出的。

**拍照要点**（直接决定过不过）：

- 别开闪光灯——身份证有压膜，一闪一片白
- 平放深色桌面，四角都要进画面
- 证件占画面 70% 以上
- 正对拍，别斜着，有透视变形会被拒
- 别用手指按着

**Yoti 是按次验证的，同一张证件可以反复用**，失败了换入口再来就行，不像信用卡一次失败就废。

---

## 邀请码机制

| 项目 | 数值 |
|---|---|
| 双方各得 | **10 亿 Muse Token** |
| 兑换窗口 | 注册后 **48 小时内** |
| 每人可邀 | **30 人** |
| 拉满总收益 | 300 亿 Token ≈ **一年付费额度**（价值 $200+） |

对比一下：Muse Power 订阅 $20/月，每周 5 亿 Token。**一张邀请码约等于两周额度。**

**兑换路径**：

- 网页版：`muse.ai` → 设置 → 通用 → 用量 → 兑换邀请码
- App：设置 → 兑换码

**我的码：`GJ8X8B`**

---

## 网络配置（重要）

**别用自动测速节点。** 这是最容易踩的坑。

原因：AI 产品的登录态绑定 IP。自动测速每 180 秒切一次节点，你的会话会在美国、香港、日本之间跳，风控会直接判定账号异常。

**正确做法**：

1. 在 Clash 里建一个 **Selector 类型**（手动选择，不是 url-test）的策略组
2. 把所有 AI 相关域名都指进去
3. 手动锁定一个干净的美国节点

需要的规则：

```yaml
- DOMAIN-SUFFIX,muse.ai,🤖AI服务
- DOMAIN-SUFFIX,metaaivm.com,🤖AI服务
- DOMAIN-SUFFIX,meta.ai,🤖AI服务
- DOMAIN-SUFFIX,meta.com,🤖AI服务
- DOMAIN-SUFFIX,googleapis.com,🤖AI服务
- DOMAIN-SUFFIX,gstatic.com,🤖AI服务
- DOMAIN-SUFFIX,googleusercontent.com,🤖AI服务
```

**怎么判断节点干不干净**：

```bash
# Fraud Score 要低于 10，proxy 要 false
curl -s "https://scamalytics.com/ip/$(curl -s ifconfig.me)"
curl -s "http://ip-api.com/json/$(curl -s ifconfig.me)?fields=proxy,hosting,country,isp"
```

**机房 IP 通常 Fraud 60+ 且 proxy=true**，这种绑卡、注册都容易被拒。找家宽服务商（AirRabbit、HKT 这类）的节点，Fraud 能到 0。

---

## 它能干什么（实测）

注册当天我让它干的事：

```
21:39  询问用户名字并确认权限     → 改名为「然然」
21:41  更换头像                   → 生成 3 个选项
21:49  修改图片风格               → 生成 3 个真人风格选项
21:51  生成虚拟形象视频
21:52  安装 bai.zip               → Installed and verified its files
21:56  搜索热门技能提升方法       → Searched GitHub and X
21:59  整理技能安装顺序           → 按性价比分三档，标注每个的坑
```

**注意最后一条**——它不是把搜到的仓库列给你，是**做了取舍**：

> claude-mem 选 observer 会进 30 天试用要绑卡，匿名统计默认开，装的时候要关掉
> anthropics 只装 document-skills 就行，frontend-design 和已装的设计技能重叠

这种判断搜索引擎给不了。

---

## 技能体系

Muse 有自己的「技能」概念，跟你 DSH / Claude Code 里的 `SKILL.md` 是同一个思路：一个文件夹 + 一份说明文档。

社区里被验证好用的：

| 仓库 | Star | 干什么 |
|---|---|---|
| `anthropics/skills` | 197k | 官方基座，docx/xlsx/pptx/pdf |
| `obra/superpowers` | — | 通用超能力合集 |
| `thedotmack/claude-mem` | 120k | 跨会话记忆 |
| `Panniantong/Agent-Reach` | — | 信息触达 |
| `firecrawl/firecrawl` | — | 网页抓取 |
| `ChromeDevTools/chrome-devtools-mcp` | — | 让 agent 操控浏览器 |

装在 Muse 里的方式：给它一个 zip，它会解压、校验、装好。

---

## 已知的坑

**1. 桌面版会自己挂起**

macOS 的 App Nap 会把 WebKit 挂起，导致会话失效登出。修复：

```bash
defaults write NSGlobalDomain NSAppSleepDisabled -bool YES
defaults write com.meta.endo NSAppSleepDisabled -bool YES
```

**2. 网页版比桌面版稳**

卡在「正在预热」的时候，直接开 `muse.ai` 网页版，通常立刻能用。

**3. 登录态存在多个位置**

重装或换账号前要清干净，否则会一直卡旧状态：

```
~/Library/Application Support/com.meta.endo/
~/Library/Caches/com.meta.endo/
~/Library/WebKit/com.meta.endo/
~/Library/HTTPStorages/com.meta.endo/
```

**4. 云浏览器进不去**

Browser Use 之类的云浏览器把 `muse.ai` 加进了域名黑名单（`ERR_BLOCKED_BY_NETWORK_POLICY`），但 `auth.meta.com`、`meta.ai` 都是通的。**不需要云浏览器**，本地干净的美国 IP 就够。

---

## 它做不到什么

说清楚边界，省得你试半天：

- **碰不到你本地文件**。它在云上，你在本地
- **没有公开 API**。接不进 Cherry Studio、LobeChat 这类聚合客户端
- **不能多开并行**。一个账号一个 agent
- **中文完全没问题**。界面本身就是中文的，别担心说中文被封

---

## 邀请码

```
GJ8X8B
```

`muse.ai/join` 注册 → 48 小时内 → 设置 → 通用 → 用量 → 兑换邀请码

**双方各得 10 亿 Token。** 过期作废，只有一次机会。

---

<sub>本仓库记录的是 2026 年 12 月的实测经验。产品迭代快，遇到不一致以官方为准。</sub>
