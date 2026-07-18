# Windows 本地代理转发到 Linux 服务器：SSH 反向隧道与 Codex 配置教程

# 1. 前言

本教程解决的问题是：

> Windows 本地已有代理，如何让远程 Linux 服务器中的 `curl`、Git、npm、Codex CLI 和远程 Codex 扩展使用该代理？

本质上需要完成两件事：

1. 通过 SSH 建立一条**反向隧道**，让 Linux 服务器上的一个本地端口连接到 Windows 的代理端口；
2. 在 Linux 服务器中设置 `http_proxy` 和 `https_proxy`，让相关程序使用该端口。

链路如下：

```text
Linux 服务器程序
    ↓
服务器 127.0.0.1:17890
    ↓ SSH 反向隧道
Windows 127.0.0.1:7890
    ↓
Windows 本地代理
    ↓
Internet
```

本教程分为两部分：

- **基础方案**：在 PowerShell 中手动建立反向隧道，再在服务器中临时设置代理变量；
- **进阶方案**：通过 VS Code Remote-SSH 自动建立隧道，并在服务器登录时自动加载代理变量。

基础方案更适合理解原理和排查问题。确认基础方案可用后，再配置进阶方案。

## 1.1 本教程中的演示名称

文中统一使用：

| 项目 | 演示值 |
|---|---|
| Windows 用户名 | `starflow` |
| Linux 用户名 | `user-demo` |
| 服务器名称或地址 | `server-demo` |
| 普通 SSH 别名 | `server-demo` |
| 带反向隧道的 SSH 别名 | `server-demo-proxy` |
| Windows 本地代理端口 | `7890` |
| Linux 服务器反向监听端口 | `17890` |
| 示例项目目录 | `~/code/project` |

本教程固定使用 Windows 本地用户名 `starflow`、Linux 服务器用户名 `user-demo`，并使用 `server-demo` 和 `server-demo-proxy` 作为 SSH 别名；实际使用时只需将 `HostName server-demo` 替换为服务器真实 IP 或域名。

---

# 2. 基础方案：手动建立反向隧道

## 2.1 查看 Windows 本地代理端口

打开本地代理软件，在设置中查找以下字段之一：

- `HTTP Port`
- `Mixed Port`
- `HTTP 代理端口`
- `混合代理端口`

本教程使用：

```text
127.0.0.1:7890
```

必须以本地代理软件中的实际配置为准。

## 2.2 测试 Windows 本地代理

在 Windows PowerShell 中执行：

```powershell
curl.exe -x http://127.0.0.1:7890 `
  -sS `
  --connect-timeout 10 `
  https://api.ipify.org
```

正常情况下会输出代理出口 IP。

如果失败，应先检查：

- 代理软件是否已启动；
- 本地代理端口是否正确；
- 该端口是否支持 HTTP 或 Mixed 代理；
- Windows 防火墙是否拦截连接。

## 2.3 手动建立 SSH 反向隧道

在 PowerShell 中执行：

```powershell
ssh -NT `
  -o ExitOnForwardFailure=yes `
  -R 127.0.0.1:17890:127.0.0.1:7890 `
  user-demo@server-demo
```

参数含义：

```text
-R 127.0.0.1:17890:127.0.0.1:7890
   └────服务器端────┘ └──Windows 端──┘
```

即：

```text
服务器 127.0.0.1:17890
    → SSH 隧道
    → Windows 127.0.0.1:7890
```

该命令没有输出并持续占用窗口是正常现象。保持该 PowerShell 窗口开启。

关闭窗口或按 `Ctrl+C` 后，反向隧道会终止。

---

# 3. 基础方案：在服务器中临时配置代理

另开一个 PowerShell 窗口，登录服务器：

```powershell
ssh user-demo@server-demo
```

## 3.1 验证反向监听端口

在服务器执行：

```bash
ss -lnt | grep ':17890' || echo '17890 is not listening'
```

正常输出类似：

