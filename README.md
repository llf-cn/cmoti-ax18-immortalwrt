cmiot-ax18自用固件



1.固件源码基于https://github.com/VIKINGYFY/immortalwrt

2.固件特征：精简， no wifi，支持nss

---

## 精简记录

本固件为 no wifi 版本，但仍需主动剔除 `ath11k` 相关包。这里有两个坑叠在一起，
只处理其中一个不会生效：

**1. 包名带 `-ddwrt` 后缀。** `ipq60xx/target.mk` 的 `DEFAULT_PACKAGES` 带入的是
`ath11k-firmware-ipq6018-ddwrt`，而非 `ath11k-firmware-ipq6018`。在 `Config` 里关掉
后者等于没关。

**2. subtarget 默认包不受 `.config` 控制。** 即使包名写对，`DEFAULT_PACKAGES` 与
`DEPENDS` 里的 `+pkg` 也会盖过用户的 `is not set`。真正生效的剔除只能改 `target.mk`
源头，见 `Scripts/Handles.sh` 末尾那一段（替换后回读校验，失败即 `exit 1`）。

### 最近一次构建（run 47624146598，1h13m）

| 项 | 改造前 | 改造后 |
|---|---|---|
| 包数量 | 250 | 245 |
| `sysupgrade.bin` | 33.38 MiB | 30.91 MiB |
| `factory.ubi` | 34.75 MiB | 32.25 MiB |

减少的 5 个包里，只有 `ath11k-firmware-ipq6018-ddwrt` 是本次改动所致；其余
（`bash`、`libncurses6`、`libreadline8`、`terminfo`）是上游
`luci-app-openclash` 0.48.011 → 0.48.019 解除 bash 依赖带来的，与本次改动无关。
