<p align="center"><img src="apps/desktop/public/brand/app-icon.png" width="76" alt="声作"></p>

<h1 align="center">声作</h1>

<p align="center">给一段口播、一整篇旁白或多角色对白配音。改错一句，只补那一句。</p>

<p align="center"><a href="https://github.com/soberbw-hash/shengzuo/releases/latest">下载 Windows 便携版</a>　·　<a href="#四款模型怎么选">模型怎么选</a>　·　<a href="#许可与版权">许可与版权</a></p>

## 先试一句，再跑整篇

1. 在 Windows 10 / 11 x64 上把 ZIP **全部解压**，双击 `启动.cmd`。首次下载模型和运行组件需要联网。建议先留出 10–18 GB 空间。
2. 在「本地模型」选一款模型。没有参考录音时，可用 **VoxCPM2** 的预设声音先试。
3. 打开「生成语音」，贴一小段原稿，点「试听 30 字」。声音合适再生成，去「项目与记录」导出 MP3。

录音与文稿默认留在本机。只克隆自己的声音，或使用声音所有者明确授权的样音。程序未做商业代码签名，受管设备请按管理员要求使用。

![声作的配音工作区](docs/images/声作-界面预览.png)

## 稿子不同，入口也不同

| 手里的材料                   | 用哪个入口                                                    |
| ---------------------------- | ------------------------------------------------------------- |
| 一两句口播、产品旁白         | **生成语音**：换样音、试听，调整读音和表达                    |
| SRT、TXT、Word 或 Excel 长稿 | **长稿配音**：按句编辑、试听，合成整条音轨                    |
| 多人脚本、带画面描述的分镜稿 | **多人对话**：给角色分配声音；需要时用自配的文字 API 提取台词 |
| 已经做过一版，临时改词       | **项目与记录**：打开原项目，继续编辑或导出                    |

长稿和多人对话会保留已经完成的句子。任务中断后，只需补上失败、缺失或改过的部分。

<details>
<summary>声音管理、模型迁移与排错</summary>

## 它能做什么

| 功能           | 用途                                                    |
| -------------- | ------------------------------------------------------- |
| 生成语音       | 一段文字使用一个声音，先试听 30 字，再生成并导出 MP3    |
| 长稿配音       | 导入 SRT/TXT/Word/Excel，按句编辑、试听并合成完整音轨   |
| 多人对话       | 拖入脚本后直接拆分，或用 API 提取角色台词并去掉画面描述 |
| 克隆与管理声音 | 一个声音可保存多段参考录音，并随时切换当前使用的样音    |
| 项目与记录     | 按项目收纳所有录音版本，可改名、继续编辑、试听或导出    |
| 本地模型       | 下载、暂停、续传、换源、离线导入和迁移模型              |
| 智能处理       | 用自己的文本 API 分析定稿，只标注停顿和情绪，不改原文   |
| 检查与修复     | 检查本地生成、模型文件、权限和硬件，导出诊断包          |

长稿配音和多人对话会保留已完成的句子。中途失败、取消或重新打开软件后，只需要重做失败、缺失或修改过的句子。任务可以连续提交，在后台按顺序生成。

</details>

## 看看两个常用画面

实拍浏览器预览；文本来自软件内置示例。没有下载真实模型，也未合成或克隆声音。

**长稿按句拆开，逐句检查**

![声作长稿配音中载入内置示例，显示原稿、拆句和生成设置](docs/images/readme-longform.jpg)

**用用途、显存和许可选模型**

![声作本地模型页面按卡片展示四个模型及其用途、存储和许可](docs/images/readme-models.jpg)

## 四款模型怎么选

