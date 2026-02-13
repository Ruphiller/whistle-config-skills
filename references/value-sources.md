# 值来源参考

Whistle Value 来源详细说明，包括内联值、文件引用、远程 URL、模板字符串等。

## 目录

- [内联值](#内联值)
- [Values 引用](#values-引用)
- [本地文件](#本地文件)
- [远程 URL](#远程-url)
- [模板字符串](#模板字符串)
- [嵌入式值](#嵌入式值)
- [最佳实践](#最佳实践)

## 内联值

直接在规则中使用括号包裹内容。

### JSON 内联

**语法**:
```txt
pattern protocol://(jsonContent)
```

**示例**:
```txt
# 简单 JSON
www.example.com/api file://({"status":"ok","data":[]})

# 复杂 JSON
www.example.com/api/user file://({"id":1,"name":"张三","age":25,"roles":["admin","user"]})

# 修改请求头
www.example.com reqHeaders://({"Authorization":"Bearer token123","X-App-Id":"myapp"})

# 修改响应头（CORS）
www.example.com resHeaders://({"Access-Control-Allow-Origin":"*","Access-Control-Allow-Methods":"GET,POST,PUT,DELETE"})
```

**适用场景**:
- 简单的 mock 数据
- 快速测试
- 临时修改

**注意事项**:
- JSON 必须是有效的格式
- 内联内容不宜过长（建议 < 100 字符）
- 特殊字符需要转义（如果包含括号）

---

### HTML 内联

**示例**:
```txt
# 简单 HTML
www.example.com/test.html file://(<html><body><h1>Test</h1></body></html>)

# 带样式
www.example.com/page.html file://(<html><head><style>body{margin:0}</style></head><body>Content</body></html>)
```

---

### 文本内联

**示例**:
```txt
# 纯文本
www.example.com/data.txt file://(This is plain text content)

# CSV
www.example.com/data.csv file://(id,name,age\n1,张三,25\n2,李四,30)

# XML
www.example.com/data.xml file://(<root><item>value</item></root>)
```

---

### JavaScript 内联

**示例**:
```txt
# JSONP
www.example.com/jsonp file://(callback({"status":"ok"}))

# 脚本注入
www.example.com htmlAppend://(<script>console.log('Injected');</script>)

# 修改脚本
www.example.com/app.js jsPrepend://(window.__DEBUG__=true;)
```

---

### 特殊字符处理

如果内容包含括号或特殊字符：

**方法 1：转义**
```txt
# 使用反斜杠转义
www.example.com file://(content with \( and \) parentheses)
```

**方法 2：使用 Values 引用**（推荐）
```txt
# 在 Values 面板创建内容，然后引用
www.example.com file://{complex-content}
```

## Values 引用

引用 whistle UI Values 面板中创建的内容。

### 基本语法

**语法**:
```txt
pattern protocol://{valueName}
```

**步骤**:
1. 在 whistle UI 打开 Values 面板
2. 创建新的 Value，命名为 `valueName`
3. 编辑内容并保存
4. 在规则中使用 `{valueName}` 引用

---

### JSON 值引用

**Values 中创建** `user-data.json`:
```json
{
  "id": 1,
  "name": "张三",
  "email": "zhangsan@example.com",
  "roles": ["admin", "user"],
  "profile": {
    "avatar": "https://example.com/avatar.jpg",
    "bio": "Full stack developer"
  }
}
```

**规则中使用**:
```txt
www.example.com/api/user file://{user-data.json}
```

---

### HTML 值引用

**Values 中创建** `test-page.html`:
```html
<!DOCTYPE html>
<html>
<head>
    <title>Test Page</title>
    <style>
        body { font-family: Arial, sans-serif; }
        .container { max-width: 800px; margin: 0 auto; }
    </style>
</head>
<body>
    <div class="container">
        <h1>Test Page</h1>
        <p>This is a test page.</p>
    </div>
</body>
</html>
```

**规则中使用**:
```txt
www.example.com/test.html file://{test-page.html}
```

---

### JavaScript 值引用

**Values 中创建** `debug-script.js`:
```javascript
console.log('Debug mode enabled');
window.__DEBUG__ = true;
window.__API_URL__ = 'http://localhost:3000';

// Hook fetch
const originalFetch = window.fetch;
window.fetch = function(...args) {
    console.log('Fetch:', args);
    return originalFetch.apply(this, args);
};
```

**规则中使用**:
```txt
www.example.com htmlAppend://(<script>{debug-script.js}</script>)

# 或直接注入
www.example.com jsPrepend://{debug-script.js}
```

---

### CSS 值引用

**Values 中创建** `debug-styles.css`:
```css
body {
    border: 3px solid red !important;
}

.debug-mode {
    position: fixed;
    top: 0;
    right: 0;
    background: rgba(255, 0, 0, 0.8);
    color: white;
    padding: 5px 10px;
    font-size: 12px;
    z-index: 9999;
}
```

**规则中使用**:
```txt
www.example.com cssAppend://{debug-styles.css}
```

---

### 请求/响应头值引用

**Values 中创建** `cors-headers.json`:
```json
{
  "Access-Control-Allow-Origin": "*",
  "Access-Control-Allow-Methods": "GET, POST, PUT, DELETE, OPTIONS",
  "Access-Control-Allow-Headers": "Content-Type, Authorization, X-Requested-With",
  "Access-Control-Allow-Credentials": "true",
  "Access-Control-Max-Age": "86400"
}
```

**规则中使用**:
```txt
www.example.com resHeaders://{cors-headers.json}
```

---

### 复杂 Mock 数据

**Values 中创建** `users-list.json`:
```json
{
  "total": 100,
  "page": 1,
  "pageSize": 20,
  "data": [
    {
      "id": 1,
      "name": "张三",
      "email": "zhangsan@example.com",
      "createdAt": "2024-01-01T00:00:00Z"
    },
    {
      "id": 2,
      "name": "李四",
      "email": "lisi@example.com",
      "createdAt": "2024-01-02T00:00:00Z"
    }
  ]
}
```

**规则中使用**:
```txt
www.example.com/api/users file://{users-list.json}
```

---

### 优势

1. **内容可重用**：多个规则可以引用同一个 Value
2. **易于编辑**：在 Values 面板中集中管理
3. **支持大文件**：没有长度限制
4. **语法高亮**：Values 编辑器支持语法高亮
5. **版本管理**：可以导出和导入

## 本地文件

引用本地文件系统的文件或目录。

### 文件映射

**语法**:
```txt
# Windows
pattern file:///C:/path/to/file

# macOS/Linux
pattern file:///Users/name/path/to/file
pattern file:///home/name/path/to/file
```

**示例**:
```txt
# 映射单个文件
www.example.com/index.html file:///Users/name/project/dist/index.html

# 映射 JSON
www.example.com/api/config file:///Users/name/mocks/config.json

# 映射脚本
www.example.com/app.js file:///Users/name/project/src/app.js
```

---

### 目录映射

**语法**:
```txt
pattern file:///path/to/directory
```

**示例**:
```txt
# 映射整个目录
www.example.com/static file:///Users/name/project/static

# 请求 www.example.com/static/css/main.css
# 映射到 /Users/name/project/static/css/main.css

# 映射构建输出
www.example.com file:///Users/name/project/dist

# 映射 mock 目录
www.example.com/api file:///Users/name/mocks/api
```

**路径匹配规则**:
- whistle 会自动拼接请求路径到目录路径
- 支持多级目录自动匹配

---

### 相对路径

whistle 启动时可以设置工作目录：

```bash
# 设置工作目录
w2 start -S /path/to/project

# 或在配置文件 ~/.whistlerc 中设置
baseDir=/path/to/project
```

然后在规则中使用相对路径：

```txt
# 相对于 baseDir
www.example.com/static file://static
www.example.com/api file://mocks/api
```

---

### 路径注意事项

**Windows 路径**:
```txt
# 使用正斜杠（推荐）
file:///C:/Users/name/project/file.txt

# 或反斜杠
file:///C:\Users\name\project\file.txt

# 不要混用
```

**macOS/Linux 路径**:
```txt
# 绝对路径
file:///Users/name/project/file.txt
file:///home/name/project/file.txt

# 包含空格的路径会自动处理
file:///Users/name/My Projects/file.txt
```

## 远程 URL

引用远程 HTTP/HTTPS 资源。

### 基本语法

**语法**:
```txt
pattern file://https://remote-url.com/resource
pattern file://http://remote-url.com/resource
```

**示例**:
```txt
# 引用远程 JSON
www.example.com/api/config file://https://cdn.example.com/config.json

# 引用远程 HTML 模板
www.example.com/template.html file://https://example.com/templates/base.html

# 引用远程脚本
www.example.com/lib.js file://https://cdn.jsdelivr.net/npm/library@1.0.0/dist/lib.min.js
```

---

### 使用场景

1. **引用 CDN 资源**:
```txt
www.example.com/jquery.js file://https://code.jquery.com/jquery-3.6.0.min.js
```

2. **使用线上配置**:
```txt
www.example.com/config file://https://config.example.com/app-config.json
```

3. **共享 mock 数据**:
```txt
www.example.com/api/data file://https://mock-server.example.com/data.json
```

---

### 注意事项

- 远程资源会被缓存，重启 whistle 后清除缓存
- 需要网络连接
- 注意跨域问题（whistle 会自动处理）
- 远程资源加载失败会影响规则生效

## 模板字符串

使用反引号包裹 Values 引用，支持变量替换。

### 基本语法

**语法**:
```txt
pattern protocol://`{valueName}`
```

**注意**：使用反引号 `` ` `` 而不是普通花括号。

---

### 内置变量

在 Values 中可以使用以下变量：

**请求相关**:
- `${url}` - 完整 URL
- `${method}` - 请求方法（GET, POST 等）
- `${query.paramName}` - URL 查询参数
- `${req.headers.headerName}` - 请求头
- `${req.body}` - 请求体内容

**时间相关**:
- `${now}` - 当前时间戳（毫秒）
- `${date}` - 当前日期（YYYY-MM-DD）
- `${time}` - 当前时间（HH:mm:ss）

**网络相关**:
- `${clientIp}` - 客户端 IP
- `${clientPort}` - 客户端端口
- `${serverIp}` - 服务器 IP
- `${statusCode}` - 响应状态码（仅响应）

---

### 动态 JSON 示例

**Values 中创建** `dynamic-response.json`:
```json
{
  "url": "${url}",
  "method": "${method}",
  "timestamp": ${now},
  "date": "${date}",
  "userId": "${query.userId}",
  "userAgent": "${req.headers.user-agent}",
  "clientIp": "${clientIp}"
}
```

**规则中使用**:
```txt
www.example.com/api/info file://`{dynamic-response.json}`
```

**请求**:
```
GET https://www.example.com/api/info?userId=123
```

**响应**:
```json
{
  "url": "https://www.example.com/api/info?userId=123",
  "method": "GET",
  "timestamp": 1704067200000,
  "date": "2024-01-01",
  "userId": "123",
  "userAgent": "Mozilla/5.0...",
  "clientIp": "127.0.0.1"
}
```

---

### JSONP 回调示例

**Values 中创建** `jsonp-callback.js`:
```javascript
${query.callback}({
  "status": "success",
  "timestamp": ${now},
  "data": []
})
```

**规则中使用**:
```txt
www.example.com/api/jsonp file://`{jsonp-callback.js}`
```

**请求**:
```
GET https://www.example.com/api/jsonp?callback=myCallback
```

**响应**:
```javascript
myCallback({
  "status": "success",
  "timestamp": 1704067200000,
  "data": []
})
```

---

### 条件性内容

**Values 中创建** `conditional-response.json`:
```json
{
  "isAdmin": "${req.headers.x-user-role}",
  "message": "User role: ${req.headers.x-user-role}",
  "timestamp": ${now}
}
```

**规则中使用**:
```txt
www.example.com/api/user file://`{conditional-response.json}`
```

---

### 复杂模板

**Values 中创建** `report-template.html`:
```html
<!DOCTYPE html>
<html>
<head>
    <title>Report - ${date}</title>
</head>
<body>
    <h1>访问报告</h1>
    <p>URL: ${url}</p>
    <p>方法: ${method}</p>
    <p>时间: ${date} ${time}</p>
    <p>客户端: ${clientIp}:${clientPort}</p>
    <p>User-Agent: ${req.headers.user-agent}</p>
</body>
</html>
```

**规则中使用**:
```txt
www.example.com/report file://`{report-template.html}`
```

## 嵌入式值

在规则文件中使用代码块定义值。

### 语法

````txt
```valueName
content here
```

pattern protocol://{valueName}
````

---

### 示例

````txt
# 定义 mock 数据
```user-data.json
{
  "id": 1,
  "name": "张三",
  "email": "zhangsan@example.com"
}
```

# 使用
www.example.com/api/user file://{user-data.json}


# 定义 HTML
```test-page.html
<!DOCTYPE html>
<html>
<head><title>Test</title></head>
<body><h1>Test Page</h1></body>
</html>
```

# 使用
www.example.com/test.html file://{test-page.html}
````

---

### 优势

1. **规则自包含**：值定义和规则在同一文件
2. **便于分享**：导出规则时包含数据
3. **版本控制**：可以放入 Git

### 劣势

1. **不便编辑**：没有语法高亮
2. **难以重用**：每个规则文件独立
3. **不适合大文件**：规则文件会变得冗长

**建议**：简单、短小的值使用嵌入式，复杂的使用 Values 面板。

## 最佳实践

### 1. 选择合适的值来源

| 场景 | 推荐方式 | 原因 |
|------|---------|------|
| 简单测试 | 内联值 | 快速、直观 |
| 复杂 mock | Values 引用 | 易编辑、可重用 |
| 本地开发 | 本地文件 | 直接使用项目文件 |
| 团队共享 | 远程 URL 或 Values | 集中管理 |
| 动态内容 | 模板字符串 | 支持变量替换 |

### 2. 命名规范

**Values 命名**:
- 使用描述性名称：`user-data.json`、`cors-headers.json`
- 包含文件扩展名：便于识别类型
- 使用中划线分隔：`mock-api-response.json`
- 分组命名：`mock-user-data.json`、`mock-order-data.json`

### 3. 组织结构

**按功能分组**:
```txt
# Mock 数据
mock-users.json
mock-orders.json
mock-products.json

# 配置
config-dev.json
config-test.json
config-prod.json

# 调试工具
debug-script.js
debug-styles.css

# 响应头
cors-headers.json
security-headers.json
```

### 4. 内容管理

**Values 面板管理**:
1. 定期清理不用的 Values
2. 添加注释说明用途
3. 使用导出功能备份

**本地文件管理**:
1. 使用专门的目录存放 mock 数据
2. 使用版本控制（Git）
3. 文档化文件路径

### 5. 性能优化

**避免**:
- 过大的内联值（> 1KB）
- 频繁请求远程 URL
- 重复的 Values 内容

**推荐**:
- 大内容使用本地文件或 Values
- 远程资源注意缓存
- 相似内容合并为一个 Value

### 6. 安全注意事项

1. **不要在 Values 中存储敏感信息**（密码、Token）
2. **本地文件路径注意权限**
3. **远程 URL 注意安全性**（HTTPS）
4. **团队共享时脱敏**

## 相关参考

- [核心协议](protocols-core.md)
- [修改协议](protocols-modification.md)
- [高级功能](protocols-advanced.md)
- [Pattern 匹配](pattern-matching.md)
- [Web 开发场景](web-dev-scenarios.md)
- [Whistle 官方文档](https://wproxy.org/docs/rules/operation.html)
