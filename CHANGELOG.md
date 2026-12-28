# 变更记录

## SukiSU Ultra UAPI 5 管理器镜像（2026-12-29）

- 新增管理器固定空间 `mgr-sukisu_ultra_421`：挂 `sukisu_ultra_421.apk`
  （SukiSU Ultra v4.2.1 / 41001，管理器 UAPI 5，未修改原包，sha256 `cd4945d3…340d6f`）。
- 仓库根 `managers.json`：新增 `sukisu_ultra_421` 条目（uapi=5、size/sha256、
  apkUrl 指向 `mgr-sukisu_ultra_421`），与 `sukisu_ultra`（uapi=6）同包名并行收录；
  管理器清单同步为最新 19 条（含各分支旧 UAPI 版本回填）。

## SukiSU Ultra UAPI 6 管理器镜像（2026-12-26）

- 新增管理器固定空间 `mgr-<id>`：`mgr-sukisu_ultra` 挂 `sukisu_ultra.apk`
  （SukiSU Ultra v4.3.0-r2 / 41150，管理器 UAPI 6）。
- 仓库根 `managers.json`：`sukisu_ultra` 从「已下架仅识别」恢复为可下载条目
  （uapi=6、size/sha256、apkUrl 指向 `mgr-sukisu_ultra`）；内核 UAPI 6 的模块（route3）
  自动使用 SukiSU Ultra，其余仍按 KernelSU 条目按 UAPI 选版本。

## 模块显示名规范 + ek99235（2026-12-24）

- 新增模块显示名软规定：`name` = `<设备型号> <CVE 数字>`（机型专用优先机型代号，如 `PPG-AN00 99235`）；
  通用/多机型用 `<内核版本或系列> <CVE 数字>`；同机型同 CVE 多链在数字后加空格 + 链标识。
- 全部模块按新规范改名（同时 `version` 1.0.1 / `versionCode` 10001）：
  - `route3` → `PD1981 43499`；`extractkit` → `PPG-AN00 98260`；`ace3v_kkk` → `PJF110 98260`；
    `gl_61145` → `6.1.145 43499`；`ic_timer_61145` → `6.1.145 98260`；
    `cve98260_66127` → `6.6.127 98260 cve98260`；
    `own127_x200_66127` → `6.6.127 98260 own127-x200`；`own127_neo10_66127` → `6.6.127 98260 own127-neo10`。
- 新增模块 `ek99235`（`PPG-AN00 99235`，1.1.1 / 11001）：荣耀 GT Pro（6.6.118-android15-8-g554929766a0d）CVE-2026-99235，
  物料取自 ExtractKit v9.741（MPL-2.0；`NOTICE.md` + `LICENSES/MPL-2.0.txt`）；
  骨架新增 `call_mode=slide-env`（引擎自带 `kaslrleak` → 五写 → `ek_finalize.sh` 统一收尾）。

## 固定空间重排（模块 1.0.0）

- 发布空间改为**每模块固定 Release tag `mod-<id>`**：固定资产 `<id>.zip` 与 `update_<id>.json`，
  URL 永久稳定（`releases/download/mod-<id>/...`），版本升级原地替换资产。
- 所有模块 `module.prop` 的 `updateJson` 改为固定空间直链；
  旧版共享的 `releases/latest/download/...` 布局（v1.0.0）已删除。
- 新增 `CF.config` 镜像表（`名称|URL模板|超时秒`，参考 Modules Updater 写法）供 App 镜像下载器刷新维护。
- 模块扩充到 8 个：`route3`、`extractkit`、`ace3v_kkk`、`gl_61145`、`ic_timer_61145`、
  `cve98260_66127`、`own127_x200_66127`、`own127_neo10_66127`（均为 1.0.0 / versionCode 10000）。
- 发布由发版链 release 通道的 `modules-publish` / `verify-modules` 行为驱动：
  动态探测 `payload_src/plugins/*/module.prop`、按模块 id 匹配固定空间、并行上传、同哈希过滤跳过。
