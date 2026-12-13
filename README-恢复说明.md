# NCL PRO 1.0.0.0 源码恢复

## 结果

已从 `NCL-PRO-v1.0.0.0-win64.exe` 中静态提取实际随安装包分发的应用源码。

- `app/`：151 个文件、2,333,342 字节，包括主进程、界面、扩展 SDK、文档、资源和随包依赖。
- `app/main/`：92 个 JavaScript 模块。
- `app/renderer/`：18 个文件，包括 HTML、CSS 和 12 个 JavaScript 文件。
- `external-resources/ai/`：已编译打包的 AI JavaScript，以及 ONNX Runtime 的 MJS/WASM 文件。
- 业务代码是可读的明文 JavaScript，保留了打包时的函数名、变量名与中文字符串，不需要通过机器码反编译来获得这些文件。
- 所有提取文件保持原始字节；没有修改业务逻辑、格式化代码、移除许可证或补写缺失业务源码。

这是**分发包内的源码恢复结果**，不等同于完整的原始开发仓库。没有恢复不存在于包内的注释、历史版本、构建输入或原生程序源码。AI 依赖包中的缩短标识符没有进行语义重命名。

## 主要入口

| 路径 | 内容 |
| --- | --- |
| `app/package.json` | 应用版本、依赖、脚本和 Electron 入口 |
| `app/main/bootstrap.js` | 先初始化代码补丁系统，再加载主进程 |
| `app/main/main.js` | 主进程主体；账户、版本、安装、启动、IPC、窗口与各模块集成 |
| `app/main/preload.js` | 向渲染进程提供 `window.cube` IPC 桥 |
| `app/renderer/index.html` | 主界面 HTML |
| `app/renderer/renderer.js` | 主界面逻辑 |
| `app/renderer/styles.css` | 主界面样式 |
| `app/addon-sdk/` | .add 扩展 SDK、构建 CLI、示例及独立 SDK 测试 |
| `app/docs/` | 包内的机制说明和指南 |

其他业务模块覆盖 AI 诊断、本地模型、云同步、联机、模组、世界/NBT 编辑、存档、下载引擎、崩溃修复与代码补丁。它们直接位于 `app/main/`，无需解开额外的源码加密层。

## 外层 EXE 的结构

```text
NCL-PRO-v1.0.0.0-win64.exe
├─ Go 原生 SFX 启动器：1,820,160 字节
├─ 内嵌 ZIP：179,490,085 字节，241 个条目
│  └─ NCL/
│     ├─ NCL.exe                       原生便携启动器
│     └─ engine/
│        ├─ NCL.exe                    Electron 运行时
│        └─ resources/
│           ├─ app/                    明文应用源码
│           ├─ ai/                     AI 运行资源
│           └─ easytier/               第三方联机原生组件
└─ 24 字节尾部：NCLSFX01 + ZIP长度(u64 LE) + CRC32(u32 LE) + END!
```

ZIP 起点：`1,820,160`，即 `0x1BC600`。外层 PE 为 x64，入口 RVA 为 `0x650E0`。

Go 启动器保留了 `main.locatePayload`、`main.verifyPayload`、`main.safeName`、`main.extractPayload`、`main.extract`、`main.scheduleDelete`、`main.main` 等符号，以及 `/workspace/NCL/tools/sfx-builder/core.go` 和 `main_windows.go` 路径字符串。这些只能证明构建来源和函数边界；本交付没有把它们伪称为已恢复的 Go 源文件。

`native/sfx-stub.exe` 和 `native/portable-launcher.exe` 是原始原生二进制，保留用于后续分析，**不是源码**。未运行它们。体积较大的 Electron 运行时和 EasyTier 二进制未复制进这个源码交付包，但仍保留在原始 EXE 的 ZIP 中。

## 完整性与验证

输入文件 SHA-256：

```text
4f923877b1200bc569f6e0b55c226ce58dd3bbba0fe43b39d42a70729e1e0925
```

已完成：

