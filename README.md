# 标准化软件边界（Standardizer）

**让软件更纯粹**：购物软件只做购物，下载软件只做下载，应用商店只做分发，浏览器只做浏览。

软件厂商不改变，我们改变软件厂商。

- 包名：`io.github.wumisc.standardizer`
- 模块仓库：Xposed-Modules-Repo 提交时使用包名作为仓库名，Release 附带 APK 后才会出现在 LSPosed 模块商店。

基于 **LSPosed + KernelSU 双引擎** 的高权限应用功能边界约束工具。选择目标应用进行「标准化构造 Hook」，隐藏其越界功能入口（短视频流、直播 Tab、种草信息流等），保留核心功能不受影响。

## 主题：跟随系统 / 可手动覆盖

界面用 Miuix 的 `lightColorScheme` / `darkColorScheme`，默认跟随系统，设置页可改成「始终浅色 / 始终深色」。判断统一走 `LocalDarkTheme`，不让各组件各自调 `isSystemInDarkTheme()`——那样容易和 MiuixTheme 的实际配色打架（典型症状就是浅色界面里卡片还是深色）。

- 导航栏玻璃配方：深色 `GlassStyle.Dark`（烟灰玻璃 + 白图标），浅色 `GlassStyle.Default`（白玻璃 + 深色图标）；
- 公益卡片：`MissingKidCardStyle.Dark` / `.Light` 分别给底色、正文、辅助文字、警示红与描边；
- 选择持久化在 `standardizer_ui` 里，切换即时重建界面，不用重启进程。

## 应用图标

自适应图标按「主体 + 渐变底」拆开，不把整图直接塞进 `foreground`：

- `background` 是暖橙线性渐变（`#FFD1A3 → #F6BA7C`），任意遮罩比例下都不会露白边；
- `foreground` 是抠净背景的兔子吉祥物（绿军帽、红领巾、木尺、橙勾），占画布 60%，落在 66dp 安全区内，圆形 / squircle / 方形遮罩都不裁到主体；
- `monochrome` 用同一份 alpha 填充纯白，供 Android 13 主题图标取色；
- 另附传统 `ic_launcher.png` / `ic_launcher_round.png`（含阴影与圆角），给商店缩略图与旧路径兜底。

## 作用范围：腾讯系不介入

微信、QQ、企业微信、TIM、QQ 浏览器、应用宝与腾讯系手游（`com.tencent.*`、`com.qq.*`）是**硬白名单**，不是"默认关闭"：

- 入口层（Legacy / Modern）在 `onPackageReady` 最前面就返回，一个 Hook 都不装；
- 规则层对受保护包恒返回 `null`，手工写进规则库也不会在目标进程生效；
- 管理器保存规则时同步剔除，UI 里也看不到它们的条目；
- 日志里会留一条「受保护应用 xxx：腾讯系不介入」，方便确认保护已生效。

理由很直接：这类应用自带完整性校验与账号风控，模块挂上去轻则功能异常、重则闪退或触发风控，收益远小于代价。

## 性能与功耗

Hook 全在宿主主线程上跑，任何一次多余的全树遍历都是掉帧和耗电，所以：

