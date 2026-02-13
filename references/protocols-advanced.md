# 高级功能参考

Whistle 高级功能详细说明，包括过滤器、规则属性、插件系统等。

## 目录

- [过滤器（Filters）](#过滤器filters)
- [规则属性（Line Props）](#规则属性line-props)
- [规则优先级](#规则优先级)
- [规则继承](#规则继承)
- [插件系统](#插件系统)

## 过滤器（Filters）

过滤器用于精确控制规则的作用范围，支持路径、请求方法、请求头、请求体等多种过滤条件。

### includeFilter://

**仅匹配满足条件的请求**，其他请求不应用规则。

**语法**:
```txt
pattern operation includeFilter://condition
```

### excludeFilter://

**排除满足条件的请求**，其他请求应用规则。

**语法**:
```txt
pattern operation excludeFilter://condition
```

---

### 路径过滤

**语法**:
```txt
includeFilter:///path/pattern
excludeFilter:///path/pattern
```

**示例**:
```txt
# 仅代理 /api 路径
www.example.com http://localhost:3000 includeFilter:///api/*

# 排除 /api 路径（其他路径代理到本地）
www.example.com http://localhost:3000 excludeFilter:///api/*

# 排除多个路径
www.example.com http://localhost:3000 excludeFilter:///api/* excludeFilter:///static/*

# 仅匹配特定文件
www.example.com file://{mock.json} includeFilter:///user/*/profile
```

**路径模式**:
- `/api` - 精确匹配
- `/api/*` - 匹配 /api 下的一级路径
- `/api/**` - 匹配 /api 下的所有路径（多级）
- `*.js` - 匹配所有 .js 文件
- `/user/*/profile` - 通配符匹配

---

### 请求方法过滤

**语法**:
```txt
includeFilter://m:METHOD
excludeFilter://m:METHOD
```

**支持的方法**: GET, POST, PUT, DELETE, PATCH, OPTIONS, HEAD, CONNECT, TRACE

**示例**:
```txt
# 仅 POST 请求
www.example.com/api file://{success.json} includeFilter://m:POST

# 排除 OPTIONS 请求（避免影响 CORS 预检）
www.example.com resCors:// excludeFilter://m:OPTIONS

# 仅 GET 请求
www.example.com/api file://{data.json} includeFilter://m:GET

# 多个方法（使用多个 filter）
www.example.com/api file://{mock.json} includeFilter://m:POST includeFilter://m:PUT
```

---

### 请求头过滤

**语法**:
```txt
includeFilter://reqH:HeaderName=value
includeFilter://reqH:HeaderName=/regex/
excludeFilter://reqH:HeaderName=value
```

**示例**:
```txt
# 仅包含特定 Cookie
www.example.com file://{admin-mock.json} includeFilter://reqH:cookie=/env=dev/

# 仅包含特定 User-Agent
www.example.com file://{mobile.html} includeFilter://reqH:user-agent=/Mobile/i

# 排除包含特定 header
www.example.com operation excludeFilter://reqH:X-Internal-Request=true

# 根据 Authorization 头区分
www.example.com/api file://{admin-data.json} includeFilter://reqH:authorization=/^Bearer admin/
www.example.com/api file://{user-data.json}  # 默认
```

**注意事项**:
- Header 名称不区分大小写
- 支持正则表达式：`/pattern/` 或 `/pattern/i`（不区分大小写）
- 多个 header 条件使用多个 filter

---

### 请求体过滤

**语法**:
```txt
includeFilter://b:keyword
includeFilter://b:/regex/
excludeFilter://b:keyword
```

**示例**:
```txt
# 仅请求体包含特定关键词
www.example.com/search file://{results.json} includeFilter://b:type=advanced

# 正则匹配请求体
www.example.com/api file://{mock.json} includeFilter://b:/"userId":\s*"admin"/

# 排除包含特定内容的请求
www.example.com/api operation excludeFilter://b:test
```

**使用场景**:
- 根据请求参数区分不同 mock 数据
- 过滤测试请求
- 条件性修改请求

---

### 响应头过滤

**语法**:
```txt
includeFilter://resH:HeaderName=value
includeFilter://resH:HeaderName=/regex/
excludeFilter://resH:HeaderName=value
```

**示例**:
```txt
# 仅修改 JSON 响应
www.example.com resMerge://({"debug":true}) includeFilter://resH:content-type=/json/

# 仅处理特定状态码
www.example.com operation includeFilter://resH:status=200
```

**使用场景**:
- 根据响应类型区分处理
- 条件性修改响应

---

### 响应体过滤

**语法**:
```txt
includeFilter://resB:keyword
includeFilter://resB:/regex/
excludeFilter://resB:keyword
```

**示例**:
```txt
# 仅修改包含特定内容的响应
www.example.com resMerge://({"extra":true}) includeFilter://resB:"status":"success"

# 排除包含错误的响应
www.example.com operation excludeFilter://resB:"error"
```

---

### IP 过滤

**语法**:
```txt
includeFilter://i:ip
includeFilter://i:ip/mask
excludeFilter://i:ip
```

**示例**:
```txt
# 仅内网 IP
www.example.com operation includeFilter://i:192.168.0.0/16

# 排除特定 IP
www.example.com operation excludeFilter://i:10.0.0.1
```

---

### 客户端 IP 过滤

**语法**:
```txt
includeFilter://clientIp:ip
excludeFilter://clientIp:ip
```

**示例**:
```txt
# 仅本机请求
www.example.com operation includeFilter://clientIp:127.0.0.1

# 排除特定客户端
www.example.com operation excludeFilter://clientIp:192.168.1.100
```

---

### 协议过滤

**语法**:
```txt
includeFilter://protocol
excludeFilter://protocol
```

**支持的协议**: `http`, `https`, `ws`, `wss`, `tunnel`

**示例**:
```txt
# 仅 HTTPS
www.example.com operation includeFilter://https

# 排除 WebSocket
www.example.com operation excludeFilter://ws excludeFilter://wss

# 仅 HTTP
www.example.com operation includeFilter://http
```

---

### 组合过滤器

多个过滤器可以组合使用，所有条件都必须满足（AND 逻辑）。

**示例**:
```txt
# POST 请求 + /api 路径
www.example.com file://{mock.json} includeFilter://m:POST includeFilter:///api/*

# HTTPS + 排除 /static
www.example.com http://localhost:3000 includeFilter://https excludeFilter:///static/*

# 特定 User-Agent + 特定路径
www.example.com file://{mobile.html} includeFilter://reqH:user-agent=/Mobile/ includeFilter:///app/*

# 复杂场景：POST + JSON + /api 路径
www.example.com file://{mock.json} includeFilter://m:POST includeFilter://reqH:content-type=/json/ includeFilter:///api/*
```

## 规则属性（Line Props）

规则属性用于控制规则的行为和优先级。

### 语法

```txt
pattern operation lineProps://property1,property2
```

### 常用属性

#### enable

启用规则（默认）。

```txt
www.example.com http://localhost:3000 lineProps://enable
```

#### disable

禁用规则（保留规则但不生效）。

```txt
www.example.com http://localhost:3000 lineProps://disable
```

#### priority

设置规则优先级（数字越大优先级越高）。

```txt
# 高优先级（默认 0）
www.example.com/api http://localhost:3000 lineProps://priority=10

# 低优先级
www.example.com/api http://localhost:4000 lineProps://priority=-10
```

#### reqMerge / resMerge

强制使用合并模式（而不是替换）。

```txt
www.example.com/api file://{mock.json} lineProps://resMerge
```

#### reqReplace / resReplace

字符串替换（而不是完全替换）。

```txt
# 将响应中的所有 "old" 替换为 "new"
www.example.com resBody://old=>new lineProps://resReplace
```

#### reqWrite / resWrite

将请求/响应内容写入文件（用于调试）。

```txt
# 保存请求到文件
www.example.com lineProps://reqWrite=/path/to/save/request.txt

# 保存响应到文件
www.example.com lineProps://resWrite=/path/to/save/response.txt
```

#### proxyHost

代理和 host 规则同时生效（默认 host 会覆盖 proxy）。

```txt
# 同时使用 host 和 proxy
www.example.com 127.0.0.1:8080 socks://10.1.1.1:1080 lineProps://proxyHost
```

### 组合使用

```txt
# 高优先级 + 合并模式
www.example.com/api file://{mock.json} lineProps://priority=10,resMerge

# 禁用规则
www.example.com http://localhost:3000 lineProps://disable

# 调试：保存请求和响应
www.example.com lineProps://reqWrite=/tmp/req.txt,resWrite=/tmp/res.txt
```

## 规则优先级

Whistle 规则按以下优先级执行：

### 1. 规则顺序

- 规则从上到下依次执行
- 后面的规则会覆盖前面的相同协议
- 不同协议会累加

**示例**:
```txt
# 规则 1
www.example.com file://{mock1.json}

# 规则 2（会覆盖规则 1）
www.example.com file://{mock2.json}

# 结果：使用 mock2.json
```

### 2. Pattern 精确度

更精确的 pattern 优先级更高：

```txt
# 优先级：从高到低
www.example.com/api/user/123          # 最精确
www.example.com/api/user/*            # 次精确
www.example.com/api/*                 # 较模糊
www.example.com                       # 最模糊
```

### 3. lineProps 优先级

使用 `priority` 属性可以手动控制优先级：

```txt
# 即使在后面，优先级也更高
www.example.com file://{mock2.json} lineProps://priority=-10

# 高优先级规则
www.example.com file://{mock1.json} lineProps://priority=10

# 结果：使用 mock1.json（优先级更高）
```

### 4. 规则组优先级

在 whistle UI 中，可以调整规则组的顺序来控制优先级。

### 优先级策略建议

1. **默认规则在前，特殊规则在后**:
```txt
# 默认：所有请求到本地
www.example.com http://localhost:3000

# 特殊：API 到服务器
www.example.com/api http://api.example.com
```

2. **使用 filter 精确控制**:
```txt
# 不依赖顺序，使用 filter 明确范围
www.example.com http://localhost:3000 excludeFilter:///api/*
www.example.com/api http://api.example.com
```

3. **使用 priority 处理复杂场景**:
```txt
# 复杂规则使用 priority
www.example.com file://{mock.json} lineProps://priority=10
www.example.com/api http://localhost:3000 lineProps://priority=5
www.example.com http://www.backup.com lineProps://priority=0
```

## 规则继承

Whistle 支持规则继承，子规则可以继承父规则的设置。

### 基本继承

```txt
# 父规则
www.example.com reqHeaders://({"X-Custom":"value"})

# 子规则（自动继承父规则的 reqHeaders）
www.example.com/api file://{mock.json}
```

### 覆盖继承

```txt
# 父规则
www.example.com reqHeaders://({"X-Custom":"value1"})

# 子规则（覆盖父规则）
www.example.com/api reqHeaders://({"X-Custom":"value2"})
```

### 累加继承

不同类型的协议会累加：

```txt
# 父规则
www.example.com reqHeaders://({"X-Custom":"value"})

# 子规则（累加，同时生效）
www.example.com/api file://{mock.json}
# 结果：既有 reqHeaders，又有 file 映射
```

## 插件系统

Whistle 支持通过插件扩展功能。

### 安装插件

```bash
# 全局安装插件
npm install -g whistle.inspect

# 重启 whistle
w2 restart
```

### 使用插件

插件会提供新的协议或 UI 功能。

**示例**:
```txt
# 使用 whistle.inspect 插件
www.example.com whistle.inspect://
```

### 常用插件

- **whistle.inspect**: 增强的网络检查工具
- **whistle.script**: 执行自定义 JS 脚本
- **whistle.vase**: 提供 mock 服务器
- **whistle.autoplugin**: 自动代理插件

### 开发插件

参考 [Whistle 插件开发文档](https://wproxy.org/docs/extensions/dev.html)。

## 模板和变量

Whistle 支持在 Values 中使用模板变量。

### 内置变量

在 Values 中创建内容时，可以使用以下变量：

- `${url}` - 完整 URL
- `${method}` - 请求方法
- `${query.paramName}` - URL 查询参数
- `${req.headers.headerName}` - 请求头
- `${req.body}` - 请求体
- `${now}` - 当前时间戳
- `${date}` - 当前日期
- `${clientIp}` - 客户端 IP
- `${clientPort}` - 客户端端口
- `${serverIp}` - 服务器 IP
- `${statusCode}` - 响应状态码

### 使用模板

**步骤 1**: 在 Values 面板创建模板内容（例如 `template.json`）：

```json
{
  "url": "${url}",
  "method": "${method}",
  "timestamp": "${now}",
  "userAgent": "${req.headers.user-agent}",
  "query": "${query.id}"
}
```

**步骤 2**: 在规则中使用模板：

```txt
www.example.com/api file://`{template.json}`
```

**注意**: 使用反引号 `` ` `` 而不是普通花括号。

### 动态内容示例

**JSONP 回调**:
```txt
# Values 中创建 jsonp.js
${query.callback}({"status":"ok"})

# 规则
www.example.com/api/jsonp file://`{jsonp.js}`
```

**根据请求参数返回不同内容**:
```txt
# Values 中创建 dynamic.json
{"userId":"${query.id}","timestamp":"${now}"}

# 规则
www.example.com/api/user file://`{dynamic.json}`
```

## 调试技巧

### 1. 查看规则是否生效

在 whistle UI 的 Network 面板中：
- 查看请求的 "Rules" 列
- 点击请求，查看右侧 "Rules" 标签

### 2. 使用注释

```txt
# 这是注释：说明规则用途
www.example.com http://localhost:3000

# TODO: 需要添加 CORS 头
www.example.com/api file://{mock.json}
```

### 3. 分组管理

在 whistle UI 中创建多个规则组：
- `Development` - 开发环境规则
- `Testing` - 测试环境规则
- `Debugging` - 调试规则
- `Performance` - 性能测试规则

### 4. 临时禁用规则

```txt
# 使用 lineProps 禁用（保留规则）
www.example.com http://localhost:3000 lineProps://disable

# 或直接注释掉
# www.example.com http://localhost:3000
```

### 5. 导出和导入规则

在 whistle UI 中可以导出规则配置，方便团队共享。

## 性能优化建议

1. **使用精确的 pattern**：避免过于模糊的匹配
2. **合理使用 filter**：减少不必要的规则匹配
3. **避免过多规则**：将相似规则合并
4. **禁用不需要的规则**：使用 `lineProps://disable`
5. **使用规则组**：按场景组织规则，按需启用

## 安全注意事项

1. **不要在规则中存储敏感信息**（密码、Token）
2. **使用 Values 管理敏感内容**，不要直接写在规则中
3. **注意 CORS 配置**，不要在生产环境开放过于宽松的 CORS
4. **定期清理临时规则**
5. **团队共享规则时注意脱敏**

## 相关参考

- [核心协议](protocols-core.md)
- [修改协议](protocols-modification.md)
- [Pattern 匹配](pattern-matching.md)
- [值来源](value-sources.md)
- [Web 开发场景](web-dev-scenarios.md)
- [Whistle 官方文档](https://wproxy.org/docs/getting-started.html)
