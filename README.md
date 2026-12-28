# DawnShift Holidays (准点 · 法定节假日签名数据源)

本仓库仅用于托管「准点 (DawnShift)」App 的 Ed25519 签名节假日与调休补班数据包（无年份固定路径，长期兼容）。

## 下载线路（App 按顺序自动 Fallback）

1. jsDelivr CDN: https://cdn.jsdelivr.net/gh/haoquan-wang/DawnShift-holidays@main/cn-latest.signed.json
2. jsDelivr Fastly: https://fastly.jsdelivr.net/gh/haoquan-wang/DawnShift-holidays@main/cn-latest.signed.json
3. GitHub Raw: https://raw.githubusercontent.com/haoquan-wang/DawnShift-holidays/main/cn-latest.signed.json

## 安全校验

- 客户端使用内置公钥（对应 ed25519.pub.pem）进行 SHA-256 + Ed25519 严格验签。
- 执行单调递增 pack_version 防回滚校验及年度假日/补班数量熔断检查。
- 任何未经签名的修改或镜像异常都会被客户端拒绝并自动切换备用线路。
