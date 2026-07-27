# uni-app 跨平台 Demo 项目

基于 **uni-app 3.0** + **Vue 3** + **Vite 5** + **TDesign 0.10.2** 的跨平台应用 Demo，支持 H5 及各类小程序平台。

## 技术栈

| 技术 | 版本 |
|------|------|
| uni-app | 3.0 |
| Vue | 3.4+ |
| Vite | 5.2 |
| Rollup | 4.14 |
| TDesign | 0.10.2 |

## 支持平台

通过 uni-app 编译到以下平台：

- **H5** — Web 浏览器
- **微信小程序** (mp-weixin)
- **支付宝小程序** (mp-alipay)
- **百度小程序** (mp-baidu)
- **抖音小程序** (mp-toutiao)
- **快手小程序** (mp-kuaishou)
- **飞书小程序** (mp-lark)
- **QQ 小程序** (mp-qq)
- **京东小程序** (mp-jd)
- **小红书小程序** (mp-xhs)
- **Harmony 鸿蒙** (mp-harmony)
- **快应用** (quickapp-webview / quickapp-webview-huawei)
- **App** (5+ App / App-plus)

## 快速开始

```bash
# 安装依赖
npm install

# 启动 H5 开发服务器
npm run dev:h5

# 启动微信小程序开发
npm run dev:mp-weixin

# 启动支付宝小程序开发
npm run dev:mp-alipay

# 其他平台见 package.json scripts
```

## 构建

```bash
# 构建 H5
npm run build:h5

# 构建微信小程序
npm run build:mp-weixin
```

## 项目结构

```
├── index.html            # H5 入口 HTML
├── vite.config.js        # Vite + uni-app 插件配置
├── package.json          # 依赖与脚本
├── shims-uni.d.ts        # uni-app 类型声明
├── src/
│   ├── main.js           # 应用入口（SSR App）
│   ├── App.vue           # 根组件（onLaunch/onShow/onHide）
│   ├── pages.json        # 页面路由配置
│   ├── manifest.json     # 应用配置（AppID/权限/各平台设置）
│   ├── uni.scss          # 全局样式变量
│   ├── shime-uni.d.ts    # uni 平台类型补充
│   ├── static/           # 静态资源
│   │   └── logo.png
│   └── pages/            # 页面
│       └── index/
│           └── index.vue # 首页
└── .gitignore
```
