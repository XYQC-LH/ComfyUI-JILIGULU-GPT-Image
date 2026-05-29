# ComfyUI JILIGULU GPT-Image

这个自定义插件用于承载 JILIGULU 的 GPT-Image 系列节点，当前默认提供 `gpt-image-2` 节点，不和现有 `banana` 节点混在一起。

## 节点

- 插件名：`ComfyUI-JILIGULU-GPT-Image`
- 显示名：`JILIGULU GPT-Image-2`
- 分类：`JILIGULU`

## 鉴权

节点现在支持两种方式传 key：

1. 直接在节点的 `api_key` 输入里填写
2. 不填 `api_key` 时，回退到环境变量 `JILIGULU_API_KEY`

说明：

- `api_key` 和 `JILIGULU_API_KEY` 至少要有一个
- `JILIGULU_BASE_URL` 默认 `https://jiligulu.art`
- `JILIGULU_TENANT_ID` 按需传

如果你仍然想用环境变量，可以在启动 ComfyUI 前设置：

```powershell
$env:JILIGULU_API_KEY = "your-api-key"
$env:JILIGULU_BASE_URL = "https://jiligulu.art"
$env:JILIGULU_TENANT_ID = "optional-tenant-id"
```

## 参数

- 左侧支持 `image` 到 `image_16`，最多 `16` 张输入图
- `model` 会显示为固定单选项 `gpt-image-2`，用于明确当前节点绑定的模型，但不允许切到其他模型
- `url` 会显示当前节点实际使用的基础地址，默认来自 `JILIGULU_BASE_URL` 或内置默认值，仅展示不可修改
- 如果接了图片，节点会先自动上传到 `assets/upload`，再把返回的 URL 数组写进 `user_inputs["urls"]`
- `resolution` 使用档位输入：`1K / 2K / 4K`
- `aspect_ratio` 使用固定比例选项，例如 `1:1`、`16:9`、`9:16`
- 节点只传“用户意图参数”，即提示词、输入图、分辨率档位和比例
- 普通源 / VIP 源切换，以及最终像素尺寸换算，统一交给后端自动命中
- `1K` 表示“优先最低可用档”，不表示强制走普通源
- 任务轮询已在代码里固定为：最长等待 `15` 分钟、每 `5` 秒轮询一次，节点面板不再展示这两个技术参数

## 请求链路

节点内部调用顺序：

1. `GET /api/v1/models/{model_id}/config`
2. `POST /api/v1/models/{model_id}/run`
3. `GET /api/v1/tasks/{task_id}?include_media_urls=true`
4. 下载结果图并转换为 ComfyUI `IMAGE`

## 输出

节点返回：

1. `image`

## 示例

- 示例目录：`examples/`
- 纯文生图：`examples/text-to-image/workflow.json`
- 纯文生图截图：`examples/text-to-image/preview.png`
- 多参考图生成：`examples/multi-reference/workflow.json`
- 多参考图截图：`examples/multi-reference/preview.png`

补充说明：

- `text-to-image` 是最小可运行案例，直接展示节点基础参数
- `multi-reference` 展示 4 张参考图接入 `JILIGULU GPT-Image-2` 的用法
- `multi-reference` 里的 `LoadImage` 节点绑定的是整理案例时本地文件名，导入到你的环境后，建议手动重新选择参考图
- 更详细的案例说明见 `examples/README.md`