```text
LISTEN 0 128 127.0.0.1:17890 0.0.0.0:*
```

再直接指定代理测试：

```bash
curl -4 -sS \
  --connect-timeout 10 \
  --max-time 20 \
  -x http://127.0.0.1:17890 \
  https://api.ipify.org
echo
```

输出应与 Windows 上测试得到的代理出口 IP 相同。

## 3.2 临时设置代理变量

在服务器执行：

```bash
export http_proxy="http://127.0.0.1:17890"
export https_proxy="$http_proxy"
export HTTP_PROXY="$http_proxy"
export HTTPS_PROXY="$http_proxy"

export no_proxy="localhost,127.0.0.1,::1"
export NO_PROXY="$no_proxy"

unset all_proxy ALL_PROXY
```

这些变量只对当前终端及其启动的子进程生效。

## 3.3 验证代理变量

不再显式使用 `-x`，直接执行：

```bash
curl -4 -sS \
  --connect-timeout 10 \
  --max-time 20 \
  https://api.ipify.org
echo
```

如果仍输出代理出口 IP，说明：

```text
SSH 反向隧道正常
+
服务器代理变量正常
```

此时，支持标准代理环境变量的程序通常可以使用该代理。

---

# 4. 使用已经安装的 Codex CLI

本节假设当前用户已经安装并登录 Codex CLI。

如果尚未安装 Codex、Node.js 或 npm，请先完成第 8 节，然后再回到本节。

## 4.1 临时启用代理

在当前服务器终端执行：

```bash
export http_proxy="http://127.0.0.1:17890"
export https_proxy="$http_proxy"
export HTTP_PROXY="$http_proxy"
export HTTPS_PROXY="$http_proxy"

export no_proxy="localhost,127.0.0.1,::1"
export NO_PROXY="$no_proxy"

unset all_proxy ALL_PROXY
```

测试代理：

```bash
curl -4 -sS \
  --connect-timeout 10 \
  --max-time 20 \
  https://api.ipify.org
echo
```

## 4.2 检查 Codex

```bash
command -v codex
codex --version
```

如果 `command -v codex` 没有输出，请转到第 8 节完成安装。

## 4.3 验证 Codex 联网

进入项目目录：

```bash
cd ~/code/project
```

执行：

```bash
codex exec "Reply with exactly: proxy-ok"
```

成功输出：

```text
proxy-ok
```

说明 Codex CLI、登录凭据和代理连接均正常。

---

# 5. 进阶方案：通过 VS Code 自动建立反向隧道

基础方案验证成功后，可以把 PowerShell 中的 `-R` 参数写入 Windows SSH 配置。以后通过 VS Code Remote-SSH 登录时，SSH 会自动建立反向隧道。

本教程使用 SSH 密钥登录。若尚未配置密钥登录，请先完成第 9 节，再回到本节。

## 5.1 配置 Windows SSH 别名

打开 Windows SSH 配置文件：

```powershell
notepad "$HOME\.ssh\config"
```

写入：

```sshconfig
# 普通 SSH 连接：不建立反向隧道
Host server-demo
    HostName server-demo
    User user-demo
    Port 22

    # 仅使用指定私钥
    IdentityFile C:/Users/starflow/.ssh/id_ed25519
    IdentitiesOnly yes

    # TCP 层保活
    TCPKeepAlive yes

    # 禁止回退到密码等交互式认证
    BatchMode yes


# 代理 SSH 连接：自动建立反向隧道
Host server-demo-proxy
    HostName server-demo
    User user-demo
    Port 22

    # 仅使用指定私钥
    IdentityFile C:/Users/starflow/.ssh/id_ed25519
    IdentitiesOnly yes

    # TCP 层保活
    TCPKeepAlive yes

    # 禁止回退到密码等交互式认证
    BatchMode yes

    # 建立 SSH 反向隧道：
    # Linux 服务器 127.0.0.1:17890
    #     → SSH 隧道
    #     → Windows 本机 127.0.0.1:7890
    RemoteForward 127.0.0.1:17890 127.0.0.1:7890

    # 如果服务器端口 17890 无法监听，则终止本次 SSH 连接
    ExitOnForwardFailure yes

    # 每隔 30 秒发送一次 SSH 保活请求
    ServerAliveInterval 30

    # 连续 3 次无响应后判定连接失效
    ServerAliveCountMax 3
```

