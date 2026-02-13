# 修改类协议参考

Whistle 请求和响应修改协议详细说明。这些协议用于修改 HTTP 请求和响应的各个部分。

## 目录

- [请求修改协议](#请求修改协议)
- [响应修改协议](#响应修改协议)
- [内容注入协议](#内容注入协议)
- [Cookie 和缓存协议](#cookie-和缓存协议)

## 请求修改协议

### reqHeaders://

添加或修改请求头。

**语法**:
```txt
pattern reqHeaders://(headerJSON)
pattern reqHeaders://{valueName}
pattern reqHeaders:///path/to/file
```

**示例**:
```txt
# 添加/修改单个请求头
www.example.com reqHeaders://({"X-Custom-Header":"value"})

# 添加多个请求头
www.example.com reqHeaders://({"Authorization":"Bearer token123","X-App-Id":"myapp"})

# 修改 User-Agent
www.example.com reqHeaders://({"User-Agent":"CustomBot/1.0"})

# 使用 Values 引用
www.example.com reqHeaders://{custom-headers.json}
```

**使用场景**:
- 添加认证令牌（Authorization, API Key）
- 修改 User-Agent 模拟不同设备
- 添加自定义请求头用于测试
- 修改 Referer、Origin 等

**注意事项**:
- 如果请求头已存在，会被覆盖
- 请求头名称不区分大小写
- 使用 JSON 格式：`{"Header-Name":"value"}`

---

### reqBody://

修改或替换请求体。

**语法**:
```txt
pattern reqBody://(body)
pattern reqBody://{valueName}
pattern reqBody:///path/to/file
```

**示例**:
```txt
# 替换 JSON 请求体
www.example.com/api reqBody://({"user":"test","action":"login"})

# 替换表单数据
www.example.com/submit reqBody://name=test&email=test@example.com

# 使用 Values 引用
www.example.com/api reqBody://{request-body.json}

# 从本地文件加载
www.example.com/upload reqBody:///User/name/test-data.json
```

**使用场景**:
- 测试不同的请求参数
- 修复错误的请求数据
- 批量测试接口

**注意事项**:
- 完全替换原始请求体
- 需要确保 Content-Type 匹配
- POST、PUT 等方法才有请求体

---

### reqMerge://

合并修改请求体（仅支持 JSON 和表单数据）。

**语法**:
```txt
pattern reqMerge://(partialJSON)
pattern reqMerge://{valueName}
```

**示例**:
```txt
# 合并 JSON（原始请求体会保留，只修改指定字段）
www.example.com/api reqMerge://({"debugMode":true})

# 合并表单数据
www.example.com/submit reqMerge://extra_field=value

# 使用 Values 引用
www.example.com/api reqMerge://{extra-params.json}
```

**与 reqBody:// 的区别**:
- `reqBody://`: 完全替换
- `reqMerge://`: 合并修改（保留原始数据）

**使用场景**:
- 添加额外参数而不影响原始请求
- 开启调试模式
- 添加测试标识

---

### reqCookies://

添加或修改请求 Cookie。

**语法**:
```txt
pattern reqCookies://(cookieJSON)
pattern reqCookies://{valueName}
```

**示例**:
```txt
# 添加 Cookie
www.example.com reqCookies://({"sessionId":"abc123","userId":"user1"})

# 修改现有 Cookie
www.example.com reqCookies://({"auth":"newtoken"})

# 使用 Values 引用
www.example.com reqCookies://{test-cookies.json}
```

**Cookie 格式**:
```json
{
  "name1": "value1",
  "name2": "value2"
}
```

**使用场景**:
- 注入测试账号的 Cookie
- 修改会话 ID
- 测试不同用户身份

---

### reqCors://

启用请求的 CORS（跨域资源共享）支持，自动添加必要的请求头。

**语法**:
```txt
pattern reqCors://
```

**示例**:
```txt
# 启用 CORS
www.example.com/api reqCors://
```

**自动添加的请求头**:
- `Origin`
- `Access-Control-Request-Method`
- `Access-Control-Request-Headers`

**使用场景**:
- 测试跨域请求
- 模拟浏览器的 CORS 预检请求

---

### reqCharset://

修改请求的字符编码。

**语法**:
```txt
pattern reqCharset://charset
```

**示例**:
```txt
# 使用 UTF-8
www.example.com reqCharset://utf-8

# 使用 GBK
www.example.com reqCharset://gbk
```

**使用场景**:
- 处理编码问题
- 测试不同字符集

---

### reqType://

修改请求的 Content-Type。

**语法**:
```txt
pattern reqType://contentType
```

**示例**:
```txt
# 修改为 JSON
www.example.com/api reqType://application/json

# 修改为表单
www.example.com/submit reqType://application/x-www-form-urlencoded

# 修改为纯文本
www.example.com/data reqType://text/plain
```

**使用场景**:
- 修复错误的 Content-Type
- 测试服务器对不同 Content-Type 的处理

---

### reqPrepend:// / reqAppend://

在请求体前面或后面添加内容。

**语法**:
```txt
pattern reqPrepend://(content)
pattern reqAppend://(content)
```

**示例**:
```txt
# 在请求体前添加内容
www.example.com/api reqPrepend://{"debug":true,

# 在请求体后添加内容
www.example.com/api reqAppend://,"extra":"data"}
```

**使用场景**:
- 修复不完整的 JSON
- 添加额外数据

## 响应修改协议

### resHeaders://

添加或修改响应头。

**语法**:
```txt
pattern resHeaders://(headerJSON)
pattern resHeaders://{valueName}
```

**示例**:
```txt
# 添加 CORS 头
www.example.com resHeaders://({"Access-Control-Allow-Origin":"*","Access-Control-Allow-Methods":"GET,POST,PUT,DELETE"})

# 修改 Content-Type
www.example.com resHeaders://({"Content-Type":"application/json"})

# 添加缓存控制
www.example.com/static resHeaders://({"Cache-Control":"max-age=31536000"})

# 使用 Values 引用
www.example.com resHeaders://{cors-headers.json}
```

**常用响应头**:
```json
{
  "Access-Control-Allow-Origin": "*",
  "Access-Control-Allow-Methods": "GET,POST,PUT,DELETE,OPTIONS",
  "Access-Control-Allow-Headers": "Content-Type,Authorization",
  "Access-Control-Allow-Credentials": "true",
  "Cache-Control": "no-cache",
  "Content-Type": "application/json; charset=utf-8"
}
```

**使用场景**:
- 解决跨域问题（CORS）
- 修改缓存策略
- 添加安全头（CSP、HSTS）
- 修改 Content-Type

---

### resBody://

替换响应体。

**语法**:
```txt
pattern resBody://(body)
pattern resBody://{valueName}
pattern resBody:///path/to/file
```

**示例**:
```txt
# 替换 JSON 响应
www.example.com/api/user resBody://({"id":1,"name":"张三","role":"admin"})

# 替换 HTML
www.example.com/page.html resBody://(<html><body>New Content</body></html>)

# 使用 Values 引用
www.example.com/api/data resBody://{mock-response.json}

# 从本地文件
www.example.com/config resBody:///User/name/test-config.json
```

**使用场景**:
- Mock API 响应
- 替换错误响应
- 测试前端对不同数据的处理

---

### resMerge://

合并修改响应体（仅支持 JSON）。

**语法**:
```txt
pattern resMerge://(partialJSON)
pattern resMerge://{valueName}
```

**示例**:
```txt
# 在原始响应基础上添加字段
www.example.com/api/user resMerge://({"isTestUser":true,"debugMode":true})

# 修改特定字段
www.example.com/api/config resMerge://({"apiUrl":"http://localhost:3000"})

# 使用 Values 引用
www.example.com/api resMerge://{extra-fields.json}
```

**与 resBody:// 的区别**:
- `resBody://`: 完全替换
- `resMerge://`: 合并修改（保留原始响应）

**使用场景**:
- 在真实响应基础上添加测试数据
- 修改配置字段
- 开启调试模式

---

### resCookies://

添加或修改响应 Cookie（Set-Cookie）。

**语法**:
```txt
pattern resCookies://(cookieJSON)
pattern resCookies://{valueName}
```

**示例**:
```txt
# 设置简单 Cookie
www.example.com resCookies://({"sessionId":"test123","userId":"user1"})

# 设置带属性的 Cookie
www.example.com resCookies://({"auth":{"value":"token123","maxAge":3600,"path":"/","httpOnly":true}})

# 使用 Values 引用
www.example.com resCookies://{test-cookies.json}
```

**Cookie 格式**:

**简单格式**:
```json
{
  "name": "value"
}
```

**完整格式**:
```json
{
  "name": {
    "value": "cookieValue",
    "maxAge": 3600,
    "expires": "2024-12-31",
    "path": "/",
    "domain": ".example.com",
    "httpOnly": true,
    "secure": true,
    "sameSite": "Lax"
  }
}
```

**使用场景**:
- 注入测试 Cookie
- 修改会话 Cookie
- 测试 Cookie 安全属性

---

### resCors://

自动添加 CORS 响应头。

**语法**:
```txt
pattern resCors://
pattern resCors://origin
```

**示例**:
```txt
# 允许所有来源
www.example.com/api resCors://

# 指定允许的来源
www.example.com/api resCors://https://www.myapp.com
```

**自动添加的响应头**:
```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET,POST,PUT,DELETE,OPTIONS
Access-Control-Allow-Headers: Content-Type,Authorization
Access-Control-Allow-Credentials: true
```

**使用场景**:
- 快速解决跨域问题
- 开发环境允许跨域请求
- 测试跨域场景

---

### resCharset://

修改响应的字符编码。

**语法**:
```txt
pattern resCharset://charset
```

**示例**:
```txt
# 使用 UTF-8
www.example.com resCharset://utf-8

# 使用 GBK
www.example.com resCharset://gbk
```

**使用场景**:
- 修复编码问题
- 统一字符集

---

### resType://

修改响应的 Content-Type。

**语法**:
```txt
pattern resType://contentType
```

**示例**:
```txt
# 修改为 JSON
www.example.com/data resType://application/json

# 修改为 HTML
www.example.com/page resType://text/html

# 修改为纯文本
www.example.com/file resType://text/plain
```

**使用场景**:
- 修复错误的 Content-Type
- 强制浏览器以特定方式处理响应

---

### statusCode://

修改响应状态码。

**语法**:
```txt
pattern statusCode://code
pattern statusCode://code message
```

**示例**:
```txt
# 返回 404
www.example.com/not-found statusCode://404

# 返回 500 错误
www.example.com/error statusCode://500

# 将错误改为成功
www.example.com/api statusCode://200

# 自定义状态消息
www.example.com/custom statusCode://418 I'm a teapot
```

**使用场景**:
- 测试错误处理
- 模拟服务器错误
- 绕过错误状态码（将 404 改为 200）

---

### resPrepend:// / resAppend://

在响应体前面或后面添加内容。

**语法**:
```txt
pattern resPrepend://(content)
pattern resAppend://(content)
```

**示例**:
```txt
# 在响应前添加内容
www.example.com/api resPrepend://{"success":true,"data":

# 在响应后添加内容
www.example.com/api resAppend://,"timestamp":"2024-01-01"}
```

**使用场景**:
- 修复不完整的响应
- 添加额外数据

## 内容注入协议

### htmlPrepend:// / htmlAppend://

在 HTML 的 `<head>` 或 `</body>` 位置注入内容。

**语法**:
```txt
pattern htmlPrepend://(htmlContent)  # 注入到 <head> 后
pattern htmlAppend://(htmlContent)   # 注入到 </body> 前
```

**示例**:
```txt
# 注入调试脚本
www.example.com htmlAppend://(<script src="https://cdn.example.com/vconsole.min.js"></script>)

# 注入样式
www.example.com htmlPrepend://(<style>body{background:red;}</style>)

# 注入 meta 标签
www.example.com htmlPrepend://(<meta name="viewport" content="width=device-width">)

# 使用 Values 引用
www.example.com htmlAppend://{debug-script.html}
```

**使用场景**:
- 注入调试工具（vConsole、Eruda）
- 添加统计代码
- 修改页面样式
- 注入测试脚本

---

### jsPrepend:// / jsAppend://

在 JS 文件前面或后面注入代码。

**语法**:
```txt
pattern jsPrepend://(jsCode)
pattern jsAppend://(jsCode)
```

**示例**:
```txt
# 在脚本前注入代码
*.js jsPrepend://(console.log('Script loaded');)

# 在脚本后注入代码
www.example.com/app.js jsAppend://(window.__DEBUG__=true;)

# 注入复杂代码（使用 Values）
www.example.com/main.js jsPrepend://{debug-init.js}
```

**使用场景**:
- 注入调试代码
- 修改全局变量
- Hook 函数
- 添加 polyfill

---

### cssPrepend:// / cssAppend://

在 CSS 文件前面或后面注入样式。

**语法**:
```txt
pattern cssPrepend://(cssCode)
pattern cssAppend://(cssCode)
```

**示例**:
```txt
# 在样式前注入
*.css cssPrepend://(body{margin:0;padding:0;})

# 在样式后注入
www.example.com/main.css cssAppend://(.debug-mode{border:2px solid red;})

# 使用 Values 引用
www.example.com/style.css cssAppend://{debug-styles.css}
```

**使用场景**:
- 覆盖默认样式
- 添加调试样式
- CSS 热修复

---

### htmlBody:// / htmlHead://

替换 HTML 的 `<body>` 或 `<head>` 内容。

**语法**:
```txt
pattern htmlBody://(bodyContent)
pattern htmlHead://(headContent)
```

**示例**:
```txt
# 替换 body 内容
www.example.com htmlBody://(<h1>Test Page</h1><p>This is a test</p>)

# 替换 head 内容
www.example.com htmlHead://(<title>New Title</title><meta charset="utf-8">)
```

**使用场景**:
- 快速替换页面内容
- 创建测试页面

## Cookie 和缓存协议

### reqCookies:// / resCookies://

见前面章节。

---

### disable-cache://

禁用缓存，每次都发起真实请求。

**语法**:
```txt
pattern disable-cache://
```

**示例**:
```txt
# 禁用所有缓存
www.example.com disable-cache://

# 禁用静态资源缓存
www.example.com/static disable-cache://
```

**使用场景**:
- 开发时避免缓存干扰
- 测试最新版本
- 调试缓存问题

---

### enable-cache://

强制启用缓存（即使响应头禁用缓存）。

**语法**:
```txt
pattern enable-cache://
```

**示例**:
```txt
# 强制缓存 API 响应
www.example.com/api enable-cache://

# 缓存静态资源
www.example.com/static enable-cache://
```

**使用场景**:
- 减少重复请求
- 测试缓存行为

## 组合使用示例

多个修改协议可以组合使用：

```txt
# 本地开发 + CORS + 调试
www.example.com http://localhost:3000 resCors:// weinre://myapp log://

# Mock 数据 + 延迟 + 自定义头
www.example.com/api file://{mock.json} resDelay://2000 resHeaders://({"X-Mock":"true"})

# 修改请求 + 修改响应
www.example.com/api reqHeaders://({"Authorization":"Bearer test"}) resMerge://({"debug":true})

# 注入脚本 + 注入样式
www.example.com htmlAppend://{debug-script.html} cssAppend://{debug-styles.css}
```

## 完整协议列表

更多协议参见：
- [核心协议](protocols-core.md)
- [高级功能](protocols-advanced.md)
- [Whistle 官方文档](https://wproxy.org/docs/rules/protocols.html)
