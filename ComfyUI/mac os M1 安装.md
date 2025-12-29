好，这里给你一套 **「M1 Mac 专用 · 最稳妥」的 ComfyUI 安装方案**。
目标非常明确：**不折腾、不踩坑，能稳定出图**，适合你这种是来**学习 + 实际产出**的，而不是搞环境炼丹的 👍

> 你的设备：**MacBook Air · M1 · 8GB 内存**
> 结论先给：**能跑、能出图、但要用对方式**

---

# 一句话结论（先安心）

* ✅ **能跑 ComfyUI**
* ✅ **用 Apple Metal（MPS）加速**
* ⚠️ **速度中等偏慢（比 RTX 慢 3–6 倍）**
* ⚠️ **不适合 SDXL / 视频大模型**
* 🎯 **非常适合入门、理解原理、搭流程**

---

# 一、整体思路（为什么这样装最稳）

在 M1 Mac 上，**最稳的组合是：**

```
官方 ComfyUI + 官方 PyTorch (MPS) + Python venv
```

❌ 不用 Conda
❌ 不用 Docker
❌ 不用第三方整合包

> 原因：
>
> * Apple 官方对 **PyTorch + MPS** 支持最好
> * ComfyUI 对 MPS 支持是“被动但稳定的”
> * 少一层封装 = 少一倍问题

---

# 二、安装前准备（只做一次）

## 1️⃣ 确认 macOS 版本

```bash
sw_vers
```

👉 建议：

* macOS **13 Ventura** 或以上
* Apple Silicon（你是 M1，OK）

---

## 2️⃣ 安装 Homebrew（如果你已经有，可跳过）

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

然后：

```bash
brew --version
```

---

## 3️⃣ 安装 Python（**非常关键**）

⚠️ **不要用系统自带 Python**

```bash
brew install python@3.10
```

验证：

```bash
python3.10 --version
# 应该看到 Python 3.10.x
```

> 为什么是 3.10？
>
> * PyTorch + MPS 在 3.10 上最稳
> * ComfyUI 官方测试最多

---

# 三、下载 ComfyUI（官方原版）

```bash
cd ~
git clone https://github.com/comfyanonymous/ComfyUI.git
cd ComfyUI
```

目录结构大概是：

```
ComfyUI/
 ├─ main.py
 ├─ requirements.txt
 ├─ models/
 ├─ comfy/
```

---

# 四、创建 Python 虚拟环境（强烈建议）

```bash
python3.10 -m venv venv
source venv/bin/activate
```

激活成功后，终端前面会看到：

```
(venv) yourname@MacBook-Air ComfyUI %
```

---

# 五、安装 PyTorch（M1 专用 · 核心步骤）

⚠️ **这是最关键的一步**

```bash
pip install --upgrade pip
pip install torch torchvision torchaudio
```

> PyTorch 会自动安装 **Apple MPS 后端**
> 不需要手动指定 CUDA（Mac 没 CUDA）

验证 MPS 是否可用：

```bash
python - <<EOF
import torch
print(torch.backends.mps.is_available())
EOF
```

👉 输出 **True** 才是正确状态
如果是 False，先别往下走（我可以单独帮你排查）

---

# 六、安装 ComfyUI 依赖

```bash
pip install -r requirements.txt
```

⏳ 这一步需要几分钟，很正常

---

# 七、下载 Stable Diffusion 模型（Checkpoint）

## 1️⃣ 模型放哪里？

放到：

```
ComfyUI/models/checkpoints/
```

## 2️⃣ 推荐第一个模型（稳、轻、适合 M1）

👉 **SD 1.5 系列（必须）**

推荐关键词（你去 HuggingFace / civitai 搜）：

* `v1-5-pruned-emaonly.safetensors`
* 或任意 **SD1.5 base**

⚠️ 注意：

* 文件一般 **4GB 左右**
* 后缀是 `.safetensors` 或 `.ckpt`

---

# 八、启动 ComfyUI（第一次）

```bash
python main.py
```

看到类似输出：

```
Running on http://127.0.0.1:8188
Using device: mps
```

🎉 恭喜，你已经成功了 90%

---

# 九、打开网页 & 出第一张图

浏览器打开：

```
http://127.0.0.1:8188
```

### 最简单出图方式：

1. 右键 → **Load → Default → txt2img**
2. 选择你的 checkpoint
3. Prompt 写一句英文，比如：

   ```
   a cute cat, watercolor style
   ```
4. 点击 **Queue Prompt**

第一次出图可能要：

* ⏳ 30 秒 ～ 1 分钟（正常）
* 风扇转起来（正常）

---

# 十、M1 Mac 的「正确使用姿势」

## ⚠️ 必须注意的 5 点

### 1️⃣ 分辨率别太大

* 推荐：`512 × 512`
* 不要一开始就 1024

### 2️⃣ 批量 = 1

* batch size = 1

### 3️⃣ 步数别太高

* 20～28 steps 足够

### 4️⃣ 不要一开始碰：

* SDXL
* AnimateDiff
* 视频扩散模型

### 5️⃣ 内存不够会直接卡死

* 8GB 内存 = 要克制

---

# 十一、你现在能做什么？

用你这台 M1 Mac，你**非常适合**：

* ✅ 学 ComfyUI 节点逻辑
* ✅ 理解 Prompt / Sampler / CFG
* ✅ 搭“故事分镜图流程”
* ✅ 为以后用云 GPU 打基础

❌ 不适合：

* 批量出图
* 长视频生成
* 大模型训练

---

# 十二、下一步我可以怎么继续带你

如果你愿意，我可以**按学习路径继续**：

1️⃣ **ComfyUI 节点全图解（真正看懂）**
2️⃣ **Checkpoint / LoRA / VAE 的关系**
3️⃣ **一套「故事短视频」标准流程图**
4️⃣ **从本地 → 云 GPU 的无痛迁移方案**

你只要告诉我一句：

👉「下一步先学什么？」

我就按你的目标继续往下带你。
