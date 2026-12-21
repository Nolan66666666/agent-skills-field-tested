# 经真实使用检验的 Agent 技能集

[English](README.md)

一组 **AI Agent 技能**（Agent 在做某类任务前加载的操作手册），全部来自日常 Agent 工作中反复出现的真实失败，而不是理论推演。每个技能都写成可核查的行为：做什么、验证什么、没有证据时绝不声称什么。

技能是带 YAML 头（`name`、`description`）的纯 Markdown，适用于任何支持技能文件的 Agent 运行时，人当检查清单看也行。

## 技能列表

| 技能 | 它防止什么 |
|---|---|
| [artifact-acceptance-gate](skills/artifact-acceptance-gate/SKILL.md) | 交付核心功能是占位符、或用户在自己设备上打不开的应用/看板，还宣称完成。 |
| [recurring-delivery-health-gate](skills/recurring-delivery-health-gate/SKILL.md) | 定时推送通道已过期却每轮写新内容；恢复时倾倒积压、重复发送。 |
| [paired-device-troubleshooting](skills/paired-device-troubleshooting/SKILL.md) | 修了个相邻故障而不是用户真正的症状；交付到用户电脑的软件因缺运行时或换行符错误跑不起来。 |
| [simulation-invariant-audit](skills/simulation-invariant-audit/SKILL.md) | 规则型模拟里表单守规矩、自由文本/会议等其他入口却绕过规则。 |
| [segmented-video-continuity](skills/segmented-video-continuity/SKILL.md) | 多段 AI 视频人物脸、服装、布局、光线跨段漂移，拼接前没人逐段帧检。 |
| [multi-recipient-send-ledger](skills/multi-recipient-send-ledger/SKILL.md) | 给多位具名收件人发个性化消息包时，有人被静默漏发、只收到一半或被重复发送，而总数把三种情况都藏住了。 |

## 快速开始

把任意技能文件夹复制到你的 Agent 技能目录，例如：

```bash
git clone https://github.com/<owner>/<repo>.git
cp -r <repo>/skills/artifact-acceptance-gate ~/.your-agent/skills/
```

或者把某个 `SKILL.md` 直接贴进 Agent 指令里单次使用。无依赖、无脚本、不用安装。

## 设计原则

- **先有证据，再说完成。** 每个技能都区分已验证、未验证、被阻塞，禁止合并成一句"做好了"。
- **用户入口就是功能。** 他打不开，就不算交付。
- **修机制，不修个案。** 一处发现缺陷，审计同类表面有没有同样的缺陷。
- **不编造数据。** 拿不到的数据标注拿不到，绝不用看似合理的内容填空。

## 参与贡献

欢迎提 issue 和 PR，尤其欢迎"技能在真实场景失效"的报告，以及你从自己反复失败中沉淀的新技能。见 [CONTRIBUTING.md](CONTRIBUTING.md)，新手从 [`good first issue`](../../labels/good%20first%20issue) 开始。

## 许可证

[MIT](LICENSE)
