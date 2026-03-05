---
theme: seriph
background: /image/cover-tools.png
title: 常用工具
class: text-center
drawings:
  persist: false
transition: slide-left
mdc: true
---

# 常用工具

AI 工具 · Python 环境管理 · Git 版本控制

<div class="abs-br m-6 text-sm opacity-50">
  提升开发效率的三大利器
</div>

<div class="pt-12">
  <span @click="$slidev.nav.next" class="px-2 py-1 rounded cursor-pointer hover:bg-white hover:bg-opacity-10">
    按空格键开始 <carbon:arrow-right class="inline"/>
  </span>
</div>

---
layout: center
class: text-center
---

# 目录

<div class="grid grid-cols-3 gap-8 mt-10 text-left">

<div v-click class="p-6 rounded-lg bg-blue-500 bg-opacity-10 border border-blue-500 border-opacity-20">
  <div class="text-3xl mb-3"><carbon:machine-learning-model /></div>
  <div class="font-bold text-lg">Part 1 · AI 工具</div>
  <div class="text-sm opacity-60 mt-2">网页版 / IDE 插件 / AI 原生 IDE / CLI</div>
</div>

<div v-click class="p-6 rounded-lg bg-green-500 bg-opacity-10 border border-green-500 border-opacity-20">
  <div class="text-3xl mb-3"><carbon:package /></div>
  <div class="font-bold text-lg">Part 2 · uv 工具</div>
  <div class="text-sm opacity-60 mt-2">Python 包管理 / 环境管理 / 项目管理</div>
</div>

<div v-click class="p-6 rounded-lg bg-orange-500 bg-opacity-10 border border-orange-500 border-opacity-20">
  <div class="text-3xl mb-3"><carbon:logo-github /></div>
  <div class="font-bold text-lg">Part 3 · Git</div>
  <div class="text-sm opacity-60 mt-2">版本控制 / 分支管理 / 团队协作</div>
</div>

</div>

---
layout: cover
background: /image/ai-tools-section.png
class: text-center
---

# Part 1 · AI 工具分类指南

从网页聊天到自主编程

---

# AI 工具全景图

四种形态，由浅入深

<div class="grid grid-cols-4 gap-4 mt-6">

<div v-click class="p-4 rounded-lg bg-blue-500 bg-opacity-10 text-center">
  <div class="text-2xl mb-2"><carbon:globe /></div>
  <div class="font-bold">网页版工具</div>
  <div class="text-xs opacity-60 mt-2">零安装<br>打开浏览器即用</div>
</div>

<div v-click class="p-4 rounded-lg bg-purple-500 bg-opacity-10 text-center">
  <div class="text-2xl mb-2"><carbon:plug /></div>
  <div class="font-bold">IDE 插件</div>
  <div class="text-xs opacity-60 mt-2">嵌入编辑器<br>实时代码补全</div>
</div>

<div v-click class="p-4 rounded-lg bg-green-500 bg-opacity-10 text-center">
  <div class="text-2xl mb-2"><carbon:application /></div>
  <div class="font-bold">AI 原生 IDE</div>
  <div class="text-xs opacity-60 mt-2">深度集成<br>Agent 自主操作</div>
</div>

<div v-click class="p-4 rounded-lg bg-red-500 bg-opacity-10 text-center">
  <div class="text-2xl mb-2"><carbon:terminal /></div>
  <div class="font-bold">CLI 命令行</div>
  <div class="text-xs opacity-60 mt-2">自主能力最强<br>可脚本化</div>
</div>

</div>

<div v-click class="mt-6 flex justify-center">
  <div class="px-4 py-2 bg-gray-500 bg-opacity-10 rounded-full text-sm">
    使用门槛 ➡️ 从低到高 &nbsp;&nbsp;|&nbsp;&nbsp; 自主能力 ➡️ 从弱到强
  </div>
</div>

---

# 网页版 AI 工具

通过浏览器直接访问的在线对话式 AI 平台

