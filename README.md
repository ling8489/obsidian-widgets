# Obsidian Custom Frames Widgets

给 Obsidian 的 [Custom Frames](https://github.com/Ellpeck/ObsidianCustomFrames) 插件做的 HTML 小部件。

## 包含的小部件

### 日期时间（四环进度）

`Widgets/日期时间.html`

- 四层同心进度环：年 / 月 / 周 / 日
- 当前日期时间 + 每日一言
- 主题切换：auto / light / dark

### 热力图贡献图

`Widgets/热力图贡献图.html`

- GitHub 风格的贡献热力图

### Notion 风格日历

`Calendar/日历-Notion风格.html`

- 月视图 / 周视图切换
- 添加 / 编辑 / 删除事件卡片
- 10 种颜色标签
- 事件数据保存在 localStorage
- 支持 JSON 导出 / 导入备份

## 主题同步

所有部件共用 `lily-calendar-theme` 键（auto / light / dark），切换主题自动同步。

## 使用方式

1. 在 Obsidian 中安装 Custom Frames 插件
2. 在 Custom Frames 设置中添加自定义框架，选择对应的 `.html` 文件
3. 启用即可
