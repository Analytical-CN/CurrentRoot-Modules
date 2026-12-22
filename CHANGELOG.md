# 变更记录

## v1.0.0

- 首次发布三个模块包（均带 `module.prop` 的 `updateJson`）：
  - `route3` 1.0.0（10000）：iQOO Neo3 / V1981A / PD1981，内核 `4.19.125-perf+*`，CVE-2026-43499。
  - `extractkit` 1.0.0（10000）：荣耀 GT Pro / PPG-AN00 / PPG_AN00，内核 `6.6.118-android15-8-g554929766a0d*`，CVE-2026-98260。
  - `ace3v_kkk` 1.0.0（10000）：一加 Ace 3V / PJF110，内核 `6.1.157*`，KKK timer + KernelSU late-load。
- 模块包后缀统一改为 `.zip`；`module.prop` 增加 `versionCode`、`author`、`description`、`updateJson`。
- 每个模块独立 `update_<id>.json`，随 Release 资产上传。
