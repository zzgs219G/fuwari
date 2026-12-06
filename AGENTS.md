# AGENTS.md — 本博客写文章前必读

这是 Fuwari（Astro 静态博客）项目。用户主要让你**写文章**，而不是改代码。

---

## 一、文章放哪里

```
src/content/posts/文章名.md          ← 绝大多数文章
src/content/posts/guide/index.md     ← 有子目录的（如 guide）
src/content/spec/about.md            ← 「关于」页，独立 collection，不是文章
```

文件名用英文或拼音，不要用中文（URL 会变成乱码）。
新建文章可以跑 `pnpm new-post <文件名>` 生成空模板，但它只创建、不管内容。

## 二、frontmatter（文件开头那两个 `---` 之间的部分）

**必须严格按下面这个格式**，字段名和类型由 `src/content/config.ts` 的 zod schema 决定，写错构建会失败。

```markdown
---
title: "文章标题"
published: 2026-05-20
description: "一句话简介，用于首页和 SEO"
image: ""
tags: [标签1, 标签2]
category: 教程
draft: false
---
```

正文从这里开始写。

### 字段规则

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `title` | 字符串 | **是** | 文章标题 |
| `published` | 日期 | **是** | 见下方「日期陷阱」 |
| `updated` | 日期 | 否 | 修订日期，没改过就不写 |
| `draft` | 布尔 | 否 | 默认 `false`。`true` 时生产构建会隐藏该文章（`src/utils/content-utils.ts:9`），本地 dev 仍可见 |
| `description` | 字符串 | 否 | 默认空字符串 |
| `image` | 字符串 | 否 | 封面图路径，默认空。留空则不显示封面 |
| `tags` | 字符串数组 | 否 | 默认空数组。**必须是方括号数组**，不能是逗号分隔的字符串 |
| `category` | 字符串 | 否 | 默认空。只能有一个分类 |
| `lang` | 字符串 | 否 | 仅当本文语言和站点（`src/config.ts` 的 `lang`，当前 `zh_CN`）不同才写，如 `en` |

### 日期陷阱（最容易错）

```yaml
published: 2026-05-20      # ✅ 正确，YAML 解析成日期对象
published: "2026-05-20"    # ❌ 错误，加了引号会变成字符串，zod 校验失败
published: 2026-5-20       # ⚠️  不规范，可能出问题，月份必须补零
```

**不要给日期加引号。** YAML 会把不带引号的 `YYYY-MM-DD` 识别成日期类型，这正是 schema 要求的。

### 其他易错点

- 注释用 `#`，写在**值的外面**。不要写成 `image: "" (说明)` —— 这是 YAML 语法错误。
- `tags` 里的字符串含冒号或特殊字符时要加引号：`tags: ["AI: 入门"]`
- 标题里有双引号要转义，或改用单引号包外层。

## 三、正文可用的扩展语法

**这些不是标准 Markdown**，是 Fuwari 通过插件加的功能（`astro.config.mjs:105-155`、`src/plugins/`）。在这个博客里有效，贴到其他平台会退化成原始文字。

### 提示框

```markdown
:::note
默认标题的笔记框
:::

:::tip[自定义标题]
可以指定标题
:::

:::important
支持 note / tip / important / warning / caution 五种
:::
```

也支持 GitHub 风格：

```markdown
> [!NOTE]
> GitHub 风格提示框
```

### 剧透遮挡（悬停显形）

```markdown
这里藏着 :spoiler[被遮挡的**秘密**]。
```

### GitHub 仓库卡片

```markdown
::github{repo="所有者/仓库名"}
```

运行时会调用 GitHub API 抓 star 数等实时数据。**不要直接贴裸链接**。

### 代码块增强（Expressive Code）

````markdown
```js title="demo.js" showLineNumbers
console.log('带文件名标题 + 行号')
```

```js ins={2} del={3} {1}
高亮的行
新增的行（绿色）
删除的行（红色）
```

```js collapse={1-5}
前 5 行默认折叠
```

```js "关键词"
高亮代码里出现的某个关键词
```

```bash frame="terminal" title="命令"
pnpm install
```

```diff lang="js"
- 旧代码
+ 新代码
```
````

### 图片

两种路径规则，**不要混用**：

```markdown
<!-- 图片和 md 文件放在同一目录时 -->
![说明](./cover.jpg)

<!-- 图片放在 public/images/ 时 -->
![说明](/images/maomi.jpg)
```

`public/` 下的文件按站点根路径引用，不需要写 `public`。

### 视频嵌入

直接贴视频网站给的 `<iframe>` 代码，原样保留。

## 四、写完自检

1. frontmatter 的 `---` 是不是成对出现、在第一行和正文之前
2. `title` 和 `published` 有没有漏
3. `published` 有没有被加引号
4. `tags` 是不是方括号数组
5. `:::` 是不是成对闭合（`:::note` 对应 `:::`）
6. 代码块的反引号数量是否匹配

## 五、环境注意

- 项目锁 `pnpm@9.14.4`（`package.json:76`），README 要求 Node ≤ 22
- 本机若 Node 版本过高（如 26+），`pnpm install` / `pnpm build` 可能报奇怪的错，这不是配置问题
- 验证构建：`pnpm astro check`（只检查不产出），或 `pnpm build`
- 只写文章时**不需要**跑构建，提交后 Cloudflare Pages 会自动构建

## 六、不要动的东西

- `src/content/config.ts`（schema，改它会连锁影响所有文章）
- `astro.config.mjs`（构建配置）
- `pnpm-lock.yaml`（依赖锁文件）
- `writing-extensions.md` 里的示例代码块外观（那是给人看的教程，其中 `:::note` 等内容是**故意**展示给读者看的原始语法，不要「修好」它）
