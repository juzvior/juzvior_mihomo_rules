# clash-rules

个人自用 Mihomo / Clash 分流配置，仅供本人使用，不保证适用于他人。机场只提供节点，策略组和规则自己维护，电脑（Clash Verge Rev）和路由器（OpenWrt / OpenClash）共用同一份 `config.yaml`。

## 结构

- `config.yaml` — 主配置模板：节点来源（proxy-providers）、策略组、规则引用
- `rules/custom-direct.yaml` — 强制直连
- `rules/custom-proxy.yaml` — 强制走代理
- `rules/custom-reject.yaml` — 强制拦截

基础规则引用 MetaCubeX/meta-rules-dat 的 MRS 规则集（国内直连、AI、流媒体、社交、开发、Google、广告等），不自己维护大名单。

## 首次使用

1. 下载 `config.yaml`
2. 把 `proxy-providers` 里机场订阅占位符换成真实订阅链接（多机场复制 `airport1` 整段改名，并把新名字加进各策略组的 `use` 列表）
3. Clash Verge Rev：新建本地配置导入；OpenClash：配置管理上传
4. 启用。首次启动会自动拉节点和规则集，网络需通畅

**填了真实订阅链接的副本只放本地，不要提交回仓库。**

## 日常更新

- 节点、规则集：每天自动更新（interval 86400），拉取失败保留旧缓存，不会断网
- 改自己的分流：改 `rules/` 下三个文件并 push，客户端到时间自动拉；急用在客户端里手动刷新规则集
- 改策略组结构、加机场：改 `config.yaml` 后重新下载、填订阅链接、重新导入两边

## 策略组

节点选择 / 自动选择 / 故障转移；用途组：AI、流媒体、社交、开发、Google、广告拦截、国内直连、漏网之鱼；地区组：香港、台湾、日本、新加坡、韩国、美国（按节点名正则筛选，自动测速）。
