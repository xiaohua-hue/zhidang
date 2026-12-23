## v1.6.3（versionCode 21）· 2026-12-23

- **修好「记一条」缩略图空白**：`drawShare()` 画完附图后漏了 `hydrateImages($('#sheet'))`，`<img data-img class="gone">` 的 `opacity:0` 一直没被去掉（图片其实已存进 IndexedDB），只剩灰底。现已补上，选完图点完成即显示照片。
- **修好「下一步」点不动**：`share-go` 的校验写的是「文字为空就拦」，导致只有图时直接 return；而提示 `.toast` 的 `z-index:60` 低于 `.sheetWrap:80`，被弹窗挡住，看起来像没反应。现改为「文字或图片任一有就行」，并且把 `.toast` 提到 `z-index:120`。空的时候提示改为「写一段内容，或者加一张图，再点下一步」。
- **草稿里的附图可用**：`openViewer` / `removeImg` 支持 `kind='share'`，点缩略图能看大图、存相册、删掉重选；选图回调里先 `readShareText()`，加图不再冲掉已打文字。
- **诊断**：`压缩完成 w×h/字节数`、`图片已入库 id`、`缩略图已显示/加载失败`、`点了下一步（文字 N 字，附图 N 张）`、`已进入「放到哪儿？」`、`点了保存（模式…）` 均写入「设置 → 提醒 → 应用里的原始记录」。
- **顺手补齐**：仓库 `README.md` / `download.html` / `index.html` 版本号更新到 1.6.3。
- **安装包**：`zhidang-1.6.3-vc21.apk`（227,323 字节），SHA-256 `96f6856860e361f3080dfeed419378af97c5306fab6cf229747f63c3eeb4c29b`，证书与 1.6.2/1.1 相同（`c3163d45…`），Manifest 仅版本号变化（20→21）。

## v1.6.2（versionCode 20）· 2026-12-23

- **修好选图崩溃**：1.6.1 的外壳反编译重建时，`onActivityResult` 与 `copySharedImage` 被留成了「一调用就抛异常」的桩，选图返回必崩。现已按原逻辑重写并全程加保护：空数据/取消/多选/出错都必回调，绝不结束页面。
- **加图/删图作用在当前记录**：经历、待办详情里的加图删图以前误作用到分享草稿上，现已修正。
- **粘贴**：按钮改名「从相册选图」并写明图片不能直接长按粘贴；剪贴板里复制的图片可点「粘贴导入」收进收件箱。
- **诊断**：选图/粘贴每一步写入「设置 → 提醒 → 应用里的原始记录」。
- **渲染进程异常**：捕获 `onRenderProcessGone`，提示并自动重新载入而不是退出。
- **安装包**：`zhidang-1.6.2-vc20.apk`（227,323 字节），SHA-256 `28ebb4b4c08c591e4a51628c1c73d15a1047355ea7e0d218fa51e55de575bb1e`，证书与 1.6.1/1.1 相同（`c3163d45…`），Manifest 仅版本号变化。

# 更新记录

## v1.6.1（versionCode 19）· 2026-12-22

