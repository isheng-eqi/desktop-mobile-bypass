---
name: desktop-mobile-bypass
description: >-
  桌面端访问移动端限定网站的通用方案。用 Playwright 覆盖 navigator.userAgent 绕过
  设备检测，同时规避反调试脚本。附带 JS 渲染页面的 API 逆向与数据抓取能力。
when_to_use: >-
  用户需要从桌面浏览器访问一个仅限移动端的网站（跳转到提示页），
  或者在无需手动操作的情况下查看/抓取此类网站的 JS 渲染内容。
  典型触发："帮我打开这个手机页面""这个网站只能在手机上打开怎么办"
  "帮我看看这个移动站的内容""抓一下这个网站的搜索结果"
version: "1.1"
dependencies: python>=3.10, playwright, requests
---

# 桌面端绕过移动设备检测

## 核心问题

网站通过 JS 检测 `navigator.userAgent` 判断设备类型，桌面端即重定向到提示页。

**Chrome 的 `--user-agent` 命令行参数只改 HTTP 请求头，改不了 JS 层的 `navigator.userAgent`**，
Vue/React 前端路由检测后照样跳转。F12 设备模拟也会触发反调试脚本（无限 `debugger`）。

## 解决方案：Playwright 覆盖 UA

Playwright 在浏览器内核层面覆盖 `navigator.userAgent`，同时不依赖 DevTools，
不会触发反调试脚本。注意：Playwright 用的**自带 Chromium**，不是用户系统里装的 Chrome。

---

## 执行流程

```
① 确认目标 → ② 后台启动 Playwright → ③ （可选）抓取内容
```

---

## ① 确认目标

获得用户要访问的完整 URL。如果只给关键词或域名，先确认再继续。

---

## ② 后台启动 Playwright

**必须在 Bash 中使用 `run_in_background: true` + 脚本末尾 `&`**，
否则 `while browser.is_connected()` 会阻塞终端。

### 固定模式（不让终端卡死）：

```bash
# Bash call with: run_in_background=true, timeout=15000

python -u -c "
from playwright.sync_api import sync_playwright
import time
with sync_playwright() as p:
    b = p.chromium.launch(headless=False, args=['--start-maximized'])
    c = b.new_context(
        user_agent='Mozilla/5.0 (iPhone; CPU iPhone OS 16_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/16.0 Mobile/15E148 Safari/604.1',
        locale='zh-CN',
        no_viewport=True
    )
    pg = c.new_page()
    pg.goto('TARGET_URL', timeout=30000, wait_until='load')
    time.sleep(5)
    print('OK', flush=True)
    while b.is_connected(): time.sleep(2)
" &
```

### 关键参数说明：

| 参数 | 作用 |
|------|------|
| `headless=False` | 显示窗口，用户可交互。同时不依赖 DevTools，规避反调试 |
| `user_agent='iPhone...'` | 同时覆盖 HTTP 头 + `navigator.userAgent` |
| `no_viewport=True` | 窗口可自由拖拽缩放，不锁死为手机尺寸 |
| `locale='zh-CN'` | 中文地区，避免页面乱码 |
| `python -u` | 无缓冲输出，日志实时可见（否则缓冲区可能拖到任务结束才刷） |
| `wait_until='load'` | **不用 `networkidle`**！视频/图片类网站永远到不了 idle，会超时白屏 |
| `time.sleep(5)` | 等 Vue/React 前端 JS 渲染完成 |
| `&`（末尾） | 后台运行，终端不阻塞 |
| `run_in_background=true` | 让 Claude Code 感知这是后台任务 |

---

## ③ 内容提取（可选）

### 提取页面可见文本

```python
text = page.evaluate('() => document.body.innerText')
lines = text.split('\n')
```

### 网络请求拦截 → 发现隐藏 API

```python
api_urls = []

def on_request(request):
    api_urls.append({
        'url': request.url,
        'method': request.method,
        'post_data': request.post_data
    })

page.on('request', on_request)
# 页面加载后 api_urls 即为所有请求列表
```

### 翻页批量抓取

```python
for pg in range(1, total_pages + 1):
    page.goto(f'{base_url}&page={pg}', wait_until='networkidle')
    page.wait_for_timeout(2000)
    # 提取当前页数据
```

### 用 requests 直接调 API（响应可能加密）

部分网站 API 返回 JSON 如 `{"data": "B64加密串..."}`，
前端 JS 解密。此时必须用 Playwright 渲染后提取解密内容，
curl/requests 只能拿到密文。

---

## 经验教训

| 坑 | 现象 | 原因 |
|----|------|------|
| `chrome --user-agent` | 仍然跳转提示页 | 只改 HTTP 头，JS `navigator.userAgent` 未变 |
| `viewport=390x844` | 窗口锁死无法放大 | 缺 `no_viewport=True` |
| 脚本不 `&` 后台 | 终端卡死不回显 | `while` 循环阻塞了主线程 |
| `wait_until='networkidle'` | 页面超时白屏 | 视频/图片站在持续加载 blob，永远到不了 idle |
| F12 设备模拟 | 不停弹 debugger | 网站检测 DevTools 并注入断点 |
| curl 拿不到内容 | 只有 `<div id="app">` | 页面全部 JS 渲染 |
| 用户自己浏览器打不开 | Playwright 实例关了 | 它是独立 Chromium，不入用户浏览器 |
| 输出日志为空 | `python -c` 缓冲区不刷 | 需要用 `python -u` + `print(..., flush=True)` |

### 正确方案速查

1. **绕过设备检测** → Playwright `new_context(user_agent=...)`
2. **绕过反调试** → Playwright，不走 DevTools
3. **窗口可缩放** → `no_viewport=True`
4. **终端不回陷** → `run_in_background=true` + 脚本末 `&`

### 用户想在自己浏览器里长期解决

推荐装 **User-Agent Switcher** 浏览器扩展，一键切手机 UA。
缺点是可能仍触发反调试脚本（如果网站有），需要结合 Ctrl+F8 禁用断点。

## 参考文件

| 文件 | 何时查阅 |
|------|---------|
| `references/playwright-patterns.md` | Playwright 常用代码模板（网络拦截/内容提取/翻页） |
