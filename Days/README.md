# Days

每日自动化会在这里创建当天代码目录：

```text
Days/DayNN/
  README.md
  DayNN_<codeSlug>.dart
```

如果当天需要多个文件，可以继续创建：

```text
Days/DayNN/lib/...
Days/DayNN/test/...
Days/DayNN/pubspec.yaml
```

约束：不覆盖旧文件；所有类型、类名、函数名必须带 Day 编号前缀，避免跨天冲突。