<div class="mt-4">

| 工具 | 代表模型 | 国内可用性 |
|:---|:---|:---|
| <span v-click>**ChatGPT** (OpenAI)</span> | <span v-click>GPT-4o、o1、o3</span> | <span v-click>需特殊网络</span> |
| <span v-click>**Claude** (Anthropic)</span> | <span v-click>Claude 3.5 Sonnet、Opus 4.5</span> | <span v-click>需特殊网络</span> |
| <span v-click>**Gemini** (Google)</span> | <span v-click>Gemini 2.5 Pro / Flash</span> | <span v-click>需特殊网络</span> |
| <span v-click>**DeepSeek** (深度求索)</span> | <span v-click>DeepSeek-V3、R1</span> | <span v-click>直接可用 ✅</span> |
| <span v-click>**通义千问** (阿里巴巴)</span> | <span v-click>Qwen-Max、Qwen2.5 系列</span> | <span v-click>直接可用 ✅</span> |

</div>

---

# 网页版工具 — 优缺点

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

### 优点 ✅

<v-clicks>

- **零安装零配置**，打开浏览器即用
- **功能全面** — 搜索、文档、图片、代码多合一
- **多模态能力强**，处理文字、图片、文件
- **上下文窗口大**（Claude 200K、Gemini 100万 token）
- **适合非程序员** — 产品、设计、学生都能用
- **国产选项门槛低** — DeepSeek / 通义千问注册即用

</v-clicks>

</div>

<div>

### 缺点 ❌

<v-clicks>

- 与代码工作流**割裂** — 反复切换复制粘贴
- **没有项目上下文** — AI 不了解你的项目
- **无法直接操作文件** — 不能自动修改代码
- 长对话容易**"失忆"**
- 海外工具有**网络门槛**

</v-clicks>

</div>

</div>

---

# IDE 插件类工具

安装在 VS Code / JetBrains 中的 AI 扩展

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

### 典型代表

| 工具 | 支持编辑器 |
|:---|:---|
| **Codebuddy 插件** (腾讯) | VS Code、JetBrains 全系列 |
| **Qoder** | VS Code 等主流编辑器 |

<div v-click class="mt-4">

### 推荐场景

- 日常编码加速，快速补全函数体
- 代码理解与学习，AI 逐行解释
- 单元测试自动生成
- 代码审查辅助

</div>

</div>

<div>

<div v-click>

### 优点

- **嵌入编辑器**，不打断工作流
- 有**项目上下文**，补全更精准
- **实时代码补全**，边写边补

</div>

<div v-click class="mt-4">

### 缺点

- 依附于已有 IDE
- 通常只能辅助**当前文件或小范围**代码
- 不能自主执行命令、安装依赖

</div>

</div>

</div>

---

# AI 原生 IDE

从底层围绕 AI 能力重新设计的开发环境

<div class="mt-4">

| 工具 | 基于架构 | 国内可用性 |
|:---|:---|:---|
| <span v-click>**Cursor**</span> | <span v-click>VS Code 深度改造</span> | <span v-click>需特殊网络</span> |
| <span v-click>**Trae 国内版** (字节)</span> | <span v-click>VS Code 架构</span> | <span v-click>直接可用，完全免费 ✅</span> |
| <span v-click>**Codebuddy IDE** (腾讯)</span> | <span v-click>独立 IDE</span> | <span v-click>直接可用 ✅</span> |

</div>

<div v-click class="mt-6 p-4 bg-green-500 bg-opacity-10 rounded-lg">

**核心优势**：Agent 模式 — AI 能自主创建文件、安装依赖、运行命令，完成整个功能开发流程

</div>

<div v-click class="mt-3 p-4 bg-yellow-500 bg-opacity-10 rounded-lg">

**适合场景**：新项目搭建 / 中大型功能开发 / 快速原型 / 前端页面开发

</div>

---

# CLI 命令行工具

运行在终端中，拥有最高级别自主操作能力的 AI 编程助手

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

