# MySkill

我的个人开发 Skill 集合，用于沉淀日常 AI 辅助开发中的工作方法，让代码定位、模块划分、能力复用和结果验证有明确的执行流程。

每个 Skill 独立存放，按任务需要选用；具体执行规则以对应的技能文件为准。

## Skill 清单

| Skill | 用途 | 适用场景 | 入口 |
| --- | --- | --- | --- |
| `codebase-navigator` | 按模块维护中文代码导航，记录职责、关键入口与相关文档，沿用项目已有导航约定 | 建立代码地图、同步受变更影响的导航 | [技能说明](codebase-navigator/SKILL.md) |
| `modular-development` | 划分业务职责、公开入口和依赖方向，用实际行为验证边界 | 建立模块化架构、新建业务模块、设计模块公开入口、调整跨模块依赖 | [技能说明](modular-development/SKILL.md) |

## 目录结构

```text
MySkill/
├── README.md
├── codebase-navigator/
│   └── SKILL.md                 # 按模块建立与维护代码导航
└── modular-development/
    ├── SKILL.md                 # 任务范围、参考索引、主流程（定位、归位、实现、验收）
    ├── agents/
    │   └── openai.yaml          # 展示名称、简介与默认提示词
    ├── assets/
    │   ├── architecture.md      # 项目架构文档模板
    │   ├── conventions.md       # 项目开发规范模板
    │   ├── motion-tokens.css    # 动效变量与“减少动态效果”示例
    │   └── eslint-boundaries.js # 分层边界检查示例（TypeScript / JavaScript）
    └── references/
        ├── project-bootstrap.md # 新项目起步流程
        ├── layering.md          # 分层规则：请求流向、混层写法、前端模块与复用条件
        ├── naming.md            # 命名规则：层后缀、文件、函数、字段与数据库命名
        ├── api-conventions.md   # 接口约定：方法、状态码、统一响应体与数据格式
        ├── experience.md        # 体验原则：八条原则在后端、前端的具体做法与审查方法
        ├── motion.md            # 动效规范：按状态变化检查、统一动效变量、性能与适配
        ├── git-workflow.md      # Git 规范：分支、提交信息、合并请求与版本标签
        └── release-checklist.md # 上线清单
```

## 使用方式

在目标项目中开展任务时，让 AI 助手读取所需 Skill 的入口文件，再结合项目自身的约定执行。读取时保留 Skill 的完整目录，便于继续访问引用文件。

未配置技能加载时，可以在对话中明确指定技能文件的实际路径。例如，将下面的占位内容替换后发送：

```text
请先读取 <MySkill 所在目录>/modular-development/SKILL.md，
再按其中的流程完成当前项目的开发任务：<具体需求>。
```

如使用支持 Skill 加载的工具，按该工具的要求配置技能目录，再使用其调用方式。每个 Skill 的入口文件统一为 `SKILL.md`。

### 维护代码导航

读取 `codebase-navigator/SKILL.md` 后，可以提出：

```text
请为当前项目建立中文代码地图，按模块说明职责、关键入口和相关文档，
沿用已有导航约定，没有导航时使用 docs/ai-nav/。
```

已有导航时，可以限定增量范围：

```text
请根据本次源码变更同步代码导航，保留现有文档中的手写修改指南。
```

该 Skill 默认按模块索引，按需补充详情；导航信息受变更影响时才维护，不要求逐文件生成镜像。已有逐文件导航保留并按需更新。目录内仅有技能说明，未附带自动运行的 hook 或脚本。

### 按模块分层开发

读取 `modular-development/SKILL.md` 后，可以提出：

```text
请用 modular-development 为 <业务模块> 划分职责、设计公开入口，
沿用项目约定并验证关键调用路径。
```

需要决定模块边界时，按定位、归位、实现和验收推进。有旧结构的小改动沿用现有职责和文件边界，明确要求修复的审查问题才进入实施。

- 新项目参考[项目起步流程](modular-development/references/project-bootstrap.md)，按首个可验证的业务流程建立需要的架构和约定。已有项目核对实际调用方、契约和复用位置。
- 会影响业务、范围或兼容性的取舍先核对现有依据。无法确认时报告阻塞项，并继续独立、可逆的工作。
- 划分职责或提取共享能力时看[分层规则](modular-development/references/layering.md)。
- 新建或重命名文件、函数、字段和表时，按[命名规则](modular-development/references/naming.md)：同一个业务概念用同一个词，同一个操作从前端到后端用同一个函数名；层后缀只在这里定义。
- 设计或变更 HTTP 契约时看[接口约定](modular-development/references/api-conventions.md)，沿用现有项目契约。
- 设计或审查用户反馈和错误恢复时看[体验原则](modular-development/references/experience.md)。
- 实施或审查本次涉及的界面过渡时看[动效规范](modular-development/references/motion.md)。
- 建分支、写提交信息和发起合并请求时，按[Git 规范](modular-development/references/git-workflow.md)。
- 准备部署时，按[上线清单](modular-development/references/release-checklist.md)核对适用项和授权范围。

普通功能和缺陷修复按项目约定执行。命令行工具、库和脚本按实际规模简化使用。

## 配合使用

两个 Skill 可以分别使用，也可以在同一项开发任务中配合：

1. 需要梳理代码时，使用 `codebase-navigator` 建立或更新导航。
2. 需要决定模块边界或公开入口时，使用 `modular-development` 确认模块归属、复用能力与验证方式。
3. 完成开发后，按实际变化同步相关导航、架构说明与开发规范。

## 维护说明

- 新增 Skill 时使用独立目录，并在上方清单中补充用途和入口。
- 修改流程时，同步更新受影响的引用文档和示例。
- `modular-development` 的 SKILL.md 是流程地图：新增专项流程（如前端页面开发）时，在 `references/` 下新增一个文件，并在流程地图里加一行；同一类规则只写在一个文件里。
- README 负责提供概览与使用入口，详细规则保留在对应 Skill 中。
