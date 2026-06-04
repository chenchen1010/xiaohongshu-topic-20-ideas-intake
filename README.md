# xiaohongshu-topic-20-ideas-intake

一个可直接安装的 Hermes / Skills skill，用来处理“先补齐 4 项关键信息，再生成更准的小红书 20 个选题”的场景。

## 这个 skill 做什么

当用户一上来就说：

- 给我 20 个小红书选题
- 帮我想一波内容方向
- 我做某某赛道，给我一版 20 个题

这个 skill 不会直接泛泛出题，而是会先对齐 4 项最关键的信息：

1. 业务
2. 目标客户
3. 账号身份
4. 3 个种子关键词

如果用户已经给全，就直接输出 20 个可发的题。

## 安装

```bash
npx skills add chenchen1010/xiaohongshu-topic-20-ideas-intake -g -y
```

如果你想先看看这个仓库里有什么 skill：

```bash
npx skills add chenchen1010/xiaohongshu-topic-20-ideas-intake -l
```

## 使用示例

你可以直接对 agent 说：

- 给我 20 个小红书选题
- 我要做 AI 培训赛道，帮我出 20 个题
- 帮我想一波小红书内容方向

理想情况下，agent 会先收集这 4 项：

```text
业务：
目标客户：
账号身份：
关键词：
```

然后再输出更准确的 20 个选题。

## 适用场景

- AI 培训
- 电商培训
- 陪跑
- 卖课
- 需要先做赛道/人群对齐，再做内容选题的账号

## 文件结构

```text
.
├── README.md
└── SKILL.md
```

## License

MIT
