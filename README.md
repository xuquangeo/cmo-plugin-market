# OpenCMO CMO Plugin Market

这是一个面向 AI 原生 CMO 系统的 Codex GitHub 插件市场。

它的定位不是收集通用 AI 工具，而是围绕 CMO 的真实经营场景提供可安装的专家插件：

- CMO 驾驶舱
- AI智能预警
- 决策事项
- 员工任务
- GEO / AI PR / AICRM 协同
- 公司版 / 集团版 / OPC版经营系统

## 核心样板

首批只发布一个标杆插件：`huchao-cmo`。

它代表本市场的判断标准：

1. 从真实 CMO 使用场景出发，而不是从功能清单出发。
2. 先看经营生命体征，再看异常、预警、决策和执行。
3. 把 AI 员工、真员工、CMO 决策放进同一个经营系统。
4. 让 GEO、AI PR、AICRM、客户现场和销售协同形成成交闭环。

## 已发布插件

| 插件 | 定位 |
| --- | --- |
| `huchao-cmo` | CMO 八步、品牌定位、AI 原生 CMO 系统总设计 |

## 后续候选插件

这些能力暂不进入首批 GitHub 市场，后续成熟后再发布：

- `cmo-cockpit-designer`：设计 CMO 驾驶舱、集团版全球总览和公司版首页。
- `ai-warning-center`：设计 AI 智能预警、预警分类和转决策闭环。
- `cmo-decision-center`：设计 CMO 决策事项、证据链和拍板后流转。
- `ai-employee-ops`：设计 AI 员工 / 真员工任务协同和飞书钉钉推送。

## Codex UI 添加方式

```text
来源:
owner/cmo-plugin-market

Git 引用:
main

稀疏路径:
留空
```

## Codex CLI 添加方式

```bash
codex plugin marketplace add owner/cmo-plugin-market --ref main
codex plugin add huchao-cmo@cmo-plugin-market
codex plugin list
```

## 安全边界

这个 GitHub 市场只放通用插件壳、方法论和可公开案例。

不要放入：

- 客户合同
- API Key / Token
- 私有知识库
- 内部脑库绝对路径
- 未脱敏的销售录音、CRM、客户资料
