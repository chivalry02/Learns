好，这里我会**非常现实、一步不跳、以“你这张卡 + Windows”为前提**，带你把 **ComfyUI 真正跑到“能出第一张图”**。
不是“理论最优”，而是 **新手能成功的方案**。

> 你的环境：
> **AMD RX 5700 + Windows + 学习 ComfyUI + 能出图即可**

---

# 先说清楚一个关键事实（不吓你，但要诚实）

### ⚠️ RX 5700 + Windows 的现实情况

* **不能用 ROCm**（ROCm 仅 Linux，且 5700 支持也不理想）
* **CUDA 不存在**
* 所以 👉 **只能走 DirectML 或 CPU**

👉 **本教程选择：Windows + DirectML（最稳的新手路线）**

性能不快，但：

* ✅ 能出图
* ✅ 能学 ComfyUI
* ✅ 能跑基础流程
* ❌ 不适合高频生产（你现在也不需要）

---

# 最终目标（你照着做就行）

完成后你将能：

* 打开 ComfyUI 页面
* 加载 SD 模型
* 输入 Prompt
* **生成第一张图片**

---

# 一、准备工作（一次性）

## 1️⃣ 安装 Python（非常重要）

### 推荐版本

👉 **Python 3.10.x（不要 3.12）**

### 安装要点

* 官网下载安装包
* **勾选：Add Python to PATH**
* 安装完成后，打开 CMD：

```bat
python --version
```

看到：

```text
Python 3.10.x
```

✅ 通过

---

## 2️⃣ 创建一个工作目录（示例）

比如：

```
D:\AI\ComfyUI
```

后面所有操作都在这里

---

# 二、安装 ComfyUI（程序本体）

## 3️⃣ 下载 ComfyUI

方式一（推荐新手）：**ZIP 方式**

* 打开 ComfyUI 官方 GitHub
* 点击 **Code → Download ZIP**
* 解压到：

```
D:\AI\ComfyUI\
```

解压后你应该看到：

```
ComfyUI\
 ├─ main.py
 ├─ requirements.txt
 ├─ models\
 ├─ comfy\
```

---

# 三、安装 DirectML 版本的 PyTorch（关键步骤）

这是 **AMD + Windows 的核心**

## 4️⃣ 打开命令行（CMD 或 PowerShell）

进入 ComfyUI 目录：

```bat
cd D:\AI\ComfyUI
```

---

## 5️⃣ 创建 Python 虚拟环境（强烈建议）

```bat
python -m venv venv
```

激活它：

```bat
venv\Scripts\activate
```

你会看到前面有 `(venv)`，说明成功。

---

## 6️⃣ 安装 PyTorch（DirectML 版本）

**这一步不要用默认的 PyTorch！**

执行：

```bat
pip install torch-directml
```

等待安装完成。

---

## 7️⃣ 安装 ComfyUI 依赖

```bat
pip install -r requirements.txt
```

如果中途报 warning，先不用慌，只要不报 fatal error。

---

# 四、下载 Stable Diffusion 模型（“脑子”）

## 8️⃣ 下载一个最稳的新手模型

### 强烈推荐（新手 + AMD）：

👉 **SD 1.5（4GB 左右）**

你可以选择：

* `v1-5-pruned.safetensors`
* 或 Civitai 上的任意 SD1.5 基础模型

---

## 9️⃣ 放到正确目录

把下载好的模型文件放到：

```
D:\AI\ComfyUI\models\checkpoints\
```

例如：

```
models/checkpoints/v1-5-pruned.safetensors
```

---

# 五、启动 ComfyUI（第一次）

## 🔟 启动命令（DirectML）

在 `(venv)` 激活状态下，执行：

```bat
python main.py --directml
```

你会看到类似输出：

```text
Running on DirectML
Starting server...
```

最后看到：

```text
Listening on http://127.0.0.1:8188
```

---

## 11️⃣ 打开浏览器

访问：

```
http://127.0.0.1:8188
```

🎉 **ComfyUI 页面出现了！**

---

# 六、最小可用“出图工作流”（新手必跑）

## 12️⃣ 加载官方示例工作流

在 ComfyUI 页面右上角：

* 点击 **Load**
* 选择 `examples/text2image.json`

你会看到一堆节点连好了。

---

## 13️⃣ 修改 3 个地方（就能出图）

### ✅ ① 选择模型

在 **Checkpoint Loader** 节点中：

* 选择你刚才放的 SD 模型

---

### ✅ ② 写 Prompt

在 **CLIP Text Encode (Positive Prompt)** 节点：

```text
a cute cat, anime style, high quality
```

---

### ✅ ③ 降低参数（非常重要，AMD）

在 **KSampler** 节点：

* Steps：**20**
* CFG：**7**
* Width：**512**
* Height：**512**
* Batch size：**1**

---

## 14️⃣ 点击 Queue Prompt

右上角点 **Queue Prompt**

⏳ 等待（可能 30 秒～2 分钟）

---

## 15️⃣ 出图成功 🎉

生成的图片会显示在 **Save Image** 节点中
同时保存在：

```
ComfyUI/output/
```

---

# 七、常见问题（你大概率会遇到）

### ❌ 显存不够 / 报错

* 降低分辨率到 `512x512`
* Steps ≤ 20
* 关闭浏览器其他大页面

---

### ❌ 非常慢

👉 **这是正常的**

* RX 5700 + DirectML 就是偏慢
* 学习阶段 OK

---

# 八、你现在“已经具备的能力”

到这里，你已经可以：

* 理解 ComfyUI 的基本节点
* 跑通 SD 推理
* 正式开始学习：

  * 图 → 视频
  * 故事分镜
  * 工作流拆分

---

# 下一步我可以怎么继续带你？

我非常建议你接下来这样走（一步不陡）：

1️⃣ **拆解 text2image 工作流（每个节点干嘛）**
2️⃣ **学“图 → 视频”的最简单方案（逐帧生成）**
3️⃣ **把“故事”拆成：脚本 → 分镜 → 出图 → 合成**

如果你愿意，下一条你直接说一句：

> **“带我拆第一个 ComfyUI 工作流”**

我就继续往下教你 👌
