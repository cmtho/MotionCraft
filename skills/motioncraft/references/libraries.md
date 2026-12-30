# 八个候选库

只阅读与当前任务相关的条目。链接指向上游仓库，按项目锁定版本查文档。

## 布局与行为

- [Motion](https://github.com/motiondivision/motion) · 面板让位、共享元素和进出场。React 新项目可核对 motion/react 的 layout、AnimatePresence 与 useReducedMotion。退出节点使用稳定 key，保持父容器挂载。已有 framer-motion 时先查其 API，不重复引入。原生页面可用 JS animate。
- [dnd kit](https://github.com/clauderic/dnd-kit) · 多项排序。先核对项目使用 @dnd-kit/core 与 sortable 还是新版适配器，避免跨代混用。以业务 ID 排序，手柄单独处理触摸，保留页面滚动。支持键盘、取消、上下移按钮和位置播报。保存失败恢复原顺序并提示。
- [NumberFlow](https://github.com/barvian/number-flow) · 统计值变化。选择 React、Vue、Svelte 或 Web Component 入口。传入数值，统一 locale 和 format。百分比格式以 0.42 表示 42%。使用等宽数字，预留符号位。高频数据合并显示更新，底层保留精确值。读屏只读有意义的最终结果。
- [Bézier Easing](https://github.com/gre/bezier-easing) · 手写帧循环需要求曲线值时使用 bezier-easing。将经过时间除以总时长并限制到 0–1，再计算插值。零时长直接到终值。纯 CSS 用 cubic-bezier，横坐标控制点限定在 0–1。

## 视觉与组件

- [Liquid Glass React](https://github.com/rdev/liquid-glass-react) · React 浮动工具栏等小区域。Safari 和 Firefox 的位移效果有限，先做半透明底色、边框和可读前景。检查明暗背景和低端设备，避免全屏多层模糊。
- [Animate UI](https://github.com/imskyleen/animate-ui) · React 开关、按钮、折叠区。检查组件依赖和样式路径，保留已有语义、禁用态、焦点环及受控状态。先预览生成文件差异，禁止覆盖已定制组件。
- [React Bits](https://github.com/DavidHDev/react-bits) · React 首页标题、背景和粒子。选择匹配 TS/JS 与 CSS/Tailwind 的版本。文本拆分时提供完整可访问名称，装饰层 aria-hidden 且不拦截指针。重型效果延迟加载，提供静态背景。
- [Magic UI](https://github.com/magicuidesign/magicui) · React 复制反馈、进度和局部强调。复制成功以剪贴板写入完成为准，拒绝权限时允许手动复制。未知进度显示等待态。与 Animate UI 功能重叠时只取一套。

引入源码前复核 LICENSE 和第三方声明。Animate UI、React Bits 包含 Commons Clause；涉及组件再分发时单独核对条款。保留适用版权和许可文本。
