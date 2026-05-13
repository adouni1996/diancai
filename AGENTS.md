# AGENTS.md

## 项目概述

TDesign 微信小程序组件库演示项目，展示所有 TDesign Miniprogram 组件在 WebView 和 Skyline 渲染引擎下的使用示例。

## 技术栈

- **框架**: 微信小程序原生框架
- **组件库**: [tdesign-miniprogram](https://github.com/Tencent/tdesign-miniprogram) (NPM 包)
- **渲染引擎**: WebView + Skyline 双引擎支持
- **基础库**: >= 3.4.3

## 项目结构

```
├── app.js / app.json / app.wxss    # 应用入口配置
├── theme.json                       # 主题变量（支持深色模式）
├── pages/                           # 组件演示页面（每个组件一个目录）
│   ├── button/                      # 示例：按钮组件演示
│   │   ├── button.js/wxml/wxss/json # WebView 渲染
│   │   └── skyline/button/          # Skyline 渲染
│   └── ...
├── components/                      # 公共组件（demo-block、demo-header）
├── behaviors/                       # 公共 behaviors
├── utils/                           # 工具函数
├── miniprogram_npm/                 # NPM 构建产物
└── demos/                           # 演示数据
```

## 开发约定

### 新增组件演示页面

1. 在 `pages/` 下创建 `{component-name}/` 目录
2. 创建 WebView 版本的 page（js/wxml/wxss/json）
3. 如需 Skyline 版本，在同目录下创建 `skyline/{component-name}/`
4. 在 `app.json` 的 `pages` 数组中注册页面路径
5. 如需分包，添加到 `subpackages` 配置中

### 页面结构

每个组件演示页面由两部分组成：
- **demo-header**: 顶部标题栏
- **demo-block**: 带标题和描述的演示区域

```json
{
  "usingComponents": {
    "t-demo": "../../components/demo-block/index",
    "t-demo-header": "../../components/demo-header/index",
    "t-{component}": "tdesign-miniprogram/{component}/{component}"
  }
}
```

### NPM 构建

修改 `package.json` 或 `miniprogram_npm` 后，需在微信开发者工具中执行「工具 → 构建 npm」。

## 常用命令

本项目无构建脚本，开发调试通过微信开发者工具完成：

- 打开项目：用微信开发者工具打开此目录
- 构建 NPM：工具 → 构建 npm
- 预览：在开发者工具中点击预览，扫码查看

## 注意事项

- 项目已启用 Skyline 渲染（`skylineRenderEnable: true`），组件需同时适配两种渲染引擎
- 支持深色模式（`darkmode: true`），主题变量定义在 `theme.json`
- 组件通过 `tdesign-miniprogram` NPM 包引入，全局注册的组件见 `app.json` 的 `usingComponents`
