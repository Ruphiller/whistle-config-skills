# Pattern 匹配参考

Whistle Pattern 匹配语法详细说明，用于精确匹配需要代理的 URL。

## 目录

- [基础匹配](#基础匹配)
- [通配符匹配](#通配符匹配)
- [正则表达式匹配](#正则表达式匹配)
- [协议匹配](#协议匹配)
- [捕获组和替换](#捕获组和替换)
- [匹配优先级](#匹配优先级)
- [常见模式](#常见模式)

## 基础匹配

### 完整 URL 匹配

匹配完整的 URL（协议 + 域名 + 路径）。

**语法**:
```txt
http://www.example.com/path
https://www.example.com/path
```

**示例**:
```txt
# 精确匹配
http://www.example.com/index.html file:///local/index.html

# 仅匹配 HTTPS
https://www.example.com/api file://{mock.json}
```

**使用场景**:
- 区分 HTTP 和 HTTPS
- 精确匹配特定 URL

---

### 域名匹配

匹配指定域名的所有请求。

**语法**:
```txt
www.example.com
example.com
```

**示例**:
```txt
# 匹配 www.example.com 的所有请求
www.example.com http://localhost:3000

# 匹配 example.com（不包括子域名）
example.com http://localhost:3000
```

**注意事项**:
- `www.example.com` 不匹配 `example.com`
- `example.com` 不匹配 `www.example.com`
- 如需匹配所有子域名，使用通配符（见下文）

---

### 域名 + 路径匹配

匹配指定域名的特定路径。

**语法**:
```txt
www.example.com/path
www.example.com/path/to/resource
```

**示例**:
```txt
# 仅匹配 /api 路径
www.example.com/api http://localhost:3000/api

# 匹配具体文件
www.example.com/index.html file:///local/index.html

# 匹配多级路径
www.example.com/user/profile/settings file://{settings.json}
```

**路径匹配规则**:
- 精确匹配：`www.example.com/api` 仅匹配 `/api`，不匹配 `/api/user`
- 前缀匹配：需要使用通配符（见下文）

---

### 端口匹配

匹配指定端口的请求。

**语法**:
```txt
www.example.com:port
www.example.com:port/path
```

**示例**:
```txt
# 匹配特定端口
www.example.com:8080 http://localhost:3000

# 匹配端口 + 路径
www.example.com:8080/api file://{mock.json}

# 区分不同端口
www.example.com:8080 http://localhost:3000
www.example.com:9090 http://localhost:4000
```

**使用场景**:
- 开发环境使用非标准端口
- 区分同域名不同端口的服务

## 通配符匹配

### 单级子域名通配符：`*`

匹配单级子域名，不包括主域名。

**语法**:
```txt
*.example.com
```

**示例**:
```txt
# 匹配所有一级子域名
*.example.com http://localhost:3000

# 匹配：
# - www.example.com ✓
# - api.example.com ✓
# - m.example.com ✓

# 不匹配：
# - example.com ✗ (主域名)
# - a.b.example.com ✗ (二级子域名)
```

**使用场景**:
- 统一代理所有一级子域名
- 排除主域名

---

### 多级子域名通配符：`**`

匹配所有子域名（包括多级），不包括主域名。

**语法**:
```txt
**.example.com
```

**示例**:
```txt
# 匹配所有子域名（多级）
**.example.com http://localhost:3000

# 匹配：
# - www.example.com ✓
# - api.example.com ✓
# - a.b.example.com ✓
# - x.y.z.example.com ✓

# 不匹配：
# - example.com ✗ (主域名)
```

**使用场景**:
- 代理所有子域名（包括多级）
- 微服务架构（多级子域名）

---

### 路径通配符：`*`

匹配路径中的单级目录或文件名。

**语法**:
```txt
www.example.com/path/*/file
www.example.com/*.html
```

**示例**:
```txt
# 匹配任意用户 ID
www.example.com/user/*/profile file://{user-profile.json}

# 匹配：
# - www.example.com/user/123/profile ✓
# - www.example.com/user/abc/profile ✓

# 不匹配：
# - www.example.com/user/123/456/profile ✗ (多级)

# 匹配所有 HTML 文件
www.example.com/*.html file:///local/pages/$1.html

# 匹配所有 JS 文件
www.example.com/static/*.js file:///local/js/$1.js
```

**使用场景**:
- 匹配动态路径参数
- 批量映射文件

---

### 路径递归通配符：`**`

匹配路径中的任意多级目录。

**语法**:
```txt
www.example.com/**/file
www.example.com/path/**
```

**示例**:
```txt
# 匹配任意层级的 config.json
www.example.com/**/config.json file://{config.json}

# 匹配：
# - www.example.com/config.json ✓
# - www.example.com/app/config.json ✓
# - www.example.com/a/b/c/config.json ✓

# 匹配 /static 下的所有文件（任意层级）
www.example.com/static/** file:///local/static/$1
```

**使用场景**:
- 匹配任意层级的文件
- 递归目录映射

---

### 协议通配符：`^`

匹配任意协议（http/https）。

**语法**:
```txt
^www.example.com
^http*://www.example.com
```

**示例**:
```txt
# 同时匹配 HTTP 和 HTTPS
^www.example.com http://localhost:3000

# 匹配：
# - http://www.example.com ✓
# - https://www.example.com ✓

# 更明确的写法
^http*://www.example.com http://localhost:3000
```

**使用场景**:
- 同时代理 HTTP 和 HTTPS
- 避免重复写规则

---

### 组合通配符

多种通配符可以组合使用。

**示例**:
```txt
# 所有子域名 + 所有路径
**.example.com/** http://localhost:3000

# 所有子域名 + 特定文件
**.example.com/*/config.json file://{config.json}

# 协议通配 + 子域名通配 + 路径通配
^*.example.com/api/* http://localhost:3000/api/$1

# 复杂场景
^**.example.com/user/*/profile/*.json file:///local/profiles/$1-$2.json
```

## 正则表达式匹配

### 基本语法

使用正则表达式进行高级匹配。

**语法**:
```txt
/regex/
/regex/flags
```

**标志（flags）**:
- `i` - 不区分大小写
- `g` - 全局匹配
- `m` - 多行匹配

**示例**:
```txt
# 基本正则
/^https?://www\.example\.com/user/\d+/ file://{user.json}

# 匹配：
# - http://www.example.com/user/123 ✓
# - https://www.example.com/user/456 ✓

# 不区分大小写
/^https?://www\.example\.com/i http://localhost:3000

# 匹配：
# - http://www.example.com ✓
# - http://WWW.EXAMPLE.COM ✓
```

---

### 捕获组

使用括号捕获匹配的内容，用于后续引用。

**语法**:
```txt
/regex-with-(capture)-groups/ operation://$1
```

**示例**:
```txt
# 捕获用户 ID
/^https?://www\.example\.com/user/(\d+)/ file:///local/users/user-$1.json

# 请求：www.example.com/user/123
# 映射到：/local/users/user-123.json

# 捕获多个部分
/^https?://www\.example\.com/(\w+)/(\d+)/ file:///local/$1/$2.json

# 请求：www.example.com/user/123
# 映射到：/local/user/123.json

# 捕获文件扩展名
/^https?://www\.example\.com/files/(.+)\.(js|css)/ file:///local/$1.$2

# 请求：www.example.com/files/app.js
# 映射到：/local/app.js
```

**引用捕获组**:
- `$1`, `$2`, `$3` ... - 引用第 1、2、3 ... 个捕获组
- `$&` - 整个匹配的内容
- `$0` - 同 `$&`

---

### 常用正则模式

**匹配数字**:
```txt
# 仅数字
/^https?://www\.example\.com/user/(\d+)/ file://{user.json}

# 一个或多个数字
/^https?://www\.example\.com/id/(\d+)/ file://{data.json}
```

**匹配字母**:
```txt
# 仅字母
/^https?://www\.example\.com/category/([a-z]+)/i file://{category.json}

# 字母和数字
/^https?://www\.example\.com/item/([a-zA-Z0-9]+)/ file://{item.json}
```

**匹配 UUID**:
```txt
/^https?://www\.example\.com/resource/([0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12})/ file://{resource.json}
```

**匹配文件扩展名**:
```txt
# JS 或 CSS
/^https?://www\.example\.com/static/(.+)\.(js|css)/ file:///local/static/$1.$2

# 图片文件
/^https?://www\.example\.com/images/(.+)\.(jpg|png|gif|webp)/ file:///local/images/$1.$2
```

**匹配查询参数**:
```txt
# 包含特定参数
/^https?://www\.example\.com/api\?.*debug=true/ file://{debug-mock.json}
```

## 协议匹配

### 精确协议

**语法**:
```txt
http://domain
https://domain
ws://domain
wss://domain
```

**示例**:
```txt
# 仅匹配 HTTP
http://www.example.com http://localhost:3000

# 仅匹配 HTTPS
https://www.example.com https://localhost:3443

# WebSocket
ws://www.example.com ws://localhost:3001
wss://www.example.com wss://localhost:3001
```

---

### 协议通配

**使用 `^`**:
```txt
^www.example.com
```

**使用正则**:
```txt
/^https?://www.example.com/
/^wss?://www.example.com/
```

**示例**:
```txt
# HTTP/HTTPS 通配
^www.example.com http://localhost:3000

# WebSocket 通配
/^wss?://www.example.com/ ws://localhost:3001
```

## 捕获组和替换

### 通配符捕获：`$1`, `$2`, ...

通配符 `*` 匹配的内容会自动捕获。

**示例**:
```txt
# 单个通配符
www.example.com/user/*/profile file:///local/users/$1/profile.json

# 请求：www.example.com/user/123/profile
# 映射到：/local/users/123/profile.json

# 多个通配符
www.example.com/*/data/*.json file:///local/$1/data/$2.json

# 请求：www.example.com/app/data/config.json
# 映射到：/local/app/data/config.json
```

---

### 正则捕获组：`$1`, `$2`, ...

**示例**:
```txt
# 捕获数字 ID
/^https?://www\.example\.com/user/(\d+)/ file:///local/user-$1.json

# 捕获多个部分
/^https?://www\.example\.com/(\w+)/(\d+)/(\w+)/ file:///local/$1/$2/$3.json

# 捕获并重组
/^https?://www\.example\.com/old/(.+)/ redirect://https://www.example.com/new/$1
```

---

### 整个匹配：`$&` 或 `$0`

引用整个匹配的内容。

**示例**:
```txt
# 记录原始 URL
www.example.com/api log://原始URL=$&

# 使用原始路径
www.example.com/* file:///local/$&
```

## 匹配优先级

Pattern 的匹配优先级从高到低：

### 1. 精确匹配

完全匹配的 URL 优先级最高。

```txt
# 优先级最高
https://www.example.com/api/user/123

# 优先级次之
https://www.example.com/api/user

# 优先级再次之
https://www.example.com/api
```

### 2. 长度优先

更长、更具体的 pattern 优先级更高。

```txt
# 优先级：从高到低
www.example.com/api/user/profile/settings
www.example.com/api/user/profile
www.example.com/api/user
www.example.com/api
www.example.com
```

### 3. 具体性优先

具体的字符优先于通配符。

```txt
# 优先级：从高到低
www.example.com/user/123           # 精确字符
www.example.com/user/*             # 通配符
**.example.com/user/*              # 子域名通配
^**.example.com/user/*             # 协议 + 子域名通配
```

### 4. 正则表达式

正则表达式的优先级取决于其具体性。

```txt
# 具体正则优先级高
/^https?://www\.example\.com/user/\d{3}$/

# 模糊正则优先级低
/^https?://www\.example\.com/user/\d+/
```

### 优先级示例

给定规则：
```txt
# 规则 1
www.example.com file://{mock1.json}

# 规则 2
www.example.com/api file://{mock2.json}

# 规则 3
www.example.com/api/user file://{mock3.json}

# 规则 4
www.example.com/api/user/123 file://{mock4.json}
```

请求匹配：
- `www.example.com` → 规则 1
- `www.example.com/api` → 规则 2
- `www.example.com/api/user` → 规则 3
- `www.example.com/api/user/123` → 规则 4

## 常见模式

### Web 开发

```txt
# 本地开发服务器（排除 API）
www.example.com http://localhost:3000 excludeFilter:///api/*

# API 代理到后端
www.example.com/api http://localhost:8080/api

# 静态资源映射
www.example.com/static/** file:///local/project/static/$1
```

### Mock API

```txt
# 用户详情（动态 ID）
www.example.com/api/user/* file:///local/mocks/user-$1.json

# 列表接口
www.example.com/api/users file://{users-list.json}

# 根据请求方法区分
www.example.com/api/submit file://{success.json} includeFilter://m:POST
```

### 移动端调试

```txt
# 移动端页面
m.example.com weinre://mobile log://

# 移动端 API
m.example.com/api file://{mobile-mock.json}
```

### 多环境

```txt
# 开发环境
www.example.com http://dev.example.com includeFilter://reqH:cookie=/env=dev/

# 测试环境
www.example.com http://test.example.com includeFilter://reqH:cookie=/env=test/

# 生产环境（默认）
www.example.com http://prod.example.com
```

### 微前端

```txt
# 主应用
www.example.com http://localhost:3000

# 子应用 1
www.example.com/app1/** http://localhost:3001/$1

# 子应用 2
www.example.com/app2/** http://localhost:3002/$1
```

### 文件类型批量处理

```txt
# 所有 JS 文件
**.example.com/**.js file:///local/js/$1.js

# 所有图片
**.example.com/images/**.(jpg|png|gif) file:///local/images/$1.$2

# 所有 CSS
*.example.com/**.css file:///local/css/$1.css
```

## Pattern 调试技巧

### 1. 从具体到模糊

先写具体的 pattern，测试成功后再泛化。

```txt
# 步骤 1：测试具体 URL
www.example.com/api/user/123 file://{test.json}

# 步骤 2：使用通配符
www.example.com/api/user/* file://{test.json}

# 步骤 3：使用正则（如需要）
/^https?://www\.example\.com/api/user/\d+/ file://{test.json}
```

### 2. 检查匹配结果

在 whistle UI 的 Network 面板中：
- 查看请求的 "Rules" 列
- 确认 pattern 是否正确匹配

### 3. 使用注释标记

```txt
# 测试：匹配所有用户 API
www.example.com/api/user/* file://{test.json}
```

### 4. 逐步排查

如果规则不生效：
1. 检查域名是否正确
2. 检查路径是否匹配
3. 检查协议（HTTP/HTTPS）
4. 检查是否有 filter 阻止
5. 检查是否有更高优先级的规则

## 相关参考

- [核心协议](protocols-core.md)
- [修改协议](protocols-modification.md)
- [高级功能](protocols-advanced.md)
- [值来源](value-sources.md)
- [Web 开发场景](web-dev-scenarios.md)
- [Whistle 官方文档](https://wproxy.org/docs/rules/pattern.html)
