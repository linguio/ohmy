# Roadmap 日期排查

Issue 的 `Start date` 和 `Target date` 是排期来源。优先让 Project 展示这两个已有字段，保留 Issue 上的唯一值。

1. **查日期。** 先用官方 MCP 回读 Issue 的开始和目标日期，确认值存在，且开始日不晚于目标日。
2. **查可见性。** 核对 Project 是否公开，以及这两个 Issue 字段是否为 `Restricted`。公开和内部 Project 只显示设为 `Public` 的 Issue fields。需要公开日期时，由用户确认公开范围，再到账户或组织的 **Settings → Planning → Issue fields** 设置这两个现有字段。已有权限范围内可继续在 Issues 视图读取排期。
3. **引用已有字段。** 到 Project 的 **Table → + → Add field**，选已有的 `Start date` 和 `Target date`。回读表格日期，与 Issue 值对照。这一步让 Project 显示同一份值。
4. **核对 Roadmap 日期来源。** 在 Roadmap 右上角 **Date fields** 选择已有的开始和结束字段，并把时间窗口切到任务所在月份。如果两个字段能在 Table 显示但未出现在 Roadmap 的日期选项中，记录该视图的字段支持情况，继续用 Issues 或 Table 看同一份排期。

先用官方 MCP 核对日期、字段和视图。配置写入能力以当前实际工具为准。设置入口未开放给 MCP 时，说明具体缺哪项，保留现有数据与可见性。

[Issue 字段与可见性](https://docs.github.com/en/issues/planning-and-tracking-with-projects/understanding-fields/about-issue-fields) · [管理 Issue 字段](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/managing-issue-fields) · [Roadmap 日期设置](https://docs.github.com/en/issues/planning-and-tracking-with-projects/customizing-views-in-your-project/customizing-the-roadmap-layout#setting-the-start-and-target-date-fields)
