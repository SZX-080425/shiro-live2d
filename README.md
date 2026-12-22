# Shiro · 白龙

一套可直接用于 VTube Studio 的 Live2D 角色模型（Cubism 4.0 MOC3），附带**离线网页互动预览**与**完整制作素材**。

[在线互动预览](https://szx-080425.github.io/shiro-live2d/) · [预览视频](Shiro-Preview.mp4) · [下载模型](Shiro-Live2D.zip) · [下载素材与脚本](Shiro-Source.zip)

[![点击观看 Shiro 预览视频](assets/preview.jpg)](Shiro-Preview.mp4)

## 简介

Shiro（白龙）是一套非官方角色模型：白发双角、精灵耳、白龙翼尾，正面全身立绘。模型包含 **30 个可动绘制部件、30 个参数、5 段动作与 6 个表情**，并配有头发、耳坠、腰链与裙摆的物理效果。

- **VTube Studio 可直接使用**：解压后放入模型目录即可加载，支持面捕、自动眨眼、动作与物理。
- **单文件离线网页预览**：`Shiro-Interactive.html` 内含全部资源，不调用摄像头、麦克风或网络；按住拖动可控制头部与视线，点按角色可打招呼，右上角可切换全身/特写/半身与绿幕背景。
- **完整制作素材**：PSD（2280 × 3800，30 个透明图层）与 Node.js / Python 脚本，可用于改画或重新生成模型。
- **透明背景成品**：MP4 由 Live2D 原生运行库渲染，星空背景仅用于展示。

## 文件清单

| 文件 | 大小 | 说明 |
| --- | --- | --- |
| `Shiro-Interactive.html` | 约 5.0 MB | 单文件离线互动预览，支持桌面与移动端浏览器 |
| `Shiro-Live2D.zip` | 约 3.3 MB | VTube Studio 模型运行包：`Shiro/` 模型目录 + `使用说明.txt` |
| `Shiro-Preview.mp4` | 约 11 MB | 18.5 秒预览视频（1080 × 1440，30 fps） |
| `Shiro-Source.zip` | 约 18 MB | 制作素材：分层 PSD、制作脚本、素材说明 |

## 快速开始

### 在 VTube Studio 中使用

1. 解压 `Shiro-Live2D.zip`。
2. 把整个 `Shiro` 文件夹复制到 VTube Studio 的模型目录：
   - Windows（Steam 版）：通常为 `VTube Studio_Data/StreamingAssets/Live2DModels`
   - macOS（Steam 版）：通常在应用包内 `Contents/Resources/Data/StreamingAssets/Live2DModels`
   - 也可以直接在 VTube Studio 的模型选择界面打开模型目录后复制进去
   - 正确路径示例：`Live2DModels/Shiro/Shiro.model3.json`
3. 重新打开 VTube Studio，选择 `Shiro`，首次载入时运行 Auto-Setup，开启摄像头并正视镜头校准。头像可选 `Shiro/Icon.png`。
4. 使用面捕时，建议把默认待机动作设为 `motions/Tracking.motion3.json`（只驱动龙翼、尾巴和衣袖）；需要自动表演时可改用 `motions/Idle.motion3.json`。

> 移动端可在电脑加载后，通过 Wi-Fi 或受支持的 USB 使用 **Send Model to Phone** 传输；iPhone / iPad 也可用「文件」把整个 `Shiro` 文件夹复制到 VTubeStudio 应用目录的 `Live2DModels`。请保留目录结构，不要单独移动 `.moc3` 或 `texture_00.png`。

### 浏览器预览

直接用支持 WebGL 的浏览器打开 `Shiro-Interactive.html`，或访问[在线预览](https://szx-080425.github.io/shiro-live2d/)。该文件可离线使用；部分手机文件预览器会禁用脚本，此时可换用浏览器或直接观看 MP4。

## 动作与表情

在 VTube Studio 的热键设置中，可为动作与表情分配按键。模型使用标准参数 ID，首次设置由 VTube Studio 在本机生成；未预置个人热键与 `.vtube.json`。

| 动作 | 时长 | 说明 |
| --- | --- | --- |
| `Tracking` | 12 秒循环 | 面捕时为翅膀、尾巴和衣袖提供轻微动作 |
| `Idle` | 12 秒循环 | 眨眼、呼吸、转头和视线移动 |
| `Greeting` | 3.5 秒 | 点头、微笑、单眼眨眼 |
| `Unfurl` | 4 秒 | 抬头展翼，瞳孔出现星光 |
| `Talk` | 6 秒 | 预设口型演示，无声音 |

| 表情 | 说明 |
| --- | --- |
| `Smile` | 微笑 |
| `Blush` | 害羞 |
| `Wink` | 单眼眨眼 |
| `Starlight` | 星瞳 |
| `Pout` | 嘟嘴 |
| `Doze` | 小憩 |

> `Wink` 和 `Doze` 会固定部分眼睛参数；若眼睛不再跟随面捕，请关闭这两个表情并检查待机动作。刘海、侧发、后发、耳坠、腰链和裙摆由 `Shiro.physics3.json` 驱动，建议先保留默认物理强度。

## 制作素材与脚本

`Shiro-Source.zip` 是供改画或继续制作的素材包，成品使用只需要 `Shiro-Live2D.zip`。

- `Shiro-Layers.psd`：2280 × 3800 像素，30 个透明图层，按绘制顺序命名。嘴部默认显示闭口线，张口、星光和红晕默认隐藏；PSD 不含 Live2D 参数或变形器。
- `Build/front.png`、`Build/prompt.txt`：透明正面底图与实际使用的提示词。正面基于项目方提供的三视图参考，经 AI 重绘，并另外制作了眼口、衣领、发束等可动部件；脸部、挂饰与局部纹样与参考图略有差异。
- `Build/` 制作脚本：模型通过脚本直接生成，**没有 Cubism Editor 的 `.cmo3` 工程**。

制作环境：Node.js 24、Python 3.11、NumPy 与 Pillow。在 `Build` 目录中执行：

```bash
npm ci
python -m pip install numpy pillow
node textures.cjs
python actions.py
```

- `textures.cjs`：从 `front.png` 和各部件构建图集，输出 `atlas.json` 与 `Shiro/Shiro.2048/texture_00.png`。
- `rig.py`：定义网格、参数、形变与遮罩。
- `actions.py`：调用 `rig.py`，生成模型及配套的物理、表情、动作文件。
- 可选执行 `node psd.cjs`，从图集导出 `Shiro-Layers.psd`；修改 PSD 后不会自动更新模型。
- 重新生成会更新 `Build/Shiro` 内的同名文件，修改前请先备份。

## 兼容性与验证

- 在 Windows 环境使用 **live2d-py 1.1.1** 调用 Cubism Native 运行库，完成 MOC3 一致性检查，并检查了 30 个绘制部件、30 个参数、5 段动作和 6 个表情。
- **未在 VTube Studio 客户端或移动真机上逐一实测**；不同播放器、系统与相机可能需要调整。
- 其他兼容 Cubism 4.0 MOC3 的播放器，请选择 `Shiro.model3.json` 作为入口。能否自动眨眼、播放动作、同步口型和响应点击由播放器决定。

### 已知限制

- 非官方角色模型，与 Live2D Inc.、VTube Studio 无关。
- 基于正面立绘制作，只能在正面附近做有限角度转动；身体和礼裙部分区域共用网格，极端姿势可能出现局部拉伸。
- 未绑定手指追踪；材料包不含 Cubism Core、Cubism Editor 或 VTube Studio。

## 声明与致谢

- Live2D Cubism SDK / Core 与 VTube Studio 为 Live2D Inc. 的产品，需自行获取并遵守其许可；本仓库不包含这些组件。
- `Build/autorig` 与 `Build/moc3` 的部分代码来自 [henceketh/live2d-autorig-claude](https://github.com/henceketh/live2d-autorig-claude)（MIT），原许可文件随 `Shiro-Source.zip` 提供（`Build/LICENSE-autorig.txt`）。
- 本机渲染与检验使用 [Arkueid/live2d-py](https://github.com/Arkueid/live2d-py)。
- 参考资料：[VTube Studio 模型导入](https://github.com/DenchiSoft/VTubeStudio/wiki/Loading-your-own-Models)、[VTS 模型设置](https://github.com/DenchiSoft/VTubeStudio/wiki/VTS-Model-Settings)、[Live2D MOC3 / Motion3 导出说明](https://docs.live2d.com/zh-CHS/cubism-editor-manual/export-moc3-motion3-files/)。
