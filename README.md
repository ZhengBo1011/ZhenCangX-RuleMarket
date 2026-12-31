# ZhenCangX-RuleMarket · 中枢Download 规则市场

[中枢Download](https://github.com/ZhengBo1011/ZhenCangX)（主仓库，私有）的**规则应用市场**：整理与发布可直接导入的解析规则、开发模板与第三方规则链接。

> 本页分两大板块：**普通用户**复制链接即可导入使用；**开发者**从模板起步开发规则并了解注意事项。

---

# 📱 面向普通用户

## 官方规则包（中枢Download 1.6.5 起）

应用不再预装官方解析规则。首次使用或从旧版升级后，打开「我的 → 规则中心 → 从 GitHub 导入示例规则」，导入成功后手动启用；已安装后可直接在规则中心点「更新」原地同步最新版，无需删除重装。也可手动下载原文件后从本地导入：

- **中枢Download 1.8.1 及以上**：[下载官方包 1.2.0](https://raw.githubusercontent.com/ZhengBo1011/ZhenCangX-RuleMarket/main/official/official-1.2.0.zrule)（更新 B 站规则版本至 `2026.12.1`，配合 1.8.1 分 P / 合集多集选集下载与清晰度标签映射）
- **中枢Download 1.6.5 – 1.8.0**：[下载官方包 1.1.0](https://raw.githubusercontent.com/ZhengBo1011/ZhenCangX-RuleMarket/main/official/official-1.1.0.zrule)

请保留原文件，修改后无法通过应用校验。

- 免费版可导入、启用、停用及删除官方包。该包提供 Telegram、哔哩哔哩和 X 的链接规则，仅用于本人有权访问和保存的内容。
- 登录为可选会员功能。在「官方规则 → 详情 → 凭据授权」中登录后，返回详情核对接收域名并授权。可随时撤回授权或退出登录。
- 其他规则及规则市场属于会员功能。已自行导入的规则不受本次拆分影响。

## 其他规则的使用方法（三步）

1. **复制**下方表格中任意规则的「导入链接（raw）」；
2. 打开中枢Download → **我的 → 规则中心** → 导入面板（顶栏「粘贴导入」或「从网络导入」）；
3. **粘贴链接** → 校验并安装 → 回列表**启用**该规则（导入默认停用，需手动启用，这是安全设计）。

> 也可以在系统浏览器或文件管理器打开 raw 链接，选择「用中枢Download打开」，直达导入面板。
> 解析失败时可用规则中心的「规则调试」看卡在哪一步；规则随平台改版可能失效，以更新日期为准。
>
> 若某条规则「需要凭据」，请在 **规则中心 → 该条规则 → 凭据授权** 里填写你自己的密钥并授权。
> 密钥经 HUKS 加密存储在本机，**规则文件里读不到它**，且只会发往规则声明的域名，可随时撤回。

## 现成规则（复制链接直接导入）

| 规则 | 说明 | 需要凭据 | 导入链接（raw） | 更新日期 |
|------|------|---------|----------------|---------|
| 小红书视频笔记解析 | 分享短链 `xhslink.cn` / 网页直链均可；提取直链、作者、发布时间，携带防盗链头下载；仅视频笔记 | 否 | `https://raw.githubusercontent.com/ZhengBo1011/ZhenCangX-RuleMarket/main/rules/xiaohongshu.recipe.json` | 2026-10-01 |
| **抖音视频解析（解析服务）** | **主推**。短链展开 → 调解析服务 → 输出**无水印**直链 + 标题 / 发布者 / 发布时间 / 封面 | **是**（解析服务 API Key，自定义档案 `douyin-service`） | `https://raw.githubusercontent.com/ZhengBo1011/ZhenCangX-RuleMarket/main/rules/douyin.recipe.json` | 2026-10-01 |
| 抖音视频解析（本机服务） | 指向你在本机/局域网自建的服务（默认 `127.0.0.1:8080`），需在规则中心开启「访问本机与局域网」授权 | 否（自建实例若开鉴权需自行加头） | `https://raw.githubusercontent.com/ZhengBo1011/ZhenCangX-RuleMarket/main/rules/douyin-local.recipe.json` | 2026-10-01 |
| 抖音视频解析（匿名降级说明） | 不触网，仅如实说明「为什么匿名解析不了」及解决办法。适合暂时不想配密钥的用户 | 否 | `https://raw.githubusercontent.com/ZhengBo1011/ZhenCangX-RuleMarket/main/rules/douyin-anonymous.recipe.json` | 2026-10-01 |
| X（推特）无登录解析（社区规则） | **1.4.0** · 支持多清晰度 MP4、转发、嵌套引用和视频卡片，可识别带敏感提示的公开媒体 | 无需登录。启用时需允许「携带凭据头」，详见下方说明 | `https://raw.githubusercontent.com/ZhengBo1011/ZhenCangX-RuleMarket/main/rules/x-nologin-rule-package.zrule` | 2026-12-26 |

### 关于抖音：为什么必须经解析服务？

2026-10 端侧实测结论（**不是规则写得不好，是平台侧加固**）：

- `v.douyin.com/xxx` 短链仍可 302 展开 ✅；
- 分享页 `window._ROUTER_DATA` 已**不再下发** `videoInfoRes` / `play_addr` ❌；
- web 详情接口返回 **403 ArgusSecurityPlugin**（需 `a_bogus` 签名 + 客户端指纹）❌；
- 旧 `iteminfo` 接口返回 **空响应体** ❌；换爬虫 UA 亦无效 ❌。

所以任何"复制一条规则就能匿名解析抖音"的说法都不成立。上表三条抖音规则是**并列模块**：

- 有解析服务（公共实例自备 API Key，或本机自建）→ 用前两条，能拿无水印原片；
- 都没有 → 用第三条，至少能拿到一句明确的解释和解决路径；
- 同时启用多条也没关系，中枢Download 会按具体度择优，也可以只启用其中一条。

> ⚠️ 「解析服务」规则默认指向公共实例 `https://api.douyin.wtf`（**第三方服务**）。
> 你的链接会经该服务解析，请自行评估信任与隐私；在意隐私请改用「本机服务」规则。
> 本机自建可参考 [Evil0ctal/Douyin_TikTok_Download_API](https://github.com/Evil0ctal/Douyin_TikTok_Download_API)（docker 起一个即可）。

### X（推特）无登录解析 1.4.0

这条社区规则用于解析公开推文中的视频。已安装旧版的用户可用上表原链接重新导入，确认版本为 **1.4.0**，启用后打开「优先于内置解析」。

规则先查询 X 公开 GraphQL。未取得可用 MP4 时，依次尝试 [FxTwitter](https://github.com/FxEmbed/FxEmbed)（`api.fxtwitter.com`）和 VxTwitter（`api.vxtwitter.com`）。各通道优先读取当前推文的视频，再检查响应中附带的转发和引用内容，不会递归请求其他帖子。

**1.4.0 新增**　可识别转发中的原帖、转发内的引用、二层引用，以及统一卡片和播放器卡片中的 X 视频。补充 FxTwitter 变体列表和 VxTwitter 备用地址列表。仅提取 `video.twimg.com` 的 HTTPS MP4。

带有敏感提示的推文，只要公开响应中提供 MP4，仍可解析。若 X 明确要求登录、年龄验证或标记为受保护，规则停止匿名请求，不再把该推文 ID 发给镜像。镜像拒绝请求也不会单独判定为私密账号。

- **画质与格式**　支持多个 MP4 清晰度，按接口提供的数据提取分辨率、码率、编码、标题、作者、封面和发布时间。只有图片或 m3u8 播放列表时会继续尝试下一通道。规则本身不展开 HLS。
- **请求与隐私**　「携带凭据头」用于向 X 发送公开客户端标识和临时访客令牌。社区规则不读取个人登录 Cookie。第三方镜像可见推文 ID、请求 IP 和客户端标识。
- **访问权限**　匿名查询只能读取公开可用的内容。支持自动切换的应用可在明确需要登录时，由已获授权的官方模块使用本人会话重查。单独更新规则不会为旧版应用增加这一能力。旧版用户可停用社区规则，使用有查看权限的账号登录后尝试内置解析。
- **失败排查**　遇到限流请稍后重试。请求超时、DNS 或 TLS 错误可能中断解析。已取得直链后发生的下载错误不会自动切换镜像。

#### X 无登录规则历史版本

1.0.0、1.1.0、1.2.1 已使用独立模块 ID，名称中标有版本号，解析逻辑保持原样。可与 1.4.0 同时安装。在规则中心将要测试的版本设为当前规则即可切换。此前导入过旧存档的用户请重新导入以下链接。

- [导入 1.0.0](https://raw.githubusercontent.com/ZhengBo1011/ZhenCangX-RuleMarket/main/rules/archive/x-nologin/1.0.0/x-nologin-rule-package.zrule)
- [导入 1.1.0](https://raw.githubusercontent.com/ZhengBo1011/ZhenCangX-RuleMarket/main/rules/archive/x-nologin/1.1.0/x-nologin-rule-package.zrule)
- [导入 1.2.1](https://raw.githubusercontent.com/ZhengBo1011/ZhenCangX-RuleMarket/main/rules/archive/x-nologin/1.2.1/x-nologin-rule-package.zrule)

## 📎 社区共享文档

**[中枢Download 规则共享文档（金山文档）](https://www.kdocs.cn/l/cn40bZCWccah)** —— 社区协作收集的
规则链接与使用心得，在线查看、直接复制其中的导入链接使用，也欢迎在线补充你找到的规则。

> 同一链接也可在中枢Download **规则中心 →「规则共享文档」**入口一键打开（系统浏览器）。

---

# 🛠 面向开发者

一条规则 = `matcher`（匹配哪些链接）+ `steps`（解析步骤流水线）+ `capabilities`（能力声明）。
引擎是声明式 Recipe（**不执行任何脚本**），完整语言参考见中枢Download 工程内
`docs/14-13-3规则模块与声明式规则语言参考.md`，本仓库细则见 [RULE_GUIDE.md](./RULE_GUIDE.md)。

## 📚 文档地图（按"我想做什么"选）

| 我想… | 看这篇 |
|---|---|
| 从零写一条能跑的规则 | [RULE_GUIDE.md](./RULE_GUIDE.md) §一模板 + §二**必读的六个坑** |
| 看懂一条真实复杂规则（分支 / 凭据 / 跨块传值） | [docs/WALKTHROUGH_DOUYIN.md](./docs/WALKTHROUGH_DOUYIN.md) 完整实例精读 |
| 知道收录要满足什么 | [RULE_GUIDE.md](./RULE_GUIDE.md) §四要素要求 |
| 处理"需要登录 / 需要 API Key" | [RULE_GUIDE.md](./RULE_GUIDE.md) §三凭据三通道 |
| 确认"免登录"规则是否越线 | [RULE_GUIDE.md](./RULE_GUIDE.md) §五合法的"跳过登录" |
| 提 PR 前自检 | `node tools/validate-rules.mjs rules` |
| 了解"复制 GitHub 地址就能导入" | [docs/RULE_SOURCE_SPEC.md](./docs/RULE_SOURCE_SPEC.md) |

> 全部文档索引：[docs/README.md](./docs/README.md)

## 开发模板（从这里起步）

| 模板 | 用途 | 链接（raw） |
|------|------|------------|
| 最小单文件模板 | 从零改出一条可运行规则（改 matcher / 接口地址 / 直链字段 / 发布者与时间字段四处） | `https://raw.githubusercontent.com/ZhengBo1011/ZhenCangX-RuleMarket/main/templates/minimal.recipe.json` |
| 完整规则包模板 | manifest + rules/ 目录形态（可回滚、可启停的正规发布形态） | 目录见 [templates/full-package/](./templates/full-package)，下载两个文件后在规则中心「从文件导入」多选 |

## 语法示例（最常用能力）

| 事项 | 写法 |
|------|------|
| 引用 | `$input.url` 输入链接 · `$step.N` **同层**第 N 步产出 · `$var.名字` 命名变量 · `${var.xxx}` 模板拼接 |
| 网络 | `http.request`（GET/POST/HEAD/PUT/DELETE/PATCH/OPTIONS）· `http.resolve`（短链展开取最终地址） |
| 抽取 | `extract.regex` / `extract.jsonPath`（支持 `[*]`、`.*` 通配）/ `extract.jsonParse`（页面内嵌 JSON）/ `extract.html.*` |
| 输出 | `output.media`（可带 `headers` 防盗链下载头）· `output.metadata`（约定键 `title`/`author`/`coverUrl`/`publishAt`） |
| 受限上报 | `restricted.mark`（原因支持自由文本；如实上报，引擎没有放行通道） |
| 能力 | `network` / `json_parse` / `html_parse` / `media_resolve` / `redirect` / `media_transform` / `auth_reference` / `cookie` |

## ⚠️ 六个高频踩坑（先看这节再动手）

1. **`matcher.hosts` 命中就命中，`urlPatterns` 不能收窄** ——
   `hosts: ["example.com"]` 会让该域名下**任何**链接命中本规则。要收窄就别把宽域名写进 `hosts`，
   或在规则内用分支对不支持的形态如实 `restricted.mark`。
2. **跨块引用会被遮蔽** —— 嵌套分支/循环里 `$step.N` 先按本层解析；跨块传值一律用 `$var.*`。
3. **`http.request` 的 `body` 不支持 `${}` 插值** —— 参数请放进 URL 查询串。
4. **`collection.sort` 是字典序** —— 不能用它按码率/分辨率选最高画质。
5. **`publishAt` 要 epoch 毫秒** —— 站点只给 ISO 字符串时，去找同一响应里的数字时间字段；
   实在没有就省略该输出，**不要**填当前时间。
6. **`output.media` 空值会报错** —— 直链可能取不到时，先用 `condition.*` 分支导向 `restricted.mark`。

## 凭据：优先用「自定义凭据档案」

需要用户自己提供 API Key / Cookie 时，**不要**把密钥明文写进规则文件，改用通道 C：

```jsonc
"capabilities": ["network", "json_parse", "media_resolve", "auth_reference"],
"auth": {
  "profile": "douyin-service",          // 档案名（小写字母/数字/._-）
  "label": "抖音解析服务 API Key",        // 用户看到的展示名
  "header": "X-API-Key",                // 注入的请求头名（缺省 Cookie）
  "hosts": ["api.douyin.wtf"],          // 允许注入的域名（必填；不得含通配符）
  "hint": "在服务控制台创建后粘贴",        // 填写指引
  "loginUrl": "https://example.com/login" // 可选：界面会出现「通过网页登录获取」入口
}
```

用户导入后在规则中心填值并授权；密钥 HUKS 加密存储、规则读不到、只发往 `hosts` 里的域名。
**声明 `loginUrl`（https）后**，凭据卡片会多出「通过网页登录获取」按钮：用户在内嵌网页里
登录自己的账号，应用自动从 `hosts` 声明的域取 Cookie 存为该档案的值——适合需要登录态的站点。
指向本机/局域网（`127.0.0.1` 等）的规则，用户在规则中心开启「访问本机与局域网」后才放行。

> ⚠️ 不是所有站点都能靠 Cookie 拿到数据：需要请求签名（如抖音的 `a_bogus`）的平台
> 单有 Cookie 仍会被拒，请改用「服务型规则」（把签名交给服务）。

## 规则中心页面结构（1.5.0 三级导航）

```text
我的 / 首页
 └─ 规则中心（二级）            ← 模块列表 + 四个入口
     ├─ 模块详情（三级）         ← 凭据授权 / 高级权限 / 启用停用 / 回滚 / 删除
     ├─ 规则包导入（三级）        ← 粘贴 / 文件 / 网络地址；外部打开规则文件也进这里
     ├─ 示例与说明（三级）        ← 快速上手、六个踩坑、凭据、合规边界、6 个内置示例
     ├─ 规则调试台（三级）
     └─ 网页登录获取凭据（三级）   ← 声明了 auth.loginUrl 的凭据档案才有
```

三级页面返回即回规则中心列表（不再直接退出规则中心）。

## 第三方 · 参考脚本仓库（不能直接导入，供移植）

以下仓库是**代码**（Python/JS），中枢Download 引擎不执行脚本；价值在提取其中的
「URL 模式、接口地址、字段路径」，按 [RULE_GUIDE.md](./RULE_GUIDE.md) 手工转成声明式步骤，
或把提取器源码粘贴导入自动生成脚手架。

> 「**复制 GitHub 项目地址就能直接导入使用**」目前**尚不支持**。规范已定稿（含四项决策：
> 允许清单指向外部域名但需逐条确认、做规则源订阅、合成规则标注服务来源与作者、
> 不接受第三方包格式），代码尚未实现。规范与分级见
> [docs/RULE_SOURCE_SPEC.md](./docs/RULE_SOURCE_SPEC.md)。
>
> 简言之：仓库若提供 `zhencangx-rules.json`（规则清单）或 `zhencangx-service.json`
> （服务声明，配 `openapi.json` 可自动合成规则）→ 可实现一键导入；
> 纯代码爬虫项目（绝大多数）**永远不能**直接转换——中枢Download 不执行脚本。

| 仓库 | 用途 | 移植方式 |
|------|------|---------|
| [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) | 通用视频提取器标准 | 取某站点 `_VALID_URL` 源码粘贴导入 → 脚手架；其余步骤手工补 |
| [mikf/gallery-dl](https://github.com/mikf/gallery-dl) | 图库/画廊下载 | 同上（识别 `pattern` 声明）；JSON 配置仅参数层可识别 |
| [Evil0ctal/Douyin_TikTok_Download_API](https://github.com/Evil0ctal/Douyin_TikTok_Download_API) | 抖音/TikTok 解析 API（约 20k★） | **本仓库抖音规则的默认服务**；可 docker 自建后配合 `douyin-local` 规则使用 |
| [putyy/res-downloader](https://github.com/putyy/res-downloader) | 资源嗅探下载器（约 20k★） | 其自定义规则的字段思路可参考；格式不通用，需手工移植 |
| [Johnserf-Seed/f2](https://github.com/Johnserf-Seed/f2) | 多平台异步框架（按平台 YAML 配置） | 端点/请求头配置可参考移植 |
| [NanmiCoder/MediaCrawler](https://github.com/NanmiCoder/MediaCrawler) | 浏览器驱动爬虫（约 60k★） | 依赖注入签名脚本，不适用声明式引擎；仅作字段路径参考 |

## 注意事项（收录本市场的要素要求，不满足不予收录）

- **规则**：必须是 `zhencangx.recipe` 2.0 或 `.zrule` 包且能通过导入校验链（附调试台命中说明）；
  `meta.id` 全局唯一；**内容变更必须递增三段版本号**（用户端缓存与回滚依赖它），索引表同步维护
  「更新日期」、失效规则 48 小时内升版或标注；`meta.author`/`manifest.author` 必填真实可追溯
  （规则作者署名，禁止留空或冒充），改编规则署名原作者与来源；
  禁止脚本类操作符（引擎不执行代码）；受限内容必须 `restricted.mark` 如实上报。
- **凭据**：优先用自定义凭据档案（通道 C，见上）；若确实要写凭据类**字面量**请求头，
  必须在描述中明示「该凭据是公开/演示用途，会随规则文件泄露」，且用户启用时会被要求授权。
- **平台**：`matcher` 写实际覆盖的域名与路径形态；⚠️ `hosts` 命中即命中、`urlPatterns` 不能收窄；
  `moduleId` 禁止 `official.` 前缀、不得冒充官方。
- **发布者（视频）**：规则须提取**视频的发布者**（站点的昵称/用户名字段）并经
  `output.metadata key=author` 输出——该值展示在媒体库条目信息行（`发布者 · 平台 · 发布日期`），
  缺这步媒体库就没有发布者；字段必须来自站点数据，禁止伪造。
- **时间（视频上传时间）**：规则须提取**视频的上传/发布时间**并经
  `output.metadata key=publishAt` 输出（epoch 毫秒，站点给秒会自动换算）——该值展示在媒体库的
  发布日期；取不到就省略该输出，禁止写入错误时间。
- **标题 / 封面**：建议一并输出 `title` 与 `coverUrl`。

> 完整细则与提交验收口径见 [RULE_GUIDE.md](./RULE_GUIDE.md)。

---

## 参与

提交你的规则：Fork → 放入 `rules/` → 更新本页索引表（说明 + raw 链接 + 更新日期 + 是否需要凭据）→ PR；
或开 Issue 附 raw 链接（gist 亦可），由维护者验收后代为收录。
CI 会对 `rules/*.json` 跑结构校验（见 [.github/workflows/validate-rules.yml](./.github/workflows/validate-rules.yml)）。

## 免责

本仓库收录的第三方规则来自社区，中枢Download 不为其背书；导入即表示你理解「下载 ≠ 信任」，
请仅用规则归档你合法可访问的公开内容。规则随平台改版可能失效，以更新日期为准。
