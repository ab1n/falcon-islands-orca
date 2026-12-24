# Falcon Islands for Orca

将 Falcon Relaxing-Eyes 的 14 套 Islands 配色移植到 Orca，覆盖应用界面、编辑器语法高亮和终端 ANSI 颜色。

- 浅色：Green、Green Contrast、Celadon、Bean Green、Grey、Pink、Yellow、Buff
- 深色：Dark、Darcula、Green、Blue、Violet、Coffee

## 安装与切换

适用于 Orca 1.4.246 或更新版本。在插件目录执行：

```powershell
orca plugin install . --json
```

打开 **Settings → Appearance**，在主题选择器中选择任意以 **Falcon Islands** 开头的主题。终端使用同一设置页中单独的主题选择器。若已启用单独的浅色终端主题，可为浅色和深色分别选择配色。

## 配色来源

应用界面采用 Falcon 的背景和强调色，映射到 Orca 的侧栏、弹层和编辑区。语法颜色来自对应的 JetBrains 编辑器方案，终端配色结合上游控制台颜色和针对浅色背景选配的 ANSI 颜色。部分文字色和强调色按 Orca 的背景做了对比度调整。面板布局和圆角沿用 Orca 自身样式。

上游版本及许可见 [Falcon Relaxing-Eyes Themes](https://github.com/panxiaoan/falcon-jetbrains-themes/tree/6127b9813ee065ac6a7727c6b902be0e509ab190) 和 [MIT 许可](LICENSE)。
