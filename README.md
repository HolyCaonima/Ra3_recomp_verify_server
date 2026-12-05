# Red Alert 3 Recomp 启动器版本准入

此公开仓库仅存静态 JSON 和说明，无需服务器、GitHub Actions 或 GitHub Pages。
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

启动/返回启动器时联网验证，验证期间 Play 灰色。网络错误、非 200 响应、超时或配置格式错误
均禁止进入，背景变灰并在画面中央显示原因和“重新验证”；验证通过后不显示重试按钮。
重试过程中隐藏按钮、显示验证中，通过后自动关闭遮罩。不保存允许进入的离线缓存；开放状态最多有效五分钟，
启动器保持打开时会自动重新验证。GitHub 内容分发可能有短暂更新延迟，可点击重新验证。

同一规则适用于普通游戏、Mod 和录像的启动按钮。验证仅属于启动器：不进行账号登录、
不上传 CD Key 或玩家资料、不修改游戏逻辑，也不会终止已经进入的游戏。
尚未接入此机制的旧安装包不会受到该文件控制。

开发端更新 `liftingCPath/hosts/common/recomp_version.h` 中的 `RA3_RECOMP_VERSION` 后重新构建即可发布新版本。
Dev/Release 和各平台使用同一个产品版本条目。
