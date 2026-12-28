# Current Root 方案

Current Root 的独立提权方案包（KernelSU 类管理器路线），每个方案对应机型与内核。

方案包是标准 zip：包内 `plan.prop` 声明机型/内核匹配规则、骨架协议 `spec=`（标准条 id）与 `updateJson`，只含数据与物料（不含流程脚本）；
在 Current Root App「方案」页导入后，一键开启时按当前机型自动匹配，由骨架按 `spec=` 执行标准条对应的通用提权链。
`plan.prop` 的 `updateJson` 指向本仓库对应方案的**固定空间**，KernelSU / SukiSU Ultra / KSU-Next 等支持方案更新描述的管理器与 App 内置镜像下载器可据此在线更新。

> 本仓库发布方案包与管理器镜像（载荷/脚本/更新描述、管理器清单与 APK），不包含 Current Root App 本体。
> GPL 合规材料（二进制补丁与修改说明）见 [Analytical-CN/CurrentRoot-GPL](https://github.com/Analytical-CN/CurrentRoot-GPL)。

## 固定空间（每方案一个固定 Release）

每个方案在本仓库拥有固定的发布空间，URL 永久稳定（版本升级时原地替换资产，不需要改链接）：

- 固定 tag：`mod-<id>`
- 固定资产：`<id>.zip`、`update_<id>.json`
- 固定直链：
  - `updateJson=https://github.com/Analytical-CN/CurrentRoot-Modules/releases/download/mod-<id>/update_<id>.json`
  - `zipUrl=https://github.com/Analytical-CN/CurrentRoot-Modules/releases/download/mod-<id>/<id>.zip`
- 仓库根 `CF.config`：镜像表（`名称|URL模板|超时秒`），App 内置并自动刷新维护；镜像只代理 GitHub / GitHubusercontent 地址，非 GitHub 地址直连。
- 仓库根 `modules.json`：方案商店清单（全部已发布方案的 id / 名称 / 版本 / 机型 / 内核 / 大小 / sha256 / zipUrl / updateJson），App「方案」页「方案商店」据此在线下载并导入尚未拥有的方案。
- 仓库根 `managers.json`：常见 KSU 类管理器清单（id / 名称 / 包名 / 仓库 / 版本 / apkUrl / 大小 / sha256 / 说明 / branch / uapi，含 KernelSU、KernelSU-Next、SukiSU Nova、SukiSU Ultra、BakaSU、KazeSU、MakoSU、YukiSU、APatch、Magisk）；App 首页「当前内核管理器」浮窗经镜像拉取，未安装的可直接点条目下载安装。
- 管理器固定空间 `mgr-<id>`：管理器 APK 自托管（`mgr-sukisu_ultra` 固定资产 `sukisu_ultra.apk` = SukiSU Ultra v4.3.0-r2，管理器 UAPI 6，对应内核 UAPI 6 的方案；`mgr-sukisu_ultra_421` 固定资产 `sukisu_ultra_421.apk` = SukiSU Ultra v4.2.1，管理器 UAPI 5，对应内核 UAPI 5 的方案）；`managers.json` 的 `sukisu_ultra` / `sukisu_ultra_421` 条目 `apkUrl` 分别指向对应固定直链。

## 方案列表

| 方案 | ID | 适配机型 / 内核 | 固定空间 tag | updateJson |
|---|---|---|---|---|
| PD1981 43499 | `route3` | iQOO Neo3（V1981A / PD1981）· 内核 `4.19.125-perf+*` | `mod-route3` | [update_route3.json](https://github.com/Analytical-CN/CurrentRoot-Modules/releases/download/mod-route3/update_route3.json) |
| PPG-AN00 98260 | `extractkit` | 荣耀 GT Pro（PPG-AN00 / PPG_AN00）· 内核 `6.6.118-android15-8-g554929766a0d*` | `mod-extractkit` | [update_extractkit.json](https://github.com/Analytical-CN/CurrentRoot-Modules/releases/download/mod-extractkit/update_extractkit.json) |
| PPG-AN00 99235 | `ek99235` | 荣耀 GT Pro（PPG-AN00 / PPG_AN00）· 内核 `6.6.118-android15-8-g554929766a0d*` | `mod-ek99235` | [update_ek99235.json](https://github.com/Analytical-CN/CurrentRoot-Modules/releases/download/mod-ek99235/update_ek99235.json) |
| PJF110 98260 | `ace3v_kkk` | 一加 Ace 3V（PJF110）· 内核 `6.1.157*` | `mod-ace3v_kkk` | [update_ace3v_kkk.json](https://github.com/Analytical-CN/CurrentRoot-Modules/releases/download/mod-ace3v_kkk/update_ace3v_kkk.json) |
| 6.1.145 43499 | `gl_61145` | 内核 `6.1.145-android14-11-maybe-dirty*` | `mod-gl_61145` | [update_gl_61145.json](https://github.com/Analytical-CN/CurrentRoot-Modules/releases/download/mod-gl_61145/update_gl_61145.json) |
| 6.1.145 98260 | `ic_timer_61145` | 内核 `6.1.145*` | `mod-ic_timer_61145` | [update_ic_timer_61145.json](https://github.com/Analytical-CN/CurrentRoot-Modules/releases/download/mod-ic_timer_61145/update_ic_timer_61145.json) |
| 6.6.127 98260 cve98260 | `cve98260_66127` | 内核 `6.6.127*`（按管理器分发 5 个载荷变体） | `mod-cve98260_66127` | [update_cve98260_66127.json](https://github.com/Analytical-CN/CurrentRoot-Modules/releases/download/mod-cve98260_66127/update_cve98260_66127.json) |
| 6.6.127 98260 own127-x200 | `own127_x200_66127` | 内核 `6.6.127-android15-8-g3b723d0e8507-abogki558077879*` | `mod-own127_x200_66127` | [update_own127_x200_66127.json](https://github.com/Analytical-CN/CurrentRoot-Modules/releases/download/mod-own127_x200_66127/update_own127_x200_66127.json) |
| 6.6.127 98260 own127-neo10 | `own127_neo10_66127` | 内核 `6.6.127-android15-8-g24b70dd1cb81-abogki543702391*` | `mod-own127_neo10_66127` | [update_own127_neo10_66127.json](https://github.com/Analytical-CN/CurrentRoot-Modules/releases/download/mod-own127_neo10_66127/update_own127_neo10_66127.json) |

## 安装

1. 在 Current Root App「方案」页点「方案商店」（在线下载并导入，自动校验 id/versionCode 与 sha256），
   或下载上表对应机型的 `<id>.zip` 后在「方案」页右下角「＋ 导入」本地 zip。
2. 首页点「一键开启」：App 先把已导入方案同步到设备，骨架按 `plan.prop` 的 `model` / `kernel` 匹配本机并执行；
   匹配不到不会执行（会列出已安装但不匹配的方案）。

> 方案 zip 不是给 KSU/Magisk 管理器直接刷入的——里面没有 `customize.sh`，只由 Current Root App 导入执行。
> 管理器里装的是本仓库 Release 的方案包时，`updateJson` 仍可用于检查更新。

## 在线更新

每个方案 `updateJson` 固定指向自己的固定空间（见上表）；内容与 KernelSU 更新描述一致：

```json
{
  "version": "1.0.0",
  "versionCode": 10000,
  "zipUrl": "https://github.com/Analytical-CN/CurrentRoot-Modules/releases/download/mod-<id>/<id>.zip",
  "changelog": "https://cdn.jsdelivr.net/gh/Analytical-CN/CurrentRoot-Modules@main/CHANGELOG.md"
}
```

App 端内置镜像下载器按 `CF.config` 并发测速选择最快可用镜像（GitHub 直连 / gh-proxy / fastgit 等）下载清单与方案包，
并自动从 jsDelivr / 镜像刷新 `CF.config`（24 小时 TTL，失败保留旧值）。

## 风险声明

所有方案都利用内核/系统漏洞获取临时提权，可能导致设备重启、内核 panic 或数据丢失；仅限表中列出的机型与内核版本使用，
不保证其它版本可用。修改方案包或自行组合 payload 带来的后果自负。作者不对任何直接或间接损失负责。

## 变更记录

见 [CHANGELOG.md](CHANGELOG.md)。

## 许可

[GPL-3.0](LICENSE) © Analytical-CN
（KernelSU / SukiSU Ultra 的版权归其原作者所有，本仓库与官方无隶属关系。）
