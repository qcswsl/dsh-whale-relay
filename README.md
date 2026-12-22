# dsh-whale-relay

**把多组 OpenAI 兼容中继收束成一个 DSH 全局工具：`whale_gpt`。**

聊天、生图、参考图改图、设计概念工作流，全走一个工具。纯 JavaScript，零第三方依赖，配置与代码分离，令牌只留在本机。

> A global multi-group relay tool for DeepSeek Harness (DSH): `whale_gpt` provides `list` / `chat` / `draw` / `design` actions for any OpenAI-compatible chat and image endpoints.

## 功能

- **list** — 列出所有已配置的中继分组、掩码后的令牌、模型清单；`probe: true` 会实测每个令牌可用的模型。
- **chat** — 调文字模型提问，支持自定义 system / model / group / timeout。
- **draw** — 调图像模型生成或编辑图片，支持多张候选、参考图、多种尺寸；模型失败自动在分组内回退。生成的图片直接回到会话，同时保存到本地 `imageDir`。
- **design** — 平面设计工作流：文字模型先出概念 + 配色 + 构图 + 英文生图提示词 → 图像模型出概念图 → 文字模型做方案评审与下一轮建议（评审是纯文本的，看不到成图；可用 `skipReview: true` 跳过）。

## 兼容性

- 开发并测试于 **DSH NEXT 2.0.29-next / dsh 0.3.0-rc.3**。
- `package.json` 声明 `engines.dsh: ^0.3.0-rc.3`。
- 需要 DSH 提供 `tools` 与 `attachments` 服务。
- 系统中需有 `curl`（插件通过 `curl` 发 HTTP 请求，以兼容本地代理）。

## 安装