- **定位到「23:00 没响」的确定性缺陷**：`Reminder` 排程时对时间的判断是「`at <= now` 就丢弃」——她设 12月22日 23:00、按「改这个时间」的那一刻如果已经是 23:00 或更晚（同一分钟、哪怕只差 1 秒），这条就被直接丢掉：`skippedPast++`、`plan` 里不出现，而详情页仍显示「已单独设：12月22日 23:00」。系统闹钟根本不会响，用户侧看到的正是「设了但没收到」。
- **修掉时间边界**：新增 `GRACE_MS = 180000`。`at` 落在 `[now-3min, now]` 时不再丢弃，而是排到 `now+2s`（自定义提醒）/ `now+2.5s`（默认日期提醒）立刻补发一条，并标 `late`；只有早于 3 分钟才 `skippedPast`，同时在 `plan` 里给每条写「时间已经过去，不会响」。前端保存时也放行 3 分钟内的过去时间，超过则提示换未来时间。
- **每条子提醒有回执**：`plan.list` 逐条给 `{id,title,at,text,kind,why}`，详情页显示「✓ 系统里已排上：…（已排，到点弹）」；没排上直接显示原因；已经过去的时间显示红字「这个时间已经过去，不会再响（到点时没能发出去，系统不会补）」并给「改成 5 分钟后」一键改期。
- **通知类别自动更替**：`CHAN_CANDIDATES = {zd_remind_v3, v4, v5}`，`ensureChannel()` 发现当前类别 `importance == 0` 就建下一个候选并切换，`chanNote` 记下原因。安卓「类别被关后应用无法改回」的限制被绕开，不需要用户去系统设置里翻。
- **「立刻发给我」**：`testNow(Context)` 不经过 `AlarmManager`，直接 `NotificationManager.notify`，返回 JSON（`ok`/`code`/`reason`）。与「5 秒后」「30 秒后」组成三分法：立刻不弹 → 权限/类别；5 秒不弹而立刻能弹 → 闹钟或后台限制；5 秒能弹而 23:00 不弹 → 精确闹钟/深睡/进程被杀。
- **没发出去的提醒有兜底**：`post()` 因权限、总开关或类别被拦时，除了记日志，还把 `{title,text,at}` 写进 `alerts`（最多 10 条）；`MainActivity.onResume` 用原生 `AlertDialog` 列出这几条并给「去允许通知」，完全不依赖通知权限。
- **原生日志环**：`logEvent/logs/clearLogs`（`prefs: log`，最近 50 条），记录「收到网页同步」「已排精确/近似闹钟 code=… at=…」「闹钟广播到了」「排程失败」「精确被拒回退」；设置 → 提醒 最下面「应用里的原始记录」原样展示，可清空。
- **回到应用再问一次权限**：`onResume` 里 `ensureChannel` + `reschedule`，若仍未授权且本进程没问过，再 `requestPermissions(POST_NOTIFICATIONS, 2601)` 一次。
- **不改动既有功能**：1.5.8 / 1.5.9 / 1.6.0 的自更新、精确闹钟、单独提醒、提醒自检、启动排队提示全部保留；`AndroidManifest.xml` 与 1.6.0 完全相同（包名 `com.zhidang.app`、minSdk 24、targetSdk 36、同一 receiver 与权限）。
- **签名**：`zipalign -p -f 4` → `apksigner sign --min-sdk-version 24 --v1-signing-enabled true --v2-signing-enabled true --v3-signing-enabled true`，证书 SHA-256 `c3163d45ffaf6985d91417e859fbc19b8793614b09ea2ef6907cede6a9d68a58`（与 1.0 起同一张 debug 证书，可直接覆盖安装）。负向自检：篡改 `classes.dex` 一个字节后 `apksigner verify` 报 `DOES NOT VERIFY`。
- **安装包**：`zhidang-1.6.1-vc19.apk`（223,227 字节）
  SHA-256：`2edabe13bfaa286a56c2b6e41e19b2f249131c899780f7691b2b8df55f30520d`

## v1.6.0（versionCode 18）· 2026-12-22

