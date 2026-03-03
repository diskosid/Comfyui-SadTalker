# Comfyui-SadTalker

## 🍎 Apple Silicon / MPS Port

Standing on the shoulders of giants — [OpenTalker/SadTalker](https://github.com/OpenTalker/SadTalker) and [haomole's ComfyUI integration](https://github.com/haomole/Comfyui-SadTalker) — this fork makes a few targeted changes to provide a workable solution for Apple Silicon (MPS) users. All credit for the core technology and original node goes to the original authors.

### What's Changed

- **MPS GPU acceleration** — automatic device detection (CUDA → MPS → CPU)
- **MPS `grid_sample` workaround** — surgical CPU fallback for the 3 `grid_sample` calls that produce artifacts on MPS; all other ops remain on GPU
- **MPS `.type()` fix** — replaced `tensor.type()` string pattern with `device`/`dtype` throughout the animation pipeline
- **NumPy 2.x compatibility** — replaced deprecated `np.int`/`np.float` with `np.int32`/`np.float64`
- **Expression scale slider** — UI control (0.0–3.0) to adjust mouth movement intensity
- **Audio hash caching** — skip re-encoding identical audio between runs
- **Model caching** — models stay in memory between generations (lazy loading)

### Performance (Apple Silicon)

| Setup                                 | 527 frames  |
| ------------------------------------- | ----------- |
| CPU only                              | ~2+ hours   |
| MPS + CPU grid_sample fallback        | ~10 minutes |
| MPS + `PYTORCH_ENABLE_MPS_FALLBACK=0` | ~5 minutes  |

> **Tip:** Set `PYTORCH_ENABLE_MPS_FALLBACK=0` in your environment for best performance.
> The code handles the necessary CPU fallbacks explicitly.

### Tips

- Use **`expressionScale` 1.5–2.0** for more pronounced lip movement
- Enable **`stillMode`** to eliminate head warping/stretching
- Try different **`poseStyle`** values (0–46) for varied head motion patterns

---

### 版权声明（Copyright）

- [SadTalker](https://github.com/OpenTalker/SadTalker)
- Original ComfyUI node by [haomole](https://github.com/haomole/Comfyui-SadTalker)

### 注意（Notice）

- 首次开发插件，节点可能存在问题，如果遇到了困难，请提交 Issues.（This is the first time to develop a plugin. There may be problems with the node. If you run into difficulties, please submit Issues.）
- 使用ComfyUi-aki-v1.3.7z（新版本未适配）

### 例子（Examples）

![Workflow](./examples/workflow.png)

### 可能遇到的问题(Problems That You May Have)

- 如果报错 audio 不存在或者未定义，请升级 comfyui.(If you get the error that audio does not exist or is undefined, upgrade comfyui.)
- 如果 video 显示异常，请刷新浏览器.（Reload your browser if the video displays abnormally.）
- 如果报错：FileNotFoundError: [Errno 2] No such file or directory: 'F:\\\\ComfyUI-aki-v1.3\\output\\6b5735c4-ef50-4933-a34d-ccbad3b5936d.mp4'，请下载ffmpeg并且将ffmpeg/bin目录加入环境变量中.（If you get an error: FileNotFoundError: [Errno 2] No such file or directory: 'F:\\\\ComfyUI-aki-v1.3\\output\\6b5735c4-ef50-4933-a34d-ccbad3b5936d.mp4', download ffmpeg and add the ffmpeg/bin directory to the environment variable.）

### 安装（Install）

1. ...custom_nodes\Comfyui-SadTalker\SadTalker\checkpoints\
   - SadTalker_V0.0.2_256.safetensors（691MB）
   - SadTalker_V0.0.2_512.safetensors（691MB）
   - mapping_00109-model.pth.tar（148MB）
   - mapping_00229-model.pth.tar（148MB）
2. ...(comfyui root)\gfpgan\weights\
   - alignment_WFLW_4HG.pth（184MB）
   - detection_Resnet50_Final.pth（104MB）
   - GFPGANv1.4.pth（332MB）
   - parsing_parsenet.pth（81.3MB）

### 联系我（Contact Me）

<image src='./examples/qq.jpg' style="width:30%;"></image>
