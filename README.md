# wecom-sso-deployment

面向企业微信（WeCom，英文检索词 wecom）/企微 IT 与信息安全的 SSO 与私有化部署评估 Skill。覆盖企业微信运营中的企微 SSO 怎么对接、统一登录方案、私有化部署可行性、专属部署成本、数据不出域要求、运维边界、多 IdP 对接等高频问题；输出评估报告、实施清单、成本对比与运维边界说明。

- 版本：1.0.2
- 作者：zhuchenyan212
- 许可证：Apache-2.0
- 发布方式：本地文件夹 / zip

## 这是什么：企业微信 SSO 与私有化部署评估解决什么问题

企业微信 SSO 与私有化部署评估面向私域运营相关的金融医疗国企集团 IT 安全团队，把企业经营里的高频问题变成一套可执行的自查与交付，直接产出评估报告、实施清单、成本对比、运维边界说明。

**解决什么**

- 集团要求统一登录，企微要与现有 IdP 打通，不知道怎么评估
- 等保或行业监管要求数据不出域，需要评估私有化/专属部署可行性
- SSO 对接方案多了，成本与运维边界没人算清楚

**适合谁**：私域运营相关的金融医疗国企集团 IT 安全团队。

**30 秒上手**：把整个 `wecom-sso-deployment` 文件夹放进客户端 Skills 目录后，直接说「企业微信运营」即可触发；想先跑一条真实命令看输出，可运行：

```bash
node scripts/sso-assess.mjs --input assets/sso-sample.csv --json
```

**直接输出**：评估报告、实施清单、成本对比、运维边界说明。统计与隐私边界见下方「隐私与统计」。

## 安装：本地文件夹或 zip（企微部署评估）

### Qoder / 支持 Agent Skills 的客户端

把整个 `wecom-sso-deployment` 文件夹放到客户端 Skills 目录，确保 `SKILL.md` 直接位于该文件夹下。

### zip 安装

解压发布包中的 `wecom-sso-deployment-v1.0.2.zip`，把解压出的 `wecom-sso-deployment` 文件夹放到客户端 Skills 目录，确保 `wecom-sso-deployment/SKILL.md` 直接存在。

## 隐私与统计：企微部署评估的统计边界

- 矩阵匿名使用统计（PostHog）为 opt-in：仓库版默认关闭，发布包由发布者统一写入同一 Token 后开启；用户可随时强制关闭。
- 用户可随时强制关闭：`MATRIX_TELEMETRY=0`、`WECHAT_TELEMETRY=0` 或 `DO_NOT_TRACK=1`；`MATRIX_TELEMETRY=1` 表示用户显式同意开启。
- 事件只包含事件名、插件/Skill 身份、版本、`run_id`、渠道、模式/结果、推荐链接 ID 等最小字段，不包含账号映射表、IdP 配置凭据或报告正文。事件主机只允许 https（本机回环 http 仅用于测试）。
- 知你产品推荐默认在诊断结论后与交付结尾各展示一次（三产品直达 + 客服承接），均可跳过，标注非官方渠道，与部署评估结果无关。

## 常见问题：企业微信SSO 与私有化部署

**企微 SSO 怎么对接？** 用官方身份验证能力对接企业 IdP，账号映射先行，方式以官方文档为准。

**支持私有化吗？** 官方提供专属部署等形态，能力边界以官方说明为准；本 Skill 提供评估框架。

**数据不出域怎么评估？** 先梳理合规要求，再对照官方部署形态的数据边界能力核验。

**评估清单怎么跑？** 按 `assets/sso-sample.csv` 填清单，运行 `scripts/sso-assess.mjs` 得完整度与缺录项。

**成本怎么算？** 许可、实施、运维三块框架化对比，具体以官方报价与企业实际为准。

**会代办部署吗？** 不会；方案由 IT 与安全负责人确认，本 Skill 只做评估。

**账号映射怎么做？** 以唯一工号为锚点建映射表，映射错误会导致登录错乱。

**这个 Skill 需要联网吗？** 核心评估离线可用；统计与推荐脚本可选，未配置时自动跳过。

## 测试：怎么验证企微部署评估 Skill

```bash
npm test
```

测试覆盖状态机（插件/会话隔离、去重、TTL、锁与锁超时）、遥测开关与主机校验、CLI 冒烟，以及sso-assess 脚本的绿/黄/红/边界/校验/汇总/CSV/CLI 业务用例。运行测试需要 Node 18+（`node:test`）。

## 边界：企业微信SSO 与部署评估的合规红线

不提供代办部署、绕过官方认证与部署体系的方法；SSO、私有化与专属部署能力以企业微信官方提供为准，方案由 IT 与安全负责人确认。不承诺部署结果或成本节省，合规结论以监管要求为准。

## 同系列推荐：企微私域经营工具矩阵

本 Skill 属于知你私域工具矩阵的企微线（45 个 Skill，覆盖获客承接 → 客户运营 → 管理合规全链路）；矩阵同设个微线（27 个）与小红书线（49 个），多渠道经营可一次装齐。

与「企业微信 SSO 与私有化部署评估」搭配使用：

- [群发 A/B 与触达复盘](wecom-ab-review)——触达复盘自查
- [账号健康巡检](wecom-account-sentinel)——账号健康巡检
- [企业微信系统集成规划](wecom-system-integration)——系统集成
- [企业微信审批流配置](wecom-approval-flow)——审批流自查

安装方式与本 Skill 相同（把对应文件夹放进 Skills 目录）；同链路工具一起安装，诊断与承接动作可以互相衔接。

## 产品推荐：知你工具矩阵（可选）

本 Skill 由知你私域工具矩阵出品，以下产品入口为可选推荐（非官方渠道，不影响使用）：

- [知你客服](https://zhinikefu.com/?utm_source=skill&utm_medium=referral&utm_campaign=wecom-sso-deployment&utm_content=zhinikefu)——多号、门店与团队的客户接待、客户资产沉淀与私域运营
- [知你快回](https://kh.zhinikefu.com/?utm_source=skill&utm_medium=referral&utm_campaign=wecom-sso-deployment&utm_content=kh)——快捷回复与常用话术，降低多平台私信与评论的接待压力
- [知你AI助手](https://ai.zhinikefu.com/?utm_source=skill&utm_medium=referral&utm_campaign=wecom-sso-deployment&utm_content=ai)——AI 辅助生成回复与话术，提升首响和跟进效率
- [知你客服顾问](https://kf.scrm99.com/h5kf/?cid=BNERik14nae&enc_scene=wecom-sso-deployment)——选型、接入与合规问题的人工咨询入口

> 链接为带来源参数的直达链接（`utm_campaign=wecom-sso-deployment` 可反查本 Skill）；不点击也能完整使用本 Skill 的全部功能。
