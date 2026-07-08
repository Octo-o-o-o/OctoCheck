# 阶段 3 · 换证据类型交叉验证（元反思 + 打包/运行时/真机）

## 3.1 元反思（先于任何补充动作）

对前两阶段做六维自查，每维回答"缺了什么、值不值得补"：

| 维度 | 自查问题 | 典型缺失（实测案例） |
| --- | --- | --- |
| 证据类型 | 结论是否全部来自静态源码？证伪是否只是"用 grep 证伪 grep"（同源互证有共同盲区）？ | 零运行时验证；打包断言全标"未核实" |
| 覆盖面 | 分组方式天然漏掉了什么？ | 按一级模块分组漏掉全部"不挂导航的能力"（生成工具/CLI/内置资产/导出） |
| 分析深度 | 宣称层的量化卖点逐个核了吗？点状发现有规模度量吗？ | "智能推荐"卖点实际不存在；"~150 孤儿 key"无精确计数 |
| 结论稳健性 | 优先级排序经过反方检验吗？提炼清单与原始观察对过账吗？ | J 清单漏提炼 4-5 条有价值观察 |
| 持久化 | memory/文档索引登记了吗？走查证据留存了吗？ | 忘写 memory、忘在 docs 地图登记 |
| 工作流对齐 | 与 owner 进行中的分支/文档/决策对齐了吗？ | 把 owner 有意的 flag 开闸误判为事故（未查决策记录） |

**产出补做清单，按价值排序执行。以下 3.2-3.5 是四类标准补做的配方。**

## 3.2 打包产物验证（若存在近期构建，成本最低收益高）

```bash
ls -la dist/ dist-electron/ release/ 2>/dev/null   # 找现成构建（看时间戳判断新鲜度）
```
- CSS 顺序类断言：grep 打包 CSS 验证选择器存在性与顺序（源码推断的样式覆盖 bug 在这里坐实）。
- mock/fixture 泄漏：用 fixture 内**独特字符串**（中文文案/独特 id）grep dist/——通用词会误报。
- flag/常量在产物中的实际值：grep 压缩 JS（注意压缩后 `default: !0` = true 这类形态）。
- ❌ 坑：`grep -rl X | head` 无匹配时管道返回 0，`&&` 分支照样执行——**判定逻辑用显式计数**：`MATCHES=$(grep -rl X | wc -l)` 再 if。

## 3.3 浏览器/运行时 UI 走查（renderer 级）

适用：Web 应用或桌面应用的 renderer-only 预览（配 mock stub）。
- 起 dev server（注意：包管理器可能不在非交互 PATH，用 `./node_modules/.bin/*` 直调）。
- 用 Playwright 工具走查：`browser_navigate` → `browser_snapshot`（读结构）→ `browser_evaluate`（精确计数/文本提取——比截图更可断言）。
- 每个走查点对应一条静态断言（"眼见为实"或推翻）；新发现编号 RD-xx。
- **声明边界**：stub 环境的 flag/服务端数据面 ≠ 真实主进程——flag 类断言不可用它裁决；写进报告的每条注明验证手段与边界。

## 3.4 真机/真实主进程走查

**桌面 Electron（真实主进程）**：
1. 数据安全：`APP_USER_DATA_DIR=<临时目录>` 启动（不碰真实用户数据 + 顺带验证全新用户首启旅程 + 隐私三赢）。
2. 启动方式的坑（按序避雷）：
   - vite dev 可能自带 electron 插件：**自动编译 main 并 spawn Electron**——手动 `electron .` 会与它打架；中断 vite 会留下截断的编译产物（下次启动 "Unexpected end of input"）。
   - 正确姿势：完整 vite dev 让它编译一轮（等 Electron 被 spawn 说明产物完整）→ 全部杀掉 → 起 RENDERER_ONLY vite（不带 electron 插件）→ 用仓库自带 playwright-core 的 `_electron.launch()`（自动注入 CDP）：
   ```js
   import { _electron } from '<repo>/node_modules/playwright-core/index.mjs'
   const app = await _electron.launch({ executablePath: '<repo>/node_modules/electron/dist/Electron.app/Contents/MacOS/Electron',
     args: ['.', '--no-sandbox'], cwd: '<repo>', env: { ...process.env, VITE_DEV_SERVER_URL: 'http://localhost:5173', APP_USER_DATA_DIR: '/tmp/walkthrough-userdata' } })
   ```
   - `firstWindow()` 可能抓到 DevTools 窗口——**按 URL 过滤**窗口列表挑主窗口。
   - native 模块 ABI 错误（如 better-sqlite3 "NODE_MODULE_VERSION"）：进包目录 `./node_modules/.bin/prebuild-install --runtime electron --target <electron 版本>` 秒修，不必全量 rebuild。
   - 杀进程用精确模式（`pkill -f "node_modules/electron/dist"`）——**宽模式 `pkill -f Electron` 会误杀用户的其他 Electron 应用**（IDE！），杀完必须验证。
3. 验证目标选择：真实 flag 面（stub 裁决不了的）、真实 IPC 返回、全新用户态。**警惕混合污染**：dev renderer 下 stub 的 fetch mock 可能无守卫依然生效（electronAPI 真、fetch 假）——评估数据来源时逐面判断，说不清来源的数据降级为"存疑"。
4. 纪律：只读走查——不发 AI/计费请求、不发邮件、不写业务数据。

**移动真机（computer-use 的 CLI 等价物）**：
- Android：`adb devices` → `adb shell pm list packages | grep <id>` → `adb shell am start -n <pkg>/<activity>`（activity 用 `cmd package resolve-activity --brief` 查）→ **截图 `adb exec-out screencap -p > x.png`** → Read 图片分析 → `adb shell input tap x y`（坐标=截图原始分辨率）→ 再截图。
- HarmonyOS：`hdc list targets` → `hdc shell aa start -a EntryAbility -b <bundle>` → `hdc shell snapshot_display -f /data/local/tmp/x.jpeg` + `hdc file recv`。
- iOS：`xcrun devicectl list devices` → `device process launch --device <id> <bundle>` → **截图用 `xcrun devicectl device capture screenshot --device <id> --destination x.png`**（旧的 idevicescreenshot/screenshotr 在新 iOS 不可用）。
- 截图含用户真实数据 → 只存会话临时目录分析，正式文档只写脱敏结论。
- 移动端定位为"实况快照"（首屏/关键面/版本/与桌面的配对触点），不做全量评估（那是另一个工程）。

## 3.5 规模度量（把点状发现变成可决策的数字）

- 原则：**防夸大与防缩小同样重要**——数字会直接改变优先级。
- 硬编码文案规模：grep 含目标语言字符的文件 → 排除 locales/tests/fixtures → **再排除注释行、限定字符串字面量** → 分桌面/移动/域给计数（实测：粗计 342 文件 → 收紧后核心区仅 14 文件，结论从"弥漫性债"变"集中可数"）。
- 错误模式是否系统性：对可疑模式全仓 grep 计数（实测："HTTP 503 裸串"全仓仅 1 处 = 个案，防止报告把个案写成系统性问题）。
- 孤儿 i18n：写脚本对比全部 key 与代码引用，**动态拼接前缀保守不判死**，产出"硬孤儿 N + 可能动态 M"两个数。

## 3.6 完成标准

- [ ] 每条补充验证对应一条既有断言的"坐实/推翻/收紧"，或一条 RD 新发现
- [ ] 每种手段的边界已声明（哪些问题这个手段回答不了）
- [ ] 仍未覆盖的验证如实列入"诚实边界"节（留给实施时 verify）
