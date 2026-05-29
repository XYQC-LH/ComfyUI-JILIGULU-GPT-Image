# Examples

这个目录用于放 `ComfyUI-JILIGULU-GPT-Image` 的示例工作流和对应截图，也就是叽里咕噜 GPT-Image 插件的案例文件。

## 目录结构

- `text-to-image/workflow.json`
  一个最小纯文生图案例，节点只接提示词，不接参考图。
- `text-to-image/preview.png`
  对应工作流截图，便于在 GitHub 页面直接预览。
- `multi-reference/workflow.json`
  一个多参考图案例，演示把多张 `LoadImage` 输入接到 `JILIGULU GPT-Image-2` 节点，也就是叽里咕噜的出图节点。
- `multi-reference/preview.png`
  对应工作流截图。

## 示例说明

### text-to-image

- 用途：验证插件是否已正确安装、接口是否可以正常出图
- 节点参数：
  - `prompt`: `一个中国美女`
  - `model`: `gpt-image-2`
  - `url`: `https://jiligulu.art`
  - `resolution`: `1K`
  - `aspect_ratio`: `auto`
- 适合场景：
  - 首次安装后的连通性验证
  - 最基础的文生图演示

### multi-reference

- 用途：演示多张参考图输入的接法
- 节点参数：
  - `prompt`: `这几张图片结合在一起`
  - `model`: `gpt-image-2`
  - `url`: `https://jiligulu.art`
  - `resolution`: `1K`
  - `aspect_ratio`: `9:16`
- 当前工作流里有 4 个 `LoadImage` 节点接入了参考图
- 适合场景：
  - 参考图融合
  - 多图风格/主体组合测试

## 使用提醒

- 导入 `multi-reference/workflow.json` 后，建议重新为每个 `LoadImage` 节点选择你本地环境里的图片
- 如果只想验证节点能否出图，优先使用 `text-to-image/workflow.json`
- 截图文件仅用于展示节点接线方式，不影响工作流导入