实际使用时，将两处：

```sshconfig
HostName server-demo
```

替换为服务器真实 IP 或域名。

普通别名和代理别名的职责是：

```text
server-demo
    → 普通登录
    → 不申请服务器端口 17890

server-demo-proxy
    → 登录服务器
    → 同时申请服务器端口 17890
```

其中：

```sshconfig
RemoteForward 127.0.0.1:17890 127.0.0.1:7890
```

等价于基础方案中的：

```powershell
-R 127.0.0.1:17890:127.0.0.1:7890
```

`ExitOnForwardFailure yes` 表示：如果服务器端口 `17890` 无法建立监听，则终止 SSH 连接，避免出现“SSH 已连接，但代理隧道并未建立”的情况。

## 5.2 测试代理 SSH 别名

在 Windows PowerShell 中执行：

```powershell
ssh server-demo-proxy
```

密钥登录已正确配置时，应直接进入服务器，不要求输入服务器账号密码。

在服务器中检查：

```bash
ss -lnt | grep ':17890' || echo '17890 is not listening'
```

再测试：

```bash
curl -4 -sS \
  --connect-timeout 10 \
  --max-time 20 \
  -x http://127.0.0.1:17890 \
  https://api.ipify.org
echo
```

## 5.3 通过 VS Code Remote-SSH 登录

在 VS Code 中：

1. 安装 Remote-SSH 扩展；
2. 执行 `Remote-SSH: Connect to Host...`；
3. 选择 `server-demo-proxy`；
4. 打开服务器项目目录。

只要这条 VS Code SSH 连接存在，服务器上的：

```text
127.0.0.1:17890
```

就会保持监听。

此时不需要再单独运行：

```powershell
ssh -NT -R ...
```

手动隧道和 VS Code 自动隧道不要同时占用同一个服务器端口，否则会出现：

```text
remote port forwarding failed for listen port 17890
```

同理，当 `server-demo-proxy` 已经维持隧道时，其他需要登录同一服务器的客户端应使用普通别名：

```powershell
ssh server-demo
```

不要再次使用 `server-demo-proxy` 申请同一个 `17890` 端口。

---

# 6. 使用 `proxy_on` 和 `proxy_off` 管理服务器代理

基础方案中，每次打开新终端都需要手动设置代理变量。为了方便长期使用，可以把代理配置封装为以下命令：

```text
proxy_on      启用当前终端的代理
proxy_off     关闭当前终端的代理
proxy_auto    根据反向隧道是否存在，自动决定是否启用代理
proxy_status  查看隧道和代理变量状态
```

这些命令只修改当前 Linux 用户的 Shell 环境，不修改服务器系统级代理，也不影响其他用户。

## 6.1 创建代理管理脚本

在服务器中执行：

