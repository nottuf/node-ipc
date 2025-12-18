# node-ipc-compat

这是一个基于 [@achrinza/node-ipc](https://github.com/achrinza/node-ipc) v9.2.9 的兼容性修复版本。

## 修改内容

1. **仅修改了 `package.json` 中的 `engines` 字段**：
   - 原版：` "node": "8 || 9 || 10 || 11 || 12 || 13 || 14 || 15 || 16 || 17 || 18 || 19 || 20 || 21 || 22"`
   - 本版：`"node": ">=14.0.0"`

2. **无其他代码修改**，功能与原版一致。

## 为什么创建这个 fork？

原包在某些 Node.js 新版本中报引擎版本错误，此 fork 放宽了版本限制。

## 安装

```bash
npm install node-ipc-compat