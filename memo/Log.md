# 开发日志 (Log)

## 2026-04-06
- **完成内容**：复刻视频中的“多智能体 Figma 实时协同搭建网页”启动动画（`SwarmIntroManager`），应用于博客首页首屏核心区域：
  - `_layouts/default.html`：新增首页首次访问防闪烁预备类 `swarm-intro-preparing`（带超时安全兜底）。
  - `_includes/navigation.html`：在导航栏右侧新增 `✨` 重播页面构建动效按钮（`#swarmReplayBtn`）。
  - `assets/css/main.scss`：新增动效舞台、深色设计台网格背景、中心头像徽章、Figma 选区蓝框与四角控制柄、蓝底像素尺寸标签（`W × H`）、红/蓝贯穿对齐标尺线、带双层残影拖尾的虚拟光标、底部毛玻璃胶囊 HUD 控制栏样式。
  - `assets/js/main.js`：实现 `SwarmIntroManager`，包含“亲情、友情、同学、网络、热爱、理想、好奇心、初心、青春、灵感、深夜、远方、代码、回忆”等 24 个抽象人生羁绊 Agent，按“螺旋风暴集结 → 主画板拉框与标尺切入 → 首屏多线程拉框/打字机/安放组件 → 竣工退场”四阶段运行，支持 `1x/2x` 倍速、`Replay` 重播与 `✕ / Esc` 跳过。
- **当前状态**：已完成并通过语法检查。
- **二次优化**：
  1. 鼠标数量缩减为 12 个（亲情、友情、同学、网络、热爱、理想、好奇心、初心、青春、灵感、代码、回忆）。
  2. 缓动曲线全面升级为四次方缓动（`easeInOutQuart` / `easeOutQuart`），并放慢 `type` 模式的打字速度（58ms/字）。
  3. 收集并跑完整张页面的所有图层，且不强制自动滚屏。
  4. 采用异步工作队列模式，每个鼠标完成自身最后一项任务后立即独自飞向右下角移出屏幕并淡出销毁，不再集中消失。
  5. 修复边界线与选区框对齐偏差：消除 `.reveal` 初始 `translateY` 位移与 `.swarm-target-hidden` 的 `scale` 偏移，主画板框与红/蓝标尺线直接对齐 `.hero-grid` 内容区真实边界，拉框采用 `clip-path` 并在每帧实时贴合 `getBoundingClientRect()`。
- **三次优化**：
  1. 恢复为仅收集和构建首屏视口可见区域（不跑完整张页面）。
  2. 彻底消除开场与第一轮任务之间的停顿等待感：阶段 1 旋涡汇聚缩短至 680ms，散开瞬间 12 个鼠标 0ms 等待同时直奔各自的首个任务（1 号鼠标拉主画板框与其余 11 个鼠标构建元素完全并发，移除预备点停靠与 `wait(idx * 95)` 原地等待，改为在飞行时长中自然形成空中错落感），默认缓动设为初速度饱满的 `easeOutQuart`。
  3. 移除鼠标残影拖尾（`.swarm-cursor-ghost`），画面更干净利落。
- **首页 Bento Grid 美化与防漏出优化**：
  1. `_layouts/home.html`：将首屏 `.hero` 升级为独立占满一屏（`min-height: calc(100vh - 3.5rem)`）的 12 列 Bento Grid 现代仪表盘（包含主介绍卡、个人名片与统计卡、技术栈与工具矩阵卡、探索与实践领域卡、近期文章速览卡及底部滚动引导条），并为无封面精选文章增加几何渐变占位头图。
  2. `assets/css/main.scss`：新增 Bento Grid 全套响应式样式与玻璃拟态卡片防溢出约束；修复 `.posts-grid` 因 JS `display: grid` 覆盖 `columns: 2` 导致的单列拉宽问题，改为双列等高 CSS Grid；在 `swarm-intro-preparing` 与 `swarm-running` 期间锁定首屏外内容不漏出，修复 `.swarm-text-highlight` 对渐变文字的兼容性。
  3. `assets/js/main.js`：`SwarmIntroManager` 适配 Bento Grid，采用“先拉 5 张 Bento 卡片外框 + 顶栏、待父卡片完成后再填充卡片内组件”的两级同步任务队列，并预先锁定打字元素的宽高占位，彻底杜绝内容漏出画板或卡片框外。




## 2026-xx 开屏打字速度微调
- assets/js/main.js：SwarmIntroManager 打字机任务时长 `len*52` → `len*42`，上下限 1650/480 → 1350/400，开屏鼠标打字约快 20%。
- 已提交 75e3d86。

## 开屏动效结尾演出 + 中途重播修复
- 顶栏 ✨ 重播按钮不再作为构建任务：动画全程 `swarm-replay-pending`（透明 + 不可点），由结尾第 13 只光标「爱」衔着图标从画面左下飞入顶栏，歪着放下（`is-tilted`），模拟点击涟漪后 `is-springing` Q 弹回正，再退场。
- 结束同时进度条 `is-collapsed` 平滑收起，HUD 文案显示耗时。
- 新增 `runId` 实例守卫（`isAlive(run)`），`moveAgentTo`/`wait`/`runTimeline` 全部校验，中途重播不再出现白屏与新旧任务打架。
- 用 /tmp 静态桩页 + Chrome CDP 实测：无 JS 报错，结尾环节按序发生，结束后可正常再次重播。
- 结尾演出重排：小鼠从画面中心衔图标淡入 → 曲线飞至顶栏把图标对准放入槽位（右倾 22°）→ 向右下曲线退开 → 从右侧冲刺撞击（190ms）→ 图标 `is-springing` 撞正 + 涟漪，小鼠斜下弹开 → 停顿 340ms → 撤离淡出。

## 2026-12-02
- **完成内容**：将本地新文章提交（`_posts/2026-12-2-blog.md` 及配套图片）rebase 至 `origin/main` 最新统计提交（`ba1fab1`）之上，消除与远端 26 条 `chore(stats)` 提交的分叉并推送至 GitHub。
- **当前状态**：`main` 与 `origin/main` 已同步，工作区干净。
