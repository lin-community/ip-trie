# ip-trie

[English](README.md) | 简体中文

基于扁平索引 Arena 的纯 Lin 双栈 IPv4/IPv6 CIDR 最长前缀匹配树。零外部依赖、零 FFI，查询路径零堆分配。要求 Lin `>=0.22.0`。

## 安装

```toml
[dependencies]
"lin-community/ip-trie" = "0.1.1"
```

```bash
lin fetch
```

## 特性

- 纯 Lin `Ipv4Addr`、`Ipv6Addr`、`IpAddr` 解析与 RFC 5952 规范化格式化
- IPv4 映射 IPv6 地址（`::ffff:a.b.c.d`）归一化，确保双栈查询行为一致
- `IpPrefix` CIDR 解析与自动主机位掩码清零
- `IpTrie[V]` 基于扁平 `List[TrieNode[V]]` Arena 实现，删除节点时回收槽位
- 纯 IP/CIDR/Trie 辅助函数标注 `@NoGC`，`Lookup`、`LookupLongest` 与 `Contains` 查询路径零堆分配
- 结构化 `IpTrieError` 错误诊断，清晰反馈非法地址与 CIDR 格式

## 公开 API

- `Ipv4Addr`、`Ipv6Addr`、`IpAddr`
- `IpPrefix`
- `IpTrieErrorKind`、`IpTrieError`
- `IpMatch[V]`（`prefix: IpPrefix`, `value: V`）
- `IpTrie[V]`：
  - `New() -> IpTrie[V]`
  - `Insert(var self, prefix: IpPrefix, val: V)`
  - `Remove(var self, prefix: IpPrefix) -> ?V`
  - `Lookup(self, ip: IpAddr) -> ?V`
  - `LookupLongest(self, ip: IpAddr) -> ?IpMatch[V]`
  - `Contains(self, ip: IpAddr) -> Bool`
  - `Len(self) -> I64`
  - `IsEmpty(self) -> Bool`

## 使用示例

```lin
var trie = IpTrie[String].New()
trie.Insert(try IpPrefix.Parse("0.0.0.0/0"), "default")
trie.Insert(try IpPrefix.Parse("10.0.0.0/8"), "corp")
trie.Insert(try IpPrefix.Parse("10.20.30.0/24"), "office")

let target = try IpAddr.Parse("::ffff:10.20.30.42")
let hit = trie.Lookup(target) // .Some("office")
```

## 许可证

Apache-2.0
