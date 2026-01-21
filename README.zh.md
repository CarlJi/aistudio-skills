# aistudio-skills

[English](./README.md) | 中文

AIStudio 分享的 Claude Code 技能，提升日常工作效率。

## 前置要求

- 已安装 Node.js 环境
- 能够运行 `npx` 命令

## 安装

### 快速安装（推荐）

```bash
npx skills add <your-github-username>/aistudio-skills
```

### 注册为插件市场

在 Claude Code 中运行以下命令：

```bash
/plugin marketplace add <your-github-username>/aistudio-skills
```

### 安装技能

**方式一：通过浏览界面**

1. 选择 **Browse and install plugins**
2. 选择 **aistudio-skills**
3. 选择你想安装的插件
4. 选择 **Install now**

**方式二：直接安装**

```bash
# 安装 SEO 技能插件
/plugin install seo-skills@aistudio-skills
```

**方式三：让 AI 帮你安装**

直接告诉 Claude Code：

> 请从 github.com/<your-github-username>/aistudio-skills 安装技能

## 可用插件

| 插件 | 描述 | 技能 |
|------|------|------|
| **seo-skills** | SEO 优化和营销 | [seo-specialist](#aistudio-seo-specialist) |

## 更新技能

更新到最新版本：

1. 在 Claude Code 中运行 `/plugin`
2. 切换到 **Marketplaces** 标签
3. 选择 **aistudio-skills**
4. 选择 **Update marketplace**

你也可以 **启用自动更新** 来自动获取最新版本。

## 可用技能

### SEO 技能

SEO 优化和营销相关技能。

#### aistudio-seo-specialist

专业 SEO 策略师，专注于技术 SEO、内容优化和搜索引擎排名。

```bash
# 完整 SEO 审计
/aistudio-seo-specialist audit https://example.com

# 关键词研究
/aistudio-seo-specialist keywords "主题或行业"

# 内容优化
/aistudio-seo-specialist optimize path/to/content.md

# 技术 SEO 检查
/aistudio-seo-specialist technical https://example.com

# 竞争对手分析
/aistudio-seo-specialist competitor https://competitor.com
```

**能力范围**：

| 领域 | 描述 |
|------|------|
| 技术 SEO | 可抓取性、可索引性、网站速度、移动端优化 |
| 页面 SEO | 标题标签、元描述、标题层级、内容优化 |
| 站外 SEO | 外链分析、域名权威度、链接建设 |
| 关键词研究 | 搜索量、难度、意图分类 |
| 竞争对手分析 | 排名对比、内容差距、机会挖掘 |
| 结构化数据 | Schema 标记实施和验证 |

**分析工具**：
- Google Search Console 集成
- Google Analytics 洞察
- PageSpeed Insights 指标
- Rich Results Test 验证
- Screaming Frog 风格分析
- SEMrush/Ahrefs 风格研究

**交付物**：
- 技术 SEO 审计报告
- 关键词研究文档
- 内容优化指南
- Schema 实施模板
- 月度绩效报告

## 自定义

所有技能都支持通过 `EXTEND.md` 文件进行自定义。

**扩展路径**（按优先级检查）：
1. `.aistudio-skills/<skill-name>/EXTEND.md` - 项目级别
2. `~/.aistudio-skills/<skill-name>/EXTEND.md` - 用户级别

## 许可证

MIT
