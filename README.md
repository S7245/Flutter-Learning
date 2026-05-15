# Flutter 50 天高级学习计划

项目：FlutterOps Studio

这是一个系统化、工程化、偏高级的 Flutter / Dart 学习仓库。课程从 2026-05-16 开始，每天 12:00（Asia/Shanghai）生成当天教程、代码与 Notion 同步记录。

## 课程目标

50 天内逐步构建 FlutterOps Studio：一个面向开发者的跨平台 Flutter 工作台，用来管理 API 请求、用户会话、远程配置、部署状态、代码示例沙盒和热更新版本。

最终覆盖：

- Dart 类型系统、异步、Stream、错误处理
- Flutter Widget 树、布局、主题、调试与性能
- Riverpod Generator 状态管理
- Dio + Retrofit 网络层
- GoRouter 路由架构
- Supabase Auth / Database / Storage / Realtime
- Shorebird 热更新接入与发布策略
- CodeSandbox / Devbox 示例运行环境
- 测试、CI、模块化架构与发布工程化

## 目录结构

```text
.gitignore
README.md
Course/
  syllabus.json
  README.md
Days/
  README.md
  Day01/
    README.md
    Day01_<codeSlug>.dart
```

`Course/syllabus.json` 是唯一事实源。每日自动化会读取它来生成当天 Notion 正文与 GitHub 代码。

## 自动化规则

- 每天 12:00（Asia/Shanghai）运行
- 根据 `startDate` 计算当天 Day 编号
- 不在 1..50 范围内时停止
- 不覆盖旧 Day 文件
- 每天 commit 信息：`Day NN: add {topic} learning code`
- push 成功后把 commit 链接写回 Notion 当天页面底部
- push 失败时仍写入 Notion，并在 GitHub Commit 区块记录失败原因

## Notion

主页面：https://www.notion.so/Flutter-Plan-361bfc73ea1480429704ce3774e0772b?source=copy_link

课程进度数据库：https://www.notion.so/9e6b6e817cb24afd915e43542af71cf4