```bash
cat > ~/.proxy_env.sh <<'EOF'
PROXY_PORT="17890"
PROXY_URL="http://127.0.0.1:${PROXY_PORT}"

proxy_tunnel_ready() {
    ss -lnt 2>/dev/null |
        grep -qF "127.0.0.1:${PROXY_PORT}"
}

proxy_on() {
    export http_proxy="$PROXY_URL"
    export https_proxy="$PROXY_URL"
    export HTTP_PROXY="$PROXY_URL"
    export HTTPS_PROXY="$PROXY_URL"

    export no_proxy="localhost,127.0.0.1,::1"
    export NO_PROXY="$no_proxy"

    unset all_proxy ALL_PROXY

    echo "Proxy enabled: $PROXY_URL"
}

proxy_off() {
    unset http_proxy https_proxy
    unset HTTP_PROXY HTTPS_PROXY
    unset all_proxy ALL_PROXY
    unset no_proxy NO_PROXY

    echo "Proxy disabled"
}

proxy_auto() {
    if proxy_tunnel_ready; then
        proxy_on >/dev/null
    else
        proxy_off >/dev/null
    fi
}

proxy_status() {
    echo "=== Reverse tunnel ==="
    if proxy_tunnel_ready; then
        echo "127.0.0.1:${PROXY_PORT} is listening"
    else
        echo "127.0.0.1:${PROXY_PORT} is not listening"
    fi

    echo
    echo "=== Proxy variables ==="
    env |
        sort |
        grep -iE '^(http|https|all|no)_proxy=' ||
        echo "No proxy variables"
}
EOF

chmod 600 ~/.proxy_env.sh
bash -n ~/.proxy_env.sh && echo "Proxy script syntax OK"
```

脚本中的：

```bash
PROXY_PORT="17890"
```

应与 SSH 配置中 `RemoteForward` 左侧的服务器监听端口保持一致。

需要注意：`proxy_tunnel_ready` 只检查端口是否正在监听，不证明 Windows 本地代理一定可用。最终仍应通过 `curl` 验证网络。

## 6.2 在当前终端加载脚本

执行：

```bash
source ~/.proxy_env.sh
```

手动启用代理：

```bash
proxy_on
```

查看状态：

```bash
proxy_status
```

测试：

```bash
curl -4 -sS \
  --connect-timeout 10 \
  --max-time 20 \
  https://api.ipify.org
echo
```

临时关闭代理：

```bash
proxy_off
```

关闭后检查：

```bash
env | grep -i proxy || echo "No proxy variables"
```

## 6.3 登录服务器时自动加载

Ubuntu 默认的 `~/.profile` 通常会在 Bash 登录时加载 `~/.bashrc`。可以先检查：

```bash
grep -n 'bashrc' ~/.profile
```

如果能看到 `. "$HOME/.bashrc"` 或类似内容，只需要把代理加载命令写入 `~/.bashrc`，无需再向 `~/.profile` 重复写入。

执行下面的命令，将代理加载代码直接追加到 `~/.bashrc` 文件结尾：

```bash
grep -qxF '[ -f "$HOME/.proxy_env.sh" ] && . "$HOME/.proxy_env.sh" && proxy_auto' ~/.bashrc || \
printf '\n# Personal proxy helpers\n[ -f "$HOME/.proxy_env.sh" ] && . "$HOME/.proxy_env.sh" && proxy_auto\n' >> ~/.bashrc
```

检查文件结尾：

```bash
tail -n 8 ~/.bashrc
```

检查语法：

```bash
bash -n ~/.bashrc && echo ".bashrc syntax OK"
```

这样，每次打开新的交互式服务器会话时：

```text
反向隧道存在
    → proxy_auto 自动启用代理

反向隧道不存在
    → proxy_auto 自动清除代理变量
```

重新连接服务器，或仅更新当前终端：

```bash
source ~/.bashrc
```

`source ~/.bashrc` 只会更新当前终端，不会修改已经启动的 VS Code Server、Remote Extension Host 或 Codex 扩展进程。

如果 VS Code Remote-SSH 在配置脚本之前已经连接，应完全断开并重新连接；必要时执行：

```text
Remote-SSH: Kill VS Code Server on Host...
```

然后重新使用 `server-demo-proxy` 连接。

## 6.4 验证自动化配置

执行：

```bash
proxy_status
```

如果反向隧道已经建立，预期可以看到：

```text
127.0.0.1:17890 is listening
```

以及相关代理变量。最后测试：

```bash
curl -4 -sS \
  --connect-timeout 10 \
  --max-time 20 \
  https://api.ipify.org
echo
```

---

# 7. 日常使用、端口调整与安全说明

## 7.1 日常使用流程

