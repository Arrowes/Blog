---
title: DL train：Code, Ideas, Workflow
date: 2022-11-27 16:04:02
tags:
- python
- 深度学习
---
记录了深度学习训练的代码、想法和工作流程。
<!--more-->

# 炼丹经验
## MTN多任务训练
多任务训练主要问题有四类：
1. 数据不一致：不同任务标注不一定同时存在，数据分布和采样比例不同。
    任务均衡采样、mask loss 只计算有标注任务
2. loss scale 不一致：检测、分割、回归 loss 数值范围不同，直接相加会导致某个任务主导。
    loss 权重调节
3. 梯度冲突：不同任务对共享 backbone 的优化方向可能相反，导致一个任务提升、另一个任务下降。
    GradNorm/uncertainty/DWA/PCGrad
4. 任务容量竞争：共享 backbone 容量有限，复杂任务可能占用更多表示能力。
    多阶段训练、冻结/解冻策略、任务私有 neck 或 adapter
    
主流多任务训练合并方法：
### 1.端到端联合训练（联合 Backbone）

这是最标准的做法，两个任务同时输入、同时反向传播。

* **结构设计：** 共享一个 Backbone（如 ResNet/ViT），后面接两个独立的 Head（比如 Head A 负责检测，Head B 负责分割）。
* **训练流程：**
1. 前向传播：图片过 Backbone 提取特征，特征分别输入 Head A 和 Head B，得到 $Loss_A$ 和 $Loss_B$。
2. 损失聚合：$Loss_{total} = w_A \cdot Loss_A + w_B \cdot Loss_B$。
3. 反向传播：根据 $Loss_{total}$ 更新整个网络的参数。

* **难点：** 容易发生梯度冲突和 Loss Scale 不一致。必须引入 **PCGrad（梯度投影消除冲突）** 或 **GradNorm**。

### 2. 分别训练再拼接（多阶段/热启动）
#### 方案 A：预训练 + 微调拼接（最推荐）
1. **任务 A 预训练:**
用任务 A（通常是数据量大、任务更基础的那个，比如分类或自监督）完整训练一个模型，获得一个对图像有强大泛化特征提取能力的 Backbone。

2. **锁定 Backbone，初始化任务 B:**
把这个 Backbone 拿过来，后面拼接上任务 A 的 Head 和任务 B 的 Head。**锁定（Freeze）Backbone 的参数**，只训练任务 B 的 Head，让其适应这个 Backbone 的特征空间。

3. **联合微调（Fine-tuning）:**
**解冻（Unfreeze）整个网络**，以一个**非常小的学习率**（例如平时的 $1/10$），让任务 A 和任务 B 联合训练几个 Epoch。这一步叫**特征对齐**，让 Backbone 微调到同时兼顾两个任务。


#### 方案 B：引入 Adapter / 任务私有 Neck（不改变原模型）

如果无法改动已经分别训练好的任务 A 和任务 B 的 Backbone，你可以通过“加外挂”的方式拼到一起：

* **做法：** 固定住任务 A 的 Backbone。在 Backbone 的不同层后面，挂载轻量级的 **Adapter（适配器模块）** 或者 **任务私有 Neck**（如各自的 FPN）。
* **训练：** 训练时只更新任务 B 的 Head 和这些外挂的 Adapter。这样任务 A 的性能完全不受影响（因为 Backbone 没变），而任务 B 通过 Adapter 强行把任务 A 的特征“扭转”成自己需要的特征。

