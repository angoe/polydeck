# Polydeck_Pro · 聚盘 Pro

把实体唱片收藏放回架上的单文件黑胶收藏本。唱片、副本、心愿单、清单、估值和偏好全部保存在浏览器本机的 IndexedDB 中，封面以 Blob 独立存储；不需要服务器、不需要账号，双击 HTML 就能用。

- 在线体验：`https://angoe.github.io/polydeck/`
- 下载使用：到 Releases 下载 `Polydeck_Pro.html`（v3.0.1 起），双击用浏览器打开
- 上一代版本：`Polydeck_Plus.html`（v2.0.x）；Pro 为正式升级版，相对 Plus 的变更见 [CHANGELOG.md](CHANGELOG.md)

> ⚠️ **升级前请先备份原始 JSON**：用旧版打开 → 设置 → Your data → Export JSON，保存完整备份。
> 在同一浏览器、同一打开方式下，Polydeck_Pro 沿用同一个 IndexedDB 数据库（`polydeck`），从 Polydeck_Plus v2.0.x 直接替换文件即可延续收藏与偏好；从 Polydeck v1.x 升级时首次启动会自动把旧 localStorage 数据迁入 IndexedDB 并清除旧存储。如需回退旧版，只能凭这份 JSON 重新导入。

## 功能

- **收藏管理**：收录唱片、版本、品相、入手价、购买日期、备注，支持网格 / 书脊 / 表格三种视图
- **专辑详情**：点击封套翻到自动排版的封底（LP 按 A/B 面、CD 按 Disc 分栏），封面取色点缀，桌面宽屏封套吸顶，收藏序号随总数自动变位
- **黑胶检视与盘面样式**：每份副本可单独配置黑胶盘面——12 种样式（经典黑胶、纯色、透明、泼溅、旋涡、条纹、烟熏、双拼、金属、银河、液体填充、图案唱片），主色 / 副色可选预设或自定义，多张 LP 可分张配置，编辑页实时预览；详情页悬停抽出盘面，副本行同步显示盘面图标
- **首页扇形轮播**：每次进入首页随机打散全部收藏，11 张滑动窗口循环向左滚动，中心放大约 1.5 倍、左右渐隐；悬停暂停、移开 0.5 秒恢复、可拖拽、可点击居中或打开详情；下方标注居中唱片的标题与艺人
- **书脊视图**：45px × 600px 模拟架上唱片，单排 24 张，窄屏横向滚动
- **封面取色**：从封面用 Median Cut + Vibrant 提取主色，自动校验文字对比度与色相区分，生成书脊配色
- **统计与估值**：Bento 布局统计页，含收藏总估值、花费、最贵唱片 Top 3、按月花费走势（悬停提示 + 拖动滚动条）、年代 / 流派 / 格式 / 评分分布、艺人花费排行，货币可切换
- **动效**：封面环境背景与强调色派生、共享元素 View Transition、悬停胶囊、指针倾斜与高光、占位 shimmer，遵循系统「减少动态效果」
- **心愿单与清单**：心愿单记录想收的唱片，自定义清单做主题归档
- **Discogs 与 Apple Music 填充**：Discogs 可选填个人 Access Token 搜索；Apple Music 无需令牌即可按「艺人 + 专辑」搜索封面；收藏页可一键批量获取并切换 Apple Music 封面，详情页可随时切回默认封面
- **导入导出**：JSON 完整备份 / 恢复（导入前按 schema 校验并清洗异常数据），CSV 批量导入（支持封面与 Discogs ID 列）
- **外观**：午夜 / 日光主题、十种强调色（Indigo / Cyan / Amber / Rose / Emerald / Brass / Cobalt / Coral / Lime / Orchid）、轮播速度四档（悠缓 2s / 标准 1.5s / 轻快 1s / 急速 0.5s 一张）、减少特效（低配设备模式）
- **首页大标题**：自定义 Hero 两行文案（主标题 / 强调行），留空使用默认
- **中英双语**：中文界面下菜单栏主副标题可自定义
- **演示数据**：内嵌 49 张 WebP 封面，首次打开自带演示收藏；其中 10 张示例预置了 1–4 LP 与全部 12 种黑胶盘面样式，可直接体验盘面与「编辑样式」

