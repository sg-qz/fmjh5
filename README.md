# 伏魔记 H5（fmjh5）

步步高电子词典经典游戏《伏魔记》的 H5 移植版，部署于 GitHub Pages。
引擎源码：<http://gitee.com/bgwp/fmj.kt>

## 入口

- `index.html`：根据 UA 自动跳转（移动端 → `m.html`，桌面端 → `pc.html`）
- `pc.html`：桌面键盘操作版
- `m.html`：移动端触屏版（虚拟摇杆 + 按键）
- `export.html`：存档导出工具

## 静态版说明

本项目原本就是纯前端实现，无后端依赖：

- 存档通过 `localStorage` 保存（`sav/fmjsave*`），不上传服务器。
- 游戏 ROM、字体、Kotlin 运行时全部打包在 `js/` 本地加载。
- 无需 PHP 环境；原服务器专属配置 `.user.ini`、失效的子模块声明 `.gitmodules` 已移除。
- 补充了 `favicon.png`（消除移动端入口的 favicon 404）。

**注意**：存档保存在浏览器 localStorage，清除浏览器数据会丢失。
可用 `export.html` 导出存档文本做备份。

## 本地运行

必须通过 HTTP 访问（不要用 `file://` 双击打开）：

```bash
cd 本目录
python -m http.server 8080
# 打开 http://localhost:8080/
```

## 操作

- 桌面版：方向键移动，Enter 确认，Esc/空格 取消
- 移动版：屏幕左侧摇杆 + 右侧虚拟按键
