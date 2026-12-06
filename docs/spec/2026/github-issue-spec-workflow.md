# GitHub Issue 与 Spec 协作验收

主 Issue [linguio/ohmy#5](https://github.com/linguio/ohmy/issues/5)

## 目标

验证 `github-issue` 和 `github-spec` 可以各自使用，也能通过设计文档与执行记录交接。本文件同时用作实际测试的 Spec。相关工作见 [#2](https://github.com/linguio/ohmy/issues/2) 和 [#3](https://github.com/linguio/ohmy/issues/3)。

## 已确认的设计

- 讨论和询问是否值得写 Spec 时，先给建议。收到明确的设计或建档指令后，才在 `docs/spec/YYYY/<主题>.md` 保存设计。技术细节和文档深度按主题决定。
- 同一设计更新原文件，保持路径稳定。有相关 Issue 时，Spec 顶部回链主 Issue，Issue 链接 Spec 的文件或对应章节。
- 开发从明确要求处理的 Issue 启动。Issue 维护进度、排期和验收。Project 展示已有数据。确认的设计变更影响范围、验收、依赖或排期时，才同步相关 Issue。
- 验收有证据才勾选。由 PR 合并触发关闭前，先写回并回读验收；需等合并后验证时，先链接 PR，验证完成后再关闭。

## 验证方式

1. 从主 Issue 打开本文件，再通过顶部链接返回 #5。确认两边都能定位到同一项工作。
2. 单独使用 `github-spec`，先询问是否值得增加一段设计，确认只收到建议。再明确要求更新本文，检查原路径仍是 `docs/spec/2026/github-issue-spec-workflow.md`。
3. 单独使用 `github-issue`，读取一条 Issue 的交付范围与验收。关联本 Spec 时，核对文件链接可访问。只改本文措辞时，Issue 的范围和进度保持原值。
4. 在明确授权的 Issue 更新里验证验收流程。有通过证据的条目勾选并回读；仍待验证的条目保持未勾选。

## 提交证据

- 用户要求提交时，可以保存一个尚未完成的阶段。提交说明使用中文，按可独立验证的改动目的确定提交粒度。
- `github-commit` 在本地提交后返回哈希、范围、已跑的检查和剩余工作。任务已授权按 Issue 跟踪时，由 `github-issue` 把有用证据写回原 Issue。只涉及实现进展时，Spec 沿用当前设计。
- 通过 [#4](https://github.com/linguio/ohmy/issues/4) 验证独立提交，再通过 [#5](https://github.com/linguio/ohmy/issues/5) 验证三个技能的交接。
