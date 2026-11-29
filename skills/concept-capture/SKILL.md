---
name: concept-capture
description: Capture a concept encountered in conversation into a short Obsidian note, or append a later clarification to the existing note. Use when the user says they do not understand a term or concept, asks to record, remember, explain, or deepen a concept, or asks to update a concept note in the Obsidian inbox.
metadata:
  short-description: Capture and deepen concept notes in Obsidian
---

# 概念沉淀

把对话里遇到、容易后续被淹没的概念，沉淀成 Obsidian 可识别的 Markdown 笔记。重点不是写长文，而是先留下一个足够短、后续可继续加深的锚点。

## 存储规则

- 目录：`/Users/chenglintao/Applications/Obsidian/程晨橙的灵感仓/0-Inbox`
- 文件名：`概念 - <概念名>.md`
- 概念名使用对话中自然、可识别的称呼；必要时补上限定词以区分歧义。例如：`概念 - 向量数据库.md`、`概念 - Function Calling.md`。
- 直接使用文件工具读写这些 Markdown 文件。不要为此新增或依赖 MCP；该路径是普通 Obsidian vault 目录，直接写入即可被 Obsidian 识别。
- 一条概念只维护一个文件。后续深化写入同一文件，不另建副本来记录同一概念。

## 记录判断

在以下情况记录：

- 用户明确说不理解某个概念，或希望把它记下来、之后继续深化。
- 一个概念在对话中被解释清楚，且用户可能以后还会遇到它。

不必记录：

- 临时变量名、普通命令参数、一次性的业务细节。
- 用户只是随口提到一个已知概念，没有理解障碍，也没有沉淀意图。

## 新建笔记

1. 先在目标目录查找 `概念 - <概念名>.md`，确认是新建还是追加。
2. 用一两句话写清楚概念是什么、解决什么问题；保留关键因素，例如它与相邻概念的区别、适用边界或典型例子。
3. 内容要短。优先写“以后看到能立刻想起来的解释”，不要复制整段对话。
4. 写入以下模板：

```markdown
# <概念名>

## 一句话解释

<用一两句话说明这个概念是什么，以及它解决什么问题。>

## 关键理解

- <最值得记住的要点、边界或与相邻概念的区别。>
```

5. 保留 Obsidian 能识别的 Markdown 结构。不要加 YAML frontmatter、标签或自定义元数据，除非用户明确要求。
6. 写完后告诉用户文件路径，并用一句话复述记录的核心理解。

## 追加深化

当同一概念在后续对话中有了新的解释、例子、反例、使用边界或关联概念时：

1. 读取原文件，保留已有内容，不覆盖或重写之前的理解。
2. 在文件末尾添加一个新的日期小节：

```markdown
## 深化（YYYY-MM-DD）

- <这次新增的理解。>
```

3. 如果新内容与旧内容冲突，把冲突写清楚，而不是静默删除旧内容：

```markdown
## 深化（YYYY-MM-DD）

- 之前的理解：...
- 现在的理解：...
- 变化原因：...
```

4. 只在用户明确表示要记录或更新时写入；普通聊天中解释概念本身，不自动改文件。
5. 写完后告诉用户追加到了哪个文件，以及新增了什么。

## 概念名与歧义

- 优先使用用户说出的名称；如果用户用了缩写，首次记录可在标题或解释中补上全称。
- 同名但不同领域的概念，用限定词区分，例如 `概念 - 注意力机制（AI）.md`。
- 用户没有给出明确概念名时，先从对话中提炼一个最贴切的短名，再写入。
- 如果目录里已有相近但名称不完全一致的文件，先判断是不是同一概念；不确定时询问用户，避免重复创建。