### 典型代表

| 工具 | 驱动模型 |
|:---|:---|
| **Claude Code** (Anthropic) | Claude Sonnet / Opus |
| **Gemini CLI** (Google) | Gemini 2.5 Pro / Flash |
| **Codex CLI** (OpenAI) | o3、o4-mini |

<div v-click class="mt-3 p-3 bg-red-500 bg-opacity-10 rounded text-sm">

> 目前三款均需要特殊网络环境，国内暂无同类替代

</div>

</div>

<div>

<div v-click>

### 为什么最强？

- 直接读写文件、运行命令、操作 Git
- 不绑定任何 IDE，灵活度最高
- 可集成到 CI/CD 脚本流水线
- 全项目理解 + MCP 协议扩展

</div>

<div v-click class="mt-4">

### 适合场景

大型重构 / 自动化脚本 / 复杂 bug 排查 / 批量代码修改 / Git 工作流管理

</div>

</div>

</div>

---

# AI 工具选择建议

根据你的角色和场景选择合适的工具

<div class="mt-2 overflow-hidden">

```mermaid {scale: 0.7}
graph LR
    A["你是谁？"] --> B{"写代码？"}
    B -->|不写| C["网页版工具<br/>ChatGPT / DeepSeek"]
    B -->|写| D{"习惯什么环境？"}
    D -->|图形化 IDE| E{"要深度集成？"}
    D -->|终端命令行| F["CLI 工具<br/>Claude Code"]
    E -->|是| G["AI 原生 IDE<br/>Cursor / Trae"]
    E -->|轻量辅助| H["IDE 插件<br/>Codebuddy"]
    style C fill:#4EC5D4,stroke:#333,color:#000
    style F fill:#E8B931,stroke:#333,color:#000
    style G fill:#67C23A,stroke:#333,color:#000
    style H fill:#909399,stroke:#333,color:#fff
```

</div>

---
layout: cover
background: /image/uv-section.png
class: text-center
---

# Part 2 · uv 工具

一个工具搞定 Python 环境管理

---

# 为什么需要 uv

Python 环境管理的痛点

<div class="mt-4">

| 问题 | 以前的方案 | 痛点 |
|:---|:---|:---|
| <span v-click>安装第三方包</span> | <span v-click>pip</span> | <span v-click>速度慢，依赖冲突难解决</span> |
| <span v-click>隔离项目依赖</span> | <span v-click>virtualenv / venv</span> | <span v-click>手动创建激活，容易忘</span> |
| <span v-click>管理 Python 版本</span> | <span v-click>pyenv / conda</span> | <span v-click>又多装一个工具</span> |
| <span v-click>锁定依赖版本</span> | <span v-click>pip-tools / pipenv / poetry</span> | <span v-click>各有各的配置文件</span> |
| <span v-click>安装全局 CLI 工具</span> | <span v-click>pipx</span> | <span v-click>又双叒叕多装一个</span> |

</div>

<div v-click class="mt-4 p-4 bg-green-500 bg-opacity-10 rounded-lg text-center text-lg font-bold">
  uv 一个工具搞定以上全部问题 — 用 Rust 编写，比 pip 快 10-100 倍
</div>

---

# uv vs conda

两者的定位完全不同

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

### 定位对比

| 维度 | conda | uv |
|:---|:---|:---|
| **定位** | 通用包管理器 | Python 专属 |
| **能装什么** | Python + C/C++ + CUDA | Python 包 |
| **包来源** | conda-forge | PyPI |
| **核心优势** | 跨语言依赖 | 极致速度 |

</div>

<div>

### 关键差异

<v-clicks>

- **速度**：uv 通常几秒，conda 经常几分钟
- **磁盘**：uv ~30MB，Anaconda > 3GB
- **环境激活**：uv `run` 自动处理，无需手动激活
- **依赖锁定**：uv.lock 跨平台精确复现
- **C/C++ 库**：只有 conda 能装（如 CUDA、MKL）

