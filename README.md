16g版本（推荐）
链接：https://pan.quark.cn/s/f03963f05c56?pwd=Wiyx

8g版本（模型比较笨）
https://pan.quark.cn/s/2b5379ce6c42?pwd=fU66

# lanye-chat
兰烨 · 本地跑的 QQ 聊天机器人（8G / 16G 两版）
[发布说明.md](https://github.com/user-attachments/files/35567785/default.md)

```
兰烨 v1.0 · 本地 QQ 聊天助手（8G / 16G 双版本 · 离线包）
```


```markdown
全套跑在你自己电脑上：本地模型、本地记忆、本地画图。不花钱调 API，聊天记录不出本机。

## 下载哪个？

| 你的显卡显存 | 下载 | 大小 | 能干什么 |
|---|---|---|---|
| 8 GB（3060Ti / 4060 / 3070） | `lanye-8g.zip` | 7.2 GB | QQ 聊天、长期记忆、主动找你、看图、刷 B 站 |
| 16 GB（4080 / 5080 / 3090 / 4090） | `lanye-16g.zip` | 24.3 GB | 上面全部 + 语音条、表情包、**画图**（可选） |

显存 12~13 GB：装 8G 版；显存 8 GB 以下：能跑但会很笨，不建议。

## 怎么装

1. 下载对应 zip，解压到**纯英文路径**（如 `D:\lanye`，别放桌面/别带中文）
2. 装 [DSH](https://github.com/deepseek-ai/dsh)（帮你干活的 AI 助手）
3. 双击包里的 `装我.cmd` 做体检
4. 打开 `提示词\复制这段给DSH.txt`，填路径和 QQ 号，整段发给 DSH
5. 跟着 DSH 走。要你动手的只有：**扫码登 QQ 小号**、点几次 UAC

详细步骤见包里的 `使用说明.docx`。全程约 1~2 小时。

## 两个版本都包含

- AstrBot 机器人大脑 + 13 个插件（8G）/ 17 个插件（16G）
- 本地模型（已下好，仓库里不带，装在 zip 里）
- 人设生成器：你口述几句，DSH 补全成完整人设；说「害羞/傲娇」自动加害羞机制
- 长期记忆（Ollama + bge-m3，跑 CPU，不占显存）
- 体检脚本、诊断脚本、备份/卸载脚本

## 重要提醒

- ⚠️ **必须用 QQ 小号**。协议端（SnowLuma）hook 桌面 QQ，违反用户协议，**有封号风险**
- 只支持 Windows 10/11，不支持 macOS
- 成人向内容默认关闭，要开自己改配置
- 包里 `private` 目录会存你的聊天记录，别外发

## 校验

每个 zip 解压后双击 `装我.cmd` 会自动核对所有模型文件的字节数。
`文件清单.txt` 里有完整的文件大小列表。

## 致谢

AstrBot · LM Studio · Qwen / unsloth / mradermacher / HauhauCS · SnowLuma / NapCat · ComfyUI
第三方插件：鱼的心 astrbot_plugin_fish_heart（Vivy33，MIT）· LivingMemory astrbot_plugin_livingmemory（lxfight，AGPL-3.0）
完整清单见包内 lanye-chat\第三方组件与致谢.md
```

## 上传附件命名（由于GitHub上传太慢，还未上传，请使用网盘链接）

```
lanye-8g.zip     ← 双击 E:\release\lanye-8g 打包
lanye-16g.zip    ← 双击 E:\release\lanye-16g 打包
```

打包命令（PowerShell，压缩 24 GB 大约 10~20 分钟）：

```powershell
# 8G
Compress-Archive -Path 'E:\release\lanye-8g\*' -DestinationPath 'E:\release\lanye-8g.zip' -CompressionLevel Fastest

# 16G
Compress-Archive -Path 'E:\release\lanye-16g\*' -DestinationPath 'E:\release\lanye-16g.zip' -CompressionLevel Fastest
```

> 模型是 GGUF（已经压过），再压缩收益很小，`Fastest` 就行。
> 如果 `Compress-Archive` 超过 2GB 出错，改用 7-Zip：
> `7z a -mx1 lanye-16g.zip E:\release\lanye-16g\*`

## v1.0 发布内容（2026-11-26 定稿）

| 包 | 体积 | 文件数 | 说明 |
|---|---|---|---|
| `lanye-8g` | 7.16 GB | 279 | 8 GB 显存可跑；8B 模型 + 看图模型 |
| `lanye-16g` | 24.29 GB | 303 | 16 GB 显存；27B 原生视觉 + 语音 + 表情包 + 画图包 |

每个包根目录都有 `SHA256SUMS.txt`，可逐个文件校验完整性：

```powershell
# 在包目录里执行
Get-Content SHA256SUMS.txt | ForEach-Object {
  $h, $f = $_ -split '  ', 2
  if ((Get-FileHash $f -Algorithm SHA256).Hash.ToLower() -ne $h) { "BAD: $f" }
}
```

### 已做的可移植性处理

- 所有脚本不再包含作者本机的绝对路径（`E:\dafeiyu`、`E:\models`、`E:\ComfyUI`、`D:\...` 等）
- 不再包含作者本机的 QQ 号、token、API key；`使用说明.docx` 里只有 `<填你的小号>` 占位
- 平台名统一为「兰烨」；窗口标题统一为 `LanYe-...`
- 模型、插件、脚本全部随包；安装时的临时目录由脚本参数决定
- 画图插件里的 ComfyUI 路径由 `wire-up.ps1` 现场写入，不再写死

### 运行前提

| 需要 | 说明 |
|---|---|
| Windows 10/11 | 64 位；需要 PowerShell 5.1（系统自带） |
| 联网 | 仅用于装 LM Studio（winget）、uv/Python、Ollama；模型和插件都在包里 |
| 磁盘 | 8G 版约 12 GB，16G 版约 30 GB（含模型） |
| 显卡 | 8G 版 ≥ 8 GB；16G 版 ≥ 14 GB（N 卡 CUDA / A 卡 Vulkan，脚本自动选） |
| 画图（可选） | 仅 N 卡；另外要自己下 ComfyUI 便携版（约 1 GB） |

### 两个版本理论上都能在 AMD 卡上跑（未测试）

- 聊天 / 记忆 / 看图 / B 站：能
- 语音（16G）：能（走 CPU + 联网）
- 画图：不能（ComfyUI 需要 CUDA）

---

## 分卷下载（WinRAR 分卷，1900 MB/卷）

### 8G 版（4 卷，合计 7.16 GB）

| 卷 | 大小 |
|---|---|
| lanye-8g.part1.rar | 1900 MB |
| lanye-8g.part2.rar | 1900 MB |
| lanye-8g.part3.rar | 1900 MB |
| lanye-8g.part4.rar | 1631 MB |

### 16G 版（14 卷，合计 24.29 GB）

| 卷 | 大小 |
|---|---|
| lanye-16g.part01.rar | 1900 MB |
| lanye-16g.part02.rar | 1900 MB |
| lanye-16g.part03.rar | 1900 MB |
| lanye-16g.part04.rar | 1900 MB |
| lanye-16g.part05.rar | 1900 MB |
| lanye-16g.part06.rar | 1900 MB |
| lanye-16g.part07.rar | 1900 MB |
| lanye-16g.part08.rar | 1900 MB |
| lanye-16g.part09.rar | 1900 MB |
| lanye-16g.part10.rar | 1900 MB |
| lanye-16g.part11.rar | 1900 MB |
| lanye-16g.part12.rar | 1900 MB |
| lanye-16g.part13.rar | 1900 MB |
| lanye-16g.part14.rar | 172 MB |

**使用说明**：同一版本的 .rar 全部下载，放在同一个文件夹，右键点 **part1** → 「解压到当前文件夹」。
WinRAR 会自动接上后面的卷；7-Zip 也能解。每卷的 SHA256 在该版本文件夹的 SHA256SUMS.txt 里。

解压后根目录应有：使用说明.docx、装我.cmd、文件清单.txt、models\、scripts\、lanye-chat\。

### 8G 版上下文（2026-11-27 调整）

原来锁 8192，太短；现在按显存分档：

| 显存 | 8G 版上下文 |
|---|---|
| ≤ 6 GB | 8192（不推荐） |
| 7~8 GB | **16384（默认）** |
| 9~13 GB | 20480 |
| 16 GB 卡想更长 | 直接用 16G 版（27B + 20480） |

8B 模型每 1K token 的 KV 约 144 MB：8192→约 5.9 GB 显存，16384→约 7.1 GB，20480→约 7.7 GB。