| 模型                    | 推荐度 | 突出特点                                 | 建议显存 | 典型用途                       |
| ----------------------- | -----: | ---------------------------------------- | -------: | ------------------------------ |
| **VoxCPM2**             |  ★★★★★ | 综合最推荐；三种克隆/造声方式、30 种语言 |     8GB+ | 大多数口播、旁白和多语言创作   |
| **Fun-CosyVoice3 0.5B** |  ★★★★☆ | 19 种中文方言/口音，中文方言选择更多     |     8GB+ | 粤语、东北话、四川话等方言内容 |
| **IndexTTS-2.5**        |  ★★★★★ | 情绪演绎、五种语言与发音控制             |    12GB+ | 非商业的细腻语气与指定发音     |
| **Qwen3-TTS 1.7B Base** |   克隆 | 普通话和中英混读，可填写参考录音原文     |    12 GB | 本软件单次推理约 2 分钟        |

语言菜单会列出当前软件中的全部选项。模型不支持的语言会显示锁标志，并提示需要切换到哪款模型。默认只加载一个大模型，切换时会释放上一款。

> IndexTTS-2.5 当前安装组合包含采用 CC BY-NC 4.0 的 MaskGCT 辅助权重，只能按非商业用途使用。模型页会在下载前明确提示；商业用途请先取得相应授权，或选择许可符合用途的其他模型。

<details>
<summary>电脑要求与本地存储位置</summary>

## 电脑要求

- Windows 10/11 x64。
- 推荐 16GB 以上系统内存。
- NVIDIA 显卡不是必需；满足显存要求时自动使用 CUDA，没有合适显卡时自动切换 CPU。
- CPU 可以使用，但首次准备和生成速度明显更慢。
- 单款建议预留 10–18 GB；只需安装有用到的模型。
- 无需预装 Node.js、Python、FFmpeg 或 CUDA Toolkit。

## 模型与个人文件放在哪里

模型默认保存在：

```text
%LOCALAPPDATA%\声作模型库
├── voxcpm2
├── fun-cosyvoice3
└── indextts2-5
```

首次下载前可以选择其他位置，之后可在“设置 → 模型文件夹 → 迁移位置”整体移动已下载模型和未下载完的文件。程序升级不会删除独立模型库。

含模型便携包会直接使用与 `启动.cmd` 同级的 `模型库` 文件夹，不会额外复制几十 GB。旧的“安装到本机模型库”脚本已经删除；需要固定位置时统一使用设置页迁移，步骤更清楚，也会在切换前核对文件。

声音档案位于 Windows“文档\声作声音库”，项目、队列和生成记录位于当前用户的应用数据目录。软件升级不会覆盖这些内容；“我的声音”可直接打开声音文件夹。

需要随软件预放声音时，把完整的 `voice-...` 声音文件夹复制到软件旁的“预置声音”。对方第一次打开后，声音会自动进入自己的“文档\声作声音库”。

</details>

<details>
<summary>可选的文字 API 会读取什么</summary>

## 可选的 AI 功能

在“设置 → API配置”中填写 OpenAI 兼容接口的 Base URL、Model 和 API Key。配置后只有两个 AI 功能：“生成语音 → 更多设置”的智能处理会读取整篇定稿，划分配音片段并标记停顿、情绪和表达，但不会修改正文；“多人对话”的智能提取角色会从分镜稿、对白稿或混杂脚本中提取角色台词。

智能处理会先在本机固定原稿和分段，只让 API 按编号返回停顿与情绪建议；API 不负责返回正文，因此即使响应里混入改写文字也不会覆盖原稿。确认后只保存不朗读的配音参数。IndexTTS-2.5 会应用逐段情绪，Fun-CosyVoice3 和 VoxCPM2 可控克隆会应用逐段表达；极致克隆和描述造声不会重复叠加表达要求。密钥使用 Windows 安全存储加密，界面不会回显。未配置或接口不可用时不影响本地克隆、配音和导出。

多人对话使用的完整规则保存在 [多人对话脚本整理提示词](prompts/多人对话脚本整理.md)，可直接复制给其他支持结构化 JSON 输出的文本模型使用。

