# Current Root 模块

Current Root 的独立提权模块包（KernelSU 类管理器路线），每个模块对应一个机型与内核。

模块包是标准 zip：包内 `module.prop` 声明机型/内核匹配规则、入口与 `updateJson`，在 Current Root App「模块」页导入后，
一键开启时按当前机型自动匹配同步执行。`module.prop` 的 `updateJson` 指向本仓库最新 Release 的 `update_<id>.json`，
KernelSU / SukiSU Ultra / KSU-Next 等支持模块更新描述的管理器可据此在线更新。

> 本仓库只发布模块包（载荷/脚本/更新描述），不包含 Current Root App 本体。
> GPL 合规材料（二进制补丁与修改说明）见 [Analytical-CN/CurrentRoot-GPL](https://github.com/Analytical-CN/CurrentRoot-GPL)。

## 支持的模块

| 模块 | ID | 适配机型 / 内核 | 下载（最新版） | 机制摘要 |
|---|---|---|---|---|
| GhostLock 路线3（iQOO Neo3） | `route3` | iQOO Neo3（V1981A / PD1981）· 内核 `4.19.125-perf+*` | [route3.zip](https://github.com/Analytical-CN/CurrentRoot-Modules/releases/latest/download/route3.zip) | CVE-2026-43499 内核提权 + KernelSU 模块直授 su（`builtin=route3`） |
| ExtractKit（荣耀 GT Pro） | `extractkit` | 荣耀 GT Pro（PPG-AN00 / PPG_AN00）· 内核 `6.6.118-android15-8-g554929766a0d*` | [extractkit.zip](https://github.com/Analytical-CN/CurrentRoot-Modules/releases/latest/download/extractkit.zip) | CVE-2026-98260 uid0 + ksu_stage（`builtin=extractkit`） |
| 一加 Ace 3V 一键提权 | `ace3v_kkk` | 一加 Ace 3V（PJF110）· 内核 `6.1.157*` | [ace3v_kkk.zip](https://github.com/Analytical-CN/CurrentRoot-Modules/releases/latest/download/ace3v_kkk.zip) | KKK timer 内核漏洞 + KernelSU late-load；无管理器时兜底安装内置 SukiSU Ultra |

## 安装

1. 按上表下载对应机型的 zip（或到 [Releases](../../releases/latest) 选对应文件）。
2. 在 Current Root App 的「模块」页点右下角「＋」导入。
3. 首页点「一键开启」：App 先把已导入模块同步到设备，骨架按 `module.prop` 的 `model` / `kernel` 匹配本机并执行；
   匹配不到不会执行（会列出已安装但不匹配的模块）。

> 模块 zip 不是给 KSU/Magisk 管理器直接刷入的——里面没有 `customize.sh`，只由 Current Root App 导入执行。
> 管理器里装的是本仓库 Release 的模块包时，`updateJson` 仍可用于检查更新。

## 在线更新

每个模块 `module.prop` 的 `updateJson`（均指向本仓库最新 Release 资产）：

| 模块 | updateJson |
|---|---|
| `route3` | `https://github.com/Analytical-CN/CurrentRoot-Modules/releases/latest/download/update_route3.json` |
| `extractkit` | `https://github.com/Analytical-CN/CurrentRoot-Modules/releases/latest/download/update_extractkit.json` |
| `ace3v_kkk` | `https://github.com/Analytical-CN/CurrentRoot-Modules/releases/latest/download/update_ace3v_kkk.json` |

`update_<id>.json` 字段与 KernelSU 更新描述一致：

```json
{
  "version": "1.0.0",
  "versionCode": 10000,
  "zipUrl": "https://github.com/Analytical-CN/CurrentRoot-Modules/releases/latest/download/<id>.zip",
  "changelog": "https://raw.githubusercontent.com/Analytical-CN/CurrentRoot-Modules/main/CHANGELOG.md"
}
```

每次发布一个 Release 挂全部模块包（`<id>.zip`）与更新描述（`update_<id>.json`），`latest/download` 直链始终有效；
仓库内 [`updates/`](updates/) 另存一份同内容的更新描述，便于查看。

## 风险声明

所有模块都利用内核/系统漏洞获取临时提权，可能导致设备重启、内核 panic 或数据丢失；仅限表中列出的机型与内核版本使用，
不保证其它版本可用。修改模块包或自行组合 payload 带来的后果自负。作者不对任何直接或间接损失负责。

## 变更记录

见 [CHANGELOG.md](CHANGELOG.md)。

## 许可

[GPL-3.0](LICENSE) © Analytical-CN
（KernelSU / SukiSU Ultra 的版权归其原作者所有，本仓库与官方无隶属关系。）