完成进阶配置后，日常使用流程是：

1. 启动 Windows 本地代理软件；
2. 确认本地代理端口仍为 `7890`；
3. 在 VS Code 中通过 `server-demo-proxy` 登录服务器；
4. SSH 自动建立服务器端 `127.0.0.1:17890`；
5. 服务器登录脚本自动设置当前用户的代理环境变量；
6. 直接使用 `curl`、Git、npm、Codex CLI 或运行在远程端的 Codex 扩展。

查看隧道和代理状态：

```bash
proxy_status
```

测试代理连接：

```bash
curl -4 -sS \
  --connect-timeout 10 \
  --max-time 20 \
  https://api.ipify.org
echo
```

临时关闭当前终端的代理：

```bash
proxy_off
```

重新启用：

```bash
proxy_on
```

根据反向隧道状态自动判断：

```bash
proxy_auto
```

## 7.2 端口变化时如何修改

### Windows 本地代理端口变化

例如本地代理端口从 `7890` 改为 `7891`，只修改 Windows SSH 配置右侧：

```sshconfig
RemoteForward 127.0.0.1:17890 127.0.0.1:7891
```

服务器仍然使用 `17890`，无需修改代理脚本。

### 服务器监听端口变化

例如服务器监听端口从 `17890` 改为 `17891`，需要修改两处。

Windows SSH 配置：

```sshconfig
RemoteForward 127.0.0.1:17891 127.0.0.1:7890
```

服务器代理脚本：

```bash
sed -i 's/^PROXY_PORT=.*/PROXY_PORT="17891"/' ~/.proxy_env.sh
```

然后关闭并重新建立 SSH 连接。

## 7.3 安全说明

本方案监听：

```text
127.0.0.1:17890
```

而不是：

```text
0.0.0.0:17890
```

因此反向代理端口只允许服务器本机访问，不会直接暴露给其他主机。

同时应遵守以下原则：

- 不使用 `sudo` 安装个人用户的 Codex；
- 不修改服务器系统级代理；
- `proxy_on` 和 `proxy_off` 只影响当前 Shell 及其后续子进程；
- 私钥只保存在 Windows 本地；
- `auth.json` 只允许当前 Linux 用户读取；
- 不将私钥或 `auth.json` 提交到 Git；
- 关闭负责维持反向隧道的 SSH 连接后，隧道会随之终止。

## 7.4 远程 Codex 扩展的加载时机

本节专门说明：当 Codex 扩展运行在 VS Code Remote-SSH 的远程 Extension Host 中时，它何时获得代理环境变量。

在本教程的 Ubuntu + Bash 场景下，典型启动链路是：

```text
VS Code 使用 server-demo-proxy 建立 SSH 连接
    ↓
RemoteForward 先建立服务器 127.0.0.1:17890
    ↓
VS Code Server 获取远程用户的登录 Shell 环境
    ↓
读取 /etc/profile
    ↓
读取以下第一个存在的用户登录文件：
~/.bash_profile
~/.bash_login
~/.profile
    ↓
Ubuntu 默认 ~/.profile 通常继续加载 ~/.bashrc
    ↓
~/.bashrc 加载 ~/.proxy_env.sh 并执行 proxy_auto
    ↓
VS Code 启动 Remote Extension Host
    ↓
运行在远程端的 Codex 扩展继承代理环境变量
```

因此，代理配置必须在 Remote Extension Host 和 Codex 扩展启动之前就存在。

连接成功后，再在 VS Code 终端中临时执行：

```bash
export HTTP_PROXY=http://127.0.0.1:17890
export HTTPS_PROXY=http://127.0.0.1:17890
```

只会影响当前终端及其后续子进程，不会反向修改已经运行的 Remote Extension Host 和 Codex 扩展。

修改 `~/.bashrc` 后，应：

1. 断开当前 Remote-SSH 连接；
2. 必要时执行 `Remote-SSH: Kill VS Code Server on Host...`；
3. 重新通过 `server-demo-proxy` 登录；
4. 再测试 Codex 扩展。

