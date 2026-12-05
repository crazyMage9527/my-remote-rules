# DistributionRules 项目指南

本项目用于维护适用于 **Clash Meta / Mihomo / Clash Verge Rev / Clash Party / FlClash** 的代理分流规则配置。

## 文件说明

- `clash-config.yaml`：通用 Clash Meta / Mihomo 配置
- `clash-config-flclash.yaml`：FlClash 客户端配置

> 除非用户明确要求仅修改某个客户端版本，否则调整通用规则或分组时，应同时检查两份配置是否需要保持同步。

## 配置修改规范

1. **Mihomo 正则兼容性**
   - Mihomo（Go regexp）不支持负向先行断言 `(?!...)`，排除节点必须使用 `exclude-filter` 字段。
2. **规则顺序与优先级**
   - 精细规则（自定义券商/银行/站点、AI 服务、流媒体）放前面。
   - `IP-CIDR` / `IP-ASN` / `GEOIP` 规则在不需要 DNS 解析时应加上 `no-resolve`。
   - 兜底规则 `GEOIP,LAN,DIRECT,no-resolve`、`GEOIP,CN,DIRECT`、`MATCH,默认` 必须保持在 `rules` 最末尾。
3. **引用一致性**
   - 新增或重命名 `proxy-groups` / `rule-providers` 时，必须同步检查 `rules` 中所有引用是否一致，避免出现未定义的策略组或规则集名称。
4. **隐私与安全**
   - `proxy-providers` 中包含订阅链接和 token，除非用户明确要求，不要修改订阅 URL，也不要在日志、文档或提交信息中泄露敏感 token。

## 验证要求

每次修改 YAML 配置后，应先验证 YAML 语法正确性以及 `rule-providers` / `proxy-groups` 引用完整性（可激活 `validate-clash-config` 技能执行检查）。