- **GitHub Release 预构建包**：从 [Releases](https://github.com/qcswsl/dsh-whale-relay/releases) 下载 `dsh-whale-relay.tgz`，交给 DSH 的插件管理器安装。
- **DSH 插件市场**：社区目录收录后，可直接在市场搜索 `dsh-whale-relay` 安装。
- **npm**：npm 分发随后推出；当前请优先使用上面的预构建包。

本地开发时，在 profile 的插件目录使用 `link:` 指向本包；修改配置不需要重启，修改源码后需要重载插件/DSH。

包是纯 JS，**没有安装期脚本**，也不需要构建步骤。

## 配置

默认读取 `~/.config/whale-relay/groups.json`；可用环境变量 `WHALE_RELAY_CONFIG` 指定其他路径。建议权限设为 `600`。

```json
{
  "proxy": "",
  "imageDir": "~/.dsh/whale-relay-images",
  "groups": [
    {
      "name": "my-chat",
      "kind": "chat",
      "base": "https://api.example.com/v1",
      "token": "sk-your-chat-token",
      "models": ["gpt-4o-mini"],
      "defaultModel": "gpt-4o-mini"
    },
    {
      "name": "my-image",
      "kind": "image",
      "base": "https://api.example.com/v1",
      "token": "sk-your-image-token",
      "models": ["gpt-image-1", "my-fallback-image-model"],
      "defaultModel": "gpt-image-1",
      "defaultSize": "1024x1024"
    }
  ]
}
```

说明：

- `kind` 为 `chat` 或 `image`；不写按 `chat` 处理。
- `base` 需为 OpenAI 兼容 API 根路径（含 `/v1` 之类；插件自行拼接 `/chat/completions`、`/images/generations`、`/images/edits`、`/models`）。
- `token` 只在本机配置文件里；`list` 的输出会掩码。**不要把真实令牌提交进仓库。**
- `proxy` 可选：省略或留空则直连；填如 `http://127.0.0.1:8118` 时通过 `curl -x` 走代理。
- `imageDir` 可选；省略时保存到 `~/.dsh/whale-relay-images`。
- 每次调用都会重新读取配置文件，修改分组/令牌/默认模型后无需重启 DSH。
- 若不指定 `group`，同类分组按配置顺序尝试；若不指定 `model`，先试 `defaultModel`，再按 `models` 顺序自动回退（图像任务会逐个实测直到成功）。

## 使用

安装后，在对话中调用全局工具 `whale_gpt`：

```js
// 查看分组；加 probe 实测模型列表
await tools.whale_gpt({ action: "list", probe: true });

// 文字对话
await tools.whale_gpt({ action: "chat", prompt: "帮我列三个标题", system: "你是一位编辑" });

// 出图 / 参考图改图（参考图为本地绝对路径）
await tools.whale_gpt({
  action: "draw",
  prompt: "A minimalist book cover, orange and black, bold geometric shapes",
  images: ["/abs/path/to/reference.png"],
  size: "1024x1024",
  n: 1
});

// 平面设计工作流
await tools.whale_gpt({
  action: "design",
  prompt: "Design a square premium collector box lid for a music art book…",
  images: ["/abs/path/to/moodboard.png", "/abs/path/to/keyvisual.png"],
  skipReview: false
});
```

### 参数速查

| 参数 | 用于 | 说明 |
|---|---|---|
| `action` | 全部 | `list` / `chat` / `draw` / `design` |
| `prompt` | chat / draw / design | chat 的消息；draw 最长 1000 字符；design 为设计需求 |
| `system` | chat | 可选系统提示词 |
| `group` | chat / draw / design | 指定配置里的分组 `name`；聊天组用于 design 的方案/评审，图像组用于出图 |
| `model` | chat / draw / design | 可选，覆盖默认模型（design 的 model 作用于图像步骤） |
| `images` | draw / design | 本地图片绝对路径数组；建议 design 最多 4 张。draw 走图像编辑（`/images/edits`）；design 先让文字模型看图，再让图像模型按参考图编辑 |
| `size` | draw / design | `1024x1024`（默认）/ `1536x1024` / `1024x1536` / `auto`，取决于上游支持 |
| `n` | draw / design | 1–10，默认 1 |
| `probe` | list | 实测每个令牌的 `/v1/models` |
| `skipReview` | design | 跳过最后一步文字评审 |
| `timeoutSec` | chat/design | 文字请求/步骤超时秒数（默认 120s） |
| `attemptTimeoutSec` | draw | 单个图像任务最长等待秒数（默认 120s） |
| `noProxy` | 全部 | 本次调用不走代理 |

返回结构：`{ text, images, meta }`；`images` 是附件引用数组，同时文件路径在 `meta.files`。

## 隐私与安全

- 本插件**不收集遥测**，不会把密钥回传第三方；令牌只在请求对应分组时放进 `Authorization` 头发往该分组的 `base`。
- 使用时，提示词/参考图/生成图会发给你配置的模型提供方；请自行确认提供方的条款。
- `list` 会掩码令牌；但请勿公开分享你的 `groups.json`。
- 本包不包含任何令牌或密钥；发布前已扫描。
- 请在可信网络/设备上运行；不要将含有他人隐私或未授权版权的素材上传到不信任的服务。

## 已知限制

- `design` 的评审阶段是文字模型按方案文本评审，**看不到实际生成的图片**；需要基于成图的评审请另行看图。
- v0.1.0 尚未暴露图像 `quality` 参数；实际质量/耗时由上游默认值和模型决定。
- 不同中继对 `/images/edits` 的多参考图、异步任务、模型别名等兼容性不同；遇到失败先看 `meta` / 返回错误。
- 生成一张高细节图片可能需要数十秒；`whale_gpt` 工具超时 900s，可用 `attemptTimeoutSec` 调整单次等待。
- 文字模型的回答或生成图可能出错；不要不经人工复核直接用于正式出版或合规场景。

## 开发

```sh
node --check src/index.js     # 语法检查
npm pack --dry-run            # 查看发布包内容
```

结构：

- `src/index.js` — 完整实现（单文件）
- `cordis.patch.yml` — bundle 声明，插入 `dsh-whale-relay` 插件行
- `package.json` — `dsh.bundle.patch` 指向 `cordis.patch.yml`
- `dsh.plugin.json` — 入口元数据（兼容旧版）

## 许可

[MIT](./LICENSE) © 2026 qcswsl
