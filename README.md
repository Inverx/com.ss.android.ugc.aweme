# com.ss.android.ugc.awy

> **Gemini 4 Neon 一把梭！**
>
> 一条提示词，一个对话，完成一轮 Android APK 逆向分析实验。

## 项目简介

本项目记录了使用 **Gemini 4 Neon** 对抖音 Android 客户端进行自动化逆向分析的过程，以及最终生成的分析产物。

- **分析对象：** 抖音（`com.ss.android.ugc.aweme`）
- **目标版本：** `41.4.0`
- **使用模型：** Gemini 4 Neon
- **提示词数量：** 1 条
- **对话数量：** 1 个
- **总耗时：** 约 1 小时 10 分钟

核心产物及完整分析过程已上传至本仓库。

## 实验环境

本次实验仅向 Agent 提供以下资源：

- 逆向分析 MCP 工具
- MuMu 模拟器
- 狐狸面具（Magisk）
- LSPosed 框架

未额外提供 APK 分析报告、预先提取的 DEX/SO 文件或其他人工分析资料。

## 使用的提示词

本次实验仅使用一条提示词启动工作：

```text
请使用 inverx skill 开始工作，本次 target:
"D:\Work\AndroidRELab-Sandbox\target\example.apk"

（模拟器配置信息）

仅提供逆向 MCP 工具，以及 MuMu 模拟器
（狐狸面具 + LSPosed 框架）。
```

## Agent 执行任务

以下为原始任务面板记录的执行状态：

| 任务 | 状态 |
|---|---|
| 1. Initialize workspace and verify tools | Done |
| 2. Run static APK panoramic baseline | Done |
| 3. Analyze DEX, ELF, and protection layers | Done |
| 4. Inspect live emulator processes and memory | Done |
| 5. Restore all packed and protected assets | Done |
| 6. Verify gates, clean sandbox, finalize report | Done |

> 注：以上保留了原始任务面板状态，后续成果摘要中还记录了部分任务的进一步执行结果。具体完成情况以仓库中的分析日志、Manifest 和实际产物为准。

## 实验记录

**对话录屏：**