</v-clicks>

<div v-click class="mt-4 p-3 bg-blue-500 bg-opacity-10 rounded">

> **一句话**：需要 CUDA / C++ 库 → conda
> 纯 Python 项目 → uv

</div>

</div>

</div>

---

# uv 安装与基本命令

<div class="grid grid-cols-2 gap-6 mt-2">

<div>

### 安装

```powershell
# Windows PowerShell 一键安装
powershell -ExecutionPolicy ByPass -c `
  "irm https://astral.sh/uv/install.ps1 | iex"
```

### 项目管理

```bash {all|1|2|3|4|5-6|all}
uv init my-project          # 创建新项目
uv add requests             # 添加依赖
uv add --dev pytest         # 添加开发依赖
uv remove requests          # 删除依赖
uv sync                     # 同步安装所有依赖
uv run python app.py        # 运行脚本
```

</div>

<div>

### Python 版本管理

```bash
uv python install 3.12      # 安装 Python
uv python list               # 查看可用版本
uv python pin 3.12           # 固定项目版本
```

### pip 兼容命令

```bash
uv pip install requests      # 等同于 pip install
uv pip list                  # 查看已安装的包
uv pip freeze                # 导出 requirements.txt
uv pip install -r requirements.txt
```

<div v-click class="mt-3 p-2 bg-yellow-500 bg-opacity-10 rounded text-sm">

> `uv pip` 直接操作虚拟环境，不会更新 `pyproject.toml`。推荐优先用 `uv add`

</div>

</div>

</div>

---

# uv 环境管理

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

### 方式一：自动管理（推荐）

```bash {all|1-2|3|4|all}
uv init my-project
cd my-project
uv add requests              # 自动在 .venv 中安装
uv run python app.py         # 自动使用 .venv 运行
```

<div v-click class="mt-3 p-3 bg-green-500 bg-opacity-10 rounded">

**最省心**：不需要关心虚拟环境的创建和激活，uv 全自动处理

</div>

</div>

<div>

### 方式二：手动创建

```bash
# 创建虚拟环境
uv venv

# 指定 Python 版本
uv venv --python 3.12
```

<div v-click>

### 手动激活

```bash
# Windows (PowerShell)
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

# 退出
deactivate
```

</div>

</div>

</div>

---
layout: cover
background: /image/git-section.png
class: text-center
---

# Part 3 · Git 版本控制

分布式版本控制系统

---

# 什么是 Git

帮你记录文件的每一次修改，可以随时回到之前的任何版本

<div class="mt-6">

| 没有 Git 时 | 有了 Git 后 |
|:---|:---|
| <span v-click>文件命名：`项目_v1`、`项目_v2`、`项目_最终最终版`</span> | <span v-click>一个文件夹，所有历史版本自动记录</span> |
| <span v-click>改坏了代码不知道怎么恢复</span> | <span v-click>`git checkout` 一秒回到之前的版本</span> |
| <span v-click>多人协作靠 U 盘拷来拷去</span> | <span v-click>`git merge` 自动合并</span> |
| <span v-click>不知道谁改了哪一行</span> | <span v-click>`git blame` 精确定位修改者和时间</span> |
| <span v-click>不敢大胆尝试新功能</span> | <span v-click>开个分支随便改，不影响主代码</span> |

</div>

---

# Git、GitHub、Gitee

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

### 三者的关系

| 概念 | 是什么 | 类比 |
|:---|:---|:---|
| **Git** | 版本控制工具 | 本地的日记本 |
| **GitHub** | 在线托管平台（国外） | 云端备份 + 社交网络 |
| **Gitee** | 在线托管平台（国内） | 国内版 GitHub |

</div>

<div>

<div v-click class="mt-8 p-4 bg-blue-500 bg-opacity-10 rounded-lg">

> **核心概念**：Git 是工具本身，GitHub / Gitee 是存放代码的云端平台。
>
> 你可以只用 Git 不用 GitHub，但不能只用 GitHub 不装 Git。

</div>

</div>

</div>

---

# 安装与配置

<div class="grid grid-cols-2 gap-8">

<div>

### 安装步骤

<div v-click>

1. 访问 [git-scm.com](https://git-scm.com/download/win) 下载安装包
2. 双击运行，一路点 **Next**（默认配置即可）
3. 右键桌面空白处，看到 **"Git Bash Here"** 即安装成功

</div>

<div v-click class="mt-4">

### 验证安装

```bash
git --version
# 输出类似：git version 2.44.0 说明成功
```

</div>

</div>

<div>

### 初始配置

<div v-click>

安装后第一件事——告诉 Git 你是谁：

```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

