# 🔍 Awesome Code Audit Skills

> 汇聚全球优秀代码审计 Skill 集合 —— 一站式安全审计技能库

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/awesome-code-audit-skills/pulls)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

---

## 📖 简介

本项目聚合 GitHub 上公开的代码审计 Skill 资源，覆盖 **Java、PHP、Go、C/C++、Python、Android、云原生** 等多个安全审计领域。每个 Skill 均为可复用的审计知识/流程/工具链，适用于：

- 🔬 **安全研究员** — 快速构建审计工作流
- 🛡️ **安全工程师** — 集成到 CI/CD 管线
- 🎓 **安全学习者** — 学习实战审计方法
- 🤖 **AI Agent** — 加载为 Agent Skill 实现自动化审计

---

## 📂 Skill 目录

### ☕ Java 审计

| 项目 | 简介 | Stars |
|------|------|-------|
| [AuroraProudmoore/java-audit-skill](https://github.com/AuroraProudmoore/java-audit-skill) | Java 代码审计 Skill，覆盖反序列化/JNDI/RCE 等场景 | ⭐ |
| [RuoJi6/audit-skills](https://github.com/RuoJi6/audit-skills) | 多语言审计技能库，含 Java/Go/C/C++ 专项 | ⭐ |

### 🐘 PHP 审计

| 项目 | 简介 | Stars |
|------|------|-------|
| [0xShe/PHP-Code-Audit-Skill](https://github.com/0xShe/PHP-Code-Audit-Skill) | PHP 代码审计系统性 Skill 集合 | ⭐ |

### ☁️ 云原生 / 基础设施审计

| 项目 | 简介 | Stars |
|------|------|-------|
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | Cloudflare 官方安全审计 Skill，权威参考 | ⭐ |
| [mouren101/cloud-vuln-skill](https://github.com/mouren101/cloud-vuln-skill) | 云原生漏洞审计 Skill | ⭐ |
| [fatboyer/linux-vuln-discovery](https://github.com/fatboyer/linux-vuln-discovery) | Linux 内核/系统漏洞发现 Skill | ⭐ |

### 📱 Android / 移动端审计

| 项目 | 简介 | Stars |
|------|------|-------|
| [s7safe/android-h1](https://github.com/s7safe/android-h1) | Android 应用安全审计 Skill | ⭐ |

### 🌐 通用 / 多语言审计

| 项目 | 简介 | Stars |
|------|------|-------|
| [pashov/skills](https://github.com/pashov/skills) | 知名安全研究员 pashov 的审计 Skill 合集 | ⭐ |
| [zhiyuwang720-dev/CodeAuditSkill](https://github.com/zhiyuwang720-dev/CodeAuditSkill) | 通用代码审计 Skill | ⭐ |
| [youki992/zh-audit-skills-hub](https://github.com/youki992/zh-audit-skills-hub) | 中文审计 Skill 聚合中心 | ⭐ |

---

## 🚀 快速使用

```bash
# 克隆本仓库
git clone https://github.com/awesome-code-audit-skills.git

# 进入项目
cd awesome-code-audit-skills

# 克隆所有子 Skill
git submodule update --init --recursive
```

### 按语言筛选

```bash
# 查看所有 Java 审计 Skill
ls skills/java/

# 查看所有云原生审计 Skill  
ls skills/cloud/

# 查看所有 PHP 审计 Skill
ls skills/php/
```

---

## 📋 Skill 分类

| 分类 | 数量 | 适用场景 |
|------|------|---------|
| ☕ Java | 2 | 反序列化、JNDI、RCE、Spring、Fastjson |
| 🐘 PHP | 1 | SQL注入、文件包含、反序列化 |
| ☁️ Cloud/Native | 3 | K8s、Docker、Serverless、Linux内核 |
| 📱 Android | 1 | APK分析、组件安全、权限提升 |
| 🌐 General | 3 | 跨语言审计、方法论、流程自动化 |
| **总计** | **10** | |

---

## 🤝 贡献指南

欢迎提交 PR 添加新的审计 Skill！要求：

1. Skill 必须为**公开可访问**的 GitHub 仓库
2. 质量要求：有清晰的文档、可复用的审计流程或工具链
3. 提交时注明分类（Java/PHP/Cloud/Android/General）
4. 优先收录**原创**内容，避免重复聚合

```bash
# Fork + Clone
git clone git@github.com:YOUR_USER/awesome-code-audit-skills.git
cd awesome-code-audit-skills

# 添加新 Skill
# 编辑 README.md 在对应分类表格中添加一行

# 提交 PR
git add README.md
git commit -m "feat: add <skill-name>"
git push origin main
```

---

## ⭐ Star 历史

<a href="https://star-history.com/#rockmelodies/awesome-code-audit-skills&Date">
  <img src="https://api.star-history.com/svg?repos=rockmelodies/awesome-code-audit-skills&type=Date" alt="Star History Chart" width="600" />
</a>

---

## 📄 许可证

MIT License © 2026 [](https://github.com/rockmelodies)

---

> 💡 **提示**: 如果你有优秀的审计 Skill 未收录进此列表，欢迎提 Issue 或 PR！
