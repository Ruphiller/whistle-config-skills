# Web 开发常见场景

Web 开发中使用 Whistle 的常见场景和完整配置示例。

## 目录

- [前端开发环境](#前端开发环境)
- [API Mock 和测试](#api-mock-和测试)
- [跨域问题解决](#跨域问题解决)
- [移动端调试](#移动端调试)
- [性能测试](#性能测试)
- [HTTPS 本地开发](#https-本地开发)
- [微前端架构](#微前端架构)
- [第三方资源替换](#第三方资源替换)

## 前端开发环境

### 场景 1：Vite/Webpack 本地开发

**需求**：
- 前端开发服务器运行在 `localhost:5173`
- API 请求转发到测试服务器 `test-api.example.com`
- 静态资源使用本地文件

**配置**:
```txt
# 主站点转发到本地开发服务器（排除 API）
www.example.com http://localhost:5173 excludeFilter:///api/*

# API 转发到测试服务器
www.example.com/api http://test-api.example.com/api

# 或者使用 host 方式
# www.example.com 127.0.0.1:5173 excludeFilter:///api/*
# www.example.com/api test-api.example.com
```

**访问方式**:
- 浏览器访问 `www.example.com`
- 前端资源来自本地 `localhost:5173`
- API 请求自动转发到测试服务器

---

### 场景 2：多服务协同开发

**需求**:
- 主应用在 `localhost:3000`
- 管理后台在 `localhost:3001`
- BFF 层在 `localhost:8080`
- 其他服务使用线上

**配置**:
```txt
# 主应用
www.example.com http://localhost:3000 excludeFilter:///admin/* excludeFilter:///api/*

# 管理后台
www.example.com/admin http://localhost:3001/admin

# BFF API
www.example.com/api http://localhost:8080/api

# 其他路径保持线上（不配置规则）
```

---

### 场景 3：部分文件本地开发

**需求**:
- 仅修改了部分文件，其他使用线上版本
- 使用 `xfile://` 实现回退

**配置**:
```txt
# 优先使用本地文件，不存在则请求线上
www.example.com/static xfile:///Users/name/project/static

# 具体文件
www.example.com/app.js xfile:///Users/name/project/src/app.js
```

---

### 场景 4：Vite HMR（热更新）配置

**需求**:
- Vite 开发服务器的热更新（HMR）需要 WebSocket 支持

**配置**:
```txt
# HTTP 请求
www.example.com http://localhost:5173 excludeFilter:///api/*

# WebSocket（HMR）
www.example.com ws://localhost:5173
```

**注意**：通常 Vite 的 WebSocket 会自动处理，无需特殊配置。

## API Mock 和测试

### 场景 1：完全 Mock API

**需求**:
- 前端开发时完全使用 mock 数据
- 不依赖后端服务

**配置**:
```txt
# 用户相关 API
www.example.com/api/user file://{mock-user.json}
www.example.com/api/user/profile file://{mock-profile.json}

# 列表 API
www.example.com/api/users file://{mock-users-list.json}

# 提交 API（根据方法区分）
www.example.com/api/submit file://{mock-success.json} includeFilter://m:POST
```

**mock-user.json** (在 Values 中创建):
```json
{
  "id": 1,
  "name": "张三",
  "email": "zhangsan@example.com",
  "role": "admin"
}
```

---

### 场景 2：部分 Mock，部分真实

**需求**:
- 正在开发的接口使用 mock
- 其他接口使用真实后端

**配置**:
```txt
# Mock 正在开发的接口
www.example.com/api/new-feature file://{mock-new-feature.json}

# 其他 API 转发到后端
www.example.com/api http://api.example.com/api
```

---

### 场景 3：根据请求参数返回不同 Mock

**需求**:
- 根据请求类型返回不同数据
- 测试不同场景

**配置**:
```txt
# 成功场景
www.example.com/api/submit file://{mock-success.json} includeFilter://b:action=success

# 失败场景
www.example.com/api/submit file://{mock-error.json} includeFilter://b:action=error

# 默认场景
www.example.com/api/submit file://{mock-default.json}
```

---

### 场景 4：动态 Mock 数据

**需求**:
- Mock 数据包含当前时间、请求参数等动态内容

**Values 中创建** `dynamic-mock.json`:
```json
{
  "timestamp": ${now},
  "date": "${date}",
  "userId": "${query.userId}",
  "method": "${method}",
  "url": "${url}"
}
```

**配置**:
```txt
www.example.com/api/info file://`{dynamic-mock.json}`
```

---

### 场景 5：延迟响应测试

**需求**:
- 测试加载状态
- 模拟慢速 API

**配置**:
```txt
# 延迟 3 秒返回
www.example.com/api/slow file://{mock-data.json} resDelay://3000

# 限速 + 延迟
www.example.com/api/very-slow file://{mock-data.json} resDelay://2000 resSpeed://50
```

---

### 场景 6：Mock 文件上传

**需求**:
- 测试文件上传功能
- Mock 上传成功响应

**配置**:
```txt
# 上传接口返回成功
www.example.com/api/upload file://{upload-success.json} includeFilter://m:POST
```

**upload-success.json**:
```json
{
  "status": "success",
  "fileId": "abc123",
  "url": "https://cdn.example.com/files/abc123.jpg"
}
```

## 跨域问题解决

### 场景 1：开发环境 CORS

**需求**:
- 本地开发访问远程 API 遇到跨域问题

**配置**:
```txt
# 方式 1：使用 resCors 协议（推荐）
api.example.com resCors://

# 方式 2：手动添加 CORS 头
api.example.com resHeaders://({"Access-Control-Allow-Origin":"*","Access-Control-Allow-Methods":"GET,POST,PUT,DELETE,OPTIONS","Access-Control-Allow-Headers":"Content-Type,Authorization"})
```

---

### 场景 2：带凭证的跨域

**需求**:
- 需要携带 Cookie 的跨域请求

**配置**:
```txt
api.example.com resHeaders://({"Access-Control-Allow-Origin":"http://localhost:3000","Access-Control-Allow-Credentials":"true","Access-Control-Allow-Methods":"GET,POST,PUT,DELETE,OPTIONS","Access-Control-Allow-Headers":"Content-Type,Authorization"})
```

**注意**：`Access-Control-Allow-Origin` 不能是 `*`，必须指定具体域名。

---

### 场景 3：处理 OPTIONS 预检请求

**需求**:
- 复杂请求会先发送 OPTIONS 预检

**配置**:
```txt
# 所有 API 启用 CORS
api.example.com resCors://

# 或手动处理 OPTIONS
api.example.com statusCode://200 resHeaders://({"Access-Control-Allow-Origin":"*","Access-Control-Allow-Methods":"GET,POST,PUT,DELETE,OPTIONS","Access-Control-Allow-Headers":"Content-Type,Authorization","Access-Control-Max-Age":"86400"}) includeFilter://m:OPTIONS
```

## 移动端调试

### 场景 1：手机访问本地服务器

**需求**:
- 手机和电脑在同一局域网
- 手机访问电脑的本地开发服务器

**步骤**:

1. **配置 whistle 规则**:
```txt
m.example.com http://192.168.1.100:3000
```

2. **手机设置代理**:
- Wi-Fi 设置 → 手动代理
- 服务器：电脑 IP（如 `192.168.1.100`）
- 端口：`8899`（whistle 默认端口）

3. **访问**:
- 手机浏览器访问 `http://m.example.com`

---

### 场景 2：移动端远程调试

**需求**:
- 在桌面浏览器调试手机页面的 DOM 和 JS

**配置**:
```txt
# 启用 weinre 和日志捕获
m.example.com weinre://mobile-debug log://mobile-logs
```

**使用**:
1. 手机访问页面
2. 在 whistle UI 的 Weinre 面板选择 `mobile-debug`
3. 使用调试工具检查 DOM、执行 JS
4. 在 Log 面板查看 console 输出

---

### 场景 3：注入移动端调试工具

**需求**:
- 在移动端页面注入 vConsole 或 Eruda

**配置**:
```txt
# 注入 vConsole
m.example.com htmlAppend://(<script src="https://cdn.jsdelivr.net/npm/vconsole@latest/dist/vconsole.min.js"></script><script>new VConsole();</script>)

# 或注入 Eruda
m.example.com htmlAppend://(<script src="https://cdn.jsdelivr.net/npm/eruda"></script><script>eruda.init();</script>)
```

---

### 场景 4：模拟不同网络环境

**需求**:
- 测试弱网环境下的表现

**配置**:
```txt
# 模拟 3G 网络（延迟 + 限速）
m.example.com resDelay://500 resSpeed://100

# 模拟 2G 网络（高延迟 + 慢速）
m.example.com resDelay://1000 resSpeed://20

# 仅限制图片加载速度
m.example.com resSpeed://50 includeFilter:///.*\.(jpg|png|gif|webp)/
```

## 性能测试

### 场景 1：模拟慢速资源加载

**需求**:
- 测试资源加载慢时的用户体验

**配置**:
```txt
# 图片慢速加载
**.example.com/**.{jpg,png,gif} resSpeed://50 resDelay://1000

# JS 文件慢速加载
**.example.com/**.js resSpeed://100 resDelay://500

# CSS 文件慢速加载
**.example.com/**.css resSpeed://100 resDelay://500
```

---

### 场景 2：测试资源加载失败

**需求**:
- 测试资源 404 时的降级处理

**配置**:
```txt
# 特定资源返回 404
www.example.com/critical.js statusCode://404

# 禁用特定资源
www.example.com/analytics.js disable://
```

---

### 场景 3：测试 CDN 切换

**需求**:
- 测试 CDN 故障时的回退逻辑

**配置**:
```txt
# 主 CDN 返回错误
cdn1.example.com statusCode://500

# 备用 CDN 正常（不配置规则）
```

## HTTPS 本地开发

### 场景 1：HTTPS 域名映射到本地 HTTP

**需求**:
- 线上使用 HTTPS，本地开发服务器是 HTTP

**配置**:
```txt
# HTTPS 请求映射到本地 HTTP 服务器
https://www.example.com http://localhost:3000
```

**注意**：需要安装并信任 whistle 的 HTTPS 证书。

---

### 场景 2：本地 HTTPS 开发

**需求**:
- 本地开发服务器也使用 HTTPS

**配置**:
```txt
# HTTPS 映射到本地 HTTPS
https://www.example.com https://localhost:3443
```

---

### 场景 3：强制 HTTPS 重定向

**需求**:
- 所有 HTTP 请求重定向到 HTTPS

**配置**:
```txt
# HTTP 重定向到 HTTPS
http://www.example.com redirect://https://www.example.com
```

## 微前端架构

### 场景 1：多个子应用开发

**需求**:
- 主应用和多个子应用独立开发
- 每个应用运行在不同端口

**配置**:
```txt
# 主应用
www.example.com http://localhost:3000 excludeFilter:///app1/** excludeFilter:///app2/**

# 子应用 1
www.example.com/app1 http://localhost:3001

# 子应用 2
www.example.com/app2 http://localhost:3002

# 共享 API
www.example.com/api http://localhost:8080/api
```

---

### 场景 2：部分子应用使用线上版本

**需求**:
- 仅开发某个子应用，其他使用线上版本

**配置**:
```txt
# 主应用和其他子应用使用线上（不配置）

# 仅开发的子应用使用本地
www.example.com/app1 http://localhost:3001
```

---

### 场景 3：qiankun 微前端配置

**需求**:
- 使用 qiankun 框架的微前端应用

**配置**:
```txt
# 主应用（基座）
www.example.com http://localhost:8080 excludeFilter:///micro-app-*

# 微应用 1
www.example.com/micro-app-1 http://localhost:3001

# 微应用 2
www.example.com/micro-app-2 http://localhost:3002
```

## 第三方资源替换

### 场景 1：替换 CDN 资源

**需求**:
- 使用本地版本替换 CDN 的库文件

**配置**:
```txt
# 替换 jQuery
cdn.jsdelivr.net/npm/jquery@3.6.0/dist/jquery.min.js file:///Users/name/libs/jquery.min.js

# 替换 Vue
cdn.jsdelivr.net/npm/vue@3/dist/vue.global.js file:///Users/name/libs/vue.js
```

---

### 场景 2：屏蔽广告和追踪

**需求**:
- 屏蔽广告脚本和追踪代码

**配置**:
```txt
# 屏蔽 Google Analytics
**.google-analytics.com disable://
**.googletagmanager.com disable://

# 屏蔽广告
**.doubleclick.net disable://
**.googlesyndication.com disable://
```

---

### 场景 3：注入调试工具

**需求**:
- 在第三方网站注入调试工具

**配置**:
```txt
# 注入 vConsole
example.com htmlAppend://(<script src="https://cdn.jsdelivr.net/npm/vconsole@latest/dist/vconsole.min.js"></script><script>new VConsole();</script>)

# 注入自定义脚本
example.com jsPrepend://{my-debug-script.js}
```

## 完整项目配置示例

### 大型前端项目

```txt
# ============ 域名配置 ============
# 主站点到本地开发服务器（排除 API 和管理后台）
www.example.com http://localhost:3000 excludeFilter:///api/** excludeFilter:///admin/**

# ============ API 配置 ============
# API 转发到测试环境
www.example.com/api http://test-api.example.com/api

# 正在开发的新接口使用 mock
www.example.com/api/v2/new-feature file://{mock-new-feature.json}

# ============ 管理后台 ============
# 管理后台独立开发
www.example.com/admin http://localhost:3001/admin

# ============ 静态资源 ============
# 图片资源使用本地（测试压缩效果）
www.example.com/images xfile:///Users/name/project/images

# ============ 调试工具 ============
# 启用远程调试和日志
www.example.com weinre://myapp log://myapp-logs

# ============ CORS 配置 ============
# API 启用 CORS
test-api.example.com resCors://

# ============ 第三方资源 ============
# 屏蔽统计脚本（加快开发）
**.google-analytics.com disable://

# ============ 性能测试（可选，默认禁用）============
# www.example.com resDelay://500 resSpeed://200 lineProps://disable
```

## 团队协作配置

### 导出和共享配置

**导出配置**:
1. 在 whistle UI 的 Rules 面板
2. 点击 "Export" 导出规则
3. 保存为 `.txt` 文件

**共享给团队**:
- 通过 Git 仓库共享
- 或使用团队文档
- 注意脱敏（移除敏感信息）

**导入配置**:
1. 在 Rules 面板点击 "Import"
2. 选择配置文件

---

### 使用环境变量

在团队配置中使用占位符，每个人替换为自己的路径：

```txt
# 使用 ${HOME} 或 ${USER} 占位符
www.example.com/static file:///${HOME}/project/static

# 团队成员替换为自己的路径
# macOS: /Users/yourname/project/static
# Windows: C:/Users/yourname/project/static
```

## 相关参考

- [核心协议](protocols-core.md)
- [修改协议](protocols-modification.md)
- [高级功能](protocols-advanced.md)
- [Pattern 匹配](pattern-matching.md)
- [值来源](value-sources.md)
- [Whistle 官方文档](https://wproxy.org/docs/getting-started.html)
