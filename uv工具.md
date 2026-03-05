# Python 环境管理工具 uv

## 一、为什么要使用 uv

学 Python 你一定遇到过（或即将遇到）这些头疼的事：

| 问题 | 以前的方案 | 痛点 |
|:------|:------|:------|
| 安装第三方包 | pip | 速度慢，依赖冲突难解决 |
| 隔离不同项目的依赖 | virtualenv / venv | 要手动创建和激活，容易忘 |
| 管理多个 Python 版本 | pyenv / conda | 又多装一个工具，配置复杂 |
| 锁定精确的依赖版本 | pip-tools / pipenv / poetry | 各有各的配置文件，生态分裂 |
| 安装全局 CLI 工具 | pipx | 又双叒叕多装一个工具 |

**uv 一个工具搞定以上全部问题。**

uv 是由 [Astral](https://astral.sh) 团队用 **Rust** 编写的 Python 包管理器和项目管理工具，速度比 pip 快 **10-100 倍**。

### 安装

```powershell
# Windows PowerShell 一键安装（推荐）
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

---

## 二、uv 和 conda 的区别

### 定位不同

| 维度 | conda | uv |
|:------|:------|:------|
| **定位** | 通用包管理器（不限于 Python） | Python 专属项目管理工具 |
| **能装什么** | Python 包 + C/C++ 库 + CUDA + R 包等 | Python 包 |
| **包来源** | conda-forge / Anaconda 仓库 | PyPI（pip 生态） |
| **核心优势** | 跨语言依赖管理，科学计算生态 | 极致速度，现代项目管理 |

### 功能对比

| 功能 | conda | uv | 说明 |
|:------|:------:|:------:|:------|
| 创建虚拟环境 | `conda create -n myenv` | `uv venv` | uv 更快且自动化程度更高 |
| 安装 Python 包 | `conda install numpy` | `uv add numpy` | uv 走 PyPI，包更多更新更快 |
| 管理 Python 版本 | `conda install python=3.12` | `uv python install 3.12` | 都支持 |
| 安装 C/C++ 库 | Yes（如 CUDA、MKL、OpenSSL） | **No** | conda 的独有优势 |
| 安装速度 | 慢（依赖求解经常要几分钟） | **极快**（通常几秒） | uv 用 Rust 编写的求解器 |
| 项目级依赖管理 | `environment.yml`（不精确） | `pyproject.toml` + `uv.lock`（精确锁定） | uv 的依赖锁定更可靠 |
| 环境复现 | `conda env export` 导出可能含平台特定包 | `uv.lock` 跨平台精确复现 | uv 更适合团队协作 |
| 磁盘占用 | 大（Anaconda 完整安装 > 3GB） | 小（uv 本身仅 ~30MB） | conda 环境也比 venv 大很多 |
| 激活环境 | 必须 `conda activate` | `uv run` 自动处理，无需激活 | uv 更便捷 |

### 一句话总结

- **需要 CUDA、C/C++ 库等非 Python 依赖** → 用 conda
- **纯 Python 项目，追求速度和现代工作流** → 用 uv

---

## 三、uv 的基本命令

### 项目管理

```bash
uv init my-project          # 创建新项目
uv add requests             # 添加依赖
uv add --dev pytest         # 添加开发依赖
uv remove requests          # 删除依赖
uv sync                     # 根据 uv.lock 同步安装所有依赖
uv lock                     # 只更新 lock 文件，不安装
uv run python app.py        # 运行脚本
uv run pytest               # 运行测试
```

### Python 版本管理

```bash
uv python install 3.12      # 安装 Python
uv python list               # 查看可用版本
uv python pin 3.12           # 固定项目 Python 版本
```

### pip 兼容命令

如果你习惯 pip 的用法，uv 提供了兼容接口：

```bash
uv pip install requests      # 等同于 pip install requests（但快得多）
uv pip list                  # 查看已安装的包
uv pip show requests         # 查看某个包的详细信息
uv pip freeze                # 导出 requirements.txt 格式
uv pip install -r requirements.txt   # 从 requirements.txt 安装
```

> **注意**：`uv pip` 命令直接操作当前虚拟环境，不会更新 `pyproject.toml` 和 `uv.lock`。推荐优先使用 `uv add` 来管理依赖。

---

## 四、uv 如何管理环境

### 方式一：自动管理（推荐）

使用 `uv init` 创建的项目，虚拟环境是**自动管理**的——`uv run`、`uv add`、`uv sync` 等命令会自动创建和使用 `.venv/`。

```bash
uv init my-project           # 自动创建项目 + .venv
cd my-project
uv add requests              # 自动在 .venv 中安装
uv run python app.py         # 自动使用 .venv 运行，无需手动激活
```

这是最省心的方式：**你不需要关心虚拟环境的创建和激活，uv 全自动处理。**

### 方式二：手动创建

如果你没有用 `uv init`（比如在已有项目中使用 uv）：

```bash
# 创建虚拟环境（默认在 .venv 目录）
uv venv

# 指定 Python 版本创建
uv venv --python 3.12

# 指定目录名
uv venv my-env
```

### 激活虚拟环境

虽然 `uv run` 不需要手动激活，但有时你需要在虚拟环境中交互式地操作：

```bash
# Windows (PowerShell)
.venv\Scripts\activate

# Windows (CMD)
.venv\Scripts\activate.bat

# macOS / Linux
source .venv/bin/activate

# 退出虚拟环境
deactivate
```
