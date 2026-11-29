# 站点设计规范

本文件是站点的唯一设计文档，只描述系统现状。规则的机器强制点在各节标注（`tests/test_homepage_content.py`，下称「契约测试」）。

## 1. 站点定位与内容原则

- 站点是**个人主页**：施可（Shi Ke），企业级 AI 落地实战讲师、水滴跃动 Dropleap 创始人。叙述主轴为「培训为主、FDE 驻场交付为辅」：课程体系是核心板块，交付板块定位为课堂案例的出处。
- **设计语言「纸上讲堂」（2026-11-29 改版）**：米白纸底 + 宋体 Black 大标题 + 深蓝点缀 + 细线分段，编辑风而非营销模板风。与公司站 dropleap.cn（浅蓝渐变营销风）刻意区分：公司站是产品视角，本站是人的视角。
- 文案保持**第一人称**；口号全站至多出现一次；对外售卖细节（班型全表、价格、报名方式）只在 dropleap.cn/training，本站不展开第二份。
- 客户案例中的客户名称匿名，引语仅以角色署名（企业 CEO、数字化负责人）。
- 内容红线：已废弃的口径（数商方略、乐奇 Minibus EV、阿里云 AI 大赛银奖、邻汇吧任内经营数字等）永不回归，完整清单由契约测试 `RedLineTests.RETIRED` 强制；客户规模对外口径为「100+ 家制造企业」，由 `test_client_footprint_is_stated_once` 强制。

## 2. 信息架构

页面共 7 个板块（`index.html`），顺序即导航顺序：

| # | id | 板块 | 导航 |
|---|---|---|---|
| 1 | `hero` | 首屏（宋体大标题 + 讲师署名 + 三入口文字链 + 舞台照 + 数字带） | — |
| 2 | `training` | 课程体系（三条入口行 + 完整课表四行 + 免费内容一句话） | 课程 |
| 3 | `photos` | 课堂现场（苏州 FDE 社区沙龙 2026-11，4 张 2×2 大图） | 课堂 |
| 4 | `books` | 出版与写作（3 本，课程的教材底座） | 著作 |
| 5 | `work` | 实战交付（导语 + 2 核心 Skill + 2 案例，案例的出处） | 交付 |
| 6 | `about` | 关于我（档案段落 + 职业经历行 + 行业演讲 + 品牌墙 + 其他业务一句话） | 关于 |
| 7 | `contact` | 联系（纸底大标题 CTA + 微信二维码） | 联系 |

- 全站单一纸底（`--soft`），**不再做深浅交替**；分段靠细线（`--line` / 虚线 `--line-soft`）与留白。
- 叙述顺序即页面顺序：培训为 `hero` 后第一个内容板块，课堂现场紧随培训，交付紧随著作（背书位），联系收尾，由 `test_training_leads_and_delivery_backs_it_up` 强制；课程事实以 workshop 讲师资料库（产区口径）为源。
- 原 `agent-skills`（WorkBuddy SkillHub 上架 skill）板块已撤出主叙事；`experience` / `speaking` / `ventures` 并入「关于我」板块（履历为编辑风行，其他业务线为一句话段落）。
- 每个 `section` 有唯一 `id`，导航链接必须指向其中之一——当前板块高亮依赖此契约（`js/main.js` 的 IntersectionObserver；`test_every_nav_link_points_at_a_section`）。
- 每个板块恰有一个 `h2`，标题层级不跳级（`StructureTests`）。
- 语言解析顺序：`?lang=` URL 参数（命中后持久化）→ `localStorage` → 中文默认。

## 3. 设计系统

**排印**：宋体 Black 承担 display（h1 56px、h2 42px、板块题眉小字距标签），正文系统黑体 16px/1.9。宋体栈 `--font-serif`："Songti SC" → "Noto Serif SC" → "SimSun" → Georgia，零 webfont（中文系统黑体无真实 900 字重，宋体有真实 Black）。容器 1200px，gutter 40px（移动 22px）；section 上下 96px（移动 60px）。

| 角色 | token | 用途 |
|---|---|---|
| 点缀蓝 | `--blue` / `--blue-strong` | 色块、focus 环；hover 加深 |
| 文字蓝 | `--blue-text` | 链接、按钮深色填充之外的强调、数字（`stat-num`/KPI/年份），白底 7.11 / 纸底 6.41 |
| 装饰蓝 | `--blue-soft` / `--blue-line` / `--blue-light` | 标签底、强调细线、深底高亮 |
| 文字四级 | `--ink` / `--body` / `--mut` / `--faint` | 标题 → 正文 → 次要 → 最弱，双背景 AA 由 `DesignSystemTests` 实算强制 |
| 底与线 | `--soft`（纸底）/ `--card` / `--line` / `--line-soft` / `--dark` | 全站底、卡片微提亮、实线、虚线、深色按钮 |
| 圆角阴影 | `--r` 3px / `--r-l` 6px；`--sh-1..3` | 编辑风小圆角；阴影只在浮层出现 |

- `--blue` 禁止作为文字色（`test_brand_blue_is_never_used_for_text`）；正文流内链接为蓝色+下划线双重区分。
- 组件母题：细实线分段、虚线行分隔、衬线大数字（数字带/KPI/履历年份）、灰度 logo 墙、深色墨水按钮（`btn-primary`/`btn-white`，全站唯一实心深色）。交互保持最小：无轮播、视差、进场动画或第三方组件库。
- 断点仅两个：1024px 与 768px（导航折叠为汉堡菜单）。CSS 无 `!important`、行数预算 <2600（`test_css_hygiene`、`test_only_two_responsive_breakpoints`）。
- 样式表引用带版本参数 `css/style.css?v=20261129`，改版时同步更新该参数。