本节只讨论**运行在远程端的 Codex 扩展**。可以在 VS Code 中执行：

```text
Developer: Show Running Extensions
```

确认 Codex 是否运行在 `SSH: server-demo-proxy` 对应的 Remote Extension Host 中。

---

# 8. Ubuntu 服务器：用户级 npm、Codex 安装与登录教程

本节适用于没有 `sudo` 权限的 Ubuntu 服务器。目标是将 Node.js、npm 和 Codex 全部安装在当前用户目录下，不影响服务器其他用户。

## 8.1 临时启用代理

即使尚未创建 `proxy_on` 等函数，也可以直接执行：

```bash
export http_proxy="http://127.0.0.1:17890"
export https_proxy="$http_proxy"
export HTTP_PROXY="$http_proxy"
export HTTPS_PROXY="$http_proxy"

export no_proxy="localhost,127.0.0.1,::1"
export NO_PROXY="$no_proxy"

unset all_proxy ALL_PROXY
```

验证：

```bash
curl -4 -sS \
  --connect-timeout 10 \
  --max-time 20 \
  https://api.ipify.org
echo
```

## 8.2 安装 nvm

指定 nvm 安装脚本将初始化代码写入 `~/.bashrc`：

```bash
export PROFILE="$HOME/.bashrc"

curl -o- \
  https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.4/install.sh |
  bash

unset PROFILE
```

nvm 默认安装到：

```text
/home/user-demo/.nvm
```

如果安装过程中出现与以下目录相关的错误：

```text
/home/user-demo/.npm-global/lib
```

说明当前用户可能残留了旧的 npm `prefix` 配置。使用 nvm 时，不应继续使用自定义 `.npm-global` 前缀。可以执行：

```bash
npm config delete prefix 2>/dev/null || true

if [ -f "$HOME/.npmrc" ]; then
    sed -i '/^[[:space:]]*prefix[[:space:]]*=/d' "$HOME/.npmrc"
fi

unset NPM_CONFIG_PREFIX
unset PREFIX
```

在当前终端加载 nvm：

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
[ -s "$NVM_DIR/bash_completion" ] && . "$NVM_DIR/bash_completion"
```

验证：

```bash
command -v nvm
nvm --version
```

`command -v nvm` 应输出：

```text
nvm
```

## 8.3 安装用户级 Node.js、npm 和 Codex

安装最新 LTS 版本的 Node.js。npm 会随 Node.js 一并安装：

```bash
nvm install --lts
nvm alias default 'lts/*'
nvm use default
```

检查 Node.js 和 npm：

```bash
command -v node
command -v npm
command -v npx

node --version
npm --version
npm prefix -g
npm root -g
```

正常路径应类似：

```text
/home/user-demo/.nvm/versions/node/vXX.XX.X/bin/node
/home/user-demo/.nvm/versions/node/vXX.XX.X/bin/npm
/home/user-demo/.nvm/versions/node/vXX.XX.X
/home/user-demo/.nvm/versions/node/vXX.XX.X/lib/node_modules
```

这表示 Node.js、npm 以及通过 `npm install -g` 安装的包都位于 `user-demo` 的个人目录中，不会写入 `/usr`，也不会影响其他用户。

安装 Codex CLI：

```bash
npm install -g @openai/codex@latest
hash -r
```

验证：

```bash
command -v codex
codex --version
npm ls -g --depth=0
```

Codex 路径应类似：

```text
/home/user-demo/.nvm/versions/node/vXX.XX.X/bin/codex
```

## 8.4 登录 Codex

### 方式一：直接在服务器运行 Codex 登录

执行：

```bash
codex
```

按照界面提示使用 ChatGPT 账号完成登录。

### 方式二：复制本地 `auth.json`

当远程服务器登录回调不便时，可以先在 Windows 本地登录 Codex，然后将登录文件复制到服务器。

Windows 本地登录后，通常会存在：

```text
C:\Users\starflow\.codex\auth.json
```

先在服务器创建目录：

```bash
mkdir -p ~/.codex
chmod 700 ~/.codex
```

然后在 Windows PowerShell 中复制：

```powershell
scp "$HOME\.codex\auth.json" `
  server-demo:~/.codex/auth.json
```

