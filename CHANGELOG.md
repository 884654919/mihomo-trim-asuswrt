# 更新日志

本文件记录 mihomo-trim-asuswrt 的重要变更。格式参考
[Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，日期为北京时间。

项目本身不单独编版本号，二进制随上游 mihomo 的 tag 发布（如 `v1.19.34`）。

## 2026-12-26

### Changed

- 兼容优先重做裁剪：恢复 SSR、Hysteria(v1)、SOCKS5、HTTP、Snell、WireGuard 客户端出站；
  保留顶层 `port` / `socks-port` / `mixed-port` / `redir-port` / `tproxy-port`，以及
  `listeners` 的 `socks` / `http` / `mixed`。
- 只裁服务端协议入站、`listeners` 的 tproxy/redir/tunnel/tun、`tunnels`、TUN、内置 iptables
  自动配置，以及插件不用的 `yq` / `generate` / `convert-ruleset` CLI 和 `/debug/pprof`。
- `build.sh` 的 `go mod tidy` 改到 `sing_tun` stub 替换之后执行，避免已裁掉的 `listener/sing`
  仍被原 `sing_tun` 引用；自检不再禁止 `mipstack`（WireGuard 客户端需要），仍检查
  `sing-tun` / `gvisor` / `naiveproxy-go` 未链接。

### 实测

- arm64 lowmem 兼容版 28,442,748 B（原标准版 26,673,276 B，+1.77 MB）；全客户端出站协议版
  47,120,508 B（含 naive/easytier/zerotier/openvpn/ssh 等，未采用）。
- README 补充配置级内存实测：`GOMEMLIMIT=32MiB` 可把原样配置 RSS 从 65.1 MB 降到 52.8 MB；
  大广告列表转 domain 行为、GEOSITE 换 RULE-SET、叠加 GOMEMLIMIT 后可到约 43–45 MB。

## 2026-12-25

### Changed

- 适配上游 mihomo v1.19.36：刷新 `patches/clientonly.patch` 与 `patches/router-gc.patch`；
  `patches/trim-list.txt` 补充上游新增的 naive 客户端/服务端文件与 sudoku v2 测试，
  `no_naive` 构建标签加入构建参数，自检新增 `naiveproxy-go` 未链接检查。
- 本地构建（未显式指定 tag）改用匹配 `v[0-9]*` 的 tag 生成版本串，避免命中上游同提交上的
  `Prerelease-Alpha` 滚动标签。
- `build.sh` 在裁剪源码、应用补丁后自动执行 `go mod tidy`，按实际保留的包重新生成
  `go.mod` / `go.sum`；上游调整依赖版本时不再需要手工同步依赖补丁。
- `patches/clientonly.patch` 不再包含 `go.mod` / `go.sum` 的改动，只保留 8 个 Go 源码文件的
  裁剪修改，并跟随上游最新源码刷新上下文，避免依赖变更导致补丁冲突。
- README 同步更新补丁维护流程与目录说明。

## 2026-12-05

### Added

- 支持 armv7（32 位 ARM，`GOARM=7`）：`TARGET_ARCH=armv7 ./build.sh`，`deploy.sh` 按远端
  `uname -m` 自动选择 aarch64 / armv7 二进制。
- 新增 GitHub Actions 自动发布流程：每 6 小时检查上游 release，构建并发布
  armv7 / arm64 × 默认 / 低内存共 4 个 tar.gz；`build.sh`、补丁或 workflow 变更时也会重建。
- 补丁改为“删除名单 + 小补丁”方式：被裁文件记录在 `patches/trim-list.txt`，不再进入补丁。

### Changed

- README 与部署脚本补充 armv7、armv6/armv5 识别及发布包说明。

## 2026-11-06

### Added

- 初始版本：面向华硕路由器 armv8（aarch64）的 mihomo 精简内核。
- 只保留客户端出站协议，裁剪服务端与未使用的协议；`listener/sing_tun` 替换为 stub，
  彻底摘掉 TUN（`sing-tun` / `gvisor` / `mipstack` 不参与链接）。
- `main.go` 烘焙 `GOGC=20`，支持 `GOGC` / `GOMEMLIMIT` 环境变量覆盖。
- 支持 `LOW_MEMORY=1` 构建选项，将 TCP/UDP 中继缓冲由 32K/16K 减半到 16K/8K。
- 提供一键构建脚本 `build.sh` 与部署脚本 `deploy.sh`（备份、上传、`-v` 自检、失败回滚）。
