# Magnet

[![CI](https://github.com/itharbors/magnet/actions/workflows/ci.yml/badge.svg)](https://github.com/itharbors/magnet/actions/workflows/ci.yml)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](./LICENSE)

[English](./README.md) · [简体中文](./README.zh-CN.md)

Magnet 是面向 Harbors 兼容 Node.js 应用的**宿主无关插件运行时**。它负责校验插件清单（Manifest）、加载构建后的插件入口、管理插件生命周期转换、隔离插件专属存储目录，并向会话宿主与应用宿主暴露强类型契约。

## 当前状态

Magnet 目前处于早期独立包阶段。公开 API 已可正常使用，但在 `1.0.0` 正式版发布前暂不承诺向后兼容不变更。

## 环境要求

- Node.js `>= 22.13`
- ESM 模块（`"type": "module"`）

## 安装与使用

当前尚未发布到 npm 官方源。在首个版本发布前，可克隆仓库在本地构建或通过 `npm pack` 生成离线包引入：

```sh
git clone https://github.com/itharbors/magnet.git
cd magnet
npm ci
npm run build
```

发布到 npm 后可直接安装：

```sh
npm install @itharbors/magnet
```

## 插件包约定

每个插件都是一个标准 ESM npm 包：`main` 必须指向 `dist` 目录下的编译产物，并通过 `"ce-editor"` 字段声明运行时契约（注：`"ce-editor"` 清单键名与 `editor.plugin.define` 注册桥接器均沿用早期命名，以兼容既有 Harbors 插件生态）：

```json
{
  "name": "@example/hello-plugin",
  "version": "1.0.0",
  "type": "module",
  "main": "./main/dist/index.js",
  "ce-editor": {
    "schemaVersion": 1,
    "capabilities": [],
    "contribute": {
      "message": {
        "request": {
          "hello": ["greet"]
        }
      }
    }
  }
}
```

插件入口模块必须通过定义桥接器完成且仅完成一次注册：

```js
editor.plugin.define({
  lifecycle: {
    load(runtime) {
      console.log(`Loaded with data at ${runtime.paths.data}`);
    },
  },
  methods: {
    greet(name) {
      return `Hello ${name}`;
    },
  },
});
```

## 宿主接入示例

```ts
import { PluginModule, type PluginRuntimeHost } from '@itharbors/magnet';

const plugins = new PluginModule();
await plugins.register('/absolute/path/to/plugin');
await plugins.load('/absolute/path/to/plugin', {
  scope: 'session',
  host: yourHost satisfies PluginRuntimeHost,
  paths: {
    roots: {
      applicationData: '/absolute/application-data',
      data: '/absolute/application-data/plugins/data',
      cache: '/absolute/application-data/plugins/cache',
      temp: '/absolute/application-data/plugins/temp',
    },
    legacyDataDirectories: [],
  },
});
```

根路径 `@itharbors/magnet` 导出运行时、生命周期、存储、凭据门面与宿主类型契约；如果只需解析与校验清单，也可按需引入更轻量的子路径 `@itharbors/magnet/manifest`。

## 安全边界

- 插件入口文件与面板静态资源必须位于插件包目录内部，且指向构建后的 `dist` 产物。
- 插件存储目录采用归属哈希隔离与私有目录权限（在受支持平台上），并对符号链接与路径替换攻击执行默认拒绝（fail-closed）校验。
- 凭据访问受能力声明（capability）门控，并在插件卸载前自动吊销。
- 加载插件会在宿主进程中直接执行第三方 JavaScript——Magnet **不提供进程内沙箱**；宿主应用只应安装和加载受信任的插件，或自行在独立子进程中隔离运行。

安全漏洞请按 [SECURITY.md](SECURITY.md) 中的私密渠道提交。

## 本地开发与校验

```sh
npm ci
npm run check
```

`npm run check` 会依次执行 Prettier 格式检查、ESLint、TypeScript 类型检查、带覆盖率门禁的单测、构建编译、`publint` 清单检查、打包产物核验以及临时消费者工程安装冒烟测试。

## 开源协议

基于 [Apache License 2.0](./LICENSE) 开源，署名声明见 [NOTICE](./NOTICE)。