</details>

## 更新

打开“设置 → 检查更新”。软件会读取本仓库最新正式 Release，并显示当前版本与最新版本；发现更新后可以打开下载页。便携版不会在后台静默覆盖文件。

升级时下载新的便携包并完整解压。独立模型库不需要重新下载；含模型便携包仍应保持 `app`、`模型库` 和 `启动.cmd` 在同一个总文件夹中。

## 隐私与安全

- 不提供账号、会员、订阅、分析或遥测；“支持作者”只展示内置收款码，不接入支付 SDK，也不读取交易信息。
- 录音、声音档案和生成结果保存在本机；文稿默认也只在本机处理。
- 只有主动使用“智能处理”或“智能提取角色”时，对应文字才会发送到用户自己配置的文本 API；不会发送录音、音频、模型文件或本地路径。
- 模型安装只下载固定官方版本，关键文件经 SHA-256 校验后才启用。
- 本地 Worker 只监听 `127.0.0.1`，每次启动使用短期一次性令牌。
- Electron Renderer 开启沙箱和上下文隔离，禁用 Node 集成。
- 诊断包不包含文稿、录音、生成音频、访问令牌或完整私人路径。

详见 [隐私说明](PRIVACY.md)、[安全说明](SECURITY.md)、[安全设计](docs/security-and-privacy.md) 与 [架构说明](docs/architecture.md)。

<details>
<summary>从源码运行与项目结构</summary>

## 从源码运行

需要 Node.js 22+、pnpm 10.14+。模型运行环境仍由声作单独管理。

```powershell
pnpm install --frozen-lockfile
pnpm dev
```

提交前的完整检查：

```powershell
pnpm format:check
pnpm lint
pnpm typecheck
pnpm test
pnpm build
pnpm package:win
pnpm visual:capture
```

本地审核或受限环境测试不要直接使用 `apps/desktop/release/win-unpacked`。运行下面的命令会生成自带 `启动.cmd` 和独立 Electron 运行时的便携审核包：

```powershell
pnpm package:review
```

生成不含模型权重的便携包：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/create-share-package.ps1
```

正式发布时可以固定英文资产名：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/create-share-package.ps1 -ReleaseDate "2026-11-27" -PackageName "ShengZuo-1.0.4-Windows-Portable"
```

本机四款模型完整安装后，生成含模型文件夹：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/create-complete-package-with-models.ps1
```

## 项目结构

```text
apps/desktop/        Electron 主进程、预加载层和 React 界面
engines/             隔离模型插件与本地 Worker
packages/            共享类型、UI、下载、模型和硬件组件
scripts/             启动、验证、截图与打包脚本
tests/               桌面交互与视觉自动化测试
docs/                架构、产品、设计、安全和进度文档
```

完整开发状态见 [docs/progress.md](docs/progress.md)，用户可见更新见 [CHANGELOG.md](CHANGELOG.md)。问题反馈前请先阅读 [SUPPORT.md](SUPPORT.md)；贡献规则见 [CONTRIBUTING.md](CONTRIBUTING.md)。

</details>

## 许可与版权

本仓库公开是为了展示、审阅和发布声作，**不代表声作本体是开源软件**。除各自声明的第三方组件外，声作的源代码、界面、品牌、文档和构建脚本均保留全部权利。未经版权所有者书面许可，不得复制、修改、分发、再许可、销售、部署为服务或用于商业产品。

完整条款见 [LICENSE](LICENSE)。VoxCPM2、Fun-CosyVoice3、IndexTTS-2.5、Electron、React 等第三方项目仍适用各自许可。界面内置华为官方未修改的 HarmonyOS Sans SC 字体，并在软件内显著声明；详见 [第三方许可说明](licenses/README.md)、[字体许可](licenses/HarmonyOS-Sans-LICENSE.txt) 与 [模型许可审计](docs/license-audit.md)。
