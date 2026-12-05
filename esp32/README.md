# ESP32 通讯测试页（GitHub Pages）

线上地址：`https://ai.oldking.wang/esp32/`

这是第一阶段 ESP32 测试页的公网静态版本。页面本身只包含 HTML/CSS/JS，通过浏览器直接请求 ESP32 的局域网 HTTP API；不使用 HTTPS 隧道、反向代理、MQTT、WebSocket 中转、云函数或端口映射。

## 工作原理

公网 HTTPS 页面访问局域网 `http://192.168.x.x` 时，Chrome 142 及以上版本会使用 **Local Network Access（LNA）**：

1. 页面发起带 `targetAddressSpace: "local"` 的 `fetch` 请求。
2. 浏览器弹出「查找并连接本地网络上的任何设备」权限提示；允许后请求才会发往 ESP32。
3. 只有 ESP32 返回有效设备信息，页面才显示「设备已连接」。

参考：<https://developer.chrome.com/blog/local-network-access>

## 使用方式

### 公网 HTTPS（GitHub Pages）

1. 手机或电脑连接与 ESP32 相同的 Wi-Fi。
2. Chrome 打开 <https://ai.oldking.wang/esp32/>。
3. 输入 ESP32 屏幕上的 8 位连接码，点击「连接设备」。
4. 浏览器询问局域网访问权限时选择允许。
5. 连接成功后点击「发送」，ESP32 屏幕应显示「收到指令」。

### Mac 本地 HTTP

```bash
cd "/Users/eran/WorkGround/OldKingStudio/ESP32/修仙挂机桌宠/阶段验证/第一阶段"
./run.command
```

本地页面与线上页面使用同一份代码和相同的请求参数，只是本地 HTTP 页面不显示 LNA 权限说明。

## 浏览器要求

- Mac / Android：Chrome 142 及以上。
- iPhone Safari、iPhone Chrome 暂不作为本阶段验收条件。
- 必须与 ESP32 处于同一局域网；公网页面只负责加载 UI，设备请求仍走局域网直连。

## 排错

- 一直停在「连接中」：确认 ESP32 在线、IP 未变化、手机/电脑与设备在同一 Wi-Fi；查看页面日志中的请求地址、耗时和浏览器原始错误。
- 没有权限弹窗且请求失败：在 Chrome 网站设置中检查该站点的「本地网络」权限，或清除站点权限后重试。
- 页面仍是旧版：GitHub Pages 有约 10 分钟缓存，可用 `https://ai.oldking.wang/esp32/?v=lna` 强制刷新。
- 设备 IP 变化：连接码会校验返回的设备 IP，需使用屏幕/串口显示的当前 IP 对应的连接码。

## 文件

- `index.html`：单文件页面，无外部依赖。
- 本地副本：`阶段验证/第一阶段/web/index.html`。
