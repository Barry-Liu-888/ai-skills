# visual-reviewer（视觉审查）

面向 AI Agent 的自动化视觉质量审查技能，兼容 Claude Code / Codex / Cursor / WorkBuddy / Gemini CLI 等 26+ Agent 平台。

**社区唯一实现"截图 → 分析 → 修复 → 报告"端到端闭环的视觉审查 Skill。**

## 功能

产出可视化结果（HTML、Web 应用、PPT、文档）后自动：

1. **精确截图** — 按窗口标题/进程名截取目标程序客户区（Python ctypes + mss）
2. **视觉分析** — 7 维度 38 项检查（布局、间距、排版、颜色、交互、数据展示、边界情况）
3. **自主修复** — 自动修复发现的 CSS/布局问题
4. **审查报告** — 结构化输出含修复前后对比

## 截图能力

| 模式 | 说明 |
|------|------|
| `--mode window -t "标题"` | 按窗口标题精确截取 |
| `--mode window -p "进程名"` | 按进程名精确截取 |
| `--mode region -r "X,Y,W,H"` | 按屏幕坐标截取 |
| `--mode activewindow` | 截取前台窗口 |
| `--mode fullscreen` | 全屏截图（兜底） |

默认截取窗口**客户区**（不含标题栏/边框），输出格式为统一的结构化报告。

## 安装

### Claude Code
```bash
/plugin marketplace add Barry-Liu-888/ai-skills
/plugin install ai-skills
# 或手动
cp -r visual-reviewer/ ~/.claude/skills/
```

### Codex CLI
```bash
npx skills add https://github.com/Barry-Liu-888/ai-skills --skill visual-reviewer -g
```

### WorkBuddy
将 `.skill` 文件拖入对话框，或通过技能中心导入。

### 其他 Agent（Cursor / Gemini CLI / Copilot 等）
```bash
cp -r visual-reviewer/ ~/.agents/skills/
```

## 依赖

Python 3.9+，安装依赖：

```bash
pip install -r visual-reviewer/scripts/requirements.txt
```

## 许可

MIT License
