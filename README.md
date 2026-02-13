# Whistle 代理配置技能

这是一个帮助配置 [whistle](https://github.com/avwo/whistle) 代理规则的 AI Agent 技能。

## 功能概述

这个技能帮助你：
- 配置本地开发环境的代理规则（静态资源本地代理 + 远程 API）
- 创建 API Mock 规则
- 修改请求/响应头和内容
- 设置代理转发和 SOCKS 代理
- 配置调试工具（weinre、log）
- 处理跨域问题
- 模拟网络延迟和限速

## 文件结构

```
whistle-config-skills/
├── SKILL.md                          # AI Agent 使用的主要指令文件
├── README.md                         # 本文件：人类阅读的使用指南
├── references/                       # 详细参考文档
│   ├── protocols-core.md            # 核心协议（host, file, proxy, weinre, log 等）
│   ├── protocols-modification.md    # 修改协议（reqHeaders, resBody, statusCode 等）
│   ├── protocols-advanced.md        # 高级功能（filters, lineProps, 插件等）
│   ├── pattern-matching.md          # URL 模式匹配语法
│   ├── value-sources.md             # 值来源（内联、文件、远程、模板）
│   └── web-dev-scenarios.md         # Web 开发常见场景示例
└── tests/
    └── scenarios.md                  # 自动化测试场景（用于技能质量评估）
```

### 文件说明

- **SKILL.md**: AI Agent 读取的指令文件，包含工作流程、协议选择、配置模板等
- **references/**: 按功能领域划分的详细文档，采用渐进式披露模式，避免单一文件过长
- **tests/scenarios.md**: 测试场景文件，可配合 `/evaluating-skills-with-models` 命令评估技能在不同模型（sonnet, opus, haiku）上的表现

## 使用方法

### 通过命令调用

在 Claude Code 中使用 `/whistle-config-skills` 命令来触发这个技能：

```
/whistle-config-skills
```

然后描述你的代理需求，例如：
- "我想把 www.example.com 的流量转发到 localhost:3000，但排除 /api 路径"
- "帮我 mock www.example.com/api/user 返回一个用户数据"
- "配置跨域响应头"

### 常见场景示例

**场景 1：本地开发代理**
```
用户: /whistle-config-skills
用户: 我在开发 www.example.com，前端运行在 localhost:3000，API 在远程服务器 192.168.1.100:8080，帮我配置代理
```

**场景 2：API Mock**
```
用户: /whistle-config-skills
用户: 我想 mock www.example.com/api/user 返回 {"id":1,"name":"张三"}
```

**场景 3：修改响应**
```
用户: /whistle-config-skills
用户: 我需要给 www.example.com 的所有响应添加 CORS 头
```

## 安装要求

这个技能需要：
1. **Whistle 已安装并运行**: `npm install -g whistle` 和 `w2 start`
2. **浏览器代理配置**: 浏览器需要配置使用 whistle 代理（通常是 `127.0.0.1:8899`）
3. **HTTPS 证书信任** (如果需要代理 HTTPS): 参考 [whistle HTTPS 配置](https://wproxy.org/docs/getting-started.html)

## 技能权限

这个技能预先批准了以下工具：
- `Read`: 读取本地文件（用于检查配置文件）
- `Glob`: 搜索文件（用于查找配置相关文件）

不需要执行 Bash 命令或修改文件，所有配置都是生成文本让用户手动应用到 whistle UI。

## 测试场景

`tests/scenarios.md` 包含了多个测试场景，用于评估技能质量。你可以使用 `/evaluating-skills-with-models` 命令来运行这些测试：

```
/evaluating-skills-with-models whistle-config-skills
```

这将使用不同模型（sonnet, opus, haiku）执行测试场景，并生成质量评估报告。

## 相关资源

- [Whistle 官方网站](https://wproxy.org)
- [Whistle GitHub](https://github.com/avwo/whistle)
- [Whistle 文档](https://wproxy.org/docs/getting-started.html)
- [Claude Code 技能开发指南](https://docs.claude.ai/claude-code/skills)

## 贡献

如果你发现技能可以改进，欢迎：
1. 在项目中提出 issue
2. 修改 SKILL.md 或 references/ 中的文档
3. 在 tests/scenarios.md 中添加新的测试场景

## 许可证

本技能遵循 whistle 项目的许可证。
