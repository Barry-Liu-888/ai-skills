# AI Skills

面向中文开发者的 AI Agent 技能包，兼容 Claude Code / Codex / Cursor / WorkBuddy / Gemini CLI 等 26+ Agent 平台。

## Skills

### requirement-translator（需求转译）

将口语化、模糊、主观的用户需求翻译为结构化、精确的 AI 可执行规格。

**触发**：用户需求存在歧义/模糊时自动触发，或明确说"需求转译"。

**输出**：7 维结构化规格书（目标 → 功能 → 技术 → 设计 → 验收 → 边界 → 优先级）+ 执行建议。

**特色**：中文原生、推断内容 `[推断]` 标注、含推荐方案+风险提示+实施顺序。

### visual-reviewer（视觉审查）

产出可视化结果后自动截图 → 分析视觉质量 → 自主修复问题。

**触发**：HTML/Web/PPT/文档等可视化产出完成后自动执行。

**流程**：打开产物 → 精确窗口截图 → 7维度38项检查 → 自主修复 → 审查报告。

**特色**：社区唯一实现"截图→分析→修复→报告"闭环的 Skill；支持按窗口标题/进程名精确截图客户区；含 Windows 截图引擎（Python mss + ctypes）。

## 安装

### Claude Code
```bash
# 安装全部 skills
/plugin marketplace add Barry-Liu-888/ai-skills
/plugin install ai-skills

# 或手动
cp -r requirement-translator/ ~/.claude/skills/
cp -r visual-reviewer/ ~/.claude/skills/
```

### Codex CLI
```bash
npx skills add https://github.com/Barry-Liu-888/ai-skills --skill requirement-translator -g
npx skills add https://github.com/Barry-Liu-888/ai-skills --skill visual-reviewer -g
```

### WorkBuddy
将 `.skill` 文件拖入对话框，或通过技能中心导入。

### 其他 Agent（Cursor / Gemini CLI / Copilot 等）
```bash
cp -r requirement-translator/ ~/.agents/skills/
cp -r visual-reviewer/ ~/.agents/skills/
```

## 依赖

- `requirement-translator`：无外部依赖
- `visual-reviewer`：Python 3.9+，`pip install -r visual-reviewer/scripts/requirements.txt`

## 许可

MIT License
