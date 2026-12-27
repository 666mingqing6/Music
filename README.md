# MQ Music · 音乐馆

沉浸式个人音乐播放器（纯静态前端，零构建），数据来自[自建 Meting API](https://github.com/666mingqing6/meting-api)（Cloudflare Workers + D1）。

## 功能

- **网易云歌单 + 本地音乐混合播放**：`config.js` 配置网易云歌单 ID 与本地音乐直链
- **加权洗牌"平均随机"**：Gumbel-top 加权无放回抽样
  - 一轮内零重复（告别"过几首又播同一首"）
  - 播放次数低的歌优先，长期收敛到人人平等
  - 新歌按"已播 4 次"起步（贝叶斯平滑），优先但不霸占
- **账户系统**：注册/登录后播放计数云端同步（D1），换浏览器/设备不丢失；游客模式完整可用（纯 localStorage）
- **Web Audio 音效**：3D 环绕 / 沉浸 / 现场感 / 迷幻 / 流行 / 重低音
- **逐行 + 逐字歌词**、MediaSession（锁屏控制）、移动端适配、PWA
- **内嵌 SVG 图标**：全部图标为页面内联 `<symbol>` + `<use>`，不加载任何图标字体或外部 CSS
- **首屏性能**：封面懒加载与按展示尺寸取图、默认封面 23 KB、UI 外壳立即绘制不等待歌单/歌词接口

## 架构

```
├── index.html        # 入口页面
├── config.js         # 唯一配置入口（API 地址 / 歌单 / 本地音乐 / 随机参数）
├── js/
│   ├── player.js     # 播放器核心（播放/歌词/音效/搜索/洗牌队列）
│   ├── playstats.js  # 播放计数（song_key 稳定标识 + 云同步调度）
│   └── auth.js       # 账户模块（登录/注册/登出 + 计数同步 UI）
├── css/modern.css    # 样式
├── img/              # 图标与默认封面（cover.webp 480×480 / 23 KB）
├── _headers          # Cloudflare Pages 缓存策略（css/js/img 长缓存）
├── robots.txt        # 爬虫规则
├── sitemap.xml       # 站点地图
└── manifest.json     # PWA manifest
```

后端 API（独立仓库）：[666mingqing6/meting-api](https://github.com/666mingqing6/meting-api)
- 音乐数据：`?type=playlist|song|url|pic|lrc|search`（网易云 weapi 直连 + 代理回退解决 525 封锁）
- 账户：`/auth/register|login|logout` + `/user/playcounts`（GET 拉取）+ `/user/playcounts/merge`（增量上报）
  （D1 存储，PBKDF2 密码哈希 + 登录限流）

## 播放记录同步策略（省云写入配额）

云端按**写入行数**计费，写是瓶颈、读几乎用不完。本项目采用「增量上报 + 写入节流」：

1. **增量上报**：只把发生变化的 key 发给 `/user/playcounts/merge`，服务端 `UPSERT` 取 `MAX`。
   一次同步写 1~3 行，而非全量替换的约 768 行（线上实测每用户 384 行 × 2）—— **约 768 倍降幅**。
2. **写入节流**：30 秒防抖 + 60 秒最小间隔 + 3 分钟最长等待保底（参数见 `config.js`）。
3. **延迟计数**：`countPlayAfterSec`（默认 20 秒）——实际播放满 20 秒才计入播放次数，
   快速切歌/试听不计入。
4. **不丢数据**：待上报项（`mq_play_pending_v2`）持久化到 localStorage，硬崩溃/强杀后
   下次开页自动补传；关页由 `pagehide` + `keepalive` 兜底。
5. **降级保护**：后端未部署 merge 接口时自动回退全量 PUT，同步不会静默失效。

## 配置（config.js）

```js
var userId = "12675886878";     // 网易云歌单 ID
var metingApiBase = "https://meting-api.646474.xyz";  // API 地址（全站唯一）
var shufflePrior = 4;           // 新歌冷启动平滑底数（越大新歌特权越小）
var shuffleAlpha = 1;           // 播放次数偏置强度（0=纯均匀，1=线性）
var localMusic = [ ... ];       // 本地音乐（url/cover/lrc 直链）
```

## 性能优化（2026-12-27，依据 PageSpeed Insights 报告）

| 报告问题 | 根因 | 优化 |
|---|---|---|
| 改进图片传送 321 KiB | `img/cover.webp` 为 1500×1377 / 354 KB | 裁剪压缩为 480×480 / 23 KB（显示约 422px） |
| 改进图片传送 99 KiB | 主封面 `param=800y800` 193 KB | 改为 `param=400y400`，降低部分封面返回过大的情况 |
| 渲染阻塞 150 ms / 字体显示 100 ms | Font Awesome CDN CSS + 3 个 woff2 字体（约 300 KB） | 全部图标改为内嵌 SVG，移除 CDN |
| 初始加载 604 请求 / 24 MB | 隐藏的播放列表一次性加载 300+ 张缩略图（含 6 MB 本地封面） | 队列按需渲染，首屏不构建 600+ 个列表节点；队列/搜索图片 `loading="lazy"`，打开列表后才加载可见项 |
| 缩略图过大 | 150×150、300×300 用于 44px 容器 | 统一 `param=100y100`（2x 屏足够） |
| LCP 被拖慢 | 遮罩等待歌单接口 + 封面 + 歌词全部就绪才揭开（慢网 LCP 数秒） | 脚本执行后立即揭开，先绘制 UI 外壳与 23 KB 占位封面；歌词异步加载，播放不再等歌词 |
| 缓存寿命短 | 静态资源 `max-age=0` | `_headers` 对 css/js/img 设一年长缓存 + `?v=` 版本号 |
| 无明确宽高 / 缺少标签 | `<img>` 无尺寸、输入框无名称 | 补 `width/height`、`aria-label`，移除 `user-scalable=no` |
| SEO 83 | 无 meta description、无 robots.txt | 补齐 `description`、`robots.txt`、`sitemap.xml` |

**维护约定**：修改 `css/`、`js/`、`img/` 下任意文件后，需同步修改 `index.html` 中的 `?v=20261227c` 版本号（例如改为当天日期），否则已访问用户在长缓存期内会继续使用旧文件。`config.js` 不在长缓存范围内，修改后无需改版本号。

## 部署（Cloudflare Pages）

纯静态站，两种方式：

1. **Dashboard 连接 GitHub**：Workers & Pages → Create → Pages → Connect to Git → 选本仓库，框架预设 `None`，构建命令留空，输出目录 `/`。之后 push 即自动部署。
2. **wrangler 直传**：`npx wrangler pages deploy . --project-name=music`

国内访问：`*.pages.dev` 同样被 DNS 污染，参照 meting-api 仓库 README 的华为云 DNS 方案（CNAME + 大陆 A 记录指向 CF 边缘 IP）。

## 致谢

基于 [HeoMusic](https://github.com/zhheo/HeoMusic)（Apache-2.0）深度重构。
