# ESP32 通讯测试页（GitHub Pages）

线上地址：`https://ai.oldking.wang/esp32/`

页面本身只有 HTML/CSS/JS，不使用 HTTPS 隧道、反向代理、MQTT、WebSocket 中转、云函数或端口映射。

## 两种通信方式

### 1. 原有 fetch（Mac / Windows / Android Chrome）

公网 HTTPS 页面访问局域网 `http://192.168.x.x` 时，Chrome 142+ 使用 **Local Network Access（LNA）**：

1. 页面发起带 `targetAddressSpace: "local"` 的 `fetch` 请求。
2. 浏览器询问「查找并连接本地网络上的任何设备」权限；允许后请求才会发往 ESP32。
3. 只有 ESP32 返回有效设备信息，页面才显示「设备已连接」。

参考：<https://developer.chrome.com/blog/local-network-access>

### 2. iPhone Safari / Chrome：发送 IOS

iOS 浏览器可能无法完成跨域 fetch，因此页面提供「发送 IOS」按钮：

1. iPhone 与 ESP32 连接同一个 Wi-Fi。
2. 打开 <https://ai.oldking.wang/esp32/>，连接码默认 `C0A81CE0`，也可手动修改。
3. 可以不点「连接设备」，直接点「发送 IOS」。即使连接失败，只要连接码合法，此按钮仍可用。
4. 浏览器顶层跳转到 `http://<连接码解析出的 IP>/ios-command`。
5. ESP32 内置网页通过同源 POST 调用 `/api/command`，屏幕显示「收到指令」3 秒。
6. 网页显示「指令发送成功」，3 秒后自动返回本页。

`/ios-command` 页面完全由 ESP32 固件提供，不依赖外部 JS/CSS/CDN。刷新同一次跳转不会重复执行指令；失败时显示真实错误，并提供「重新发送」「返回测试网页」按钮。

## Mac 本地 HTTP

```bash
cd "/Users/eran/WorkGround/OldKingStudio/ESP32/修仙挂机桌宠/阶段验证/第一阶段"
./run.command
```

本地页面与线上页面使用同一份代码；本地 HTTP 页面不显示 LNA 权限说明。

## 浏览器要求

- Mac / Windows / Android：Chrome 142 及以上。
- iPhone：Safari 或 Chrome，需与 ESP32 在同一 Wi-Fi。
- 公网页面只负责加载 UI，设备请求仍走局域网直连，不经过公网中转。
- iOS 若出现 HTTP 安全提示或局域网访问限制，请记录实际现象；这不等于 ESP32 通信失败。
- iPhone 实机（iOS Chrome）点「连接设备」会必现 `TypeError: Load failed`：iOS 不允许 HTTPS 页面跨源 fetch 局域网 HTTP，属预期现象，不是设备故障。此时直接点「发送 IOS」即可。

## 排错

- 一直停在「连接中」：确认 ESP32 在线、IP 未变化、手机与设备在同一 Wi-Fi；查看页面日志中的请求地址、耗时和原始错误。
- 没有权限弹窗且 fetch 失败：在 Chrome 网站设置中检查该站点的「本地网络」权限，或清除站点权限后重试。
- iOS fetch 失败但需要测试跳转：直接点「发送 IOS」，它不依赖 fetch 或 LNA。
- 页面仍是旧版：GitHub Pages 有约 10 分钟缓存，可先用 `Cmd+Shift+R` 强制刷新，或等待缓存过期。
- 设备 IP 变化：连接码会校验返回的设备 IP，需使用屏幕/串口显示的当前 IP 对应的连接码。

## 文件

- `index.html`：公网测试页，单文件，无外部依赖。
- 本地副本：`阶段验证/第一阶段/web/index.html`。