### GradNorm
Grad norm,- [Gradient Normalization Paper](https://arxiv.org/abs/2210.13438)

在多任务模型中，不同任务的损失函数量级、收敛速度和对共享层参数梯度的影响往往差异巨大。这会导致“任务主导（Task Domination）”现象：某个任务的梯度过大，完全主导了模型权重的更新，导致其他任务学不到东西。

**GradNorm**（由 Chen 等人在 ICML 2018 提出）是解决这一问题的经典算法，核心思想是：**动态调整每个任务的损失权重，使得所有任务在最后一个共享层上产生的梯度大小（Gradient Norm）保持相近，同时强制让训练较慢的任务产生更大的梯度。**

假设模型有 $T$ 个任务，每个任务对应一个动态变化的损失权重 $w_i(t)$，模型的总损失为：

$$L(t) = \sum_{i=1}^{T} w_i(t) L_i(t)$$

GradNorm 并不直接优化总损失来更新 $w_i(t)$，而是专门为 $w_i(t)$ 设计了一个**梯度损失函数（GradNorm Loss）**：

* **当前梯度范数 $G_i(t)$：** 任务 $i$ 在当前步骤对**最后一个共享层**权重 $W$ 的梯度 L2 范数：

$$G_i(t) = \|\nabla_W (w_i(t) L_i(t))\|_2$$


* **平均梯度范数 $\bar{G}(t)$：** 所有任务梯度范数的平均值，作为基准：

$$\bar{G}(t) = \frac{1}{T} \sum_{i=1}^{T} G_i(t)$$


* **相对训练速率 $\tilde{r}_i(t)$：** 衡量任务 $i$ 当前的训练进度。首先计算当前损失与初始损失的比值 $r_i(t) = L_i(t) / L_i(0)$，然后求相对值：

$$\tilde{r}_i(t) = \frac{r_i(t)}{\frac{1}{T}\sum_{j} r_j(t)}$$



如果 $\tilde{r}_i(t) > 1$，说明任务 $i$ 训练得比平均水平慢。
* **目标梯度范数 $G_i^{target}(t)$：** 结合平均梯度和训练速率，计算任务 $i$ 应该达到的理想梯度大小（$\alpha$ 是调节不平衡程度的超参数，通常设为 0.1 到 1.5 之间）：

$$G_i^{target}(t) = \bar{G}(t) \times [\tilde{r}_i(t)]^\alpha$$



最后，构建关于权重 $w_i(t)$ 的损失函数（通常用 L1 损失），并对其进行反向传播来更新 $w_i(t)$：

$$L_{grad}(t) = \sum_{i=1}^{T} |G_i(t) - G_i^{target}(t)|$$


在代码实现中，需要两套优化器：一套用于更新网络模型的参数，另一套专门用于更新任务权重 $w_i$。

1. **前向传播：** 将数据输入网络，得到每个任务的预测结果，计算各任务的初始损失 $L_i(0)$（仅在第一步计算并保存）和当前步骤的损失 $L_i(t)$。
2. **计算梯度范数：** 取出网络中“最后一个共享层”的参数。分别计算每个 $w_i L_i$ 对该层参数的梯度，并求其 L2 范数，得到 $G_i(t)$。
3. **计算 GradNorm 目标：** 根据公式计算当前任务的相对训练速率，并得出目标梯度范数 $G_i^{target}(t)$。注意，在计算目标值时，需要将其从计算图中分离（Detach），因为它不参与反向传播。
4. **更新任务权重 $w_i$：** 计算 $L_{grad}(t)$，对其进行反向传播，使用专门的优化器更新 $w_i$。更新后通常需要将 $w_i$ 重新归一化，使其总和为 $T$。
5. **更新网络参数：** 将更新后的 $w_i$ 与 $L_i$ 相乘求和得到总损失，进行常规的反向传播，更新整个网络的模型参数。

```python
import torch
import torch.nn as nn
import torch.optim as optim

# 假设共有 2 个任务
num_tasks = 2
alpha = 1.5

# 1. 定义任务权重（需要梯度），并将其放入专门的优化器
weights = nn.Parameter(torch.ones(num_tasks))
optimizer_weights = optim.Adam([weights], lr=0.01)

# 定义网络优化器（假设 model 是你的多任务模型）
optimizer_model = optim.Adam(model.parameters(), lr=0.001)

# 记录初始 loss
initial_task_losses = None

for batch in dataloader:
    # 模拟前向传播和计算每个任务的 loss
    task_losses = model(batch) # 返回一个包含 2 个 loss 的张量
    
    if initial_task_losses is None:
        initial_task_losses = task_losses.detach()
    
    # 获取最后一个共享层（假设是 model.shared_layer.weight）
    shared_layer = model.shared_layer.weight
    
    # 2. 计算当前每个任务对共享层的梯度范数
    norms = []
    for i in range(num_tasks):
        # retain_graph=True 因为我们还需要对整体 loss 进行一次 backward
        grad = torch.autograd.grad(weights[i] * task_losses[i], shared_layer, retain_graph=True)[0]
        norms.append(torch.norm(grad, 2))
    norms = torch.stack(norms)
    
    # 3. 计算 GradNorm 的 Target
    with torch.no_grad():
        mean_norm = norms.mean()
        loss_ratio = task_losses / initial_task_losses
        inverse_train_rate = loss_ratio / loss_ratio.mean()
        target_norms = mean_norm * (inverse_train_rate ** alpha)
    
    # 4. 计算 GradNorm Loss 并更新 weights
    loss_grad = torch.nn.functional.l1_loss(norms, target_norms)
    # 普通训练求导是为了更新网络模型参数，但这里的求导只针对任务权重
    optimizer_weights.zero_grad()
    loss_grad.backward()
    # 用专门的优化器更新 weights
    optimizer_weights.step()
    
    # 重新归一化 weights，保证权重之和为 num_tasks
    with torch.no_grad():
        normalize_coeff = num_tasks / weights.sum()
        weights.data = weights.data * normalize_coeff
    
    # 5. 常规更新网络模型参数
    total_loss = torch.sum(weights * task_losses)
    
    optimizer_model.zero_grad()
    total_loss.backward()
    optimizer_model.step()

```

* **优点：** 完全自动化，无需人工猜测不同任务的损失量级差异。它不仅平衡了不同任务的量级，还通过引入训练速率，动态地给予“学习困难”的任务更多关注。
* **缺点：** 计算开销大。为了计算 $G_i(t)$，每个任务都需要单独对共享层进行一次反向传播操作。如果任务数量极多，训练时间会显著增加。通过复用同一次前向传播的计算图，强行进行了 $T$（任务数）次局部的反向求导，外加最后 1 次全局的反向传播。 这意味着如果你的模型有 5 个任务，虽然前向传播还是 1 次，但反向传播的工作量直接变成了原来的 6 倍。此外，超参数 $\alpha$ 以及“最后一个共享层”的选择仍然需要一定的实验调优。

### Uncertainty Loss
在多任务学习（Multi-Task Learning, MTL）中，Uncertainty Loss（基于不确定性的损失权重分配）是另一种极其经典的动态权重平衡算法。与 GradNorm（强行拉平梯度大小）不同，Uncertainty Loss 走的是一条**贝叶斯概率**的优雅路线。

简单来说，它的核心思想是：**如果一个任务自带的“噪音”很大、不确定性很高（太难了或者数据太脏），模型就应该降低对它的信任度（赋予较小的权重）；反之，对于确定性高的简单任务，就给予更大的权重。**

在机器学习中，不确定性主要分几种。这里用到的是**同方差不确定性**，通俗理解就是“任务级别的固有难度或噪音”。
如果直接把多任务加起来训练，如带有高噪音的“深度预测”任务产生的杂乱梯度，就会干扰模型学习简单的分割等任务。

Uncertainty Loss 通过让模型**自己学习**每个任务的不确定性（用方差 $\sigma^2$ 表示），来动态调整权重。

对于有 $T$ 个任务的模型，假设任务 $i$ 的原始损失为 $L_i$，模型会为每个任务额外学习一个可训练的参数 $\sigma_i$。总的 Uncertainty Loss 公式如下：

$$L_{total} = \sum_{i=1}^{T} \left( \frac{1}{2\sigma_i^2} L_i + \log \sigma_i \right)$$

* **前半部分（$\frac{1}{2\sigma_i^2} L_i$）：权重惩罚。**
$\frac{1}{2\sigma_i^2}$ 就相当于任务 $i$ 的权重 $w_i$。如果任务 $i$ 的 Loss 很大（任务很难），为了让总 $L_{total}$ 降下来，模型会倾向于把 $\sigma_i$ 变得**很大**。$\sigma_i$ 变大，权重就变小了，相当于模型在说：“这个任务太难/太吵了，我不想学了，把它权重降下来吧。”
* **后半部分（$\log \sigma_i$）：正则化约束。**
如果只有前半部分，模型会耍小聪明，把所有任务的 $\sigma_i$ 都无限放大，这样总 Loss 就变成 0 了。为了防止这种作弊，加入了 $\log \sigma_i$。当你把 $\sigma_i$ 变大时，$\log \sigma_i$ 也会变大，从而对模型进行惩罚。

工业界标准的做法是定义对数方差：$s_i = \log(\sigma_i^2)$。此时损失函数可以等价转换为没有除法和对数惩罚的稳定形态：

$$L_{total} = \sum_{i=1}^{T} \left( \exp(-s_i) \cdot L_i + \frac{1}{2} s_i \right)$$

```python
import torch
import torch.nn as nn

# 假设有 2 个任务，初始化对数方差 s_i 为 0
# 必须设置 requires_grad=True，让优化器去更新它
log_vars = nn.Parameter(torch.zeros(2, requires_grad=True)) 

# 在前向传播计算出 task1_loss 和 task2_loss 后
loss_1 = torch.exp(-log_vars[0]) * task1_loss + 0.5 * log_vars[0]
loss_2 = torch.exp(-log_vars[1]) * task2_loss + 0.5 * log_vars[1]

total_loss = loss_1 + loss_2
# 然后直接 total_loss.backward() 即可
```

| 对比维度 | Uncertainty Loss (Kendall et al.) | GradNorm (Chen et al.) |
| --- | --- | --- |
| **理论基础** | 贝叶斯概率，同方差不确定性 | 梯度范数，相对训练速率 |
| **计算开销** | **极小**（只需多加几个标量参数参与一次常规的反向传播） | **极大**（每个任务都需要对共享层单独求导一次） |
| **干预逻辑** | **随遇而安：** 难的任务就降低权重，防止它捣乱。 | **劫富济贫：** 难的任务就加大权重，强迫它跟上进度。 |
| **适用场景** | 任务之间难度差异大、有些任务天生带噪音（如深度估计、特征回归）。 | 任务之间理应齐头并进，但因为量级问题导致某些任务被忽视。 |

## 自动混合精度训练：autocast、GradScaler 与 AmpOptimWrapper

AMP（Automatic Mixed Precision，自动混合精度）让不同运算使用合适的精度，在兼顾数值稳定性的同时，提高训练速度并减少部分显存开销。实际收益取决于硬件、模型和算子，并不意味着显存占用一定减半。

### FP32、FP16 与 BF16 对比

| 特性 | FP32（单精度） | FP16（半精度） | BF16（bfloat16） |
| --- | --- | --- | --- |
| 总位数 | 32 bit | 16 bit | 16 bit |
| 符号位（Sign） | 1 bit | 1 bit | 1 bit |
| 指数位（Exponent） | 8 bit | 5 bit | 8 bit |
| 尾数字段（Mantissa） | 23 bit | 10 bit | 7 bit |
| 最大有限正数 | ≈ 3.403 × 10<sup>38</sup> | 65,504 | ≈ 3.390 × 10<sup>38</sup> |
| 最小正正规数 | ≈ 1.18 × 10<sup>−38</sup> | ≈ 6.10 × 10<sup>−5</sup> | ≈ 1.18 × 10<sup>−38</sup> |
| 有效十进制精度 | 约 7 位 | 约 3–4 位 | 约 2–3 位 |

BF16 的指数位与 FP32 一样多，正规数的指数范围相同。BF16 的尾数位比 FP16 少，因此在相同量级下可表示的数更稀疏。[Google Cloud 的浮点格式说明](https://cloud.google.com/blog/products/ai-machine-learning/bfloat16-the-secret-to-high-performance-on-cloud-tpus)

| 工具 | 所属框架 | 主要职责 |
| --- | --- | --- |
| `torch.autocast` | PyTorch | 在指定区域内，按算子规则选择计算精度 |
| `torch.amp.GradScaler` | PyTorch | 缩放 loss 和梯度，减少 FP16 反向传播中的梯度下溢 |
| `AmpOptimWrapper` | MMEngine | 封装混合精度上下文、梯度缩放和优化器更新流程 |

**autocast 与 GradScaler 相互独立，需要分别启用；使用标准 MMEngine 训练流程时，AmpOptimWrapper 会统一管理两者。**

### autocast：自动选择运算精度，loss 也适用

```python
with torch.autocast(device_type="cuda", dtype=torch.float16):
    output = model(x)
    loss = loss_fn(output, target)
```

`autocast` 根据具体算子决定精度，而不是根据变量名或者“这一层是不是 loss”决定。在 CUDA FP16 autocast 中，矩阵乘法、卷积等通常使用 FP16，`cross_entropy`、`mse_loss` 等算子按规则使用 FP32。因此，`output` 可以是 FP16，而 `loss` 是 FP32。

自定义 loss 的精度取决于内部算子、输入类型及显式指定的 dtype，不能认为所有 loss 都会自动转换为 FP32。可用 `output.dtype`、`loss.dtype` 检查张量类型，但它们不能代表整个计算过程的精度。

通常保留模型参数为 FP32，不需要手动调用 `model.half()` 或 `x.half()`。autocast 主要包住前向传播和 loss 计算，反向传播放在上下文外；反向算子的精度跟随对应的前向运算。

如果某段自定义 loss 必须使用 FP32，可局部关闭 autocast，并显式转换浮点输入：

```python
with torch.autocast("cuda", dtype=torch.float16):
    output = model(x)
    with torch.autocast("cuda", enabled=False):
        loss = custom_loss(output.float(), target)
```

这里假设 `target` 已具有损失函数要求的类型；分类标签通常保持整数，浮点目标则按需要转换。关闭 autocast 本身不会自动把已有的 FP16 张量转换为 FP32。

算子规则参考：[PyTorch AMP 文档](https://docs.pytorch.org/docs/stable/amp.html)。

### GradScaler：为什么先放大 loss，再还原梯度

FP16 的数值范围有限，反向传播中的小梯度可能下溢为 0，导致对应参数丢失学习信号。GradScaler 先将 loss 乘以缩放系数，再进行反向传播；根据链式法则，梯度也被放大相同倍数。更新参数前再除以该系数，理想情况下保持原本的更新幅度，不等于调大学习率。

例如，假设某个中间梯度为 `1e-8`，在 FP16 中可能舍入为 0；若 loss 先乘以 `65536`，对应梯度的理论值变为约 `6.55e-4`，更容易被表示。常见 AMP 设置中的参数及其累积梯度保持 FP32，使最终还原的小梯度可以被保存；实际效果仍受整个计算过程的舍入误差影响。

动态缩放的过程：

1. `scaler.scale(loss).backward()`：先放大 loss，再执行反向传播。
2. `scaler.step(optimizer)`：还原该优化器管理的梯度，检查 `inf` / `NaN`；正常时调用 `optimizer.step()`，异常时跳过这次更新。
3. `scaler.update()`：出现溢出时降低缩放系数，连续若干步正常后可增大系数。

**即使最终 loss 是 FP32，反向传播仍可能经过 FP16 运算，所以依然可能需要 GradScaler。** 它也不是解决所有 NaN 的通用办法：数据异常、loss 本身不稳定、模型不适合 FP16 等问题仍需单独排查。

### PyTorch 常用训练写法

以下假设 `model` 已在 CUDA 上，且已定义 `loader`、`loss_fn` 和 `optimizer`。使用当前推荐的 `torch.amp.GradScaler` 接口，旧项目中可能看到 `torch.cuda.amp.GradScaler`。

```python
import torch

# 在训练循环外创建一次，保留动态缩放状态
scaler = torch.amp.GradScaler("cuda")

for x, target in loader:
    x = x.to("cuda")
    target = target.to("cuda")
    optimizer.zero_grad(set_to_none=True)

    # 前向传播和 loss 计算
    with torch.autocast("cuda", dtype=torch.float16):
        output = model(x)
        loss = loss_fn(output, target)

    # 反向传播在 autocast 上下文外
    scaler.scale(loss).backward()

    # 如果需要梯度裁剪，必须先还原梯度
    scaler.unscale_(optimizer)
    torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)

    scaler.step(optimizer)
    scaler.update()
```

不需要梯度裁剪时，删除 `unscale_` 和 `clip_grad_norm_` 两行即可，`scaler.step()` 会负责还原梯度。不要再额外调用一次 `optimizer.step()`，否则可能重复更新参数。梯度累积时，应在一次累积完成后再还原、裁剪和更新；累积期间保持缩放系数不变。

| 场景 | autocast | GradScaler |
| --- | --- | --- |
| FP16 混合精度训练 | 使用 | 通常使用 |
| BF16 混合精度训练 | 使用 | 通常不需要 |
| 混合精度推理 | 使用 | 不需要，没有反向传播 |

BF16 的指数范围与 FP32 相同，通常不需要通过梯度缩放防止下溢，但有效精度仍低于 FP32。以上示例使用 FP16；选择 BF16 时还需要硬件和算子支持。

训练、梯度裁剪和累积示例参考：[PyTorch AMP examples](https://docs.pytorch.org/docs/stable/notes/amp_examples.html)。

### MMEngine：使用 AmpOptimWrapper

`AmpOptimWrapper` 是 `OptimWrapper` 的子类，内部仍使用 AdamW、SGD 等优化器，只是额外接管混合精度训练流程。它适用于基于 MMEngine 的训练框架，例如 MMDetection 3.x；旧版 MMDetection 2.x 的 MMCV Runner / FP16 Hook 配置不能直接照搬。

```python
optim_wrapper = dict(
    type='AmpOptimWrapper',
    dtype='float16',
    loss_scale='dynamic',
    optimizer=dict(type='AdamW', lr=1e-4, weight_decay=0.01),
    clip_grad=dict(max_norm=1.0, norm_type=2),
)
```

`dtype` 控制 autocast 的低精度类型；`loss_scale='dynamic'` 是默认设置，使用动态梯度缩放；`clip_grad` 是可选的梯度裁剪配置。继承已有配置时，应核对合并后的优化器字段，避免把不同优化器不兼容的参数混在一起。

标准 MMEngine `BaseModel.train_step` 会通过包装器开启上下文并更新参数，通常不用再手动创建 GradScaler。自己编写循环时，假设 `optim_wrapper` 已经是构建好的包装器对象，可写成：

```python
with optim_wrapper.optim_context(model):
    output = model(x)
    loss = loss_fn(output, target)

optim_wrapper.update_params(loss)
```

`optim_context()` 开启 autocast 上下文；`update_params()` 管理反向传播、参数更新和梯度清理，也支持配置梯度累积。不要在外面再套一套手动 scaler 更新流程。

注意版本差异：MMEngine 0.10.7 的实现即使指定 `dtype='bfloat16'`，也不会仅凭 dtype 自动禁用 GradScaler；不能把原生 PyTorch 中“BF16 通常不需要 scaler”的用法直接当成包装器的自动行为。实际行为以项目安装版本为准。

参考：[AmpOptimWrapper API](https://mmengine.readthedocs.io/en/stable/api/generated/mmengine.optim.AmpOptimWrapper.html)、[实现源码](https://mmengine.readthedocs.io/en/v0.10.7/_modules/mmengine/optim/optimizer/amp_optimizer_wrapper.html)、[优化器包装器教程](https://mmengine.readthedocs.io/en/stable/tutorials/optim_wrapper.html)。

## 模型权重和偏置初始化
优秀的初始化策略是模型稳定且快速收敛的基石。在现代卷积神经网络（如 3D BEV 感知、目标检测）中，初始化通常分为两部分：针对隐藏层权重（Weight）**的 Kaiming 初始化，以及针对**输出层偏置（Bias）的稀疏类先验初始化。

### 隐藏层权重：Kaiming (He) 初始化

**核心目标：** 解决深层网络中 ReLU 激活函数带来的方差衰减问题，防止梯度消失或爆炸。

早期的 Xavier (Glorot) 初始化假设激活函数是线性且关于原点对称的（如 Tanh）。但现代网络广泛使用 **ReLU** 激活函数：

$$f(x) = \max(0, x)$$

由于 ReLU 会将所有负数截断为 0，这会导致每经过一层网络，激活值的方差就会**减半**。如果不加干预，在极深的网络中，前向传播的信号会迅速衰减到 0，导致反向传播时梯度消失。

Kaiming 初始化（何恺明等人提出）通过在方差计算中引入系数 `2`，完美补偿了 ReLU 丢失的一半方差，使得网络每一层的输入和输出方差保持一致。

权重 $W$ 的采样分布分为两种：

* **正态分布 (Normal):** 均值为 0，方差为 $\frac{2}{n_{in}}$

$$W \sim \mathcal{N}(0, \frac{2}{n_{in}})$$


* **均匀分布 (Uniform):**

$$W \sim \mathcal{U}\left(-\sqrt{\frac{6}{n_{in}}}, \sqrt{\frac{6}{n_{in}}}\right)$$



*(注：$n_{in}$ 为该层神经元的输入连接数/通道数)*

* **适配激活函数：** ReLU, Leaky ReLU, PReLU 等非对称激活函数。
* **应用位置：** 卷积层（Conv2d/Conv3d）、全连接层（Linear）的 **Weight（权重）**。

### 输出层偏置：稀疏类先验偏置 (Prior Bias)

**核心目标：** 解决目标检测/BEV网格中极度不平衡的正负样本比例问题，防止训练初期 Loss 爆炸。

**-4.59 和 -2.19**

在 3D BEV 泊车网格中，绝大多数区域是空地（背景），障碍物（正样本）极其稀疏。如果使用默认的 0 初始化，最后一层 Logits 经过 Sigmoid 激活后，所有格点的初始预测概率都会是 **50%**，这会产生海量的误检（False Positives），导致初始 Loss 极高，破坏初期梯度方向。

该策略源自 **Focal Loss (RetinaNet)**，通过强制设定初始偏置，让模型在第一次前向传播时，输出的概率直接契合真实的物理分布先验。

设 $p$ 为我们期望的初始正样本先验概率。Logits 输出 $b$ 经过 Sigmoid 映射后的概率公式为：


$$p = \frac{1}{1 + e^{-b}}$$

解方程求偏置 $b$：


$$1 + e^{-b} = \frac{1}{p}$$

$$e^{-b} = \frac{1-p}{p}$$

$$b = -\ln\left(\frac{1-p}{p}\right)$$

| 目标类别 | 稀疏度假设 ($p$) | 偏置值 ($b$) 计算 | 配置文件中的设定值 |
| --- | --- | --- | --- |
| **车辆/行人 (极稀疏)** | 1% ($0.01$) | $-\ln(99) \approx -4.595$ | **-4.59** |
| **锥桶/关键点 (中等稀疏)** | 10% ($0.1$) | $-\ln(9) \approx -2.197$ | **-2.19** |

* **应用位置：** 网络最后的分类头（Classification Head）的 **Bias（偏置）**。
* **业务场景：** 3D 目标检测、BEV 占据栅格网络（Occupancy）、语义分割中极度不平衡的类别预测。

---

在一个标准的感知模型架构中，这两种初始化策略通常是**协同工作**的：

1. **骨干网/颈部网络 (Backbone/Neck):** 负责特征提取，使用 **Kaiming 初始化**处理权重，确保特征在经过几十层卷积和 ReLU 后依然保持良好的方差和梯度流动。
2. **检测头最后输出层 (Detection Head):** 负责最终分类，使用 **先验偏置 (-4.59)** 覆盖默认的 Bias，确保第一步输出的概率空间符合物理世界的稀疏规律，稳住训练的起步阶段。

## 小目标检测
**小目标检测**：小目标检测效果不好主要原因为小目标尺寸问题。
以网络的输入608×608为例，yolov5中下采样使用了5次，因此最后的特征图大小是19×19，38×38，76×76。三个特征图中，最大的76×76负责检测小目标，而对应到608×608上，每格特征图的感受野是608/76=8×8大小。即如果原始图像中目标的宽或高小于8像素，网络很难学习到目标的特征信息。
另外很多图像分辨率很大，如果简单的进行下采样，下采样的倍数太大，容易丢失数据信息。但是倍数太小，网络前向传播需要在内存中保存大量的特征图，极大耗尽GPU资源,很容易发生显存爆炸，无法正常的训练及推理。
这种情况可以使用**分割**的方式，将大图先分割成小图，再对每个小图检测，不过这样方式有优点也有缺点： 
> 优点：准确性 分割后的小图，再输入目标检测网络中，对于最小目标像素的下限会大大降低。
比如分割成608×608大小，送入输入图像大小608×608的网络中，按照上面的计算方式，原始图片上，长宽大于8个像素的小目标都可以学习到特征。
缺点：增加计算量 比如原本1920×1080的图像，如果使用直接大图检测的方式，一次即可检测完。但采用分割的方式，切分成4张912×608大小的图像，再进行N次检测，会大大增加检测时间。
[YOLOV5 模型和代码修改——针对小目标识别-CSDN博客](https://blog.csdn.net/weixin_56184890/article/details/119840555)

此外，也可以增加一个小目标检测层：[增加小目标检测层-CSDN博客](https://blog.csdn.net/m0_70388905/article/details/125392908)

## ImageNet 预训练
ImageNet预训练是指在大型图像数据集ImageNet上先训练好一个深度学习模型，然后将其用于其他图像任务的迁移学习。
ImageNet数据集：https://image-net.org/ , 包含超过1400万张标注图像，涵盖约1000个类别，是计算机视觉领域最广泛使用的图像分类数据集之一。
在ImageNet上训练模型可以让其学习到通用的图像特征（如边缘、纹理、形状等），这些特征在很多其他任务中也很有用。
迁移学习：将预训练模型的参数（尤其是底层卷积层）迁移到新任务中，比如医学图像分类、工业检测等:
1. Frozen（冻结）策略：只使用预训练模型的底层参数，不更新它们，只训练新任务的高层参数。
2. Fine-tuning（微调）策略：在新任务中继续训练整个模型或部分层，使其更适应当前任务的数据分布。

+ 节省计算资源：从零开始训练一个深度神经网络需要大量数据和算力，预训练可以显著降低成本。
+ 提升性能：在数据量有限的任务中，预训练模型能提供更好的初始参数，从而提高最终模型的准确率。
+ 通用性强：ImageNet涵盖类别广泛，训练出的模型具有良好的泛化能力。

## 其他
使用云服务器快速训练（收费）：[AutoDL算力云 | 弹性、好用、省钱](https://www.autodl.com/home)
[AutoDL帮助文档-GPU选型](https://www.autodl.com/docs/gpu/)

+ **数据集**：输入图像的大小要求必须是32的倍数；
+ Resize保持原始图像比例调整大小更安全；
+ 标注时标注框的设计影响精度

+ **配置**：mosic有时没用可删；删卷积层可减少计算量；若显存不足需要调小batchsize或数据集分辨率；可以从小模型中学到的权重开始，对更大模型进行训练
    + 大的batch_size往往建议可以相应取大点learning_rate, 因为梯度震荡小，大learning_rate可以加速收敛过程，也可以防止陷入到局部最小值，而小batch_size用小learning_rate迭代，防止错过最优点，一直上下震荡没法收敛
    + 参数调优过程一般要反复多次进行`微调<—>训练<—>测试`，最终得出符合需求/较优的HyperPara，应用在项目中	`data/hyps/hyp.finetune.yaml`

# 数据
## 数据集
> [Kaggle数据集](https://www.kaggle.com/datasets)
[格物钛数据集](https://gas.graviti.cn/open-datasets)
[Roboflow数据集](https://universe.roboflow.com/roboflow-100)
[IEEE DataPort](https://ieee-dataport.org/datasets)

标注工具：[Roboflow](https://app.roboflow.com/395841716-qq-com)

### CVAT
```py
git clone https://github.com/cvat-ai/cvat
# 在docker-compose.yml配置端口号   traefik:   - 5000:8080 - 5001:8090
# 改数据目录  cvat_server:   volumes: - cvat_data:/home/django/data
# 配置IP
export CVAT_HOST=FQDN_or_YOUR-IP-ADDRESS
# 启动
docker compose up -d
# 添加用户
docker exec -it cvat_server bash -ic 'python3 ~/manage.py createsuperuser'
# 改数据目录
docker run --name cvat-server -v /my/cvat_data_dir:/home/django/data -d cvat/server
# 关闭
docker compose down
```
### webdataset
WebDataset 是一种基于 TAR 文件的高效数据集存储与加载方式，专为深度学习任务设计，能够将大规模图像、音频、视频等数据以分片形式流式传输到训练管道中，从而显著提升 I/O 性能。
`import webdataset as wds`
将数据打包成 TAR 分片文件（每个分片包含图像、标签等）。
使用 WebDataset 库读取这些分片。
配合 torch.utils.data.DataLoader 进行批量加载和训练。

### 其他
开源驾驶员行为数据集：[StateFarm-distracted-driver-detection](https://www.kaggle.com/c/state-farm-distracted-driver-detection/data)

数据增强：抖动模糊；三种不同的数据增强方法合成三通道；针对红外图像优化
扩大数据集：旋转 偏移（首先要保证原始数据量够）；混合数据集——彩色+红外
各集种类分配不均，测试集要用不同的人

[红外图像通道扩展特征增强算法](https://blog.csdn.net/Arrowes/article/details/130020241?spm=1001.2014.3001.5501)
[Guided image filtering 引导滤波算法实现图像细节增强](https://blog.csdn.net/Arrowes/article/details/130020426?spm=1001.2014.3001.5501)

---

# MMDetection
## 基本概念和环境搭建
[MMDetection](https://mmdetection.readthedocs.io/zh-cn/latest/) 由 7 个主要部分组成，apis、structures、datasets、models、engine、evaluation 和 visualization。
+ apis 为模型推理提供高级 API。
+ structures 提供 bbox、mask 和 DetDataSample 等数据结构。
+ datasets 支持用于目标检测、实例分割和全景分割的各种数据集。
  + transforms 包含各种数据增强变换。
  + samplers 定义了不同的数据加载器采样策略。
+ models 是检测器最重要的部分，包含检测器的不同组件。
  + detectors 定义所有检测模型类。
  + data_preprocessors 用于预处理模型的输入数据。
  + backbones 包含各种骨干网络。
  + necks 包含各种模型颈部组件。
  + dense_heads 包含执行密集预测的各种检测头。
  + roi_heads 包含从 RoI 预测的各种检测头。
  + seg_heads 包含各种分割头。
  + losses 包含各种损失函数。
  + task_modules 为检测任务提供模块，例如 assigners、samplers、box coders 和 prior generators。
  + layers 提供了一些基本的神经网络层。
+ engine 是运行时组件的一部分。
  + runner 为 MMEngine 的执行器提供扩展。
  + schedulers 提供用于调整优化超参数的调度程序。
  + optimizers 提供优化器和优化器封装。
  + hooks 提供执行器的各种钩子。
+ evaluation 为评估模型性能提供不同的指标。
+ visualization 用于可视化检测结果。

[文档 - 环境安装与验证](https://mmdetection.readthedocs.io/zh-cn/latest/get_started.html)
1. 使用 MIM 安装 MMEngine 和 MMCV。
2. 从源码安装MMDetection
3. 验证
> Debug: 
1.验证推理时报AssertionError: MMCV == 2.2.0 is used but incompatible. Please install mmcv>=2.0.0rc4, <2.2.0. 解决: mmdet/__init__.py", line 17 强行改版本适配 <=
2.ModuleNotFoundError: No module named 'mmdet' 解决：编译mmdetection：python setup.py develop
3.cuda版本问题：conda install pytorch == 1.13.1 torchvision == 0.14.1 torchaudio==0.13.1 cudatoolkit=11.7 pytorch-cuda=11.7 -c pytorch -c nvidia

[训练 & 测试](https://mmdetection.readthedocs.io/zh-cn/latest/user_guides/index.html#id1)：使用开源模型和数据集来执行常见的训练和测试任务

[实用工具](https://mmdetection.readthedocs.io/zh-cn/latest/user_guides/index.html#id2)：
+ 查看模型配置:`python tools/misc/print_config.py ./configs/_base_/models/mask-rcnn_r50_fpn.py`
+ 列出所有模型：`models = DetInferencer.list_models('mmdet')`

+ 推理：推理的高层编程接口——推理器Inferencer
    ```py
    from mmdet.apis import DetInferencer
    inferencer = DetInferencer('rtmdet_tiny_8xb32-300e_coco')   # 初始化模型
    inferencer('demo/demo.jpg', show=False,out_dir='./outputs',print_result=True)   # 推理示例图片
    # 快速验证：
    python demo/image_demo.py demo/demo.jpg rtmdet_tiny_8xb32-300e_coco.py --weights rtmdet_tiny_8xb32-300e_coco_20220902_112414-78e30dcc.pth --device cpu
    ```
    
+ 下载COCO数据集：`python tools/misc/download_dataset.py --dataset-name coco2017`

+ 测试：`python tools/test.py ${CONFIG_FILE} ${CHECKPOINT_FILE} [--out ${RESULT_FILE}] [--show]`
    ```sh
    python tools/test.py configs/rtmdet/rtmdet_l_8xb32-300e_coco.py checkpoints/rtmdet_l_8xb32-300e_coco_20220719_112030-5a0be7c4.pth --show-dir rtmdet_l_8xb32-300e_coco_results
    ```
+ 训练：
    ```sh
    python tools/train.py {CONFIG_FILE} [optional arguments]
    python tools/train.py configs/retinanet/retinanet_r50_fpn_1x_coco.py
    ```
+ `tensorboard --logdir=work_dirs`:
    tensorboard可视化--在`../_base_/default_runtime.py`--visualizer中：
    ```py
    vis_backends = [
        dict(type='LocalVisBackend'),
        dict(type='TensorboardVisBackend')
    ]
    ```

[进阶教程](https://mmdetection.readthedocs.io/zh-cn/latest/advanced_guides/index.html)
自定义模型重点看：[组件定制](https://mmdetection.readthedocs.io/zh-cn/latest/advanced_guides/index.html#id2)
深入理解看：[中文教程](https://mmdetection.readthedocs.io/zh-cn/latest/article.html)
[MMEngine](https://mmengine.readthedocs.io/zh-cn/latest/get_started/introduction.html)，较深入时要看
[算法组件](https://zhuanlan.zhihu.com/p/337375549)

![MM](https://pic3.zhimg.com/80/v2-c4e6229a1fd42692d090108481be34a6_1440w.webp)


[整体构建细节](https://zhuanlan.zhihu.com/p/341954021)

Pipeline: 由一系列按照插入顺序运行的数据处理模块组成，每个模块完成某个特定功能，例如 Resize，因为其流式顺序运行特性，故叫做 Pipeline。

MMDataParallel:处理Dataloader中pytorch 无法解析的DataContainer 对象,且额外实现了 `train_step()` 和 `val_step() `两个函数，可以被 Runner 调用

<img src="https://pic4.zhimg.com/80/v2-b03d43ed4b3dc4c02e68712e57023cff_1440w.webp" width = "80%" />

[MMDetection框架入门教程（完全版）](https://blog.csdn.net/qq_16137569/article/details/121316235)
Pytorch
1. 构建数据集：新建一个类，并继承Dataset类，重写__getitem__()方法实现数据和标签的加载和遍历功能，并以pipeline的方式定义数据预处理流程
2. 构建数据加载器：传入相应的参数实例化DataLoader
3. 构建模型：新建一个类，并继承Module类，重写forward()函数定义模型的前向过程
4. 定义损失函数和优化器：根据算法选择合适和损失函数和优化器
5. 训练和验证：循环从DataLoader中获取数据和标签，送入网络模型，计算loss，根据反传的梯度使用优化器进行迭代优化
6. 其他操作：在主调函数里可以任意穿插训练Tricks、日志打印、检查点保存等操作

MMDetection
1. 注册数据集：CustomDataset是MMDetection在原始的Dataset基础上的再次封装，其__getitem__()方法会根据训练和测试模式分别重定向到prepare_train_img()和prepare_test_img()函数。用户以继承CustomDataset类的方式构建自己的数据集时，需要重写load_annotations()和get_ann_info()函数，定义数据和标签的加载及遍历方式。完成数据集类的定义后，还需要使用DATASETS.register_module()进行模块注册。
2. 注册模型：模型构建的方式和Pytorch类似，都是新建一个Module的子类然后重写forward()函数。唯一的区别在于MMDetection中需要继承BaseModule而不是Module，BaseModule是Module的子类，MMLab中的任何模型都必须继承此类。另外，MMDetection将一个完整的模型拆分为backbone、neck和head三部分进行管理，所以用户需要按照这种方式，将算法模型拆解成3个类，分别使用BACKBONES.register_module()、NECKS.register_module()和HEADS.register_module()完成模块注册。
3. 构建配置文件：配置文件用于配置算法各个组件的运行参数，大体上可以包含四个部分：datasets、models、schedules和runtime。完成相应模块的定义和注册后，在配置文件中配置好相应的运行参数，然后MMDetection就会通过Registry类读取并解析配置文件，完成模块的实例化。另外，配置文件可以通过_base_字段实现继承功能，以提高代码复用率。
4. 训练和验证：在完成各模块的代码实现、模块的注册、配置文件的编写后，就可以使用./tools/train.py和./tools/test.py对模型进行训练和验证，不需要用户编写额外的代码。
![alt text](https://i-blog.csdnimg.cn/blog_migrate/9623846bf1a2b09682eab74e606063bb.png)
蓝色部分表示Pytorch流程，橙色部分表示MMDetection流程，绿色部分表示和算法框架无关的通用流程。
## Registry注册机制
从本质上讲，MMDetection 的注册机制是一个全局的键值映射系统，其“键”是字符串（例如，'ResNet'），“值”则是对应的类或函数（例如，ResNet 类）。这个机制由 MMDetection 的底层库 MMCV (OpenMMLab Computer Vision Foundation) 提供。
在 MMDetection 中，几乎所有的模型组件，包括骨干网络 (Backbones)、颈部 (Necks)、检测头 (Heads)、损失函数 (Losses)、数据增强流程 (Pipelines) 等，都是通过注册机制来管理的。
```py
# 实例化一个注册器用来管理模型
MODELS = Registry('myModels')

# 在类的创建过程中, 使用函数装饰器进行注册
@MODELS.register_module() #该装饰器是实现注册的核心。它将 ResNet 类和字符串 'ResNet' 关联起来。
class ResNet(object):
    def __init__(self, depth):
        self.depth = depth
        print('Initialize ResNet{}'.format(depth))
print(MODELS)
""" 打印结果为:
Registry(name=myModels, items={'ResNet': <class '__main__.ResNet'>})
"""

# 配置参数, 一般cfg从配置文件中获取
backbone_cfg = dict(type='ResNet', depth=101)
# 实例化模型(将配置参数传给模型的构造函数), 得到实例化对象
my_backbone = MODELS.build(backbone_cfg)
print(my_backbone)
""" 打印结果为:
Initialize ResNet101
<__main__.ResNet object at 0x000001E68E99E198>
"""
```
+ `@TRANSFORMS.register_module()`
这是 MMDetection 库提供的一个 Python 装饰器。它用于将一个新的模块（通常是一个定义数据增强或预处理操作的类）注册到 MMDetection 库的流水线系统中。位于一个类定义的上方。
TRANSFORMS: 这是 MMDetection 中的一个注册表，用于存储目标检测流水线中使用的不同数据增强和预处理步骤。
register_module(): 这是 TRANSFORMS 注册表中的一个函数，用于注册一个新的模块。
## Hook机制
[MMEngine - Hook](https://mmengine.readthedocs.io/zh-cn/latest/tutorials/hook.html)
Hook可以理解为一种触发器，可以在程序预定义的位置执行预定义的函数。MMCV根据算法的生命周期预定义了6个可以插入自定义函数的位点，用户可以在每个位点自由地插入任意数量的函数操作，如下图所示：
<img src="https://i-blog.csdnimg.cn/blog_migrate/a3e9e76563206c4bab09b91762341533.png" width = "50%" />
MMCV已经实现了部分常用Hook，其中默认Hook不需要用户自行注册，通过配置文件配置对应的参数即可；定制Hook则需要用户在配置文件中手动配置custom_hooks字段进行注册。
![alt text](https://i-blog.csdnimg.cn/blog_migrate/945ac8d55f31965189e6fcdc2b86a3d0.png)
和其他模块不同，当我们定义好一个Hook(并注册到HOOKS注册器中)之后，还需要注册到Runner中才能使用，前后一共进行两次注册。第一次注册到HOOKS是为了程序能够根据Hook名称找到对应的模块，第二次注册到Runner中是为了程序执行到预定义位置时能够调用对应的函数。

Runner是MMCV用来管理训练过程的一个类，封装了 OpenMMLab 体系下各个框架的训练和验证详细流程，其负责管理训练和验证过程中的整个生命周期；它内部会维护一个list类型变量self._hooks，我们需要把训练过程会调用的Hook实例对象按照优先级顺序全部添加到self._hooks中，这个过程通过Runner.register_hook()函数实现。MMCV预定义了几种优先级, 数字越小表示优先级越高, 如果觉得默认的分级方式颗粒度过大, 也可以直接传入0~100的整数进行精细划分。

实现一个Hook包含5个步骤：
1. 定义一个类，继承Hook基类
2. 根据自定义Hook的功能有选择地重写Hook基类中对应的函数
3. 注册自定义Hook模块到HOOKS查询表中（register_module）
4. 实例化Hook模块并注册到Runner中（register_hook）
5. 使用回调函数调用重写的Hook函数（call_hook）

## 算法实现流程
### 数据集
在Pytorch中Dataset的遍历是通过重写`__getitem__()`函数实现的，而MMDetection已经重写了`__getitem__()`函数，可以根据当前运行模式调用`prepare_train_img()`或`prepare_test_img()`，两者的区别在于是否加载训练标签。所以我们只需要重写`load_annotations()`和`get_ann_info()`函数

完成自定义的Dataset类后要加上`@DATASETS.register_module()`将当前模块注册到DATASETS表中。
### 注册模型
相比Pytorch的区别：
继承的父类从Module变成了BaseModule
需要按照backbone、neck和head的结构将模型拆解成3个部分，分别定义并注册到BACKBONES、NECKS以及HEADS当中：
1. Backbone: 任何一个 batch 的图片先输入到 backbone 中进行特征提取，典型的骨干网络是 ResNet, Darknet `mmdet/models/backbones`
2. Neck: 输出的单尺度或者多尺度特征图输入到 neck 模块中进行特征融合或者增强，neck 可以认为是 backbone 和 head 的连接层，主要负责对 backbone 的特征进行高效融合和增强，能够对输入的单尺度或者多尺度特征进行融合、增强输出等。典型的 neck 是 FPN `mmdet/models/necks`
3. Head: 上述多尺度特征最终输入到 head 部分，一般都会包括分类和回归分支输出;目标检测算法输出一般包括分类和框坐标回归两个分支，不同算法 head 模块复杂程度不一样，灵活度比较高。在网络构建方面，理解目标检测算法主要是要理解 head 模块。`mmdet/models/dense_heads + roi_heads`
虽然 head 部分的网络构建比较简单，但是由于正负样本属性定义、正负样本采样和 bbox 编解码模块都在 head 模块中进行组合调用，故 MMDetection 中最复杂的模块就是 head。
   1. Enhance: 在整个网络构建阶段都可以引入一些即插即用增强算子来增加提取提取能力，典型的例如 SPP、DCN、注意力机制 等等
   2. BBox Assigner，BBox Sampler：目标检测 head 输出一般是特征图，对于分类任务存在严重的正负样本不平衡，可以通过正负样本属性分配和采样策略控制 `mmdet/core/bbox/assigners + samplers`
   3. BBox Encoder：为了方便收敛和平衡多分支，一般都会对 gt bbox 进行编码，如归一化 `mmdet/core/bbox/coder`
   4. Loss: 最后一步是计算分类和回归 loss，进行训练 `mmdet/models/losses`
1. Training tricks: 在训练过程中也包括非常多的 trick，例如优化器选择等，参数调节也非常关键
### 配置文件
在 MMDetection 中，一个模型被定义为一个配置文件 和对应被存储在 checkpoint 文件内的模型参数的集合。
在MMDetection框架下，不需要另外实现迭代训练/测试流程的代码，只需要执行现成的train.py或test.py即可，由配置文件实现
[配置文件](https://mmdetection.readthedocs.io/zh-cn/latest/user_guides/config.html#id1)
[MMEngine - 配置（CONFIG）详细文档](https://mmengine.readthedocs.io/zh-cn/latest/advanced_tutorials/config.html)

`./mmdetection/configs/_base_/..`

```py
_base_ = [
    'mmdetection/configs/_base_/models/fast_rcnn_r50_fpn.py',		# models
    'mmdetection/configs/_base_/datasets/coco_detection.py',		# datasets
    'mmdetection/configs/_base_/schedules/schedule_1x.py',			# schedules
    'mmdetection/configs/_base_/default_runtime.py',				# defualt_runtime
]
# 这些配置信息样例如下：
# 1. 模型配置(models) =========================================
model = dict(
	type='FastRCNN',			# 模型名称是FastRCNN
	backbone=dict(				# BackBone是ResNet
        type='ResNet',
        ...,
    ),
    neck=dict(					# Neck是FPN
        type='FPN',
        ...,
    ),
    roi_head=dict(				# Head是StandardRoIHead
        type='StandardRoIHead',
        ...,
        loss_cls=dict(...),		# 分类损失函数
        loss_bbox=dict(...),	# 回归损失函数
    ),
    train_cfg=dict(				# 训练参数配置
    	assigner=dict(...),		# BBox Assigner
    	sampler=dict(...),		# BBox Sampler
    	...
	),
    test_cfg =dict(				# 测试参数配置
    	nms=dict(...),			# NMS后处理
    	...,
    )
)

# 2. 数据集配置(datasets) =========================================
dataset_type = '...'			# 数据集名称
data_root = '...'				# 数据集根目录
img_norm_cfg = dict(...)		# 图像归一化参数
train_pipeline = [				# 训练数据处理Pipeline
	...,
]
test_pipeline = [...]			# 测试数据处理Pipeline
data = dict(
	samples_per_gpu=2,			# batch_size
    workers_per_gpu=2,			# GPU数量
	train=dict(					# 训练集配置
		type=dataset_type,
        ann_file=data_root + 'annotations/instances_train2017.json',	# 标注问加你
        img_prefix=data_root + 'train2017/',	# 图像前缀
		pipline=trian_pipline,					# 数据预处理pipeline
	),
	val=dict(					# 验证集配置
		...,
		pipline=test_pipline,
	),
	test=dict(					# 测试集配置
		...,
		pipline=test_pipline,
	)
)

# 3. 训练策略配置(schedules) =========================================
evaluation = dict(interval=1, metric='bbox')
optimizer = dict(type='SGD', lr=0.02, momentum=0.9, weight_decay=0.0001)
optimizer_config = dict(grad_clip=None)
lr_config = dict(
    policy='step',
    warmup='linear',
    warmup_iters=500,
    warmup_ratio=0.001,
    step=[8, 11])
runner = dict(type='EpochBasedRunner', max_epochs=12)

# 4. 运行配置(runtime) =========================================
checkpoint_config = dict(interval=1)
log_config = dict(interval=50, hooks=[dict(type='TextLoggerHook')])
custom_hooks = [dict(type='NumClassCheckHook')]
dist_params = dict(backend='nccl')
log_level = 'INFO'
load_from = None
resume_from = None
workflow = [('train', 1)]
```
需要继承的配置文件，新建一个配置文件的时候，一般都是继承这4个基础配置文件，然后在此基础上进行针对性调整：
```py
# 从_base_中继承的原始优化器
optimizer = dict(type='SGD', lr=0.02, momentum=0.9, weight_decay=0.0001)

# 修改学习率
optimizer = dict(lr=0.001)		
# 修改后optimizer变成
optimizer = dict(type='SGD', lr=0.001, momentum=0.9, weight_decay=0.0001)

# 将原来的SGD替换成AdamW
optimizer = dict(_delete_=True, type='AdamW', lr=0.0001, weight_decay=0.0001)  
# 替换后optimizer变成
optimizer = dict(type='AdamW', lr=0.0001, weight_decay=0.0001)

```
### 训练和测试
**train.py**
```py
def main():
	# Step1: 解析配置文件, args.config是配置文件路径
	cfg = Config.fromfile(args.config)

	# Step2: 初始化模型, 函数内部调用的是DETECTORS.build(cfg)
	model = build_detector(cfg.model)
  model.init_weights()
	
	# Step3: 初始化训练集和验证集, 函数内部调用build_from_cfg(cfg, DATASETS), 等价于DATASETS.build(cfg)
	datasets = [build_dataset(cfg.data.train)]
    if len(cfg.workflow) == 2:
        val_dataset = copy.deepcopy(cfg.data.val)
        val_dataset.pipeline = cfg.data.train.pipeline # 验证集在训练过程中使用train pipeline而不是test pipeline
        datasets.append(build_dataset(val_dataset))
    
    # Step4: 传入模型和数据集, 准备开始训练模型
    train_detector(model, datasets, cfg)
```
**train_detector**
```py
def train_detector(model, dataset, cfg):
	# 获取Runner类型, EpochBasedRunner或IterBasedRuner
	runner_type = 'EpochBasedRunner' if 'runner' not in cfg else cfg.runner['type']
	
	# Step1: 获取dataloader, 因为dataset列表里包含了训练集和验证集, 所以使用for循环的方式构建dataloader
	# build_dataloader()会用DataLoader类进行dataloader的初始化
    data_loaders = [
        build_dataloader(
            ds,
            cfg.data.samples_per_gpu,		# batch_size
            runner_type=runner_type) for ds in dataset
    ]
	
	# Step2: 封装模型, 为了进行分布式训练
	model = MMDataParallel(model.cuda(cfg.gpu_ids[0]), device_ids=cfg.gpu_ids)
	
	# Step3: 初始化优化器
	optimizer = build_optimizer(model, cfg.optimizer)

	# Step4: 初始化Runner
	runner = build_runner(
        cfg.runner,
        default_args=dict(model=model, optimizer=optimizer)

	# Step5: 注册默认Hook(注册到runner._hooks列表中)
	runner.register_training_hooks(cfg.lr_config, optimizer_config,
                                   cfg.checkpoint_config, cfg.log_config,
                                   cfg.get('momentum_config', None))
	
	# Step6: 注册自定义Hook(注册到runner._hooks列表中)
	 if cfg.get('custom_hooks', None):
        custom_hooks = cfg.custom_hooks
        for hook_cfg in cfg.custom_hooks:
            hook_cfg = hook_cfg.copy()
            priority = hook_cfg.pop('priority', 'NORMAL')
            hook = build_from_cfg(hook_cfg, HOOKS)
            runner.register_hook(hook, priority=priority)

	# Step7: 开始训练流程
    if cfg.resume_from:
    	# 恢复检查点
        runner.resume(cfg.resume_from)
    elif cfg.load_from:
    	# 加载预训练模型
        runner.load_checkpoint(cfg.load_from)
    # 调用run()方法, 开始迭代过程
    runner.run(data_loaders, cfg.workflow)
```
**runner** 
runner 对象内部的 run 方式是一个通用方法，可以运行任何 workflow，目前常用的主要是 train 和 val。
```py
def run(self, data_loaders, workflow, max_epochs=None, **kwargs):
    while self.epoch < self._max_epochs:
        for i, flow in enumerate(workflow):
            mode, epochs = flow
            
            # 如果mode='train', 则调用self.train()函数
            # 如果mode='val', 则调用self.val()函数
            epoch_runner = getattr(self, mode)

            for _ in range(epochs):
                if mode == 'train' and self.epoch >= self._max_epochs:
                    break
                # 运行train()或val()
                epoch_runner(data_loaders[i], **kwargs)

```

**train() val()**
train()和val()的核心函数是run_iter()，根据train_mode参数调用model.train_step()或model.val_step()，这两个函数最终都会指向我们自己模型的forward()函数，返回模型的前向推理结果（一般是Loss值）。Runner到我们自己的模型中间还会经过MMDataParallel、BaseDetector、SingleStageDetector(或TwoStageDetector)四个类，最终调用我们自己模型的forward()函数，执行推理过程。
```py
def train(self, data_loader, **kwargs):
    self.model.train()
    self.mode = 'train'
    self.data_loader = data_loader
    self.call_hook('before_train_epoch')
    for i, data_batch in enumerate(self.data_loader):
        self.call_hook('before_train_iter')
        self.run_iter(data_batch, train_mode=True)
        self.call_hook('after_train_iter')

    self.call_hook('after_train_epoch')

@torch.no_grad()  #由于测试过程不需要梯度回传，所以val函数加了一个装饰器
def val(self, data_loader, **kwargs):
	# 将模块设置为验证模式
    self.model.eval()
    self.mode = 'val'
    self.data_loader = data_loader
    for i, data_batch in enumerate(self.data_loader):
        self.run_iter(data_batch, train_mode=False)

#核心函数实际上是 self.run_iter()，如下：
def run_iter(self, data_batch, train_mode, **kwargs):
    if train_mode:
        # 对于每次迭代，最终是调用如下函数
        outputs = self.model.train_step(data_batch,...)
    else:
        # 对于每次迭代，最终是调用如下函数
        outputs = self.model.val_step(data_batch,...)

    if 'log_vars' in outputs:
        self.log_buffer.update(outputs['log_vars'],...)
    self.outputs = outputs

#上述 self.call_hook() 表示在不同生命周期调用所有已经注册进去的 hook，而字符串参数表示对应的生命周期。以 OptimizerHook 为例，其执行反向传播、梯度裁剪和参数更新等核心训练功能：
@HOOKS.register_module()
class OptimizerHook(Hook):

    def __init__(self, grad_clip=None):
        self.grad_clip = grad_clip

    def after_train_iter(self, runner):
        runner.optimizer.zero_grad()
        runner.outputs['loss'].backward()
        if self.grad_clip is not None:
            grad_norm = self.clip_grads(runner.model.parameters())
        runner.optimizer.step()

#可以发现 OptimizerHook 注册到的生命周期是 after_train_iter，故在每次 train() 里面运行到self.call_hook('after_train_iter') 时候就会被调用，其他 hook 也是同样运行逻辑。
```
训练和验证的时候实际上调用了 model 内部的 train_step 和 val_step 函数，理解了两个函数调用流程就理解了 MMDetection 训练和测试流程。

MMDetection的梯度反传优化是通过一个实现了after_train_iter()的Hook实现的
![alt text](https://i-blog.csdnimg.cn/blog_migrate/bbc1b91aef9aa68f0fc1dff0720c1a29.png)



## notes
### Head流程
[Head流程](https://zhuanlan.zhihu.com/p/343433169)
![Head](https://pic4.zhimg.com/80/v2-ba9edb24f8cbf10ee77bacb7f10befa7_1440w.webp)
```py
#============= mmdet/models/detectors/single_stage.py/SingleStageDetector ============
def forward_train(...):
    super(SingleStageDetector, self).forward_train(img, img_metas)
    # 先进行 backbone+neck 的特征提取
    x = self.extract_feat(img)
    # 主要是调用 bbox_head 内部的 forward_train 方法
    losses = self.bbox_head.forward_train(x, ...)
    return losses
```
读起来有点吃力，后续结合源码读
### 修改
```sh
│
├───configs
│   └───FedPSD
│           yolo.py
│
├───mmdet
│   ├───datasets
│   │   │   markingpoint.py
│   │   │   __init__.py
│   │   │
│   │   └───pipelines   #pipeline似乎可以复用，在配置文件里改？
│   │       │   formating.py    
│   │       │   loading.py  #数据加载
│   │       │   transforms.py   #数据处理
│   │       └───__init__.py
│   │
│   └───models
│       ├───dense_heads
│       │   │   psd_head.py
│       │   └───__init__.py
│       │
│       └───detectors
│           │   parking_slot_det.py
│           └───__init__.py
```
在修改之后，需要重新编译mmdet,在根目录使用 
`python setup.py install` `pip install -v -e .`, 否则会报错

---

# YOLO

<span id="yolo-versions"></span>

## YOLO 版本速查

YOLO 是由多个团队持续发展的实时检测模型家族。下面按公开版本梳理结构、训练和推理的代表性改进。版本号用来定位论文或实现，选用时还要核对仓库、模型配置及权重版本。经典 YOLO 的张量布局、样本分配和解码流程见 [DL 笔记](/DL/#dl-yolo)。

### 各版本主要特性

下表以各项目的代表性检测模型为准，列出架构、训练策略和推理流程的主要差异。

| 版本 | 主要特性 | 版本区别与应用 | 原始资料 |
| --- | --- | --- | --- |
| YOLOv1 | **[整体检测](#yolo-tech-boxes)。** 将输入图像划成网格，目标中心落在哪一格，就由该格负责。每格预测多个候选框及其置信度，但共享一组类别概率。原版用平方误差训练，对框的宽高取平方根后计算误差。 | 单个网络一次前向给出框和类别，确立了实时单阶段检测的基本形式。粗网格和每格共享类别限制了密集小目标的区分。 | [论文](https://arxiv.org/abs/1506.02640) · [Darknet](https://pjreddie.com/darknet/yolov1/) |
| YOLOv2 | **[锚框与多尺度训练](#yolo-tech-boxes)。** 对真实框宽高做聚类，用基于 IoU 的距离选择锚框尺寸。框中心通过 sigmoid 约束在负责的网格附近。加入 BatchNorm、高分辨率分类预训练，并在训练期间切换输入分辨率。 | 相比 v1，v2 用锚框先验和相对偏移来回归框。多尺度训练是换输入尺寸，v3 的多尺度检测则是在一次前向里同时用多层特征预测。 | [论文](https://arxiv.org/abs/1612.08242) · [Darknet](https://pjreddie.com/darknet/yolo/) |
| YOLOv3 | **[三尺度预测](#yolo-tech-scales)。** 以残差结构 Darknet-53 为骨干，将深层特征上采样后与较浅层特征拼接，在三个分辨率上分别预测。检测头沿用锚框，分别输出框、objectness 和独立的 sigmoid 类别分数。 | v3 将预测扩展到三个尺度，同时利用高分辨率层的密集采样与低分辨率层的强语义。独立 sigmoid 也允许多个类别得分同时较高。 | [报告](https://arxiv.org/abs/1804.02767) · [Darknet](https://pjreddie.com/darknet/yolo/) |
| YOLOv4 | **结构、增强和损失组合。** [CSPDarknet53 的 CSP](#yolo-tech-csp) 结构拆分并融合特征路径，[SPP](#yolo-tech-spp) 用多种池化尺度聚合上下文，[PAN](#yolo-tech-scales) 加强不同分辨率之间的双向信息流。训练使用 [Mosaic](#yolo-tech-augmentation) 拼图增强，框回归采用 [CIoU](#yolo-tech-augmentation)。 | 沿用经典锚框式预测，重点是系统组合多个改动。Mosaic 改变训练输入，部署时不执行。SPP 和 PAN 位于网络中，会参与推理。 | [论文](https://arxiv.org/abs/2004.10934) · [作者仓库](https://github.com/AlexeyAB/darknet) |
| YOLOv5（经典锚框版） | **训练配方与导出。** [C3](#yolo-tech-csp) 采用分流再融合的结构，[PAN](#yolo-tech-scales) 式 neck 融合多个尺度。[Mosaic](#yolo-tech-augmentation) 增加训练图像组合，[AutoAnchor](#yolo-tech-boxes) 检查或重新拟合锚框。独立仓库从 v6.0 起用 [SPPF](#yolo-tech-spp) 替代 [SPP](#yolo-tech-spp)，并以步幅卷积替代 [Focus](#yolo-tech-spp)，改善导出兼容性。 | 这里的 v6.0 是 YOLOv5 仓库的发布标签。经典 v5 仍用锚框与 objectness，工程价值是同一套 PyTorch 脚本可以训练、验证和导出。 | [仓库](https://github.com/ultralytics/yolov5) · [v6.0 发布记录](https://github.com/ultralytics/yolov5/releases/tag/v6.0) |
| YOLOX（独立分支） | **[无锚框、解耦头与 SimOTA](#yolo-tech-assignment)。** 以特征点预测框，省去预设锚框形状。分类和回归用各自的卷积分支。SimOTA 根据分类和定位代价，从候选位置里为每个真实框动态挑选若干正样本。训练结合 [Mosaic](#yolo-tech-augmentation) 与 [MixUp](#yolo-tech-augmentation)。 | 无锚框改变框的表示，解耦头改变分支结构，SimOTA 改变训练时的正样本分配。原版 ByteTrack 用 YOLOX 提供检测框。 | [论文](https://arxiv.org/abs/2107.08430) · [仓库](https://github.com/Megvii-BaseDetection/YOLOX) · [ByteTrack](https://github.com/FoundationVision/ByteTrack) |
| YOLOv6 | **[部署友好的重参数化](#yolo-tech-rep)。** 小模型用 EfficientRep 和 Rep-[PAN](#yolo-tech-scales)，在训练阶段使用多分支卷积，部署时将可融合的分支折叠成单路卷积。v3.0 增加双向连接 [BiC](#yolo-tech-scales)，加强多尺度融合，并用锚框辅助分支和自蒸馏提供训练监督。 | 这是美团的工业检测分支。重参数化改变训练与部署时的表示形式。v3.0 的锚框辅助分支在推理时移除，主检测头仍按无锚框方式工作。 | [原论文](https://arxiv.org/abs/2209.02976) · [v3.0 论文](https://arxiv.org/abs/2301.05586) · [仓库](https://github.com/meituan/YOLOv6) |
| YOLOv7 | **[E-ELAN、缩放与辅助监督](#yolo-tech-rep)。** E-ELAN 改进层聚合与梯度路径。对含拼接层的结构协同调整深度和宽度。计划式重参数化按所在结构选择融合方式。辅助头增加训练监督，标签分配由主头预测引导，并区分较粗和较细的正样本集合。 | E-ELAN 是架构设计，辅助头属于训练策略，推理只保留主检测头。经典 YOLOv7 仍采用锚框式预测。 | [论文](https://arxiv.org/abs/2207.02696) · [仓库](https://github.com/WongKinYiu/yolov7) |
| YOLOv8 | **[C2f](#yolo-tech-csp)、[无锚框解耦头](#yolo-tech-assignment)与分布式框回归。** [C2f](#yolo-tech-csp) 拼接不同深度的中间特征。检测头分别预测类别与框，从网格点预测框到四边的距离。[Task-Aligned](#yolo-tech-assignment) 分配结合分类分数与 IoU 选正样本。用 [CIoU](#yolo-tech-augmentation) 与 [DFL](#yolo-tech-dfl) 训练框回归，[DFL](#yolo-tech-dfl) 将每条边的距离表示为离散分布。 | 和经典 v5 比，v8 从锚框偏移与独立 objectness 改为基于特征点的框预测及类别打分，训练分配也不同。标准检测推理仍用 NMS。 | [模型文档](https://docs.ultralytics.com/models/yolov8/) · [架构说明](https://docs.ultralytics.com/guides/yolo-architecture/) · [仓库](https://github.com/ultralytics/ultralytics) |
| YOLOv9 | **[PGI 与 GELAN](#yolo-tech-pgi)。** PGI 通过训练时的辅助可逆分支及多层辅助信息改善梯度信号。GELAN 将 CSP 与 ELAN 的思路结合，允许不同计算块参与特征聚合。 | PGI 回答「训练时如何获得更有用的梯度」，GELAN 回答「主网络如何组织层与聚合特征」。推理使用主分支。 | [论文](https://arxiv.org/abs/2402.13616) · [仓库](https://github.com/WongKinYiu/yolov9) |
| YOLOv10 | **[一致双重分配与免 NMS](#yolo-tech-nms)。** 一对多头为每个真实框提供多个正样本，保证训练监督充分。一对一头学习为每个真实框选择一个预测。两头采用一致的匹配度量，推理只使用一对一头。同时优化分类头与[下采样结构](#yolo-tech-nms)。 | 免 NMS 的核心是训练出一对一的预测路径，推理沿这条路径输出结果。训练时仍使用一对多分支，因此可以同时保留密集监督和端到端推理。 | [论文](https://arxiv.org/abs/2405.14458) · [仓库](https://github.com/THU-MIG/yolov10) |
| YOLO11 | **[C3k2](#yolo-tech-csp)、[C2PSA](#yolo-tech-attention) 与轻量分类头。** 用 [C3k2](#yolo-tech-csp) 替换部分 [C2f](#yolo-tech-csp)，调整骨干与 neck 的计算块。在 [SPPF](#yolo-tech-spp) 后引入 [C2PSA](#yolo-tech-attention)，在部分通道上建模空间关系。分类分支使用深度可分离卷积减少计算。 | 与 v8 比，重点变化在特征提取和分类头。默认检测沿用无锚框定位、DFL 距离回归和 NMS。 | [模型文档](https://docs.ultralytics.com/models/yolo11/) · [架构说明](https://docs.ultralytics.com/guides/yolo-architecture/) |
| YOLOv12 | **[Area Attention 与 R-ELAN](#yolo-tech-attention)。** 区域注意力将特征图划为若干区域，在区域内计算注意力，控制计算开销。R-ELAN 增加残差路径与特征聚合，改善深层网络优化。论文也采用 FlashAttention 等实现优化。 | 这一版把注意力作为检测网络的重点设计。可以对比 YOLO11 的局部引入与 v12 的区域注意力设计，讨论显存、延迟与硬件实现。 | [论文](https://arxiv.org/abs/2502.12524) · [仓库](https://github.com/sunsmarterjie/yolov12) |
| YOLOv13 | **[HyperACE 与 FullPAD](#yolo-tech-hypergraph)。** HyperACE 用自适应超边关联多个位置，进行高阶特征聚合。FullPAD 将增强特征分发到骨干、neck 到检测头的多个阶段，并采用深度可分离卷积构造部分轻量模块。 | 与 v12 的区域内成对注意力相比，v13 的切入点是用超边组织多位置关联，并把聚合后的信息送回多个阶段。 | [论文](https://arxiv.org/abs/2506.17733) · [仓库](https://github.com/iMoonLab/yolov13) |
| YOLO26 | **[直接框回归](#yolo-tech-dfl)与[可选免 NMS](#yolo-tech-nms)。** 去除 [DFL](#yolo-tech-dfl) 分布解码，直接预测四边距离，简化检测头与导出图。支持一对一免 NMS 和一对多配合 NMS 两条路径。训练使用 [Progressive Loss、面向小目标的 STAL 及 MuSGD](#yolo-tech-yolo26-training)。 | 相比 YOLO11，YOLO26 改用了直接框回归，增加了免 NMS 推理路径，并调整了训练配方。与 YOLOv10 比，两者都有一对一免 NMS 路径，YOLO26 还简化了框回归与导出。 | [模型文档](https://docs.ultralytics.com/models/yolo26/) · [训练配方](https://docs.ultralytics.com/guides/yolo26-training-recipe/) |

截至 2026-12-18，Ultralytics 将 YOLO27 列为预告，权重、代码与包支持尚未开放。社区曾以 YOLOv14 为名发布一篇研究跨成像域检测的预印本，arXiv 已标注撤回。发布状态可回查 [Ultralytics 模型总览](https://docs.ultralytics.com/models/) · [YOLO27 预告](https://docs.ultralytics.com/models/yolo27/) · [YOLOv14 档案](https://arxiv.org/abs/2608.04720)。

<span id="yolo-techniques"></span>

### YOLO 关键技术详解

<span id="yolo-tech-boxes"></span>

#### 网格预测、锚框与无锚框

- **YOLOv1 的网格预测。** 原版以 7×7 网格为例。物体中心落入哪一格，就由哪一格学习它。该格的两个候选框各预测位置和置信度，并共享一组条件类别概率。训练时选当前 IoU 较高的候选框负责回归，宽高取平方根后计算平方误差，减弱大框的绝对尺寸误差在损失中的占比。
- **YOLOv2 的锚框与尺寸聚类。** 先把真实框放在同一中心，用宽、高得出形状 IoU，以 `1 − IoU` 为聚类距离。用聚类中心作为预设宽高。预测中心用 sigmoid 约束在网格内，预测尺寸以锚框宽高为基准进行调整。AutoAnchor 用自定义数据的宽高检查已有锚框覆盖情况，并可重新搜索锚框。
- **无锚框。** 每个特征点可以直接预测物体框。以 v8 为例，若采样点是 (10, 20)，预测到左、上、右、下边界的距离为 (2, 3, 4, 5)，解码后的两角就是 (8, 17) 和 (14, 25)。坐标与距离若以特征图为单位，映射回输入图时还需乘以步幅。经典锚框头的框、objectness 和类别输出可对照 DL 的解码示例。

[YOLOv1](https://arxiv.org/abs/1506.02640) · [YOLOv2](https://arxiv.org/abs/1612.08242) · [YOLOv5 AutoAnchor](https://github.com/ultralytics/yolov5/blob/v6.0/utils/autoanchor.py) · [DL 的 YOLO 解码示例](/DL/#dl-yolo)

<span id="yolo-tech-scales"></span>

#### 多尺度与特征融合

**多尺度训练**是在训练中改输入分辨率。YOLOv2 借由全卷积结构定期切换训练尺寸，模型学到对不同输入尺寸更稳健的表示。**多尺度预测**是在同一次推理中对多个特征层分别预测。YOLOv3 将深层特征上采样并与浅层特征拼接。以常见的 640×640 输入为例，步幅 8、16、32 分别得到 80×80、40×40、20×20 个预测位置，小目标可在高分辨率层得到更密的采样。

**PAN / BiC。** FPN 从深层向高分辨率层传递语义。PAN 又增加自底向上的路径，让定位信息流回低分辨率层。YOLOv6 v3.0 的 BiC 在特征融合节点进一步引入相邻的高分辨率特征，经过尺寸对齐后融合。比较不同 neck 时可看各尺度的输出形状、拼接后的通道数和实际推理开销。

[YOLOv2](https://arxiv.org/abs/1612.08242) · [YOLOv3](https://arxiv.org/abs/1804.02767) · [YOLOv4](https://arxiv.org/abs/2004.10934) · [YOLOv6 v3.0](https://arxiv.org/abs/2301.05586) · [小目标检测](/DL/#dl-small-objects)

<span id="yolo-tech-csp"></span>

#### CSP、C3、C2f 与 C3k2

CSP 将特征分流，一路经过较深的计算块，另一路走更短的路径，最后拼接融合。经典 v5 的 C3 将这种分流、Bottleneck 堆叠和融合做成模块。v8 的 C2f 先投影再分块，将多个 Bottleneck 的中间输出一并拼接，因此融合层能看到不同深度的表示。YOLO11 的 C3k2 延续 C2f 一类的聚合框架，可按配置用 C3k 或 Bottleneck 组织内部块。比较这些模块时，关注**哪些分支经过计算、哪些中间输出进入最终拼接**。

[YOLOv5 v6.0 模块](https://github.com/ultralytics/yolov5/blob/v6.0/models/common.py) · [Ultralytics 架构说明](https://docs.ultralytics.com/guides/yolo-architecture/)

<span id="yolo-tech-spp"></span>

#### SPP、SPPF 与 Focus

YOLOv4 的 SPP 在同一特征图上做多种窗口尺寸的最大池化，拼接原特征与池化结果，在保持空间尺寸的同时引入更大范围的上下文。v5 的 SPPF 用连续三个步幅为 1 的 5×5 最大池化产生相当于 5×5、9×9、13×13 的窗口覆盖，再拼回原特征。早期 v5 的 Focus 将图像按行列奇偶切成四组并沿通道拼接。v5 v6.0 用步幅为 2 的卷积替换了这套切片操作，便于导出。

[YOLOv4](https://arxiv.org/abs/2004.10934) · [YOLOv5 v6.0 发布记录](https://github.com/ultralytics/yolov5/releases/tag/v6.0)

<span id="yolo-tech-augmentation"></span>

#### Mosaic、MixUp 与 CIoU

Mosaic 把四张图按随机中心拼到一个画布，同时缩放、平移和裁剪对应的标注框。模型会看到更多尺度和上下文组合。MixUp 将两张图按系数混合，目标检测实现可一起保留两张图的标注，具体权重由训练实现决定。两者用于训练数据构造。CIoU 则是框回归损失，在重叠度之外考虑中心距离与宽高比，让回归同时关注位置和形状。

[YOLOv4 论文](https://arxiv.org/abs/2004.10934) · [YOLOX 论文](https://arxiv.org/abs/2107.08430) · [DL 的 IoU 系列损失](/DL/#dl-losses)

<span id="yolo-tech-assignment"></span>

#### 解耦检测头、SimOTA 与 Task-Aligned 分配

- **解耦头。** 同一尺度的特征分别送入分类和框回归分支，两路用各自的卷积学习。YOLOX 另外预测 objectness，Ultralytics v8 的标准检测头输出类别与框距离分布。
- **SimOTA。** YOLOX 先限制候选位置，用分类和定位代价衡量「某个预测是否适合负责这个真实框」。再依据候选框的 IoU 动态确定每个真实框的正样本数量，并选代价较低的候选。一个预测匹配多个对象时需消解冲突。
- **Task-Aligned。** v8 用分类得分和定位质量的组合对候选排序，通常在真实框内选择 top-k 位置。因此一个类别分数高、定位很差的候选未必能排在前面。SimOTA 的候选数量随样本质量变化，Task-Aligned 则用对齐分数做排名并选取候选。

[YOLOX 论文](https://arxiv.org/abs/2107.08430) · [Ultralytics 样本分配实现](https://docs.ultralytics.com/reference/utils/tal/)

<span id="yolo-tech-dfl"></span>

#### DFL 与直接框回归

v8 和 YOLO11 的框分支为每条边预测一组距离分桶的 logits，softmax 后用期望值解码。若目标距离为 3.25，DFL 对相邻的桶 3 和 4 分别赋权 0.75 和 0.25。训练中还可用 CIoU 监督解码后的整框。YOLO26 的检测头直接预测四条边的距离，省去多分桶 softmax 和期望计算。回归表示和是否执行 NMS 可以分别选择。

[Generalized Focal Loss](https://arxiv.org/abs/2006.04388) · [Ultralytics 架构说明](https://docs.ultralytics.com/guides/yolo-architecture/)

<span id="yolo-tech-rep"></span>

#### 重参数化、E-ELAN 与辅助头

**结构重参数化。** EfficientRep / Rep-PAN 等模块可在训练时使用 3×3、1×1 和可用的恒等分支。部署时把每支的 BN 折叠进卷积，再将 1×1 核与恒等映射转成同尺寸的 3×3 核，累加权重和偏置。分支输出相加与单卷积在数学上等价。YOLOv7 的计划式重参数化还考虑外层已有残差或拼接路径，按模块位置决定是否保留内部恒等分支。

**E-ELAN 与辅助监督。** YOLOv7 用扩展、重排和合并来组织计算路径，并在含拼接层的模型里协同调整深度与通道宽度。训练时辅助头承接额外监督，主头预测引导粗、细标签分配，辅助头可以覆盖更宽的候选范围。v6 v3.0 的锚框辅助训练也在训练阶段增加监督，部署时使用主头。

[YOLOv6](https://arxiv.org/abs/2209.02976) · [YOLOv6 v3.0](https://arxiv.org/abs/2301.05586) · [YOLOv7](https://arxiv.org/abs/2207.02696)

<span id="yolo-tech-pgi"></span>

#### PGI 与 GELAN

PGI 在 v9 训练时增加辅助可逆分支，并聚合来自多个层级的辅助监督信息，使主分支更新时能获得更充分的梯度信号。部署时移除辅助分支。GELAN 则把 CSP 的分流思路和 ELAN 的层聚合结合，允许组合不同计算块，属于主网络结构。前者影响训练信号，后者影响特征传播和推理计算。

[YOLOv9 论文](https://arxiv.org/html/2402.13616)

<span id="yolo-tech-nms"></span>

#### 一致双重分配与免 NMS

密集检测的多个预测可能同时覆盖一个目标，常规流程会用 NMS 去重。YOLOv10 同时训练一对多和一对一两个头。一对多给每个物体提供多处监督。一对一为每个物体挑选单一的正样本，两头使用一致的匹配度量。推理只用一对一头，仍可做置信度筛选或 top-k 截断。v10 也将空间下采样和通道调整拆开，并使用轻量分类头来降低网络开销。YOLO26 提供一对一免 NMS 与一对多配合 NMS 两种检测路径。

[YOLOv10 论文](https://arxiv.org/html/2405.14458) · [YOLO26 文档](https://docs.ultralytics.com/models/yolo26/)

<span id="yolo-tech-attention"></span>

#### C2PSA、Area Attention 与 R-ELAN

YOLO11 的 C2PSA 在深层特征上让部分通道进入注意力块，再和旁路通道融合，控制注意力计算的范围。YOLOv12 的 Area Attention 从空间维度切分特征图，让每个位置与所在区域内的位置交互。R-ELAN 在层聚合中加入残差路径，帮助较深网络传递训练信号。论文也使用 FlashAttention 优化注意力计算时的内存读写。区域划分决定哪些位置可以直接交互，FlashAttention 改善同一注意力计算的执行方式。

[Ultralytics 架构说明](https://docs.ultralytics.com/guides/yolo-architecture/) · [YOLOv12 论文](https://arxiv.org/html/2502.12524)

<span id="yolo-tech-hypergraph"></span>

#### HyperACE 与 FullPAD

HyperACE 将多尺度特征位置视为节点，让模型学习将若干相关节点连到一条超边，并经超边聚合后更新节点。举例来说，遮挡场景里多个可见部件可以作为一组关联特征参与聚合。FullPAD 再将这份增强特征送往骨干、特征融合层和检测头附近的多个阶段。一个模块负责聚合关联信息，另一个负责把聚合结果送回预测链路。

[YOLOv13 论文](https://arxiv.org/html/2506.17733)

<span id="yolo-tech-yolo26-training"></span>

#### YOLO26 的 ProgLoss、STAL 与 MuSGD

- **ProgLoss。** 在训练过程中逐步调整一对多和一对一分支的损失权重，让训练重心逐渐转向部署使用的一对一头。具体权重可在 `E2ELoss` 的更新逻辑里查看。
- **STAL。** 小框在下采样后的网格上可能覆盖不到候选点。Ultralytics 的 Task-Aligned 实现会对特定小框放宽候选区域，让它们更容易参与匹配，再根据对齐得分筛选训练样本。
- **MuSGD。** 将 Muon 风格的更新与 SGD 结合用于训练，属于优化器配置。复现实验时应查看权重对应的训练配方、优化器及参数组。

[YOLO26 模型说明](https://docs.ultralytics.com/models/yolo26/) · [训练配方](https://docs.ultralytics.com/guides/yolo26-training-recipe/) · [损失实现](https://docs.ultralytics.com/reference/utils/loss/) · [分配实现](https://docs.ultralytics.com/reference/utils/tal/)

[返回 YOLO 版本表](#yolo-versions)

### 各版本之间的联系

- **锚框与无锚框。** v2、v3 和经典 v5 使用预设宽高的锚框。YOLOX、v8 与 YOLO11 代表无锚框路线，仍可在特征图网格位置预测边框。Ultralytics 的 YOLOv5u 是无锚框变体，读配置和迁移权重时要与独立仓库的经典 v5 区分。[YOLOX 论文](https://arxiv.org/abs/2107.08430) · [YOLOv5u 文档](https://docs.ultralytics.com/models/yolov5/)
- **架构与训练技巧各有沿用。** v4 与 v7 的作者有重合，v7 和 v9 延续了层聚合思路，v9 进一步引入 GELAN 与 PGI。Ultralytics 的 v8、11、26 属于同一工具链，配置和权重仍需要按模型匹配。YOLOv12、v13 则分别探索区域注意力与超图特征融合。[YOLOv7](https://arxiv.org/abs/2207.02696) · [YOLOv9](https://arxiv.org/abs/2402.13616) · [Ultralytics 架构说明](https://docs.ultralytics.com/guides/yolo-architecture/)
- **无锚框与免 NMS 是两个维度。** 无锚框描述边框如何参数化。免 NMS 描述推理怎样产出最终检测结果。标准 v8 检测头使用无锚框预测和 NMS，v10 与 YOLO26 的一对一推理路径可免去 NMS。[YOLOv10 论文](https://arxiv.org/abs/2405.14458) · [YOLO26 文档](https://docs.ultralytics.com/models/yolo26/)

### 实际使用与选型

公开资料可以确认各版本的教程、代码、权重和部署入口。下面按用途写选型，行业整体用量没有统一统计口径。

| 场景 | 常用入口与选择依据 |
| --- | --- |
| 串联经典检测原理 | 用 v1–v3 理解单阶段检测、锚框与多尺度预测，再用 v4 理解如何组合网络、增强和损失。 |
| 按旧教程复现或维护旧项目 | 优先沿用项目锁定的模型和 tag。经典 YOLOv5 有完整的训练与导出脚本，YOLOv8 项目可沿用已有权重和训练配置来保持结果可比。 |
| 改检测头、注意力或损失 | 若已有 CEAM / FEY 基线，继续用 v7 做消融，固定数据、输入尺寸和训练配方。关注小目标时，单独比较小目标 AP、各类召回和延迟。 |
| 多目标跟踪 | 复现原版 ByteTrack 时从 YOLOX 入手。已有 Ultralytics 工程可用相同视频评估检测器更换对跟踪指标和延迟的影响。 |
| 新建 Ultralytics 工程或做端侧部署 | 将 YOLO26 列为候选，已有 YOLO11 工程可保留作基线。对照目标设备的导出支持，实测预处理、模型推理和后处理合计延迟、峰值内存与任务指标。YOLOv6 可作为重参数化与量化方案的参考。 |
| 做算法研究和复现对比 | 看梯度与聚合选 v9，看免 NMS 设计选 v10，看区域注意力或超图融合选 v12 / v13。分别以各作者的代码、训练配方和评测口径为基准。 |

[Ultralytics 模型选型表](https://docs.ultralytics.com/models/) · [ByteTrack 原仓库](https://github.com/FoundationVision/ByteTrack) · [YOLOv6 原仓库](https://github.com/meituan/YOLOv6)

## YOLO环境配置
详细使用见 [Anaconda，Pycharm，Jupyter，Pytorch](https://wangyujie.space/Pytorch/)

**Windows环境配置**
1. 安装[miniconda](https://repo.anaconda.com/miniconda/Miniconda3-latest-Windows-x86_64.exe), [镜像源](https://mirrors.tuna.tsinghua.edu.cn/anaconda/miniconda/?C=M&O=D) （或[**Anaconda**](https://www.anaconda.com/)，更大更全但没必要）
防止环境装在C盘占空间：修改user目录下.condarc文件里的默认地址，或执行``conda config --add D:\Anaconda3\envs ``,然后``conda info`` 检查envs directories
（若报错 The channel is not accessible or is invalid 运行``conda config --remove-key channels``）

2. **配置环境**：打开Anaconda Prompt
创建环境``conda create -n pytorch python=3.8``
激活环境``conda activate pytorch``

3. 安装显卡驱动对应的**CUDA**：``nvidia-smi`` 查询支持CUDA版本，
再到[Pytorch官网](https://pytorch.org/get-started/locally/)复制对应code进行安装, 如：
``conda install pytorch torchvision torchaudio pytorch-cuda=11.8 -c pytorch -c nvidia``
（验证torch能否使用GPU：`python -c "import torch;print(torch.cuda.is_available())"`   返回True说明GPU可以被使用）

4. 安装[**Pychram**](https://www.jetbrains.com/pycharm/), 用pycharm打开YOLO项目文件夹，配置编辑器``D:P\Anaconda3\envs\pytorch\python.exe``，在pycharm的terminal中打开pytorch环境

5. 安装各种**包**：``pip install -r requirements.txt``,
换源补装失败的包``pip install opencv-python -i https://pypi.tuna.tsinghua.edu.cn/simple/``

**Linux 环境配置**
1. 安装miniconda，相较Anaconda更小巧快捷，功能一样
    ```sh
    wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
    bash Miniconda3-latest-Linux-x86_64.sh
    #一路Enter + Yes，最后使修改的PATH环境变量生效：
    source ~/.bashrc
    conda   #验证是否成功
    conda create -n pytorch python=3.6  #创建一个名为pytorch的环境
    conda activate pytorch  #激活环境
    ```
    > （若要安装：[Anaconda](https://www.anaconda.com/)，执行下载的.sh文件，输入``bash XXX.sh``，然后一路enter和yes；激活：``cd ///root/anaconda3/bin``,输入：``source ./activate``，终端前出现``(base)``则激活成功）

2. 下载pycharm，解压，进入bin文件夹，运行``./pycharm.sh``以打开pycharm（更简单且能生成图标的方法：``sudo snap install pycharm-community --classic``）
在项目中导入环境``.conda/envs/pytorch/bin/python3.6``
3. 安装CUDA
    + **pytorch**
    ``conda install pytorch torchvision torchaudio pytorch-cuda=11.7 -c pytorch -c nvidia``
    或`pip install torch==1.13.1+cu116 torchvision==0.14.1+cu116 torchaudio==0.13.1 --extra-index-url https://download.pytorch.org/whl/cu116`

    + **tensorflow**
    cuda:``conda install cudatoolkit=10.0``
    cuDNN:``conda install cudnn=7.6``
    tf:``pip install tensorflow-gpu==1.15.0``(注意版本匹配)

如果requirements中有包实在安不上，手动装包：进[网站](https://pypi.org/)搜索包，下载.whl，在包所在位置激活环境运行``pip install [].whl``(包名中cp38代表python3.8版本)
vscode导入conda：当在VScode中打开某py文件时，左下角会出现Python, 点击可切换conda环境

## YOLO资料与代码

### 我的 YOLOv7 项目

| 项目 | 任务与改动 | 资料 |
| --- | --- | --- |
| CEAM-YOLOv7 | 面向驾驶员分心行为检测，使用 GAM 加强通道与空间信息交互。 | [论文](https://ieeexplore.ieee.org/document/9980374) · [代码](https://github.com/Arrowes/CEAM-YOLOv7) |
| FEY-YOLOv7 | 面向驾驶员疲劳识别，加入坐标注意力和高分辨率检测头，强化眼睛、嘴巴等小目标检测，并用 EIoU 做框回归。 | [论文](https://www.jstage.jst.go.jp/article/transinf/E106.D/11/E106.D_2023EDP7093/_article) · [代码](https://github.com/Arrowes/FEY-YOLOv7) |

### 学习资料

YOLOv1 - v5历程：[从yolov1至yolov5的进阶之路](https://blog.csdn.net/wjinjie/article/details/107509243)
YOLOv3论文精读视频：[同济子豪兄YOLOV3目标检测](https://www.bilibili.com/video/BV1Vg411V7bJ/?)
YOLOv5知识精讲：[Yolov5核心基础知识完整讲解](https://zhuanlan.zhihu.com/p/172121380)，[YOLOV5-5.x 源码讲解](https://blog.csdn.net/qq_38253797/article/details/119043919)
YOLOv7网络结构：[理解yolov7网络结构](https://blog.csdn.net/athrunsunny/article/details/125951001) ,[Yolov7 基础网络结构详解](https://blog.csdn.net/u010899190/article/details/125883770)
全流程指导视频：[目标检测 YOLOv5 开源代码项目调试与讲解实战-土堆](https://www.bilibili.com/video/BV1tf4y1t7ru/)


算法精品仓库：[Bubbliiiing](https://github.com/bubbliiiing), [YOLO Air](https://github.com/iscyy/yoloair)，[YOLO Air2](https://github.com/iscyy/yoloair2), [yolov5_research](https://github.com/positive666/yolov5_research)

[YOLO_Note](https://github.com/Arrowes/DLpractice/tree/main/YOLO_note)

[笔记：目标检测二十年综述Object Detection in 20 Years: A Survey中英对照翻译、重点标注及关键词翻译](https://blog.csdn.net/Arrowes/article/details/121877601?spm=1001.2014.3001.5501)

## Ideas

### 网络结构
1. 在 `models/common.py` 加入新的结构代码
2. 在`models/yolo.py` 的parse_model函数中引入上面新写的结构名称
3. `.yaml` 修改网络结构
![图 2](https://raw.githubusercontent.com/Arrowes/Blog/main/images/Yolo2.png)  

### 注意力模块
[CV中即插即用的注意力模块](https://zhuanlan.zhihu.com/p/330535757)
[手把手带你YOLOv5 (v6.1)添加注意力机制](https://blog.csdn.net/weixin_43694096/article/details/124443059?spm=1001.2014.3001.5502)

> 位置：
在上采样+concat之后接一个注意力机制可能会更好？
backbone结尾使用一个注意力机制？
每个block（如residual block）结尾使用比每个Conv里使用更好？

transformer自注意力模块 CBAM注意力模块 CA注意力模块 SE注意力模块

### 激活函数 activations.py
[改进激活函数为ReLU、RReLU、Hardtanh、ReLU6、Sigmoid、Tanh、Mish、Hardswish、ELU、CELU等](https://blog.csdn.net/m0_70388905/article/details/128753641)
> activations.py：激活函数代码写在了activations.py文件里，可引入新的激活函数
common.py：替换激活函数，很多卷积组都涉及到了激活函数（Conv，BottleneckCSP），所以改的时候要全面

例：插入激活函数：Mish
1.在utils/activation.py中定义Mish激活函数
2.重构Conv模块，改激活函数：
```py
class Conv(nn.Module):
    # Standard convolution
    def __init__(self, c1, c2, k=1, s=1, p=None, g=1, act=True):  # ch_in, ch_out, kernel, stride, padding, groups
        super(Conv, self).__init__()
        self.conv = nn.Conv2d(c1, c2, k, s, autopad(k, p), groups=g, bias=False)
        self.bn = nn.BatchNorm2d(c2)
        #self.act = nn.SiLU() if act is True else (act if isinstance(act, nn.Module) else nn.Identity())
        self.act = nn.Mish() if act is True else (act if isinstance(act, nn.Module) else nn.Identity())

class ReLU(nn.Module):
    __constants__ = ['inplace']
    inplace: bool
    def __init__(self, inplace: bool = False):
        super(ReLU, self).__init__()
        self.inplace = inplace
    def forward(self, x):
        return F.relu(x, inplace=self.inplace)
    def extra_repr(self):
        inplace_str = 'inplace=True' if self.inplace else ''
        return inplace_str
```

### Loss Function
例：改 EIOU loss
1. 修改 general.py，增加EIOU。
```py
elif EIoU:
                w=(w1-w2)*(w1-w2)
                h=(h1-h2)*(h1-h2)
                return iou-(rho2/c2+w/(cw**2)+h/(ch**2))#EIOU  2021.12.29
```
2. 将loss.py中边框位置回归损失函数改为eiou。
```py
            iou = bbox_iou(pbox.T, tbox[i], x1y1x2y2=False, EIoU=True)  # iou(prediction, target)
```

### 参数配置（YOLOv5）
**Detect参数**
调用电脑摄像头: 
右上角py配置 > Edit Configurations > Parameters
``--view-img --source 0``

调用手机摄像头：
下载 [IP摄像头](https://www.123pan.com/s/goS7Vv-QeKbd.html) App，关闭代理，连同一个网，Parameters配置为：
``--source http://admin:admin@192.168.43.1:8081`` 具体地址见 APP

**Train参数**
`action='store_true'` 触发了为true，否则为false 和 default=False 效果一样

**YOLOv8（没搞懂）**
该版本参数集中配置ultralytics/yolo/configs/default.yaml
model参数可以是pt也可以是yaml。
>pt:相当于使用预训练权重进行训练，比如选择为yolov8n.pt，就是训练一个yolov8n模型，并且训练前导入这个pt的权重。
yaml:相当于直接初始化一个模型进行训练，比如选择为yolov8n.yaml，就是训练一个yolov8n模型，权重是随机初始化。

data.yaml数据只能用绝对地址
要修改代码先卸ultralytics包，利用setup.py

### 其他
剪枝：[模型剪枝、蒸馏、压缩-CSDN博客](https://blog.csdn.net/m0_70388905/article/details/128222629)
[GitHub - Torch-Pruning: [CVPR 2023] Towards Any Structural Pruning; ](https://github.com/VainF/Torch-Pruning)

融合EfficientNet和YoloV5：主要思想是训练一个图像分类模型(EfficientNet)，它可以实现非常高的AUC(约0.99)，并找到一种方法将其与目标检测模型融合。这被称为“2 class filter”

加权框融合(WBF)后处理：对目标检测模型产生的框进行过滤，从而使结果更加准确和正确的技术。它的性能超过了现有的类似方法，如NMS和soft-NMS。

用5折交叉验证
双流网络
矩形训练
PERCLOS值怎么显示？
把图像增强工作流加入算法？

The author uses ArcFace loss to measure the error of prediction. This loss was proposed for facial recognition in 2018. Other sophisticated approaches have also been published in recent years, such as [ElasticFace](https://openaccess.thecvf.com/content/CVPR2022W/Biometrics/papers/Boutros_ElasticFace_Elastic_Margin_Loss_for_Deep_Face_Recognition_CVPRW_2022_paper.pdf). author can compare the proposed loss with this approach.

[YOLOV5 模型和代码修改——针对小目标识别](https://blog.csdn.net/weixin_56184890/article/details/119840555)
