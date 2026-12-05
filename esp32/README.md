# ESP32 通讯测试页（GitHub Pages）

线上地址：`https://ai.oldking.wang/esp32/`

这是第一阶段 ESP32 手机测试页的 GitHub Pages 版本。页面本身是纯静态 HTML，直接通过浏览器请求 ESP32 的局域网 HTTP API。

## 两种使用方式

### 1. 同一 Wi-Fi：局域网直连

手机与 ESP32 在同一个局域网时，用 Mac 上的 `run.command` 打开本地 HTTP 页面：

```bash
cd "/Users/eran/WorkGround/OldKingStudio/ESP32/修仙挂机桌宠/阶段验证/第一阶段"
./run.command
```

在页面输入屏幕上的 8 位连接码即可。这种方式不经过 GitHub Pages，也不会有 HTTPS 混合内容问题。

### 2. 外网 / HTTPS：Cloudflare Quick Tunnel

GitHub Pages 强制 HTTPS。浏览器会拦截 HTTPS 页面访问 `http://192.168.x.x` 的请求（混合内容），所以不能把局域网 IP 的 HTTP 地址直接填进线上页面。

在 Mac 上（与 ESP32 同一 Wi-Fi）启动一个临时 HTTPS 隧道：

```bash
# 安装一次
brew install cloudflared

# 把 ESP32 的 80 端口暴露为临时 HTTPS 地址
cloudflared tunnel --url http://192.168.28.224
```

终端会输出类似：

```text
https://random-words.trycloudflare.com
```

把这个 `https://` 地址填入页面里的「设备 API 地址」，再输入连接码。手机使用蜂窝网络也能访问；页面请求先到 Cloudflare，再转发到家里的 ESP32。

也可以直接用查询参数打开，省去手动填写：

```text
https://ai.oldking.wang/esp32/?api=https://random-words.trycloudflare.com&code=C0A81CE0
```

## 注意

- Quick Tunnel 地址是临时的，关闭 `cloudflared` 就失效；重启后会得到新地址。
- 隧道会把 ESP32 的 HTTP API 暴露到公网。当前设备只有连接码定位，没有真正的身份认证；测试结束请立即停止隧道，不要长期开放。
- 设备 IP 变化时，隧道命令里的 `192.168.28.224` 要换成屏幕/串口显示的当前 IP。
- 页面里的「连接码」仍然用于校验设备返回的 IP，避免隧道指向了错误的设备。

## 文件

- `index.html`：单文件页面，无外部依赖。
- 页面逻辑与本地 `阶段验证/第一阶段/web/index.html` 一致，额外支持 HTTPS 隧道地址和混合内容提示。