在服务器设置权限：

```bash
chmod 600 ~/.codex/auth.json
```

`auth.json` 包含登录凭据：

- 不要上传到 Git；
- 不要发送给他人；
- 不要复制到不可信服务器；
- 不要给予其他服务器用户读取权限。

## 8.5 验证 Codex

进入项目目录：

```bash
cd ~/code/project
```

执行：

```bash
codex exec "Reply with exactly: proxy-ok"
```

成功输出：

```text
proxy-ok
```

说明 Node.js、npm、Codex、登录凭据和代理连接均正常。

## 8.6 验证重新登录后仍可使用

重新加载登录 Shell：

```bash
exec bash -l
```

再次检查：

```bash
command -v nvm
command -v node
command -v npm
command -v codex

node --version
npm --version
codex --version
```

若路径仍位于：

```text
~/.nvm/versions/node/
```

说明安装和 Shell 初始化配置正常。

## 8.7 常用维护命令

更新 Codex：

```bash
npm install -g @openai/codex@latest
```

查看用户级全局包：

```bash
npm ls -g --depth=0
```

卸载 Codex：

```bash
npm uninstall -g @openai/codex
```

直接启动 Codex：

```bash
codex
```

## 8.8 最终目录结构

```text
~/.nvm/       Node.js、npm 和用户级全局 npm 包
~/.npm/       npm 缓存和日志
~/.codex/     Codex 配置及登录信息
```

不要随意删除 `~/.codex`，否则可能丢失 Codex 的登录状态和配置。

---

# 9. 配置 SSH 密钥登录

本教程第 5 节的自动连接配置采用 SSH 密钥登录。下面给出完整配置过程。

## 9.1 在 Windows 生成密钥

在 Windows PowerShell 中执行：

```powershell
ssh-keygen -t ed25519 -f "$HOME\.ssh\id_ed25519"
```

会生成：

```text
C:\Users\starflow\.ssh\id_ed25519
C:\Users\starflow\.ssh\id_ed25519.pub
```

其中：

- `id_ed25519` 是私钥，只能保存在 Windows 本地；
- `id_ed25519.pub` 是公钥，可以复制到服务器。

## 9.2 将公钥复制到服务器

在 Windows PowerShell 中执行：

```powershell
scp "$HOME\.ssh\id_ed25519.pub" `
  user-demo@server-demo:~/id_ed25519.pub
```

此步骤通常需要输入一次服务器账号密码。

## 9.3 在服务器授权公钥

登录服务器后执行：

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh

touch ~/.ssh/authorized_keys
cat ~/id_ed25519.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys

rm ~/id_ed25519.pub
```

## 9.4 配置 Windows SSH 别名

在 Windows 的：

```text
C:\Users\starflow\.ssh\config
```

中写入：

```sshconfig
Host server-demo
    HostName server-demo
    User user-demo
    Port 22

    IdentityFile C:/Users/starflow/.ssh/id_ed25519
    IdentitiesOnly yes
```

实际使用时，将：

```sshconfig
HostName server-demo
```

替换为服务器真实 IP 或域名。

## 9.5 验证密钥登录

先不要立即加入 `BatchMode yes`，执行：

```powershell
ssh -v server-demo
```

如果不再要求输入服务器账号密码，说明密钥认证已经生效。

确认密钥登录正常后，再在 SSH 配置中加入：

```sshconfig
BatchMode yes
```

这样可以禁止自动连接回退到密码认证。

> 私钥文件 `id_ed25519` 不能上传到服务器。可以上传的是公钥文件 `id_ed25519.pub`。

---
