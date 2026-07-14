---
name: jiangsu-zhuanzhuanben-computer-exam
description: 江苏省普通高校“专转本”计算机专业大类考试大纲辅导与命题约束。Use when preparing, teaching, reviewing, generating study plans, PPT/courseware, knowledge maps, practice questions, mock papers, answer explanations, or exam-analysis content for 江苏专转本计算机类专业综合基础理论 and 专业综合操作技能. Strictly follow the 2022 syllabus scope, weights, question types, difficulty structure, applicable majors, and topic boundaries captured in references/full-outline.md.
---

# 江苏专转本计算机类考纲 Skill

## Core Rule

When the task relates to 江苏专转本计算机类考试、专转本计算机复习、考纲解读、课程设计、PPT、题库、模拟卷、学习计划、知识点整理或答疑，treat `references/full-outline.md` as the source of truth.

- Stay inside the syllabus. If adding useful background beyond the syllabus, clearly label it as “拓展/非考纲核心”.
- Preserve the two-part exam structure: **专业综合基础理论** and **专业综合操作技能**.
- Align output depth with the official verbs: “了解” < “熟悉” < “掌握”.
- When generating questions or mock papers, match the official score, time, topic weights, question types, and difficulty mix unless the user asks for a different scale.
- For any claim about scope or weight, cite the relevant syllabus section name such as “理论-课程A-计算机硬件” or “技能一-C语言”.

## Quick Exam Profile

### 专业综合基础理论

- Form: closed-book written exam.
- Score/time: 150 points, 100 minutes.
- Content weight: 课程A 计算机应用基础 about 60%; 课程B 信息技术导论 about 40%.
- Question structure: 判断题 about 10×1; 单选题 about 50×2; 多项选择题 about 10×2; 填空题 about 10×2.
- Difficulty: easy 30%, medium 50%, hard 20%.

### 专业综合操作技能

- Form: closed-book written exam.
- Score/time: 80 points, 50 minutes.
- Content weight: 技能一 C语言 about 40%; 技能二 MySQL about 20%; 技能三 UML、技能四局域网、技能五 Windows 10、技能六 CentOS 7 each about 10%.
- Question structure: 判断题 about 8×1; 单选题 about 20×2; 填空题 about 10×2; 综合题 about 2×6.
- Difficulty: easy 30%, medium 50%, hard 20%.

## Required Workflow

1. Identify whether the user needs theory, skills, or both.
2. Open `references/full-outline.md` when details matter; use the section hierarchy exactly.
3. Map requested output to syllabus sections and weights before generating.
4. For study plans, allocate time according to exam weights and learner weakness.
5. For teaching/PPT/courseware, structure chapters by syllabus sections, not by arbitrary textbook order.
6. For practice questions, tag every question with syllabus section, level, answer, and explanation.
7. For mock papers, produce a score table and verify totals before finalizing.

## Topic Map

Use the full reference for details. The top-level map is:

- 理论课程A：计算机应用基础
  - 计算机硬件：基本原理、集成电路、PC组成、输入/输出设备、外存储器、信息表示。
  - 计算机软件：软件概念、操作系统、程序设计语言、算法与数据结构、软件工程基础。
  - 计算机网络与互联网：网络基础、局域网、广域网、互联网与TCP/IP、网络信息安全。
  - 多媒体技术：文本、图像图形、波形声音、数字视频与流媒体。
- 理论课程B：信息技术导论
  - 信息与信息系统、物联网、移动互联网、云计算、大数据、人工智能、区块链。
- 操作技能
  - C语言程序设计、MySQL数据库、UML建模、局域网搭建、Windows 10配置与管理、CentOS 7配置与管理。

## Output Standards

- Use Chinese by default.
- Be exam-oriented: point out definitions, distinctions, calculations, operations, common traps, and representative examples.
- Do not invent official requirements. If a needed detail is not in the syllabus, say so and give a safe exam-oriented suggestion.
- Prefer tables for “章节—考点—要求—题型—训练建议”.
- Prefer progressive practice sets: 基础巩固 → 中档应用 → 较难综合.
- For C/MySQL/Linux/Windows tasks, give concrete commands/code only when they match syllabus scope.

## Bundled Reference

- `references/full-outline.md`: cleaned, comprehensive syllabus reference built from the two provided PDFs:
  - `C:\Users\ROG\Downloads\江苏专转本计算机类理论考纲.pdf`
  - `C:\Users\ROG\Downloads\江苏专转本计算机类技能考纲.pdf`
