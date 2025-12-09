# GitHub 推送问题完整解决方案总结

## 🔍 问题原因分析

1. **SSH 连接被重置**：网络代理未配置导致 SSH 无法连接 GitHub
2. **SSH 密钥格式验证失败**：旧 RSA 密钥不符合 GitHub 最新验证标准
3. **Git 未配置代理**：Git 操作时未使用系统代理设置
4. **认证凭据问题**：HTTPS 推送缺少 Personal Access Token

---

## 🛠️ 完整解决方案

### **第1步：检测并配置 HTTP 代理**

```bash
# 检查代理设置
env | grep -i proxy
scutil --proxy

# 输出示例：
# http_proxy=http://127.0.0.1:7890
# https_proxy=http://127.0.0.1:7890
```

### **第2步：配置 Git 使用 HTTP 代理**

```bash
git config --global http.proxy http://127.0.0.1:7890
git config --global https.proxy http://127.0.0.1:7890
```

### **第3步：生成 ED25519 SSH 密钥（推荐）**

```bash
# 生成新密钥（替换邮箱地址）
ssh-keygen -t ed25519 -C "your-email@example.com" -f ~/.ssh/id_ed25519 -N ""

# 查看公钥
cat ~/.ssh/id_ed25519.pub
```

### **第4步：配置 SSH 使用代理**

```bash
# 创建 SSH 配置文件
cat > ~/.ssh/config << 'EOF'
Host github.com
    Hostname ssh.github.com
    Port 443
    User git
    IdentityFile ~/.ssh/id_ed25519
    ProxyCommand nc -X connect -x 127.0.0.1:7890 %h %p
EOF

# 添加密钥到 SSH Agent
ssh-add ~/.ssh/id_ed25519
```

### **第5步：配置 Git 使用 SSH 代理**

```bash
git config --global core.sshCommand "ssh -o ProxyCommand='nc -X connect -x 127.0.0.1:7890 %h %p'"
```

### **第6步：添加 SSH 密钥到 GitHub**

1. 访问：https://github.com/settings/keys
2. 点击 "New SSH key"
3. 粘贴上一步的公钥内容：`cat ~/.ssh/id_ed25519.pub | pbcopy`
4. 点击 "Add SSH key"

### **第7步：测试连接**

```bash
# 测试 SSH 认证
ssh -T git@github.com

# 预期输出：
# Hi username! You've successfully authenticated, but GitHub does not provide shell access.
```

### **第8步：推送代码**

```bash
# 首次推送（设置上游分支）
git push -u origin main

# 后续推送
git push
```

---

## 🔧 快速操作脚本（一键解决）

```bash
#!/bin/bash
# GitHub 推送快速配置脚本

# 检测代理并配置 Git
if env | grep -q "http_proxy"; then
    PROXY=$(env | grep http_proxy | cut -d'=' -f2)
    git config --global http.proxy $PROXY
    git config --global https.proxy $PROXY
    echo "✓ Git 代理已配置: $PROXY"
fi

# 配置 Git SSH 代理（假设代理地址）
git config --global core.sshCommand "ssh -o ProxyCommand='nc -X connect -x 127.0.0.1:7890 %h %p'"

# 测试连接
ssh -T git@github.com && echo "✓ SSH 连接成功" || echo "✗ SSH 连接失败"

echo "配置完成！运行: git push -u origin main"
```

---

## 📝 关键配置文件位置

### **~/.gitconfig**

```ini
[http]
    proxy = http://127.0.0.1:7890
[https]
    proxy = http://127.0.0.1:7890
[core]
    sshCommand = ssh -o ProxyCommand='nc -X connect -x 127.0.0.1:7890 %h %p'
[credential]
    helper = osxkeychain
```

### **~/.ssh/config**

```bash
Host github.com
    Hostname ssh.github.com
    Port 443
    User git
    IdentityFile ~/.ssh/id_ed25519
    ProxyCommand nc -X connect -x 127.0.0.1:7890 %h %p
```

---

## 🚀 新项目快速部署流程

```bash
# 1. 克隆或初始化项目
git clone <repo-url>
# 或
git init && git add . && git commit -m "Initial commit"

# 2. 配置远程仓库
git remote add origin git@github.com:username/repo.git

# 3. 首次推送
git push -u origin main
```

---

## ⚠️ 常见错误快速排查

| 错误信息 | 解决方案 |
|---------|---------|
| `Connection reset by peer` | 配置代理（步骤1-2） |
| `Permission denied (publickey)` | 添加 SSH 密钥到 GitHub（步骤6） |
| `Key is invalid` | 使用 ED25519 密钥（步骤3） |
| `Could not read from remote repository` | 配置 Git SSH 代理（步骤5） |
| `terminal prompts disabled` | 配置凭据存储（使用 SSH 密钥） |

---

## 💡 最佳实践

1. **使用 ED25519 密钥**：更安全，GitHub 推荐
2. **全局配置代理**：避免每个项目单独配置
3. **保存配置文件**：重用配置减少重复工作
4. **定期测试连接**：确保配置有效

---

## 📌 一键复制模板

### 完整配置命令（替换邮箱和仓库地址）

```bash
git config --global http.proxy http://127.0.0.1:7890 && \
git config --global https.proxy http://127.0.0.1:7890 && \
git config --global core.sshCommand "ssh -o ProxyCommand='nc -X connect -x 127.0.0.1:7890 %h %p'" && \
ssh-keygen -t ed25519 -C "your-email@example.com" -f ~/.ssh/id_ed25519 -N "" && \
cat ~/.ssh/id_ed25519.pub
```

将上面的公钥添加到 GitHub 后：

```bash
ssh-add ~/.ssh/id_ed25519 && \
git remote add origin git@github.com:username/repo.git && \
git push -u origin main
```

---

## 📄 文件修改历史

- **2025-11-24**: 初始版本 - 解决 HTTP 代理配置、SSH 密钥格式问题和 Git 推送配置
- **问题环境**: macOS, 使用 HTTP 代理 (127.0.0.1:7890)

---

**保存此总结，后续遇到类似问题可直接使用！** 🎯

## 🔗 相关链接

- [GitHub SSH 密钥设置](https://github.com/settings/keys)
- [Git 官方代理配置文档](https://git-scm.com/docs/git-config#Documentation/git-config.txt-httpproxy)
- [SSH 密钥生成指南](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)