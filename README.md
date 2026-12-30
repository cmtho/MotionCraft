# MotionCraft
A Codex skill for crafting polished interfaces with 8 curated UI and animation libraries.

让 Codex 根据项目技术栈和交互目标选择动效。覆盖 8 个库，也支持只用 CSS。安装 Skill 本身不会向项目添加前端依赖。

## 安装

在 Codex 中发送以下指令。

```text
$skill-installer 请从 https://github.com/cmtho/MotionCraft/tree/main/skills/motioncraft 安装 motioncraft
```

也可以把仓库里的 `skills/motioncraft` 整个目录复制到项目的 `.agents/skills/motioncraft`。重启 Codex 后，输入 `$motioncraft` 调用。若已安装同名技能，保留一份即可。

## 试一试

```text
$motioncraft 优化聊天页。桌面端收起侧栏时让消息区平滑让位，手机端改成抽屉。保持输入焦点和阅读位置，验证快速连续开关。
```

```text
$motioncraft 给统计面板加数字滚动，保留小数和百分号。模拟每秒 20 次更新，检查负数、跨千位和减少动态效果模式。
```

```text
$motioncraft 只做评审，不改代码。分析首页首屏的动效开销，给出适合低端手机的降级方案。
```

## 工作方式

1. 查看框架、锁文件、现有组件和设计规范。
2. 按场景选择实现，优先复用已有依赖。React 组件不会直接装进 Vue 项目。
3. 实现正常、打断、失败和减少动态效果等状态。
4. 运行项目已有检查，报告实测结果和未覆盖的设备。

[执行规则](skills/motioncraft/SKILL.md) · [八个库的选型与接入](skills/motioncraft/references/libraries.md) · [验收用例](skills/motioncraft/references/checks.md)

本仓库提供 Codex 指令与参考资料，不包含第三方组件源码。引入组件时请核对对应版本的许可证，尤其是 Animate UI 和 React Bits 的 Commons Clause。
