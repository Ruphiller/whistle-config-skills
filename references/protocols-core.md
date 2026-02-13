# 核心协议参考

Whistle 核心代理协议详细说明。这些是最常用的协议，涵盖代理转发、文件映射、调试工具等基础功能。

## 目录

- [代理转发类协议](#代理转发类协议)
- [文件映射类协议](#文件映射类协议)
- [调试工具类协议](#调试工具类协议)
- [网络模拟类协议](#网络模拟类协议)
- [其他常用协议](#其他常用协议)

## 代理转发类协议

### host://

修改 DNS 解析，将域名指向特定 IP 和端口。

**语法**:
```txt
pattern host://ip:port
pattern host://domain:port
pattern ip:port  # 简写形式
```

**示例**:
```txt
# 将域名解析到本地
www.example.com 127.0.0.1:5173
www.example.com host://127.0.0.1:5173

# 解析到其他域名
www.example.com host://www.test.com:8080

# 仅指定 IP（使用默认端口）
www.example.com 127.0.0.1
```

**使用场景**:
- 本地开发：将线上域名指向本地开发服务器
- 测试环境：将域名指向测试服务器 IP
- 多环境切换：快速切换不同环境的服务器

**注意事项**:
- 端口号可选，默认使用请求的原始端口（HTTP 80, HTTPS 443）
- 支持 IPv4 和 IPv6
- 可以与其他协议组合使用

---

### proxy://

通过 HTTP 代理转发请求。

**语法**:
```txt
pattern proxy://proxyHost:proxyPort
pattern proxy://username:password@proxyHost:proxyPort  # 带认证
```

**示例**:
```txt
# 基本代理
www.example.com proxy://127.0.0.1:8080

# 带认证的代理
www.example.com proxy://user:pass@proxy.example.com:8080

# 代理特定路径
www.example.com/api proxy://internal-proxy:3128
```

**使用场景**:
- 请求转发到上游代理
- 通过公司代理访问外网
- 代理链（多级代理）

---

### socks://

通过 SOCKS5 代理转发请求。

**语法**:
```txt
pattern socks://socksHost:socksPort
pattern socks://username:password@socksHost:socksPort  # 带认证
```

**示例**:
```txt
# 基本 SOCKS 代理
www.example.com socks://127.0.0.1:1080

# 带认证
www.example.com socks://user:pass@socks.example.com:1080

# 仅代理特定域名
*.blocked-site.com socks://127.0.0.1:1080
```

**使用场景**:
- 通过 SOCKS 代理访问受限网络
- SSH 隧道代理（`ssh -D 1080`）
- 与其他代理工具配合使用

---

### https-proxy://

通过 HTTPS 代理转发请求。

**语法**:
```txt
pattern https-proxy://proxyHost:proxyPort
pattern https-proxy://username:password@proxyHost:proxyPort
```

**示例**:
```txt
# HTTPS 代理
www.example.com https-proxy://secure-proxy.example.com:443

# 带认证
www.example.com https-proxy://user:pass@proxy.example.com:8443
```

**使用场景**:
- 通过加密代理转发请求
- 企业安全代理

---

### http:// / https://

直接指定目标服务器地址（URL 转发）。

**语法**:
```txt
pattern http://targetHost:port/path
pattern https://targetHost:port/path
```

**示例**:
```txt
# 转发到不同域名
www.example.com http://www.test.com

# 转发到不同路径
www.example.com/api http://api.example.com/v1

# 转发到本地服务器
www.example.com http://localhost:3000

# 保持路径（自动拼接原始路径）
www.example.com/user/profile http://localhost:3000
# 请求 www.example.com/user/profile 会转发到 http://localhost:3000/user/profile
```

**使用场景**:
- 简单的 URL 重定向
- 本地开发服务器代理
- API 网关模拟

**注意事项**:
- 原始请求的路径会自动拼接到目标 URL
- 如果需要完全替换路径，使用完整 URL

## 文件映射类协议

### file://

将请求映射到本地文件、目录或内联内容。

**语法**:
```txt
# 本地文件（绝对路径）
pattern file:///absolute/path/to/file

# 本地目录
pattern file:///absolute/path/to/directory

# 内联内容
pattern file://(content)

# Values 引用
pattern file://{valueName}

# 远程 URL
pattern file://https://example.com/resource

# 模板字符串
pattern file://`{templateName}`
```

**示例**:

**映射到本地文件**:
```txt
# 单个文件
www.example.com/index.html file:///User/name/project/dist/index.html

# 目录（自动匹配路径）
www.example.com/static file:///User/name/project/static
# 请求 www.example.com/static/css/main.css 会映射到 /User/name/project/static/css/main.css
```

**内联内容**:
```txt
# JSON
www.example.com/api/data file://({"status":"ok","data":[]})

# HTML
www.example.com/test.html file://(<html><body>Test</body></html>)

# JSONP
www.example.com/jsonp file://`(${query.callback}({"status":"ok"}))`
```

**Values 引用**:
```txt
# 引用 Values 面板中的内容
www.example.com/api/user file://{user-data.json}
www.example.com/template.html file://{html-template}
```

**远程 URL**:
```txt
# 从远程加载内容
www.example.com/config file://https://cdn.example.com/config.json
```

**使用场景**:
- 本地开发：映射静态资源到本地目录
- API Mock：返回预定义的 JSON 数据
- 测试：替换线上资源为本地测试文件
- 模板：使用远程或本地模板

**注意事项**:
- Windows 路径使用正斜杠：`file:///C:/Users/name/file.txt`
- 目录映射会自动匹配子路径
- 内联内容使用括号包裹：`file://(content)`
- Values 引用使用花括号：`file://{name}`
- 模板字符串使用反引号：`file://\`{name}\``

---

### xfile://

带回退的文件映射。如果本地文件不存在，会继续请求服务器。

**语法**:
```txt
pattern xfile:///path/to/file
pattern xfile://(content)
pattern xfile://{valueName}
```

**示例**:
```txt
# 优先使用本地文件，不存在则请求服务器
www.example.com/static xfile:///User/name/project/static

# 优先使用 mock 数据，失败则请求真实 API
www.example.com/api/data xfile://{mock-data.json}
```

**使用场景**:
- 部分本地开发：仅替换已修改的文件
- 渐进式测试：部分使用 mock 数据
- 灰度测试：本地文件存在时使用本地版本

**与 file:// 的区别**:
- `file://`: 强制使用本地内容，不存在则返回 404
- `xfile://`: 本地不存在时回退到服务器请求

## 调试工具类协议

### weinre://

启用 Weinre 远程 DOM 调试工具，可以在桌面浏览器调试移动端页面。

**语法**:
```txt
pattern weinre://debugId
```

**示例**:
```txt
# 为特定域名启用 weinre
www.example.com weinre://myapp

# 调试移动端页面
m.example.com weinre://mobile-debug

# 调试多个页面（使用不同 ID）
www.example.com weinre://page1
www.test.com weinre://page2
```

**使用方法**:
1. 添加规则启用 weinre
2. 访问目标页面，whistle 会自动注入 weinre 脚本
3. 在 whistle UI 的 Weinre 面板中选择对应的 debugId
4. 使用调试面板检查 DOM、样式、执行 JS 等

**使用场景**:
- 移动端页面调试
- 无法直接打开 DevTools 的环境
- 远程设备调试

---

### log://

捕获页面的 console 日志（console.log、error、warn 等）。

**语法**:
```txt
pattern log://
pattern log://logName
```

**示例**:
```txt
# 捕获所有日志
www.example.com log://

# 指定日志名称（便于区分）
www.example.com log://main-site
m.example.com log://mobile-site
```

**使用方法**:
1. 添加规则启用日志捕获
2. 访问目标页面
3. 在 whistle UI 的 Log 面板中查看捕获的日志

**使用场景**:
- 移动端调试（移动设备无法打开控制台）
- 捕获页面运行时错误
- 监控第三方脚本日志

---

### weinre:// + log:// 组合

可以同时使用 weinre 和 log 进行全面调试。

**示例**:
```txt
# 同时启用 DOM 调试和日志捕获
www.example.com weinre://myapp log://myapp-logs
```

## 网络模拟类协议

### reqSpeed:// / resSpeed://

限制请求/响应的传输速度，模拟慢速网络。

**语法**:
```txt
pattern reqSpeed://speed
pattern resSpeed://speed
```

**速度单位**:
- 数字：KB/s（例如：`100` = 100 KB/s）
- 带单位：`100k`、`1m`、`10M`

**示例**:
```txt
# 限制响应速度为 100 KB/s
www.example.com resSpeed://100

# 限制请求和响应速度
www.example.com reqSpeed://50 resSpeed://50

# 模拟 2G 网络（慢速）
www.example.com resSpeed://20k

# 模拟 4G 网络
www.example.com resSpeed://1m
```

**使用场景**:
- 测试慢速网络下的用户体验
- 测试加载动画和占位符
- 性能优化验证

---

### reqDelay:// / resDelay://

为请求/响应添加延迟，模拟网络延迟。

**语法**:
```txt
pattern reqDelay://milliseconds
pattern resDelay://milliseconds
```

**示例**:
```txt
# 响应延迟 3 秒
www.example.com resDelay://3000

# 请求延迟 1 秒
www.example.com reqDelay://1000

# 模拟高延迟 API
www.example.com/api resDelay://5000
```

**使用场景**:
- 测试加载状态和超时处理
- 模拟慢速 API
- 测试用户耐心（UX 研究）

---

### reqSpeed + resDelay 组合

可以组合使用限速和延迟，模拟真实的弱网环境。

**示例**:
```txt
# 模拟 3G 网络：延迟 500ms + 限速 100 KB/s
www.example.com resDelay://500 resSpeed://100
```

## 其他常用协议

### disable://

禁用请求，返回空响应。

**语法**:
```txt
pattern disable://
```

**示例**:
```txt
# 禁用广告脚本
ad.doubleclick.net disable://
analytics.google.com disable://

# 禁用特定资源
www.example.com/tracker.js disable://
```

**使用场景**:
- 屏蔽广告和追踪脚本
- 禁用不需要的资源
- 测试资源缺失情况

---

### redirect://

HTTP 重定向（301/302）。

**语法**:
```txt
pattern redirect://targetUrl
pattern redirect://statusCode@targetUrl
```

**示例**:
```txt
# 302 重定向（默认）
www.example.com/old redirect://http://www.example.com/new

# 301 永久重定向
www.example.com/old redirect://301@http://www.example.com/new

# 重定向到 HTTPS
http://www.example.com redirect://https://www.example.com
```

**使用场景**:
- 测试重定向逻辑
- HTTP 到 HTTPS 转换
- URL 迁移测试

---

### attachment://

强制浏览器下载响应内容（设置 Content-Disposition 头）。

**语法**:
```txt
pattern attachment://
pattern attachment://filename
```

**示例**:
```txt
# 强制下载
www.example.com/file.pdf attachment://

# 指定下载文件名
www.example.com/data attachment://report.json
```

**使用场景**:
- 测试文件下载功能
- 强制保存原本在浏览器打开的文件

---

### method://

修改请求方法。

**语法**:
```txt
pattern method://METHOD
```

**示例**:
```txt
# 将 POST 改为 GET
www.example.com/api method://GET

# 将 GET 改为 POST
www.example.com/submit method://POST
```

**使用场景**:
- 测试不同请求方法
- 绕过方法限制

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

# 自定义状态消息
www.example.com/custom statusCode://200 OK
```

**使用场景**:
- 测试错误处理
- 模拟服务器错误
- 绕过错误状态码

## 协议组合使用

多个协议可以组合使用，后面的协议会在前面的基础上生效。

**示例**:
```txt
# host + weinre + log
www.example.com 127.0.0.1:3000 weinre://test log://

# proxy + socks（代理链）
www.example.com proxy://127.0.0.1:8080 socks://127.0.0.1:1080

# file + resDelay（模拟慢速响应）
www.example.com/api file://{mock.json} resDelay://2000

# host + resHeaders（本地服务器 + CORS）
www.example.com 127.0.0.1:3000 resHeaders://({"Access-Control-Allow-Origin":"*"})
```

**组合规则**:
- 同类协议后面会覆盖前面（例如两个 `file://`）
- 不同类协议会依次生效
- 使用 `excludeFilter` 和 `includeFilter` 可以精确控制作用范围

## 完整协议列表

Whistle 支持 100+ 种协议，完整列表参见：
- [修改类协议](protocols-modification.md)
- [高级功能](protocols-advanced.md)
- [Whistle 官方协议列表](https://wproxy.org/docs/rules/protocols.html)
