# DocMax for Word

[返回 DocMax](../README.md) · [功能区定义](./src/customUI.xml) · [VBA 源码](./src/DocMax.bas) · [编辑接口](../server/wordRoute.ts)

在 Windows 桌面版 Word 里选中文字，打开 **DocMax** 选项卡，可以改写、润色、调整结构或解释选区。加载项使用主项目的本地编辑服务，请保留整个 DocMax 目录。

## 安装与检查

1. 按[主项目说明](../README.md)准备 Node.js、pnpm 和模型配置，先在本机验证编辑器可用。
2. 保存文档并关闭 Word。在仓库根目录运行 `pnpm word:install`，安装脚本将模板放入当前用户的 Word 启动目录。
3. 重启 Word，检查功能区中的 DocMax 选项卡。先在测试文档中验证选区改写。需要自检时运行 `pnpm word:test`。
4. 卸载时关闭 Word，在仓库根目录运行 `pnpm word:uninstall`，再重新启动 Word。

## 数据流

加载项把选区、编辑指令及选区前后各最多 400 个字符发送给本机 `127.0.0.1:5199`。DocMax 服务再调用配置的模型。请先确认文档允许将相关文本发送给模型服务商。

## 维护

- [构建脚本](./build.ps1) 将 VBA 和功能区定义打包为 `DocMax.dotm`。
- [安装脚本](./install.ps1) 和 [卸载脚本](./uninstall.ps1) 管理用户级加载项。
- [自检脚本](./test.ps1) 用于检查安装和集成。
