# 踩坑清单（22 条，全部来自一次真实七轮工程的实测）

按域分组。每条：❌ 坑的形态 → ✅ 规避法。执行阶段 3/6/7 前必读本文件。

## A. 判断与证据类

1. ❌ **从 i18n 文案/类型注释/旧设计稿反推 UI**，得出"界面上有 X"的结论 → ✅ 一切 UI 断言回查 JSX 挂载与渲染条件；孤儿 key 与过期注释是最常见的误导源。
2. ❌ **把代码注释当决策记录**：看到 "REVERT before merge" 注释就断定是事故待回滚 → ✅ 注释是历史快照；判"事故"前必查 memory/PR/裁决文档——owner 可能已追认为有意行为，只是文档对齐滞后。
3. ❌ **"机制存在=通道现成"**：看到 seed/store/API 存在就写"复用现成通道" → ✅ 必须两端实证（生产者+消费者坐标）；组件内部 state 不是跨模块通道。
4. ❌ 多 agent 结论矛盾时择一采信或取多数 → ✅ 亲手裁决到代码级；注意两个 agent 可能 grep 姿势不同（范围/转义），各自"没错"但口径不同。
5. ❌ 点状发现直接进报告（"约 150 处孤儿"）→ ✅ 规模度量收紧（排注释/限字符串/分域计数）；防夸大与防缩小同样重要——数字直接改变优先级。
6. ❌ 把个案写成系统性问题 → ✅ 对可疑模式全仓 grep 计数再定性（实测"HTTP 裸串"全仓仅 1 处=局部瑕疵）。
7. ❌ 承诺"复用已有审计"但从不整合其结论 → ✅ 派 agent 逐条核实旧审计 Critical/High 的当前修复状态（以代码/git 为准，不信文档勾选），未修项并入优先级、已修项列"勿重复担忧"清单。
8. ❌ owner 反馈后无脑顺从或固执原判 → ✅ 真的"再反思"：找自己论证里的具体错误（作用域误判/叙事价值低估），改判要写透理由。

## B. 走查与环境类

9. ❌ stub/mock 环境的 flag 面、服务端数据面当真 → ✅ 每种走查手段声明边界；flag 类断言只能用真实主进程裁决；说不清数据来源（stub 与真 API 混合污染）的证据降级为"存疑"。
10. ❌ dev 模式的 fetch/API mock 无守卫导致开发环境永远显示假数据 → ✅ 这本身是重大发现（"断层免检"的机制成因）：真实错误态/空态在 dev 不可见，是缺陷长期存活的温床；修一个守卫比逐个修断层治本。
11. ❌ 手动起 Electron 与 vite 的 electron 插件打架；中断 vite 留下截断编译产物 → ✅ 完整 vite dev 编译一轮（等 Electron 被 spawn）→ 全杀 → RENDERER_ONLY vite + playwright `_electron.launch`。
12. ❌ `firstWindow()` 拿到 DevTools 窗口 → ✅ 按 URL 过滤窗口列表挑主窗口。
13. ❌ native 模块 ABI 错误就跑全量 rebuild 脚本 → ✅ 进包目录 `prebuild-install --runtime electron --target <ver>` 秒修。
14. ❌ `pkill -f Electron` 宽模式 → ✅ 会误杀用户正在用的其他 Electron 应用（IDE）；用精确模式（含路径片段），杀完验证目标进程存活情况。
15. ❌ 包管理器命令直接用（pnpm/corepack）→ ✅ 非交互 shell 可能不在 PATH；用 `./node_modules/.bin/*` 直调兜底。
16. ❌ 真实 app 走查动用户数据 → ✅ 独立数据目录 env 启动（隐私+全新首启旅程+验证 env 机制三赢）；真实数据截图只进临时目录，文档只写脱敏结论；全程只读（不发计费请求/不写业务数据）。
17. ❌ iOS 截图用 idevicescreenshot（新系统 screenshotr 不可用）→ ✅ `xcrun devicectl device capture screenshot --device <id> --destination <path>`；Android 用 `adb exec-out screencap -p`；HarmonyOS 用 `hdc shell snapshot_display + file recv`。

## C. 多 agent 编排类

18. ❌ 给第二模型（codex 类）无界大任务（多文档多维度一次审）→ ✅ 数小时停滞的元凶；铁律=有界：单对象+聚焦 4 维+命令数上限，串行提交（一个回来处置完再交下一个）。
19. ❌ 轮询外部任务用"输出不含 running"或 grep 全文 → ✅ 会被 starting 状态和进度日志里的 "Command completed" 误触发；匹配**终态白名单**（done/failed/cancelled）+ 只 grep 状态行；注意运行时的会话隔离 env（不带查不到 job）；result 命令在完成前报 "No job found" 是行为怪癖非任务丢失。
20. ❌ agent 因 API 错误中断就重派新 agent 重跑 → ✅ 用 SendMessage 恢复原 agent（上下文仍在）："基于已完成调查直接写盘收尾，未收尾线索限 2-3 个工具调用或标 ⚠️"。
21. ❌ 并行 agent 各自返回长文本由你聚合 → ✅ 让 agent 直接落盘各自文件（统一模板+统一证据纪律），final message 只要 ≤10 行摘要；你通读文件而非依赖摘要。

## D. Shell 与交付类

22. ❌ `grep -rl X | head` 无匹配时靠 `&&/||` 分支判断 → ✅ 管道使返回码失真；用显式计数 `N=$(... | wc -l)` 再 if。
23. ❌ 长交付物最后一次性输出 → ✅ 分节边写边落盘（防上下文压缩与输出截断毁掉整份交付）；聊天回复只给摘要。
24. ❌ 修正某结论只改一处 → ✅ 用编号体系 grep 全部引用点同步修正（含你自己早前写的评估与 prompt）；修正处就地留标记保持可追溯。
25. ❌ 长会话中做重大裁决时被自己的叙事惯性带偏（早先形成的判断让后续推理不自觉为它找证据——实测案例：先看到 "REVERT before merge" 注释形成"事故"叙事，忽略了 owner 已有的正式开闸裁决）→ ✅ 严肃判断（改判/反转/矛盾裁决/重大取舍）开一个**干净上下文 subagent**：只带双方证据与裁决问题、不带你先前结论与推理过程，独立裁决后你再综合定稿。
