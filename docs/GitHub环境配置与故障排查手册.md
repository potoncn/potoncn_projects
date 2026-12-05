# GitHub 环境配置与故障排查手册

> 记录时间：2026-12-05
> 适用机器：Windows（ASUS 主机）
> 背景：本机网络对 `github.com:443` 存在**阶段性阻断**，本文记录已验证可用的完整方案。

---

## 一、本机当前状态

以下配置均已完成并通过实测验证，正常情况下**无需重复操作**。

| 项目 | 配置内容 | 状态 |
| --- | --- | --- |
| SSH 密钥 | `~/.ssh/id_ed25519`（ed25519，无密码短语） | 已生成 |
| SSH 指纹 | `SHA256:mYxzEg5SWBhDuec2+o6HrgoksQYFsLpLSTyBdEgb6HY` | 已入库 GitHub |
| SSH config | `~/.ssh/config`，固定 `github.com` 使用该密钥 | 已配置 |
| git 身份 | `potoncn` / `potoncn@users.noreply.github.com` | 已配置（全局） |
| git 镜像 | `https://ghfast.top`（仅改写 https 地址） | 已配置 |
| GitHub 账号 | `potoncn` | SSH 认证已通过 |
| 系统 hosts | 保持原版，**未做任何修改** | 干净 |

---

## 二、这个网络的特殊之处

诊断结论（多次实测）：

| 通道 | 状态 | 说明 |
| --- | --- | --- |
| `github.com:443`（网页/HTTPS） | ✗ 不稳定 | 端口级阻断，成功率约 40%，时而通时而断 |
| `github.com:22`（SSH） | ✓ **稳定** | 最高优先使用 |
| 镜像 `ghfast.top` | ✓ 稳定 | 下载、clone 可用 |
| `gist.github.com` | ✗ 不通 | 各候选 IP 均被阻断，无解 |
| `api.githubcopilot.com`（连接器） | ✓ 稳定 | 不受阻断影响，但**只读** |

**核心策略**：写操作走 SSH，读操作走镜像或连接器，网页访问只能碰运气等窗口。

> 注意：短时间内高频探测 GitHub 会触发更长时间的封锁。排查时每次只测 3 次、间隔 2 秒即可，不要狂刷。

---

## 三、日常用法

### 1. 推送代码（走 SSH）

```bash
cd 你的项目目录
git add -A
git commit -m "提交说明"
git push
```

前提：remote 必须是 SSH 地址。

```bash
git remote -v                                    # 查看当前 remote
git remote set-url origin git@github.com:用户名/仓库名.git   # 切换成 SSH
```

### 2. 克隆别人的仓库（走镜像，自动生效）

直接使用原地址即可，配置会自动改写为镜像：

```bash
git clone https://github.com/作者/仓库名.git
```

实际请求会变成 `https://ghfast.top/https://github.com/...`，无需手动加前缀。

### 3. 下载单个文件 / Release

需要**手动**加镜像前缀：

```bash
# raw 文件
curl -L -O "https://ghfast.top/https://raw.githubusercontent.com/用户/仓库/分支/路径"

# Release 附件
curl -L -O "https://ghfast.top/https://github.com/用户/仓库/releases/download/标签/文件名"
```

---

## 四、新机器从零配置（5 步）

每台机器的私钥必须独立生成，不能复制别台机器的 `.ssh` 目录。

### 第 1 步：确认已装 Git

```bash
git --version
```

没有则先装 Git for Windows（自带 `ssh` 命令）。

### 第 2 步：生成密钥

```bash
ssh-keygen -t ed25519 -C "备注，比如 公司电脑" -f ~/.ssh/id_ed25519 -N ""
```

`-N ""` 表示不设密码短语（方便自动化，代价是任何能读到你用户目录的人都能用它）。

### 第 3 步：把公钥添加到 GitHub

```bash
cat ~/.ssh/id_ed25519.pub
```

复制输出的**整行**，粘贴到 GitHub：
`Settings → SSH and GPG keys → New SSH key`

### 第 4 步：验证

```bash
ssh -T git@github.com
```

成功标志：

```
Hi 你的用户名! You've successfully authenticated, but GitHub does not provide shell access.
```

### 第 5 步：配置身份与远程

```bash
git config --global user.name "你的用户名"
git config --global user.email "你的用户名@users.noreply.github.com"
```

之后即可正常 `clone` / `push`。

---

## 五、报错对照表

| 报错信息 | 含义 | 怎么处理 |
| --- | --- | --- |
| `Permission denied (publickey)` | 这台机器的公钥还没登记到 GitHub | 回到「第 2、3 步」，生成并添加公钥。**不是网络问题** |
| `Connection timed out` / `Connection refused`（443） | 撞上了阻断窗口 | 改用 SSH 地址；或等网络相位好转 |
| `schannel: server closed abruptly` | TLS 被中途切断（HTTPS 特有的阻断表现） | 改用 SSH |
| `Failed to connect to github.com port 443` | 443 被封 | 改用 SSH |
| `Repository not found` | 仓库名写错，或没权限 | 核对用户名/仓库名；确认是否 Private |
| `Updates were rejected`（历史不一致） | 远程有本地没有的提交 | `git pull --rebase origin main` 后重推 |
| `Resource not accessible by integration`（连接器） | 连接器 token 只有读权限 | 写操作改用 SSH，连接器仅用于读取 |
| `git config` 提示 user.name 未设置 | 提交身份缺失 | 执行「第 5 步」 |

---

## 六、撤销与回滚

### 只撤销镜像配置（保留 SSH）

```bash
git config --global --unset url."https://ghfast.top/https://github.com/".insteadof
git config --global --unset github-accelerator.mirror
```

### 完全撤销 SSH 配置

```bash
rm ~/.ssh/id_ed25519 ~/.ssh/id_ed25519.pub ~/.ssh/config
```

同时去 GitHub 的 `Settings → SSH keys` 里删掉对应的公钥。

> 如果只是想临时关掉镜像，也可以给命令加前缀：`GIT_CONFIG_GLOBAL=/dev/null git push`（忽略全局配置，但也会丢 user 信息）。

---

## 七、速查表

| 我想…… | 命令 |
| --- | --- |
| 验证 SSH 是否正常 | `ssh -T git@github.com` |
| 查看当前 remote | `git remote -v` |
| 切换 remote 到 SSH | `git remote set-url origin git@github.com:用户/仓库.git` |
| 查看镜像配置 | `git config --global --get-regexp insteadof` |
| 测试 GitHub 是否可达 | `curl -sS -o /dev/null -w '%{http_code}' --noproxy '*' --max-time 10 https://github.com` |
| 查看本机公钥 | `cat ~/.ssh/id_ed25519.pub` |
| 查看密钥指纹 | `ssh-keygen -lf ~/.ssh/id_ed25519.pub` |

---

## 八、辅助工具：GitHub 连接器

WorkBuddy 的官方 GitHub 连接器（`github@workbuddy-connector-plugins-official`）走 `https://api.githubcopilot.com/mcp/`，**不受本机 443 阻断影响**。

**能力边界（实测）**：

- ✅ 读：账号信息、仓库内容、文件、分支、提交、PR、Issue
- ❌ 写：建仓库、fork、推送文件 —— 全部返回 `403 Resource not accessible by integration`

原因是它使用 GitHub App 的 integration token，权限被限制为只读（推测与 Copilot 订阅相关）。

**结论**：连接器适合在网页打不开时读取 GitHub 内容；**不能替代 git push**。
