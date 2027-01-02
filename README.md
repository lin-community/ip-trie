# ip-trie

English | [简体中文](README.zh-CN.md)

Pure-Lin dual-stack IPv4/IPv6 CIDR longest-prefix-match trie backed by a flat index-based arena. Zero external dependencies, zero FFI, and zero heap allocations on the lookup path. Requires Lin `>=0.22.0`.

## Installation

```toml
[dependencies]
"lin-community/ip-trie" = "0.1.5"
```

```bash
lin fetch
```

## Features

- Pure-Lin `Ipv4Addr`, `Ipv6Addr`, and `IpAddr` parsing and canonical RFC 5952 formatting
- IPv4-mapped IPv6 (`::ffff:a.b.c.d`) normalization for consistent dual-stack lookups
- `IpPrefix` CIDR parsing with automatic host-bit masking
- `IpTrie[V]` backed by a flat Stride-4 Tree-Bitmap SoA arena (`<= 8` hops for IPv4, `<= 32` for IPv6) with O(1) slot recycling on removal
- `@NoGC` pure IP/CIDR/trie helpers (`0 unsafe`) and zero heap allocation on `Lookup`, `LookupLongest`, and `Contains`
- Structured `IpTrieError` diagnostics for malformed addresses and CIDRs

## Public API

- `Ipv4Addr`, `Ipv6Addr`, `IpAddr`
- `IpPrefix`
- `IpTrieErrorKind`, `IpTrieError`
- `IpMatch[V]` (`prefix: IpPrefix`, `value: V`)
- `IpTrie[V]`:
  - `New() -> IpTrie[V]`
  - `Insert(var self, prefix: IpPrefix, val: V)`
  - `Remove(var self, prefix: IpPrefix) -> ?V`
  - `Lookup(self, ip: IpAddr) -> ?V`
  - `LookupLongest(self, ip: IpAddr) -> ?IpMatch[V]`
  - `Contains(self, ip: IpAddr) -> Bool`
  - `Len(self) -> I64`
  - `IsEmpty(self) -> Bool`

## Usage

```lin
var trie = IpTrie[String].New()
trie.Insert(try IpPrefix.Parse("0.0.0.0/0"), "default")
trie.Insert(try IpPrefix.Parse("10.0.0.0/8"), "corp")
trie.Insert(try IpPrefix.Parse("10.20.30.0/24"), "office")

let target = try IpAddr.Parse("::ffff:10.20.30.42")
let hit = trie.Lookup(target) // .Some("office")
```

## Performance

Measured on Apple Silicon (`aarch64-macos`, `Lin 0.22.0`, `lin bench --opt speed --time 100ms --samples 3 .`, `0 unsafe`, `0 B / 0 allocs`):

| Benchmark | `0.1.2` Baseline | `0.1.5` Stride-4 Tree-Bitmap | Speedup | Allocs / op |
| --- | ---: | ---: | ---: | ---: |
| `BenchLookupIpv6_1024Routes` | `380.2 ns` | `59.0 ns` | **6.44x** | `0` (`0 B`) |
| `BenchLookupIpv4_1024Routes` | `209.0 ns` | `44.5 ns` | **4.70x** | `0` (`0 B`) |
| `BenchLookupIpv4Mapped_1024Routes` | `206.5 ns` | `47.2 ns` | **4.38x** | `0` (`0 B`) |
| `BenchLookupLongestIpv4_1024Routes` | `235.2 ns` | `70.7 ns` | **3.33x** | `0` (`0 B`) |

## License

Apache-2.0
