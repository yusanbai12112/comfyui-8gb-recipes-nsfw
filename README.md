# 8 GB 显存跑 AI 绘图 · NSFW 配方

> 这是 [comfyui-8gb-recipes](https://github.com/yusanbai12112/comfyui-8gb-recipes) 的 18+ 附属仓库。

**本仓库包含成人向内容。继续访问即表示你已年满 18 周岁，并知晓所在地区的相关法律法规。**

---

## 内容

| 文件 | 内容 |
|---|---|
| `presets/nsfw-presets.json` | **22 个预设**（工口·姿势 11 / 工口·人像 10 / 工口·编辑 1） |

**不含猎奇类内容。**

---

## 前置

先读主仓库的方法论文档，这里只放配方，不重复解释原理：

- [01-环境与显存](https://github.com/yusanbai12112/comfyui-8gb-recipes/blob/main/docs/01-环境与显存.md)
- [02-尺寸与耗时](https://github.com/yusanbai12112/comfyui-8gb-recipes/blob/main/docs/02-尺寸与耗时.md)
- [03-提示词结构](https://github.com/yusanbai12112/comfyui-8gb-recipes/blob/main/docs/03-提示词结构.md)
- [04-踩坑记录](https://github.com/yusanbai12112/comfyui-8gb-recipes/blob/main/docs/04-踩坑记录.md)

---

## 关键经验

### ① 模型会主动回避

**Krea2 对裸露描述会主动变通** —— 写了也不给画，不是提示词不够强。

解决方案按有效性排序：

| 方案 | 效果 | 说明 |
|---|---|---|
| **补丁文件** | ★★★★★ | 比如 `Krea2FilterBypass`，160 字节，改写模型内部权重 |
| **专门底模** | ★★★★ | `moodyV7` / `Lusty_Krea2_NSFW` |
| **NSFW LoRA** | ★★★ | 权重 0.7-1.0 |
| 提示词加重 | ★ | 基本没用 |

### ② 底模分工

| 底模 | 能画 | 速度 |
|---|---|---|
| `krea2_turbo_nvfp4` | ❌ 自动变穿着 | 90 秒 |
| `moodyV7_nvfp4` | ✅ | 150 秒 |
| `Lusty_Krea2_NSFW_Q4_K_M` | ✅ | 8-15 分钟（12B 模型，8G 装不下） |

### ③ 补丁的威力

一个 **160 字节**的文件能让原本拒绝的模型画出来。

原理：不是普通 LoRA，是**直接改写模型内部权重**（`diffusion_model.txtfusion.proj` 这类张量）。

**补丁权重 3.0-4.0 时效果最强**，1.0 以下几乎无感。

### ④ 补丁会压画风

补丁权重高了会盖掉风格 LoRA。实测组合：

```
Krea2FilterBypass @3.0  +  Nijireol @0.70   ← 补丁压过画风，保留大部分精致度
Krea2FilterBypass @4.0  +  Nijireol @0.70   ← 更强
```

---

## 尺寸建议

成人向内容通常需要更大的画面展现细节，但 8G 卡有硬限制：

| 尺寸 | 百万像素 | 适合 |
|---|---|---|
| 832×1216 | 1.01 | 半身 |
| 1024×1536 | 1.57 | 全身 |
| 1088×1928 | 2.10 | 竖长构图（**接近上限**）|
| 1536×2304 | 3.54 | ❌ 会换页 |

**建议 2.0 百万像素以内。**

---

## 免责声明

- 本仓库仅提供**技术参数**
- 不含任何模型权重、图片或下载工具
- 使用者需自行确保内容合法合规，并遵守所在地区法律
- 严禁用于制作涉及未成年人的内容

---

## License

MIT
