# ip-trie

[English](README.md) | 简体中文

基于扁平索引 Arena 的纯 Lin 双栈 IPv4/IPv6 CIDR 最长前缀匹配树。零外部依赖、零 FFI，查询路径零堆分配。要求 Lin `>=0.22.0`。

## 安装

```toml
[dependencies]
"lin-community/ip-trie" = "0.1.5"
```

```bash
lin fetch
```

## 特性

- 纯 Lin `Ipv4Addr`、`Ipv6Addr`、`IpAddr` 解析与 RFC 5952 规范化格式化
- IPv4 映射 IPv6 地址（`::ffff:a.b.c.d`）归一化，确保双栈查询行为一致
- `IpPrefix` CIDR 解析与自动主机位掩码清零
- `IpTrie[V]` 基于扁平 Stride-4 Tree-Bitmap SoA Arena 实现（IPv4 最多 8 跳、IPv6 最多 32 跳），删除节点时 O(1) 回收槽位
- 纯 IP/CIDR/Trie 辅助函数标注 `@NoGC`（`0 unsafe`），`Lookup`、`LookupLongest` 与 `Contains` 查询路径零堆分配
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

## 性能基准

在 Apple Silicon（`aarch64-macos`，`Lin 0.22.0`，`lin bench --opt speed --time 100ms --samples 3 .`，`0 unsafe`，`0 B / 0 allocs`）实测对比：

| 基准项 | `0.1.2` 基线 | `0.1.5` Stride-4 Tree-Bitmap | 加速比 | Allocs / op |
| --- | ---: | ---: | ---: | ---: |
| `BenchLookupIpv6_1024Routes` | `380.2 ns` | `59.0 ns` | **6.44x** | `0` (`0 B`) |
| `BenchLookupIpv4_1024Routes` | `209.0 ns` | `44.5 ns` | **4.70x** | `0` (`0 B`) |
| `BenchLookupIpv4Mapped_1024Routes` | `206.5 ns` | `47.2 ns` | **4.38x** | `0` (`0 B`) |
| `BenchLookupLongestIpv4_1024Routes` | `235.2 ns` | `70.7 ns` | **3.33x** | `0` (`0 B`) |

## 许可证

Apache-2.0
