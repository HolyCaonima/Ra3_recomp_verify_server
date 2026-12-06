# Red Alert 3 Recomp 启动器版本准入

此公开仓库的主分支存放静态 JSON 和说明，Releases 存放启动器资源包附件；无需自建服务器、GitHub Actions 或 GitHub Pages。
启动器读取 `main` 分支的 [`verify.json`](verify.json)：

`https://raw.githubusercontent.com/HolyCaonima/Ra3_recomp_verify_server/main/verify.json`

## 日常修改

编辑 `verify.json` 并提交到 `main`：

- 根级 `enabled: false`：所有接入验证的版本均禁止进入，显示根级 `message`。
- 根级 `enabled: true`：继续检查 `versions` 中与应用 **recomp 版本号完全一致** 的条目。
- 对应版本 `enabled: false`：该版本禁止进入，显示该条目的 `message`。
- 对应版本 `enabled: true`：允许进入。
- 未列出的版本：禁止进入。发布新版本时，先登记新版本再分发应用。

当前接入版本是 `0.1.0`。这是 recomp 产品版本，不是原游戏资源版本 `1.12`。
例如只停用旧版、开放新版：

```json
{
  "schema": 1,
  "enabled": true,
  "message": "目前暂停进入游戏，请稍后重试。",
  "versions": {
    "0.1.0": { "enabled": false, "message": "请更新至 0.1.1。" },
    "0.1.1": { "enabled": true, "message": "" }
  }
}
```

`message` 是可选的纯文本提示，支持中文；只有禁止进入时使用，留空则显示启动器本地化提示。
不要将布尔值写成字符串，例如 `"false"`。不要添加注释、尾逗号、重复键或未知字段。
`schema` 必须为整数 `1`，`enabled` 和 `versions` 必填，每个版本的 `enabled` 必填。
最多 128 个版本，每条提示最多 511 个 UTF-8 字节，文件最多 64 KiB。

## 启动器行为

Shipping 包启动/返回启动器时联网验证，验证期间 Play 灰色。网络错误、非 200 响应、超时或配置格式错误
均禁止进入，背景变灰并在画面中央显示原因和“重新验证”；验证通过后不显示重试按钮。
重试过程中隐藏按钮、显示验证中，通过后自动关闭遮罩。不保存允许进入的离线缓存；开放状态最多有效五分钟，
启动器保持打开时会自动重新验证。GitHub 内容分发可能有短暂更新延迟，可点击重新验证。

同一规则适用于普通游戏、Mod 和录像的启动按钮。验证仅属于启动器：不进行账号登录、
不上传 CD Key 或玩家资料、不修改游戏逻辑，也不会终止已经进入的游戏。
尚未接入此机制的旧安装包不会受到该文件控制。

开发端更新 `liftingCPath/hosts/common/recomp_version.h` 中的 `RA3_RECOMP_VERSION` 后重新构建即可发布新版本。
只有 Shipping 启用版本准入；Dev/Release 不进行版本验证。各平台的 Shipping 使用同一个产品版本条目。

## 游戏资源下载

Android 和 iPad 启动器通过[在线清单](resources/1.12.json)下载 RA3 1.12 完整资源。支持 XZ 的启动器优先获取[新版资源包](https://github.com/HolyCaonima/Ra3_recomp_verify_server/releases/tag/resources-1.12-xz-zh-cn-1)，含英语、繁体中文和简体中文。首次启动默认繁体中文，已有选择会保留。

| 格式 | 下载大小 | 分段 | 整包 SHA-256 |
| --- | ---: | ---: | --- |
| XZ/LZMA2 | 6,537,604,948 字节 | 13 | `41b98a235f1f685f67eb248bc44cf3a4a4a452bb576062dda3a59796a3111184` |
| [旧版 ZIP](https://github.com/HolyCaonima/Ra3_recomp_verify_server/releases/tag/resources-1.12-28a23710) | 7,312,732,708 字节 | 4 | `28a23710354b1218ca93c1e5cb79d6cf461f900289364f72c2d1c25fd51284de` |

新包展开后共 9,466,938,956 字节。安装时请为压缩包和展开后的资源预留空间。启动器会校验各段及整包的 SHA-256，下载中断后可复用已校验分段。本地安装可直接选择完整的 `.data` 文件。

在线清单的顶层字段供旧启动器读取，新启动器读取 `formats["tar.xz"]`。两个清单均包含资源版本、总字节数、整包 SHA-256 和按顺序排列的分段地址、大小与 SHA-256。发布时先核验 Release 附件，再更新本清单。资源更新与 `verify.json` 的版本准入设置独立。

原始游戏资源保留其原始归属与许可，启动器开源许可不适用于这些素材。