- **规则读取两级节流**：远程偏好走跨进程 IPC、规则文件走 stat，都按调用频率读太贵。远程值 10 秒最多读一次，文件时间戳 5 秒最多 stat 一次；改动的最坏延迟就是 10 秒。节流读取放在锁外，不让 UI 线程排队等 IPC。
- **扫描间隔指数退避**：布局监听默认 500ms 节流，连续三轮扫不到越界入口就放慢到 1s / 2s / 3s 封顶，列表滚动不再反复全树遍历；一旦扫到东西立刻回到 500ms。
- **资源 id 名称缓存**：`getResourceEntryName` 每次都要查表分配临时对象，而全树扫描会对每个带 id 的 View 调一次。id → 名称在进程内恒定，缓存一次即可。
- **规则用索引查**：300 条规则从线性 `firstOrNull` 改为一次性 `associateBy` 建表；`hideTexts` / `hideAnywhereTexts` / `hideIdNames` 在规则对象上懒转 `Set`，判定从线性扫描变成 O(1)。
- **后台预热解析**：100KB 规则 JSON 的首次解析放到 `PackageReady` 阶段的临时守护线程，目标应用首帧不再等它；预热没赶上时规则返回 null（放行），宁可漏拦也不卡界面。
- **判定结果缓存**：同一段通知/弹窗文案常被反复 show 与重建，判定结果按「包名 + 文案指纹」缓存在 `LruCache`，规则世代变化时整体作废。
- **通知判定按成本排序**：先读 `flags` 判断是否前台服务/常驻（最便宜），再读设置与规则，最后才拼标题正文。
- **弹窗文案收集有预算**：最多 12 层、200 个节点、40 条文本，文案总长超过 4096 直接放行——弹层挂整页列表时不会在主线程遍历上千个 View。
- **去锁**：`lastApply` / `layoutWatched` / `idleRounds` 只在主线程访问，不再套 `synchronizedMap`；日志按消息前缀 1.5 秒节流，不刷 logcat。
- **日志只写 logcat**：去掉进程内那份没人读的环形缓冲（跨进程读不到），也去掉每条日志的 `SimpleDateFormat` 构造。

## 稳定性

- 规则解析失败保留上一份缓存，坏规则不会把整机规则清空；
- 并发读取用双重检查，只解析一次；
- 每个 Hook 回调仍全链路 `runCatching`，单点异常不抛回宿主；
- 视图改动全部 `post` 到下次消息循环，不在 `onResume` 同步阶段改视图树。

## 导航栏：液态玻璃

