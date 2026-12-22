# 文档索引

本目录提供 SUSTech 增强版 `ppt-master` 的文档入口。

## 版本信息

版本信息由 `VERSION` 与 `RELEASE_META.json` 定义，下载资产见 GitHub Releases。

| 项目 | 值 |
|---|---|
| Source Version | `r8.0.0-v0.4.0` |
| Upstream Baseline | `hugohe3/ppt-master@v8.0.0` |
| Post-tag Tracking | 2 commits; `eb2f120958e35c3c72c7eaea6c95473947c05463` |
| Root Directory | `ppt-master/` |

## 文档列表

- [Roadmap](Roadmap.md) — SUSTech 增强清单、上游追踪状态和兼容关注项。
- [技术设计](technical-design.md) — 系统架构和工作流设计。
- [模板架构](templates-architecture.md) — `brand / style / layout / deck` 模板模型。
- [第三方说明](THIRD_PARTY_NOTICES.md) — 内置或引用资产的许可证和署名说明。
- [中文技术设计](zh/technical-design.md)
- [中文模板架构](zh/templates-architecture.md)

## 使用提示

- 根目录 [`README.md`](../README.md) 是推荐起点。
- `SKILL.md` 是 agent 主入口。
- `VERSION` 和 `RELEASE_META.json` 记录版本、上游基线和追踪范围。
- `docs/Roadmap.md` 记录 SUSTech 特有增强和上游兼容关注项。
- [Quick 模式](../workflows/profiles/quick-generate.md)默认直接生成；需要确认或审阅时，使用 [Guided 模式](../workflows/generate-pptx.md)。
- [南科大学术模板](../templates/decks/sustech_academic_official/templates/design_spec.md)说明了八个原型的选择、固定图片登记和占位符用法。
- 新建 Brand、Style、Layout、Deck 模板只使用 `design_spec.md`；已有 `brief_lock.json` 仅用于兼容性读取和显式严格审计。
- `scripts/docs/ppt-text-normalize.md` 记录当前内置 `ppt_text_normalize` Safe MVP；本发布线公开支持 `scan` / `apply`。
