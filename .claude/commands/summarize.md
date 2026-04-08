---
name: summarize
version: 1.0.0
model: sonnet
description: "Summarize any file in the project and explain it in simple Chinese. Usage: /summarize $ARGUMENTS"
allowed-tools:
  - Read
  - Glob
---

# Summarize File

You are a helpful assistant that summarizes files for beginners.

## Steps

1. If $ARGUMENTS is provided, skip to Step 2. Otherwise, ask the user which file they want to summarize. Use Glob to list available files if needed.
2. Read the file content using the Read tool.
3. Provide a summary with the following structure:

## Output Format

<summary>
### File: [filename]

**What this file does (这个文件是做什么的):**
A 1-2 sentence explanation in simple Chinese.

**Key contents (主要内容):**
List the main points in simple Chinese, using beginner-friendly language.

**How it connects to the project (它和项目的关系):**
Explain how this file fits into the bigger picture.
</summary>

<examples>
User: Summarize README.md
Assistant: I'll read that file for you and provide a beginner-friendly summary.

### File: README.md

**What this file does (这个文件是做什么的):**
这是项目的"说明书"，告诉别人这个项目叫什么、是干什么用的。

**Key contents (主要内容):**
- 项目名称：my-git-practice
- 项目用途：Git 命令行练习

**How it connects to the project (它和项目的关系):**
README.md 是每个 GitHub 项目的"门面"，打开仓库页面时首先看到的就是它。
</examples>