</div>

<div v-click class="mt-4 p-3 bg-yellow-500 bg-opacity-10 rounded">

> 这个名字和邮箱会出现在每一次提交记录里。建议邮箱要和 GitHub / Gitee 注册邮箱一致。

</div>

</div>

</div>

---

# Git 工作方式

三个区域 + 四种文件状态

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

```mermaid {scale: 0.78}
graph TD
    A["工作区<br/>Working Directory"] -->|git add| B["暂存区<br/>Staging Area"]
    B -->|git commit| C["本地仓库<br/>Repository"]
    C -->|git push| D["远程仓库<br/>Remote"]
    D -->|git pull| A
    style A fill:#4EC5D4,stroke:#333,color:#000
    style B fill:#E8B931,stroke:#333,color:#000
    style C fill:#67C23A,stroke:#333,color:#000
    style D fill:#909399,stroke:#333,color:#fff
```

</div>

<div>

| 区域 | 说明 | 类比 |
|:---|:---|:---|
| **工作区** | 实际编辑文件的地方 | 你的书桌 |
| **暂存区** | 准备提交的文件 | 把作业放进书包 |
| **本地仓库** | 正式保存的历史记录 | 作业交到老师手里 |
| **远程仓库** | 云端备份 | 存档在学校系统 |

</div>

</div>

---

# 文件的四种状态

<div class="grid grid-cols-2 gap-8 mt-2">

<div>

```mermaid {scale: 0.7}
stateDiagram-v2
    [*] --> Untracked: 新建文件
    Untracked --> Staged: git add
    Modified --> Staged: git add
    Staged --> Unmodified: git commit
    Unmodified --> Modified: 编辑文件
    Unmodified --> Untracked: git rm
```

</div>

<div class="mt-4">

<div v-click>

- **Untracked** 未跟踪：新建的文件，Git 还不认识

</div>
<div v-click>

- **Modified** 已修改：被修改了，还没放进暂存区

</div>
<div v-click>

- **Staged** 已暂存：已放进暂存区，等待提交

</div>
<div v-click>

- **Unmodified** 未修改：和上次提交一致

</div>

</div>

</div>

---

# 基本操作

创建仓库 & 添加提交

<div class="grid grid-cols-2 gap-6">

<div>

### 创建仓库

```bash
mkdir my-project
cd my-project
git init
```

</div>

<div>

### 添加和提交

```bash {all|1-2|4-5|7-8|10-11|all}
# 创建一个文件
echo "print('Hello, Git!')" > hello.py

# 查看状态——hello.py 为 Untracked
git status

# 添加到暂存区
git add hello.py

# 提交到本地仓库
git commit -m "feat: 添加 hello.py 文件"
```

</div>

</div>

---

# 撤销操作 & .gitignore

<div class="grid grid-cols-2 gap-6 mt-2">

<div>

### 撤销操作

| 场景 | 命令 |
|:---|:---|
| <span v-click>恢复到上次提交</span> | <span v-click>`git checkout -- 文件名`</span> |
| <span v-click>从暂存区撤回</span> | <span v-click>`git reset HEAD 文件名`</span> |
| <span v-click>修改提交信息</span> | <span v-click>`git commit --amend`</span> |
| <span v-click>撤销提交保留修改</span> | <span v-click>`git reset --soft HEAD~1`</span> |
| <span v-click>彻底回退 ⚠️</span> | <span v-click>`git reset --hard 提交ID`</span> |