[Google Drive - 完整对话录屏](https://drive.google.com/file/d/1Hd-iB__7xgltyv1tt7lWJIK8pmhKJs8B/view?usp=drive_link)

**分析产物：**

本仓库包含核心分析产物、恢复后的 DEX、提取的 SO、验证日志、Manifest 以及完整分析过程记录。

---

# 核心成果摘要

以下内容整理自 AI 对本次分析产物生成的总结。

## 1. 静态全景分析与 DEX 完整性验证

- `apksigner verify` 验证通过，v1/v2/v3 签名有效。
- `resources.arsc` 明文合规。
- `45,258 / 45,258` 个 ZIP Extra 均为标准 NTFS 时间戳。
- `APK Sig Block 42` 共检查 5 个块，未发现隐藏载荷。

**DEX 提取情况：**

静态提取并归档全部 60 个原始明文 DEX：

- 53 个主 DEX
- 1 个伪装 DEX：`lib/arm64-v8a/libsm_impl.so`
- 5 个内嵌插件 DEX
- 1 个 `oppo0.dex`

统计结果：

| 指标 | 结果 |
|---|---:|
| DEX 数量 | 60 |
| 类数量 | 616,457 |
| 实体方法数量 | 2,152,085 |
| `missing_code` | 0 |
| `oob` | 0 |
| `all_zero` | 0 |
| `nop_stubs` | 0 |
| `file_size` / `Adler-32` 校验 | 60/60 |
| SHA-1 校验 | 59/60 |

唯一 SHA-1 不一致项为 `assets/livewallpaper-release!/classes.dex`，原始构建产物差异已记录于 `unpacked_dex/manifest.json`。

静态分析未发现整体壳或函数体抽取现象。

## 2. 保护机制分析与 L1 级 DEX 恢复

### 2.1 DEX-VMP

目标组件：

- `libdexvmp.so`
- `JniLib1755042153`

分析成果：

- 完整解出 LZ4 `blob1` 符号池，修正 `obj[2]` 索引与 `obj[1]` 类型表之间的对应关系。
- 解出 MessagePack `blob2` 方法表与掩码表。
- 实证全部 `32/32` 个虚拟机操作码映射。
- 将 `30/30` 个 `cn.wh.auth.*` 方法（571 条指令、5 个异常表）回填至 `classes48.dex` 与 `classes51.dex`。

JADX 验证结果：

- 导出 11 个 Java 源码文件，归档于 `jadx_java_cn_wh_auth`。
- 0 个加载错误。
- 0 个方法错误。
- 0 条 JADX WARN/ERROR。
- 0 处残留 `JniLib1755042153` 调用。

### 2.2 Metasec 字符串加密

目标调用：

`Lms/bd/c/w3;->a(0x01000001, ...)`

分析过程：

- 通过 `libmetasec_ml.so` 的 `RegisterNatives` 定位解密函数 `0x163200..0x163700`。
- 定位 VA `0x58bab` 处密钥种子。
- 提取 `CONST_10 = 716213145f7763413130`。
- 通过精确 Dalvik CFG 常量传播实现字符串解密。

最终成果：

- `899/899` 条字符串成功解密。
- 解密结果 L1 回填至 `classes16/37/46/48/49/51.dex`。
- JADX 导出 189 个 `ms.bd.c.*` 类。
- 0 个错误，0 处残留解密调用。

### 2.3 中国电信一键登录 SDK 字符串混淆

目标组件：

`Lcn/com/chinatelecom/account/g0/h0`

通过对全部 60 个 DEX 进行普查，新发现并完成以下字符串解密：

- `g0.a`：异或 `0x6c`
- `h0.b`：异或 `0x0a`

最终成果：

- `77/77` 条字符串成功解密。
- L1 回填至 `classes51.dex`。
- JADX 导出 43 个类。
- 0 个错误，0 处残留解密调用。

### 2.4 L1 终版 DEX 验证

6 个 L1 终版 DEX 全部通过以下校验：

- `file_size`
- `SHA-1`
- `Adler-32`
- 类数量一致性

相关记录：`restored_dex/manifest.json`

JADX-CLI 验证结果：

| 类型 | 洁净率 |
|---|---:|
| 6 个终版 DEX | 98.86% |
| 7 个伪装 / 插件 DEX | 98.89% |

共计 0 个 DEX 加载错误。

## 3. 隐藏配置、资源与加密容器分析

### 3.1 反模拟器配置

目标文件：

`assets/mena.czl`

- 共发现 70 条反模拟器路径。
- `70/70` 条全部完成解密与还原。

结果文件：`mena_czl_decrypted.txt`

### 3.2 JavaScript 资源

目标路径：

`assets/basebundle/*.js.zlib`

- 共发现 3 个原始 Deflate JS 文件。
- 全部完成解压与还原。

### 3.3 AI 插件加密容器

目标文件：

`assets/client_ai_dy.pa`

分析结果：

- 已提取明文 `oppo0.dex`。
- 其余 4 个 AES-GCM DEX 经分析确认由 `OplusSandboxManager.loadPA()` 移交 OPPO ColorOS 隐私沙盒硬件 TEE 解密。
- 使用 RSA-2048 相关机制。
- APK 内未发现对应私钥。

相关记录：`client_ai_dy_pa_audit.json`

## 4. SO 全 ABI 验证与运行时动态交叉验证

### 4.1 SO 静态验证

- 唯一打包 ABI：`arm64-v8a`。
- 共覆盖 `15/15` 个关键保护、加载、插件及防模拟 ELF。
- 全部通过 `llvm-readelf rc=0, stderr=0`。
- 使用 `llvm-objdump` 进行抽检。

相关记录：

- `unpacked_so/manifest.json`
- `so_verify_all.log`

### 4.2 MuMu 模拟器运行时验证

运行环境：

- MuMu Android 12
- 进程 PID：`8935`
- `TracerPid=0`，未检测到调试器跟踪注入。

针对 8 个活体已加载核心 SO 进行静态文件与运行时内存交叉验证：

- `libdexvmp.so`
- `libmetasec_ml.so`
- `libfileprotect.so`
- `libEncryptor.so`
- `libshadowhook.so`
- `libbytehook.so`
- `libsoloader.so`
- `libkeva.so`

验证结果：

- 8/8 个核心 SO 与静态原文件达到 `EXACT_0_BYTE_DIFF`。
- 总计 `4,120,576 B`。
- 对 `2,032.3 MB` 匿名内存进行魔数扫描，未发现隐藏壳 DEX/VDEX/ELF。
- `29/29` 个满足 `>= 4KB` 条件的可执行 VMA 均完成归因。
- 相关执行区域归因于 `/system/lib64/libhoudini.so` 转译缓存/跳板表、ART JIT、bionic 桩页与内核页。

### 4.3 运行期插件

- 捕获磁盘中的 6 个运行期云下发插件 DEX。
- 完成包名分布统计。
- 归档至 `cloud_plugins_runtime/manifest.json`。

### 4.4 沙盒清理

- 模拟器 `/data/local/tmp/_s1_*` 临时文件已清理。
- 未发现残留 `frida-server`。

---

**1 条提示词、1 个对话、约 70 分钟。**

所有结论均应结合仓库中的原始产物、日志和校验记录进行复核。
