# 变更记录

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
