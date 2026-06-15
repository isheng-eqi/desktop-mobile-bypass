# Playwright 常用模式

## 基础模板：打开移动端限定页面

```python
from playwright.sync_api import sync_playwright
import time

with sync_playwright() as p:
    browser = p.chromium.launch(headless=False, args=['--start-maximized'])
    context = browser.new_context(
        user_agent='Mozilla/5.0 (iPhone; CPU iPhone OS 16_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/16.0 Mobile/15E148 Safari/604.1',
        locale='zh-CN',
        no_viewport=True
    )
    page = context.new_page()
    page.goto(url, timeout=30000, wait_until='networkidle')
    print('OK')
    while browser.is_connected():
        time.sleep(2)
```

## 拦截网络请求（API 发现）

```python
all_requests = []

def on_request(request):
    all_requests.append({
        'type': 'REQ',
        'url': request.url,
        'method': request.method,
        'post_data': request.post_data
    })

def on_response(response):
    all_requests.append({
        'type': 'RES',
        'url': response.url,
        'status': response.status,
        'content_type': response.headers.get('content-type', '')
    })

page.on('request', on_request)
page.on('response', on_response)

# 页面加载完后查看
for r in all_requests:
    if 'json' in r.get('content_type', ''):
        print(f"[API] {r['url']}")
```

## 提取页面内容

```python
# 全部可见文本
text = page.evaluate('() => document.body.innerText')
lines = text.split('\n')

# CSS 选择器
elements = page.query_selector_all('.search-result .item')

# 截图
page.screenshot(path='screenshot.png', full_page=True)

# 获取 HTML
html = page.content()
```

## 提取 Vue 渲染后的数据

```python
data = page.evaluate('''() => {
    const app = document.querySelector('#app');
    if (app && app.__vue_app__) {
        const vm = app.__vue_app__;
        // 遍历组件树查找数据...
    }
    return null;
}''')
```

## 翻页抓取

```python
for pg in range(1, total_pages + 1):
    page.goto(f'{base_url}&page={pg}', wait_until='networkidle')
    page.wait_for_timeout(2000)  # 等待渲染
    # 提取当前页数据
```

## HTTP 直连 API（无需浏览器）

```python
import requests

headers = {
    'User-Agent': 'Mozilla/5.0 (iPhone; ...)',
    'Referer': 'https://www.example.com/'
}

r = requests.get('https://api.example.com/v1/data', headers=headers)
# 注意：响应可能加密，需要浏览器执行 JS 解密
```

## 常见问题

### 响应数据加密

部分网站的 API 返回 JSON 格式如 `{"data": "Bojm4aUcXSRs..."}`，
前端通过 JS 解密。此时必须用 Playwright 渲染后提取解密内容。

### 窗口闪烁

`headless=True` 可避免窗口出现，但某些网站检测无头模式。
优先用 `headless=False` 保证兼容性。
