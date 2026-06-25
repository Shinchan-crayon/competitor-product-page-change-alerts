# 竞品商品页面变化提醒

使用 changedetection.io 持续监控指定竞品商品页面的标题、卖点、规格、促销文案、配送承诺和退换政策变化，并在变化发生时保存证据和发送提醒。

## 适用场景

- 追踪竞品标题和核心卖点调整；
- 发现商品规格、套装或功能参数变化；
- 监控促销、赠品和优惠条件变化；
- 观察配送时效、运费和售后政策变化；
- 减少整页监控带来的无关通知。

价格、库存和补货监控不在本 Skill 范围内。

## 安装

```bash
npx skills add https://github.com/Shinchan-crayon/competitor-product-page-change-alerts
```

## 使用示例

```text
帮我为这 3 个竞品商品页面设计变化监控方案，重点关注标题、卖点、规格和配送承诺。
```

```text
检查我的 changedetection.io 配置，减少评论数、推荐商品和 Cookie 造成的误报。
```

## 文件

- `SKILL.md`：AI 执行流程和质量要求；
- `references/source-and-scope.md`：来源、整理内容和能力边界；
- `references/usage-guide.md`：配置步骤、记录模板和异常处理；
- `agents/openai.yaml`：Skill 展示元数据。

## 来源与整理

- 工具来源：[dgtlmoon/changedetection.io](https://github.com/dgtlmoon/changedetection.io)
- 上游项目许可：Apache-2.0

本 Skill 基于 changedetection.io 的公开能力说明，由 ThinkAI 进行中文化、场景分离和流程封装。它不是 changedetection.io 官方 Skill，未复制上游源代码。