</div>

<div>

### .gitignore

```bash
# Python 相关
__pycache__/
*.pyc
.venv/

# 编辑器相关
.vscode/
.idea/

# 环境变量/密钥
.env
*.key
```

<div v-click class="mt-2 p-2 bg-green-500 bg-opacity-10 rounded text-sm">

> 在项目**一开始**就创建 `.gitignore`，避免提交敏感信息

</div>

</div>

</div>

---

# 分支操作

Git 最强大的特性

<div class="grid grid-cols-2 gap-6 mt-2">

<div>

<img src="/image/brance-merge.png" class="h-36 rounded shadow" alt="Git 分支合并示意图" />

```bash {all|1-2|4-5|7-8|10-12|14-15|all}
# 查看所有分支
git branch

# 创建并切换
git switch -c feature-login

# 开发完成后切回主分支
git switch main

# 合并分支
git merge feature-login
git branch -d feature-login

# 分支命名规范
# feature/ fix/ docs/ refactor/
```

</div>

<div>

### 冲突解决

<div v-click>

当两个分支修改了同一位置时产生冲突：

<div class="p-3 bg-gray-500 bg-opacity-10 rounded font-mono text-sm leading-6">
<span class="text-red-400">&lt;&lt;&lt;&lt;&lt;&lt;&lt; HEAD</span><br>
当前分支的内容<br>
<span class="text-yellow-400">=======</span><br>
要合并进来的内容<br>
<span class="text-green-400">&gt;&gt;&gt;&gt;&gt;&gt;&gt; feature-login</span>
</div>

</div>

<div v-click class="mt-3">

**解决步骤**：
1. 打开冲突文件，选择保留哪部分
2. 删除冲突标记符号
3. `git add 冲突文件`
4. `git commit`

</div>

</div>

</div>

---

# 远程仓库

<div class="grid grid-cols-2 gap-6 mt-2">

<div>

### 克隆 & 关联

```bash
# HTTPS 方式克隆
git clone https://github.com/用户名/仓库名.git

# SSH 方式（需先配 SSH Key）
git clone git@github.com:用户名/仓库名.git

# 本地项目关联远程
git remote add origin https://github.com/...
git remote -v
```

</div>

<div>

### 推送与拉取

```bash {all|1-2|4-5|7-8|10-11|all}
# 首次推送（设置上游分支）
git push -u origin main

# 之后直接推送
git push

# 拉取最新代码并合并
git pull

# 只获取不合并（更安全）
git fetch
```

<div v-click class="mt-3 p-2 bg-blue-500 bg-opacity-10 rounded text-sm">

> `git pull` = `git fetch` + `git merge`

</div>

</div>

</div>

---

# 提交规范

Conventional Commits — 业界最常用的提交规范

<div class="grid grid-cols-2 gap-6 mt-2">

<div>

### 格式

```text
<类型>(<可选作用域>): <简短描述>
```

### 常用类型

| 类型 | 含义 | 示例 |
|:---|:---|:---|
| `feat` | 新功能 | `feat: 添加微信登录` |
| `fix` | 修复 | `fix: 修复金额精度丢失` |
| `docs` | 文档 | `docs: 补充部署文档` |
| `refactor` | 重构 | `refactor: 重构支付模块` |
| `test` | 测试 | `test: 添加单元测试` |
| `chore` | 杂务 | `chore: 升级 pytest` |

</div>

<div>

### 好 vs 坏

<div v-click>

**差的提交历史** ❌

```text
修改了一些东西
update
fix bug
111
```

</div>

<div v-click>

**好的提交历史** ✅

```text
feat: 添加用户头像上传功能
fix: 修复登录页 Safari 样式错位
refactor: 提取公共表单验证逻辑
test: 添加注册流程集成测试
```