- **修好「到点不弹」的真实原因**：1.5.9 里发通知前会先查权限，但**查不到就直接 return，只写一行日志**——通知权限没拿到、或通知类别被关掉时，闹钟照样响、通知被系统丢掉，用户侧就是「什么都没发生」，也看不到任何提示。现在每一步的结果都写进 `zd_reminder` 的 `plan` 与 `missed`，由 `NotifyBridge.status()` 读给设置页显示，失败不再沉默。
- **启动主动申请通知权限**：`MainActivity.onCreate()` 里（targetSdk 36 / Android 13+）直接 `requestPermissions(POST_NOTIFICATIONS, 2601)`，不再依赖网页里 `localStorage` 标记只申请一次；`onRequestPermissionsResult` 里重排提醒并回调页面（`window.zdPermResult`）。
- **首页常驻提示**：没通知权限或通知类别 importance=0 时，时间轴/待办顶部固定显示一条提示 +「允许通知」「系统设置」按钮，不再只在设置深处才看得到。
- **通知类别升级**：`zd_remind_v2`（importance 3）→ `zd_remind_v3`（`IMPORTANCE_HIGH`，声音 + 震动 + 锁屏公开 + 角标），创建时自动删除旧的 `zd_remind_v2`，避免旧类别被静音后新通知跟着一起哑掉。
- **精确闹钟失败回退并留痕**：`setExactAndAllowWhileIdle` 抛异常时写 `exactFallback`，改用 `setAndAllowWhileIdle`，设置页明确写「可能晚几分钟」，不再静默失败。
- **提醒自检（设置 → 提醒）**：一屏显示通知权限 / 通知类别及 importance / 精确闹钟 / 电池优化 / 自启动跳转 / 已排几条 / 下一条什么时候 / 因为时间已过没排上几条 / 日期无效几条 / 没弹出的原因 / 漏掉几条及原因，缺哪项一键跳系统设置。
- **秒级真实链路测试**：`Reminder.testIn(seconds)` 走完整链路（`AlarmManager` → `ReminderReceiver` → `NotificationManager`），`EXTRA_TEST` 区分测试通知，返回 JSON（`ok`、`atText`、`exact`、`reason`、`code`），前端在 `#zdTestOut` 直接展示；设置里给了「5 秒后」「30 秒后」两个按钮。
- **修好启动提示被顶掉**：1.5.9 的 `if(!state.introSeen){...}else if(justUpgraded){...}` 让升级用户只看到「这次更新了什么」、看不到使用介绍。现在用 `queueSheet()` 排队：更新弹窗关掉后紧跟「欢迎用智档 3 条要点」，两个都出现。
- **保留 1.5.9 全部改动**：应用内自更新（下载 + SHA-256 校验 + 拉起安装）、系统精确闹钟、每条单独设提醒时间；也保留 1.5.8 的启动要点、更新记录、回望月份行可点、简历正文提炼 + 单条复制。
- **签名**：apksigner 官方流程（zipalign → `--v1-signing-enabled` / `--v2` / `--v3`），证书 SHA-256 `c3163d45ffaf6985d91417e859fbc19b8793614b09ea2ef6907cede6a9d68a58`，与 1.5.7 / 1.5.8 / 1.5.9 同一张 debug 证书，可直接覆盖安装；包名 `com.zhidang.app`，minSdk 24，targetSdk 36。负向自检：篡改 `classes.dex` 一个字节后 `apksigner verify` 报 `DOES NOT VERIFY`。
- **安装包**：`zhidang-1.6.0-vc18.apk`（215,035 字节）
  SHA-256：`71a9a617b66bda2fcd7ac062ce3071d89aaa886a31e835d2ce806e7ac87405c3`

## v1.5.9（versionCode 17）· 2026-12-22

