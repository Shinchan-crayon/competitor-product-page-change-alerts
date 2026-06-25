# 来源与能力边界

## 来源项目

- 项目：[dgtlmoon/changedetection.io](https://github.com/dgtlmoon/changedetection.io)
- 许可证：Apache License 2.0
- 上游定位：网页内容变化检测、差异查看和变化通知

## 原项目提供的能力

changedetection.io 的公开说明支持：

- 监控网页内容变化并发送通知；
- 使用 Visual Selector 选择页面局部区域；
- 使用 CSS Selector 或 XPath 定位内容；
- 查看文字、行或字符级差异；
- 使用 Trigger on text、Ignore text、Remove text 等过滤规则；
- 按关键词出现或消失设置条件；
- 设置定时检查计划；
- 在变化通知中附带截图；
- 通过 Email、Discord、Slack、Telegram、Webhook 等渠道通知；
- 对需要交互的网页配置 Browser Steps。

## ThinkAI 的整理

本 Skill 没有复制上游代码，也不是 changedetection.io 官方 Skill。

ThinkAI 完成了：

- 将通用网页监控能力限定到“竞品商品页面变化提醒”场景；
- 将监控内容分为标题、卖点、规格、促销文案、配送和退换政策；
- 定义输入、基准、通知、变化记录和验收标准；
- 增加误报处理、人工审核和最小验证流程；
- 将价格、库存和补货监控分离到另一个独立 Skill。

## 不包含

- 自动搜索或识别竞品；
- 商品价格、库存和补货监控；
- 绕过登录、安全验证、付费墙或反自动化限制；
- 自动复制竞品文案或素材；
- 推断销量、利润、市场份额或竞争结果；
- 自动修改自己的商品、价格或经营策略。

## 使用责任

使用者应确认监控行为符合目标网站服务条款、robots.txt、访问政策、版权规则、隐私要求和适用法律。若启用第三方 AI 模型处理页面差异，还应确认相关页面内容允许传输给该模型服务商。
