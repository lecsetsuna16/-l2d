# 小木曾雪菜 Live2D 模型

立绘、全身立绘和 Q 版可以分别下载。想看从头到脚的动作，请选全身立绘 v110。

| 模型 | 下载运行包 | 解压后的入口文件 |
| --- | --- | --- |
| **雪菜全身立绘 v110（站姿修订版）** | [下载 ZIP（约 258 MB）](https://github.com/lecsetsuna16/-l2d/releases/download/fullbody-v110-standing/Setsuna-Fullbody-v110-Standing.zip) | `setsuna_psd2live_v001.model3.json` |
| 雪菜立绘 v103 | [下载 ZIP（约 200 MB）](https://github.com/lecsetsuna16/-l2d/releases/download/portrait-v103-chibi-v009/Setsuna-Portrait-v103.zip) | `setsuna_psd2live_v001.model3.json` |
| 雪菜 Q 版 v009 | [下载 ZIP（约 25 MB）](https://github.com/lecsetsuna16/-l2d/releases/download/portrait-v103-chibi-v009/Setsuna-Chibi-v009.zip) | `setsuna_chibi_v004c.model3.json` |

## 在电脑上预览

1. 点击表格里的 **下载 ZIP**，将压缩包完整解压到本地，保留解压后的目录结构。
2. 启动 **Live2D Cubism Viewer (for OW)**。在解压目录里找到表格列出的 `.model3.json` 文件，把它拖进 Viewer 窗口。
3. 看到雪菜后，可在 Viewer 中选择模型表情，或从解压目录的 `motions` 文件夹拖入一个 `.motion3.json` 文件试播动作。

## 在 VTube Studio 中加载

在 VTube Studio 的模型选择界面打开模型文件夹，将解压得到的包含 `.model3.json` 的整个模型文件夹复制进去，再回到模型列表选择雪菜。首次使用时按提示配置面捕和动作快捷键。

运行包包含模型、贴图、表情和动作。聊天时的自动互动由桌宠程序触发，各版本支持的动作有所不同。

[查看立绘 v103 与 Q 版 v009 的发布页](https://github.com/lecsetsuna16/-l2d/releases/tag/portrait-v103-chibi-v009)

## 全身立绘 v110 · 站姿修订

调整了鞋面透视、低跟和脚踝，让默认站姿更自然。踮脚、抬脚招手与小跳仍保留原有动作。已下载初版的用户请重新下载并解压到独立目录。

[查看 v110 发布说明与校验值](https://github.com/lecsetsuna16/-l2d/releases/tag/fullbody-v110-standing) · [下载运行包](https://github.com/lecsetsuna16/-l2d/releases/download/fullbody-v110-standing/Setsuna-Fullbody-v110-Standing.zip)

v110 保留了左右挥手、踮脚、抬脚招手、回眸和微风等 25 组动作与 14 个表情。想对比左右手，可以在 Viewer 中依次试播 `motions/full_tiptoe_wave_left.motion3.json` 和 `motions/full_tiptoe_wave.motion3.json`。

模型内置坐姿参数，瘫坐动作文件暂未发布。运行包不含桌宠程序、面捕热键预设或语音资源。

## 历史全身立绘版本

[全身 v110 初版](https://github.com/lecsetsuna16/-l2d/releases/tag/fullbody-v110)

[下载雪菜全身立绘 v104](https://github.com/lecsetsuna16/-l2d/releases/download/fullbody-v104/Setsuna-Fullbody-v104.zip)。解压后打开包内的 `setsuna_psd2live_v001.model3.json`。在 Viewer 中可试播 `motions/full_tiptoe_wave.motion3.json`（踮脚挥手）和 `motions/full_hop.motion3.json`（原地小跳）。