- **应用内直接更新（自更新）**：打开智档或「设置 → 检查更新」时静默读取 `version.json`（`latestVersionCode`、`versionName`、`changelog`、`apkUrl`、`mirrors`、`size`、`sha256`、`fileName`）；有新版本弹「发现新版本 vX」+ 更新说明 +「立即更新」。点「立即更新」由原生在应用内下载 APK 到私有目录（通知栏进度、分块下载、超时与多镜像回退），校验 SHA-256 与字节数后通过自有 ContentProvider + `ACTION_VIEW(application/vnd.android.package-archive)` + `FLAG_GRANT_READ_URI_PERMISSION` 拉起系统安装；未开「安装未知应用」时给出说明与一键跳设置，返回后自动继续。失败给出可读原因与「重试」/「改用浏览器下载」；检查失败静默不打扰。覆盖安装，签名不变，本地数据保留。
- **提醒改由系统闹钟到点触发**：`AlarmManager.setExactAndAllowWhileIdle` + 本地通知，不打开 App 也会按时弹（无精确闹钟权限时回退 `setAndAllowWhileIdle`）；通知渠道 `zd_remind_v2`；`BOOT_COMPLETED` / 应用更新 / 改时间时区后自动重建全部提醒；点通知打开对应条目。
- **每条单独设提醒时间**：待办与经历都可单独设「日期 + 时分」，到点单独发一条通知（不再走默认时间）；可一键「清除，用默认」回到统一默认时间；列表和详情里显示每条自己的提醒时间；同一分钟多条都各自排程、各自发通知。
- **设置里新增 vivo 通知自查**：通知权限、精确闹钟、电池优化、自启动/后台高耗电状态与跳转按钮，「通知不弹怎么办」逐步路径说明（自启动、后台耗电管理选「允许后台高耗电」、关闭电池优化、允许通知）。
- **保留 1.5.8 全部改动**：精简启动提示（3 条要点 + 设置里 14 条功能介绍）、更新记录、回望月份行可点开 + 全部记录、简历按正文提炼 + 单条复制。
- **分发**：`version.json` 与 APK 同源托管在 GitHub 仓库，客户端多源竞速读取 `version.json`、APK 多镜像回退（`gh-proxy.com` / `ghproxy.net`）；固定链接 `zhidang-latest.apk` 永远指向最新版。
- **签名**：apksigner v1 + v2 + v3，证书 SHA-256 `c3163d45ffaf6985d91417e859fbc19b8793614b09ea2ef6907cede6a9d68a58`（与 1.5.7 / 1.5.8 同一张 debug 证书）；包名 `com.zhidang.app`，minSdk 24，targetSdk 36。新增权限 `SCHEDULE_EXACT_ALARM`、`USE_EXACT_ALARM`、`REQUEST_INSTALL_PACKAGES`、`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` 与只读 `ApkProvider`（`com.zhidang.app.apkprovider`，exported=false，grantUriPermissions=true）。
- **安装包**：`zhidang-1.5.9-vc17.apk`（210,939 字节）
  SHA-256：`72b291e4bc901d620f2cf5c1297ae3676e513c07014aa83b04db59e2fb4d4001`

## v1.5.8（versionCode 16）· 2026-12-22

- **启动提示精简**：首次启动不再弹 14 条全文，改为 3 条要点 +「知道了」，并提示「详细功能在 → 设置 → 功能介绍」；完整 14 条只在主动点开时展示。覆盖升级首次启动显示本版「这次更新了什么」。
- **自动更新提示**：启动后静默读取同域/配置域名的 `version.json`（`latestVersionCode`、`versionName`、`changelog`、`downloadUrl`），`versionCode` 更大时弹一次「发现新版本」，带「去下载」「以后再说」「不再提示此版本」；请求失败静默忽略。只在检查更新时联网，不下载、不上传用户数据。
- **更新记录**：设置新增「更新记录」（按版本倒序，列每版要点）与「检查更新」。
- **回望页可点**：月份行可点击展开/收起该月记录列表，每条可点开详情（正文、时间、标签）；统计行附近新增「看这一年的全部记录」入口。
- **简历模块**：每条经历可点开看完整内容；每句新增单独复制（保留「复制全部」）；句子改为按经历正文提炼（做了什么、方法、结果），正文为空才退回用标题，不编造正文外事实。
- **下载**：固定直链 `zhidang-latest.apk` 永远指向最新版；下载页显示版本、大小、SHA-256 与安装步骤。
- **签名**：apksigner v2 + v3，证书 SHA-256 `c3163d45ffaf6985d91417e859fbc19b8793614b09ea2ef6907cede6a9d68a58`（与 1.5.7 同一张 debug 证书，可覆盖安装）；包名 `com.zhidang.app`，minSdk 24，targetSdk 36。
- **安装包**：`zhidang-1.5.8-vc16.apk`（194,555 字节）
  SHA-256：`9f071aba37f4ffeb904ab6cc2785a7cf1b2c4e496b814c44cb64b6fb7b5f059a`

## v1.5.7（versionCode 15）· 2026-12-21

- 修复安装包签名：改用 apksigner 标准流程（v2 + v3），证书与前版一致，可直接覆盖升级。
- 界面同 1.5.6：经历正文可直接编辑；待办条目显示摘要。

## v1.5.4（versionCode 12）· 2026-12-21

- 新增「功能介绍」页面（14 条），设置内入口；首次启动与覆盖升级后首次启动各自动展示一次。