## 4. 双语机制

- 中文写在元素文本里，英文写在 `data-en`；ARIA 覆盖用 `data-en-aria`，图片用 `data-en-alt`。英文元数据（title/description）在 `js/main.js` 的 `EN_META`，中文元数据只存在于 `<head>`——单一真相。
- **`data-en` 只能标注叶子元素**：切换语言用 `textContent` 覆盖，带子元素的元素会被抹掉且不可恢复。JS 端有运行时守卫，契约测试 `test_no_data_en_on_elements_with_children` 静态强制。
- 语言切换按钮的可访问名称必须包含可见文本（WCAG 2.5.3）。

## 5. 素材规范

### 5.1 目录与通用规则

| 目录 | 内容 |
|---|---|
| `assets/hero/` | 首屏照片（`onstage.jpg` 862×638，刀法峰会舞台照，已裁除左侧刀法竖幅；保留为 JSON-LD Person.image） |
| `assets/training/` | 课堂现场照片（苏州 FDE 社区沙龙 2026-11，4 张） |
| `assets/cases/` | 两张案例配图 |
| `assets/books/` | 三本书封（两 JPEG 一 SVG） |
| `assets/logos/` | logo 墙品牌标（展示时 CSS 灰度化） |
| `assets/wechat/` | 个人微信二维码 |
| 根目录 | `og-cover.svg`（源）→ `og-cover.jpg`（1200×630 社交预览，纸底宋体版）、`apple-touch-icon.png`（180×180） |

- 所有图片本地存储，不热链；声明 `width`/`height` 与磁盘实际一致（`test_asset_dimensions_match_their_declarations`）、`decoding="async"`、首屏外 `loading="lazy"`（`test_images_declare_dimensions_and_loading`；`assets/hero/` 前缀豁免 lazy）。
- 图片只做格式兼容、体积优化与**构图裁切**（如裁除第三方品牌竖幅）；单文件目标 <500KB。
- 社交预览再生成：改 `og-cover.svg` 后用无头 Chrome 截图渲染、`sips` 转 JPEG（流程见 README Notes）。
- 注意：`assets/books/` 的封面文件扩展名与真实字节格式可能不一致（存在 PNG 文件名、JPEG 字节的文件）；重新导出时须核对真实字节格式再定扩展名。

### 5.2 品牌素材红线

- **不重新绘制或仿制任何品牌标识**；logo 墙只用各品牌官方渠道获取的图形文件。
- **不使用 `fantown.com`**（域名属墨西哥体育周边商店，与中国聚星动力无关）与不存在的 `mallfantown.com`。
- 聚星动力展示名为「聚星动力 FanTown」，已收进「关于我」的其他业务线段落，不再展示其母公司 icon。
- 业务线 icon 已随板块精简撤出页面；若恢复展示，与可见品牌名相邻时一律 `alt=""` + `aria-hidden="true"`。

### 5.3 展示规则

- 书封：3:4 海报框（`.book-cover-frame`，`width: min(100%, 210px)`）+ `object-fit: contain` 完整保留原始封面，**不裁剪、不拉伸**。
- 展示顺序：AI Coding → FDE → WorkBuddy（最新出版在最后）。

## 6. 机器可读层（GEO）

- `index.html` 内嵌 JSON-LD `@graph`：Person（jobTitle 讲师前置）、Organization、WebSite、ProfilePage、FAQPage（8 问）、Book ×3、Course ×6（FDE 实战营、企业定制内训、WorkBuddy 全员应用实战、大模型技术基础实战、企业级大模型私有化实战、制造业企业主 AI 通识课，`instructor` 指向 Person）。节点间用 `@id` 互链（Person `worksFor` Organization，Organization `founder` Person）。
- `llms.txt` 是面向 LLM 爬虫的英文摘要，比页面更详尽（含完整培训体系、行业清单）；`robots.txt` 对 AI 爬虫全量放行。
- 一致性契约：书名、书 URL、课程名、课程 URL、案例数字、引语在页面 / JSON-LD / llms.txt 三处同源；`dateModified`、sitemap `lastmod`、llms.txt `Last updated` 三处日期一致且不晚于今天（`MachineReadableTests` 交叉断言）。

## 7. 质量门

- 契约测试：`python3 -m unittest discover -s tests`，44 项，分五组——结构锚点、双语契约、设计系统（含 WCAG 对比度实算）、机器可读层一致性、内容红线。只断言不变量，不冻结营销文案与像素值。
- Lighthouse CI：accessibility ≥0.95、SEO ≥0.95 为 error；performance、best-practices ≥0.9 为 warn；desktop preset。当前基线四项 1.00。
- CI（`.github/workflows/lighthouse.yml`）：push/PR 先跑契约测试，通过后跑 Lighthouse。

## 8. 维护约定

- 零依赖：纯 HTML/CSS/原生 JS，不引入 npm 包、CMS、运行时 API、构建步骤或 webfont。
- 文档只写终态：本文件与 README 描述系统现状；变更过程、验收与回滚不落入仓库文档。
- 协作：未经明确指示不 commit、不 push。