底部导航换成 [liquid-glass-navbar](https://github.com/wumisc/liquid-glass-navbar)，按「只拷源码」方式内嵌在 `io.github.wumisc.liquidglass` 包下（当前 1.1.3，8 个文件），唯一硬依赖 `top.yukonga.miuix.kmp:miuix-blur:0.9.4`：

- 三个页面放进 `HorizontalPager`，导航栏通过 `scrollProgress` 接收「当前页 + 偏移」，拖页时胶囊 1:1 贴手，点 tab 时页面滚过去；
- 跨页途中按行程给最多 60% 拉伸，落页收回标准宽度；`GlassStyle` 的 `liquidMotion` / `liquidStretch` / `indicatorDamping` 可调，`Still` 预设关掉形变；
- 内容层挂 `Modifier.layerBackdrop(backdrop)`、导航栏传同一个 `backdrop`，玻璃才真的能折射背后内容；只给导航栏一个新建的 backdrop 会退化成一块半透明实底；
- 页面底部自动留出「栏高 + 悬浮间隙」，滚到底最后一行不会被胶囊压住；`Scaffold` 的系统栏内边距显式清零，避免与应用内 padding 叠加把栏顶高；
- 底部只让出「系统导航栏 inset − 16dp」（下限 10dp），胶囊贴着底部悬浮；把整个 inset 全让出来会显得悬在半空；
- 滚动进度在**组合阶段**读取一次再交给 `graphicsLayer`；只在绘制 lambda 里读 pager 状态不会触发这一层重组，表现就是胶囊不动、翻页过半才跳一格；高亮同步按「最近的页」取整，拖到一半就换色；
- `GlassStyle.Dark` 配方适配深色界面；防烧屏默认开启（每 45 秒上下微移 1dp）；
- 渲染失败时先铺 `tint` 实底，AGSL 不可用也能看清图标；
- **因此 minSdk 提升到 33**（Android 13），Android 12 及以下不再安装。

## 公益板块：宝贝回家

首页内置「宝贝回家 · 公益寻人」，四卡位布局，按 [wumisc/missing-kids-card](https://github.com/wumisc/missing-kids-card) 的规范整改，数据取自 [wumisc/antiburn-missing-kids](https://github.com/wumisc/antiburn-missing-kids) 的 `kids.json`：

- 上两格「家寻宝贝」（家长找孩子），下两格「宝贝寻家」（孩子找家），标题与分组顺序由库固定，不自造布局；
- 每 2 天整体轮换 2 位，避免长期只见到同一批孩子；游标（位置 + 轮换日）本地持久化，重启不跳乱；
- 卡片信息：类别、姓名 · 性别 · 事由、走失/失散时间与地点，72dp 头像；照片加载失败回落「寻」字占位；
- 点击任一卡片直达宝贝回家启事原文；底部「传播声明」原样展示数据源的 notice，不改写、不缩写；
- 「发现线索请拨 110」常驻，同时提供官方电话一键拨号；
- 只做公益传播：不排序、不筛选、不加工文案，寻家无数据时整块跳过而不是留空壳。

## 软件标准

一个软件的标准，是它对用户承诺的那一件事，以及只为实现这件事存在的手段。软件要有边界，而不是一招鲜吃遍天——把所有能吸引注意力的功能都塞进一个壳里，用户就没有选择权了。

判定任何一条功能是否越界，只问三个问题：

1. **单一职责**：它是否服务于该软件的定义功能？浏览器服务浏览网页，云盘不属于浏览；购物服务交易，短视频不属于交易；应用商店服务分发软件，推荐位与短视频不属于分发。
2. **可拒绝**：信息流、开屏、营销推送必须能被用户主动关掉。只能被动接受、连关闭入口都藏起来的，就是占用了不属于它的注意力。
3. **无转移目的**：当功能的目的从「服务用户」变成「占用时间 / 导流自家业务」，无论包装得多自然，都越界。

同一条标准下的三种表现：**流氓弹窗**、**流氓通知**、**越界功能入口**——本质都是「占用了不属于它的注意力」。

## 标准化策略

当前强度为 **隐藏入口**（用户确认的最温和方案）。隐藏策略按容器区分：普通视图直接 `GONE`；位于 `TabLayout` / `TabWidget` / `BottomNavigation` / `TabBar` 内时改为「透明 + 不可点」，因为 GONE 会改变子项数量，容易把宿主的分页器或 Tab 内部状态打乱而闪退。

- 只隐藏越界功能的入口控件，不拦截 Activity 跳转、不修改网络请求；
- 文本匹配仅作用于屏幕底部 30% 的标签区，且要求短文本（≤8 字）精确匹配，避免误伤商品标题、搜索结果等正常内容；
- 全页面精确匹配通道（≤10 字）：处理不在底部标签区的 distinctive 越界入口，如美团/美团外卖的「神抢手」、QQ/QQ空间的「看点」、各平台「XX直播」；
- 命中文本后向上收敛到标签项容器再整体隐藏，保证入口整块消失；
- 资源 id 名称匹配全页面生效，用于无文本入口；
- 布局变化后 500ms 节流重扫，对抗动态恢复的入口；
- 全部 Hook 逻辑 runCatching 兜底 + 框架 PROTECTIVE 异常保护，最大限度降低目标应用崩溃与风控风险。

注意力边界（营销通知拦截与非标准弹窗拦截默认都开启，可在设置页单独关闭）：

- **营销通知拦截**：Hook 目标进程内 `NotificationManager.notify`，文案命中营销词（红包/抽奖/金币/限时/看视频/领现金等）则不下发；常驻通知、前台服务、下载进度、订单物流、聊天消息、账号安全类一律放行。
- **非标准弹窗拦截**：不是看它长得像不像广告，而是看它在推销什么——购物软件推「看直播领红包」、浏览器推「下载XX小说」、工具软件推「游戏中心」，都属于推销不属于该软件定义功能的内容。强营销词（限时/秒杀/抢购/领取/红包/优惠券/满减/立减/新人专享/砍价/抽奖/免单/百亿补贴/开会员…）命中即拦，弱信号仍要求「越界词 + 推销动作」同时成立；`Dialog` 与 `PopupWindow`（含 `showAsDropDown` / `showAtLocation`）两路都管；登录、验证、权限、协议、更新、删除与支付确认等基础服务弹窗一律放行，判定异常一律放行。

## 双引擎架构

```
管理器 App（Compose Miuix）
 ├─ 规则仓库 filesDir/rules.json（唯一事实来源）
 ├─ SharedPreferences("standardizer") ──→ libxposed 远程偏好（免 root 通道）
 └─ KSU 特权引擎（su）
     ├─ 部署规则 → /data/adb/standardizer/（持久化）
     │            → /data/local/tmp/standardizer/（目标进程可读）
     ├─ ksud module install 安装 KSU 守护（开机自动同步规则）
     └─ logcat 读取 Hook 日志

目标应用进程（LSPosed 注入）
 ├─ ModernEntry：libxposed API 102（主入口，支持 replaceHook 原生热重载）
 ├─ LegacyEntry：Xposed API 82（旧框架兼容入口）
 ├─ HookCore：只 Hook 公开 API Activity#onResume，视图操作 post 到消息队列
 └─ BoundaryCore：营销通知 / 非标准弹窗拦截（通知走 NotificationManager.notify，弹窗走 Dialog#show 与 PopupWindow 三个 show 方法）
```

Hook 侧规则读取顺序：远程偏好 → KSU 公共规则文件 → 模块 APK 内置默认规则。三条通道互为兜底，无 root 时现代 API 也能正常拿到管理器配置的规则。

## 内置标准化目标

覆盖 **300 款大众高频应用**，包名全部来自应用市场真实条目（小米应用商店总榜 + 豌豆荚 14 个分类热门榜，2026-11-29 抓取），不做记忆拼写、不猜包名。

| 类别 | 数量 | 默认隐藏入口 |
| --- | ---: | --- |
| 下载/工具 | 117 | 短剧 / 视频 / 直播 / 小说 / 云盘 / 网盘 / 发现 + 全页面「短视频」 |
| 社交 | 32 | 视频 / 直播 / 短视频 / 短剧 / 发现 + 全页面「看点」 |
| 生活服务 | 30 | 视频 / 直播 / 短剧 / 发现 + 全页面「神抢手」 |
| 金融 | 28 | 视频 / 直播 |
| 购物 | 26 | 逛逛 / 视频 / 直播 / 短视频 / 短剧 / 发现 |
| 出行导航 | 24 | 视频 / 直播 |
| 阅读 | 16 | 短剧 / 直播 / 视频 |
| 资讯 | 11 | 视频 / 直播 / 短剧 / 小说 / 发现 |
| 应用商店 | 10 | 视频 / 短视频 / 直播 / 短剧 / 游戏 / 发现 + 全页面「游戏中心」「福利中心」「领现金」 |
| 音乐 | 6 | 直播 / 视频 / 短剧 / 发现 |

其中淘宝 / 京东 / 拼多多 / 天猫 / 闲鱼 / 美团 / 美团外卖 / 迅雷 / 夸克 / 浏览器 / 应用商店等 36 条为逐条手工精调（含「神抢手」「短剧」「云盘」等实测命中的入口），其余按类别模板生成。

**不加规则的应用**：游戏、视频 / 短视频 / 直播平台本体（抖音、快手、B站、腾讯视频、爱奇艺、优酷、芒果TV、虎牙、斗鱼等）——它们的定义功能就是内容分发，不存在「越界」；这类应用勾选作用域也不会产生任何效果，反而增加注入开销。

> 作用域提示：`arrays.xml` 里列了 300 个包名，但 LSPosed 需要你手动勾选。**建议只勾选日常在用的应用**——全部勾选意味着 300 个进程都被注入，会增加内存占用与风险，不会带来额外收益。

## 构建环境

| 项 | 版本 |
| --- | --- |
| JDK | 21 |
| AGP | 9.1.1 |
| Gradle | 9.9.3（wrapper 已内置） |
| Kotlin | 2.4.21 |
| compileSdk / targetSdk | 37 |
| minSdk | 33（液态玻璃导航栏要求） |
| Compose BOM | 2025.12.01 |
| Miuix | 0.9.4（`top.yukonga.miuix.kmp:miuix-ui` + `miuix-blur`） |
| 导航栏 | [wumisc/liquid-glass-navbar](https://github.com/wumisc/liquid-glass-navbar)（源码内嵌，7 个文件） |
| libxposed API | 102.0.0（compileOnly） |
| Xposed 旧版 API | 82（compileOnly，仓库 `https://api.xposed.info/`） |
| KernelSU | 4.2.0+（ksud） |

```bash
./gradlew :app:assembleRelease
```

## 使用步骤

1. 安装 APK，在 LSPosed 中启用「标准化软件边界」模块，作用域勾选目标应用（默认作用域已内置）；
2. （可选，推荐）管理器「设置」页授权 root 后点击「安装 KSU 守护组件」，重启后规则开机自动同步；
3. 「首页」显示引擎状态与「宝贝回家 · 公益寻人」四卡位（数据来自 [antiburn-missing-kids](https://github.com/wumisc/antiburn-missing-kids)，版式来自 [missing-kids-card](https://github.com/wumisc/missing-kids-card)，每 2 天轮换 2 位）；
4. 「功能」页承载标准化应用列表（默认只显示 3 个，点「展开全部 300 个」查看其余），开关目标应用的标准化，点击卡片进入详情配置隐藏关键词 / 资源 id；
5. 保存即生效：root 环境自动部署规则；目标应用下次进入页面时应用新规则（无需重启目标应用）；
6. 进入「功能」页自动读取 Hook 侧实际隐藏记录（tag：`StdHook`），顶部一行显示最近一条，可分享 / 复制。

## 已知边界

- 纯 Compose 渲染的页面没有 TextView / 资源 id，视图遍历方案无法命中，需目标页面为传统 View 体系（当前内置目标的主页底部 Tab 均为 View 体系）；
- 隐藏入口不阻止深链 / 推送直接拉起越界页面（这是「隐藏入口」强度的既定边界，如需拦截跳转可升级为「入口+跳转双拦截」）；
- 目标应用大版本更新可能改动 Tab 文案，关键词可在管理器中自行增删。

### 规则部署

规则 JSON 有 100KB 量级，直接拼进 `su -c "..."` 会撞上 Linux 单参数上限（`Cannot run program "su": error=7, Argument list too long`）。现在内容走 stdin（读写并行，避免管道写满卡死），命令行只留路径；少数不转发 stdin 的 su 会退回 20KB 分块追加。

## 工程结构

```
app/src/main/java/io/github/wumisc/standardizer/
 ├─ rule/Models.kt          规则模型 + JSON 编解码（App/Hook 共用）
 ├─ hook/
 │   ├─ ModernEntry.kt      libxposed API 102 入口（含热重载）
 │   ├─ LegacyEntry.kt      Xposed API 82 兼容入口
 │   ├─ HookCore.kt         标准化核心（标签区匹配 + 容器收敛 + 节流重扫）
 │   └─ RuleLoader.kt       三通道规则加载
 └─ app/
     ├─ data/               规则仓库 / KSU 特权引擎 / 激活探针
     └─ ui/                 Miuix 管理器界面（应用/日志/设置 + 规则详情）
app/src/main/assets/
 ├─ default_rules.json      内置默认规则
 └─ ksu/                    KSU 守护模块（module.prop / service.sh / customize.sh）
```