## 界面预览

<p align="center">
  <img src="docs/screenshots/01-hero.webp" alt="首页：扇形 Hero 轮播" width="100%">
</p>

| 收藏 · 网格视图 | 收藏 · 书架视图 |
|:--:|:--:|
| ![收藏 · 网格视图](docs/screenshots/02-collection.webp) | ![收藏 · 书架视图](docs/screenshots/03-shelf.webp) |
| **专辑详情 · 盘面检视**（2 LP：泼溅 / 银河） | **编辑页 · 黑胶样式**（3 LP · 12 种样式可选） |
| ![专辑详情 · 盘面检视](docs/screenshots/04-detail.webp) | ![编辑页 · 黑胶样式](docs/screenshots/05-vinyl.webp) |
| **统计 · 数据** | **设置 · 十强调色与首页大标题** |
| ![统计 · 数据](docs/screenshots/06-stats.webp) | ![设置 · 十强调色与首页大标题](docs/screenshots/07-settings.webp) |
| **日光模式** | |
| ![日光模式首页](docs/screenshots/08-daylight.webp) | |

> 以上截图来自 Polydeck_Pro v3.0.1 的中文界面与内置演示收藏（10 张示例唱片预置了 1–4 LP、12 种盘面样式）。

## 快速开始

1. 下载 `Polydeck_Pro.html`（Releases）或 `index.html`
2. 双击用 Chrome / Edge / Safari / Firefox 等现代浏览器打开
3. 数据自动保存在当前浏览器的 IndexedDB（数据库名 `polydeck`）
4. 从 Polydeck_Plus v2.0.x 升级：在同一浏览器直接打开新版即可延续数据；从 v1.x 升级会在首次打开时自动迁移；**升级前请先按上方提示导出 JSON 备份**
5. 清理浏览器站点数据或更换设备前，到 **设置 → Your data → Export JSON** 导出备份

## 数据与隐私

- 全部收藏数据、偏好设置只存在本机浏览器的 IndexedDB 中，不上传任何服务器
- 封面以 Blob 形式存放在 IndexedDB 的 `covers` 仓库，不写入导出的元数据；JSON 导出时会自动转回 base64，格式与旧版一致
- Discogs Token 只保存在本机浏览器，不会写入导出的 JSON
- 只有主动使用 Discogs 搜索 / 测试连接时才会访问 `api.discogs.com`；使用 Apple Music 搜索、获取封面或批量获取封面时才会访问 Apple iTunes Search API
- 内嵌封面仅用于演示；专辑封面版权归各自厂牌与艺人所有

## 项目结构

```
index.html    完整应用（HTML + CSS + JS + 内嵌演示封面，无构建步骤）
README.md     项目说明
CHANGELOG.md  更新日志
LICENSE       MIT 协议
```

单文件设计：`index.html` 顶部是样式，主体是界面模板与数据逻辑，不需要安装依赖或执行打包命令。修改后刷新浏览器即可看到效果。

## 浏览器要求

- 现代 Chromium / Firefox / Safari
- 部分进阶动效使用 View Transitions 与滚动驱动动画，不支持时会自动降级
- 盘面渲染依赖 Canvas / OffscreenCanvas 与 Web Worker，不支持时降级为简化盘面
- 低配设备可在设置里打开「减少特效」
- 需要 IndexedDB；不可用时（如极端隐私设置）会降级为内存模式并在页面底部提示，不会白屏

## 已知限制

- 数据不跨浏览器、跨设备同步；迁移请用 JSON 导出 / 导入
- 数据按浏览器「源」隔离：本地双击（`file://`）与在线版（`https://angoe.github.io/polydeck/`）互不可见，切换入口需通过 JSON 导入；Polydeck_Plus.html 与 Polydeck_Pro.html 在同一来源下共用同一数据库
- 清除浏览器站点数据会清空本地收藏，请提前备份
- GitHub Pages 仅托管静态页面，不提供账号或云同步

## License

代码以 [MIT License](LICENSE) 开源。