1. 尾部 ZIP 全体 CRC32 校验通过，CRC32 为 `d90f3699`。
2. 内嵌 ZIP 的 241 个条目逐一 CRC 校验通过，包括未复制进交付包的运行时文件。
3. 清单中 159 个提取文件的大小和 SHA-256 全部一致；另外单独记录了 SFX 前缀哈希。
4. 127 个 JS/MJS 文件通过 tree-sitter JavaScript 语法解析，共 73,698 行（含打包 AI 代码及随包依赖）。
5. 4 个 JSON 文件解析通过。
6. 被检查的 JS/MJS/JSON/HTML/CSS/Markdown/DSL 文件均为有效 UTF-8，未进行字符编码转换。
7. 静态提取的 147 个相对 `require()` 调用中，146 个能定位到文件。唯一缺失项为 `app/main/curseforge.js:34` 的可选 `./secrets.js`；代码已经用 `try/catch` 处理缺失，不应凭空生成内置 API 密钥。

验证报告位于 `metadata/`：

- `extraction-manifest.json`：来源、哈希、完整 ZIP 目录和逐文件映射。
- `verification-report.json`：哈希、语法、JSON 和编码检查。
- `archive-integrity.json`：全部 ZIP 条目校验结果。
- `dependency-report.json`：静态相对模块路径检查。
- `native-pe-summary.json`：两个原生启动器的 PE 结构、导入和部分符号。
- `electron-version` / `version`：随包运行时版本 `44.7.2`。

**未运行目标 EXE、提取出的启动器或应用 JavaScript。** 语法通过不代表运行行为已经测试。原始单元测试套件未包含在安装包中，因此未执行该套件；没有声称应用已经启动成功。

## 缺失的原始工程部分

`app/package.json` 引用的以下文件/目录没有随包分发：

- `tools/setup-electron.js`
- `build/ai-runtime-entry.js`
- `test/run-unit.js`
- `test/install-test.js`
- `test/launch-test.js`
- `test/run-all.js`
- `test/core-test.js`
- AI 构建脚本引用的 `node_modules/onnxruntime-web/dist/ort.bundle.min.mjs`
- 开发依赖、原始锁文件、Git 历史和原生启动器的 Go/C/C++ 源码。

扩展 SDK 的 CLI、示例和 `addon-sdk/test/addon-engine-test.js` 已包含，部分 renderer 测试脚本也已包含；它们不能代替缺失的根测试套件。

## 后续开发注意事项

- 应用的启动脚本是 `electron .`，入口为 `main/bootstrap.js`，随包 Electron 版本为 `44.7.2`。开发环境需要先具备匹配的 Electron；本次没有安装开发依赖。
- 随包运行依赖 `adm-zip` 已保留在 `app/node_modules/`。
- `main/ai-server.js` 在开发模式下查找 `app/ai/`，而本交付为保持源码与外部资源分组，使用 `external-resources/ai/`。要使用本地 AI 功能，可在自己的开发副本中将该目录复制到 `app/ai/`，或调整路径解析；本交付没有修改原代码。
- 本地模型权重未随包分发，需要按程序的模型配置另行准备。
- EasyTier 的两个 EXE 及 DLL 位于原始 ZIP 的 `NCL/engine/resources/easytier/`，本源码包未复制它们。联机功能需要单独准备该目录；主 UI 的静态源码恢复不受影响。
- 原始许可证、第三方声明和 SDK MIT 许可证均原样保留。

## 复现提取和检查

交付包 `tools/` 内附有本次编写的提取与验证脚本；它们是恢复工具，**不是原项目自带源码**。

在原始 EXE 所在目录执行，输出目录必须不存在：

```bash
uv run python NCL-PRO-recovered/tools/extract_source.py \
  NCL-PRO-v1.0.0.0-win64.exe --out NCL-PRO-recovered-copy

uv run --with tree-sitter --with tree-sitter-javascript python \
  NCL-PRO-recovered/tools/verify_source.py NCL-PRO-recovered-copy
```

提取脚本仅使用 Python 标准库，校验外层 ZIP CRC 并提取源码/AI/原生前缀；验证脚本使用静态解析器，不加载或执行应用模块。复现脚本生成提取清单和语法/哈希报告；全条目 CRC、PE 元数据与依赖路径报告由本次额外静态检查生成。