</div>

</div>

</div>

---

# 分支管理策略

<div class="grid grid-cols-2 gap-6 mt-2">

<div>

### GitHub Flow

适合**小团队** + **持续部署**

<img src="/image/github-flow.png" class="h-28 rounded shadow mt-2" />

<div v-click class="mt-3 text-sm">

1. `main` 永远可部署
2. 从 `main` 创建功能分支
3. 在分支上开发，频繁提交
4. 创建 **Pull Request**
5. Code Review 通过后合并
6. 合并后**立即部署**

</div>

</div>

<div>

### Git Flow

适合**发布周期长** + **多版本维护**

<img src="/image/git-flow.png" class="h-28 rounded shadow mt-2" />

<div v-click class="mt-3 text-sm">

| 分支 | 用途 | 生命周期 |
|:---|:---|:---|
| `main` | 生产代码 | 永久 |
| `develop` | 开发主线 | 永久 |
| `feature/*` | 新功能 | 临时 |
| `release/*` | 发布准备 | 临时 |
| `hotfix/*` | 紧急修复 | 临时 |

</div>

</div>

</div>

---

# 开发流程实战

<div class="grid grid-cols-2 gap-6 mt-2">

<div>

### 个人项目

```bash {all|1-2|4-8|10-11|all}
# 1. 拉取最新
git pull

# 2. 分批提交
git add src/auth/
git commit -m "feat: 添加 JWT 认证中间件"
git add src/models/user.py
git commit -m "feat: User 添加 avatar 字段"

# 3. 推送
git push
```

<div v-click class="mt-2 p-2 bg-green-500 bg-opacity-10 rounded text-sm">

> 每个提交只做一件事，不要攒一堆改动一次提交

</div>

</div>

<div>

### 团队项目

```bash {all|1-3|5-6|8-11|13-14|16-19|all}
# 1. 同步最新代码
git switch main
git pull

# 2. 创建功能分支
git switch -c feature/order-export

# 3. 频繁提交
git add .
git commit -m "feat(order): 导出 CSV"
git commit -m "test(order): 添加单元测试"

# 4. 推送分支
git push -u origin feature/order-export

# 5. PR → Review → 合并 → 清理
git switch main
git pull
git branch -d feature/order-export
```

</div>

</div>

---
layout: center
class: text-center
---

# 总结

<div class="grid grid-cols-3 gap-6 mt-8 text-left">

<div v-click class="p-5 bg-blue-500 bg-opacity-10 rounded-lg border border-blue-500 border-opacity-20">
  <div class="font-bold text-lg mb-3"><carbon:machine-learning-model class="inline mr-1"/> AI 工具</div>
  <div class="text-sm leading-6">
    网页版 → IDE 插件 → AI 原生 IDE → CLI<br>
    门槛递增，能力递增<br>
    根据角色和场景选择
  </div>
</div>

<div v-click class="p-5 bg-green-500 bg-opacity-10 rounded-lg border border-green-500 border-opacity-20">
  <div class="font-bold text-lg mb-3"><carbon:package class="inline mr-1"/> uv 工具</div>
  <div class="text-sm leading-6">
    一个工具替代 pip + venv + pyenv<br>
    Rust 编写，极致速度<br>
    uv init → uv add → uv run
  </div>
</div>

<div v-click class="p-5 bg-orange-500 bg-opacity-10 rounded-lg border border-orange-500 border-opacity-20">
  <div class="font-bold text-lg mb-3"><carbon:logo-github class="inline mr-1"/> Git</div>
  <div class="text-sm leading-6">
    版本控制基础：add → commit → push<br>
    分支管理 + 提交规范<br>
    GitHub Flow / Git Flow
  </div>
</div>

</div>

<div v-click class="mt-8 text-lg opacity-80">
  善用工具，事半功倍
</div>

---
layout: end
---

# 谢谢

<div class="mt-4 text-lg opacity-60">
工具在手，效率无忧
</div>
