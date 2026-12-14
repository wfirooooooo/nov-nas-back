# nov-nas-back

[![最新版本](https://img.shields.io/github/v/release/wfirooooooo/nov-nas-back?color=2563eb)](https://github.com/wfirooooooo/nov-nas-back/releases/latest)
[![支持平台](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-0f766e)](https://github.com/wfirooooooo/nov-nas-back/releases/latest)
[![加密算法](https://img.shields.io/badge/encryption-X25519%20%2B%20XChaCha20--Poly1305-1e3a8a)](#非对称公钥加密)
[![License: MIT](https://img.shields.io/github/license/wfirooooooo/nov-nas-back)](LICENSE)

[English](README.md) | **简体中文** | [图文手册 (中文)](docs/manual.html) | [HTML Manual (EN)](docs/manual.en.html)

**nov-nas-back** 是一款面向 **群晖 NAS** 的轻量、高性能离线增量备份工具，支持 **Windows、macOS 与 Linux** 三平台。单文件开箱即用，内置**非对称公钥加密**（备份机只持公钥无法解密历史备份）、**v3 只读内容寻址对象池**（全文件系统含 exFAT 真去重、彻底防误双击 Excel 改坏密文）、**默认保留已删文件**以及**四层防勒索防护**。

---

## 核心特性

- **非对称公钥加密（`NVENC2`）** — 采用 **X25519 + XChaCha20-Poly1305 STREAM** 混合流式认证加密。备份机仅部署**公钥（`nvpub1:...`）**执行单向加密，**私钥（`nvsec1:...`）**完全离线保管，仅在恢复时使用。即使备份机失陷也无法解密任何历史密文。
- **v3 只读内容寻址对象池 & 自动 GC** — 所有文件内容以无扩展名、**只读**对象去重存储于 `dest/.objects/`，每个快照目录（`dest/.snapshots/<时间戳>/`）仅包含几 KB 的只读 `manifest.json`。无论 NTFS/APFS/ext4 还是 **exFAT/FAT32 移动硬盘**均实现真正零重复占用，消除“快照文件夹重复占空间”困惑，并从根源杜绝双击 Excel 打开密文误保存；裁剪旧快照后自动执行崩溃安全垃圾回收（GC）。
- **默认保留源端已删文件（`preserve_deleted = true`）** — 源端删除的文件在新快照中自动结转保留（零额外空间，支持按任务设为 `false` 切回镜像模式），`restore` 离线解密后自动还原为正常可写文件与原始 `mtime`。
- **特殊文件名兼容与异常容错跳过** — 完整兼容空格、Emoji、255 字节长名、Windows 长路径（`\\?\`）、大小写重名与乱码字节；遇到权限不足或个别坏文件自动跳过并记录于 `manifest.json`（`skipped`），绝不中断整体流程。
- **四层防勒索纵深防御** — 版本化不可变快照 + 变化率门禁 + 公钥 Keyed BLAKE3 内容复核（捕获伪造 mtime）+ 逐快照清单与可选 AEAD 解密审计。
- **多目录独立配置 & 旧版无缝兼容** — 一份配置管理任意多个 NAS 文件夹，支持独立加密开关/密钥对，三平台密文互通，并 100% 兼容历史 v1/v2 快照的校验、恢复与免重传升级。
- **Outlook 邮件通知（OAuth 2.0 + Microsoft Graph API）** — 支持在 `run`（默认开启）与 `verify`（可配置）完成后通过 Microsoft Graph API（HTTPS 443）自动发送 HTML 执行报告；企业 Microsoft 365 默认采用无密码 `client_credentials` 令牌模式（亦支持 `delegated` 设备码 + 滚动刷新令牌），邮件异常绝不影响主备份流程。

---

## 下载与校验

前往 [**GitHub Releases**](https://github.com/wfirooooooo/nov-nas-back/releases/latest) 下载对应平台的预编译压缩包：

| 平台 | 架构 | 发布压缩包 |
| :--- | :--- | :--- |
| **Windows** | x86_64 | `nov-nas-back-windows-x86_64.zip` |
| **macOS** | Apple Silicon (arm64) | `nov-nas-back-macos-aarch64.tar.gz` |
| **Linux** | x86_64 | `nov-nas-back-linux-x86_64.tar.gz` |

每个压缩包均包含可执行文件、`config.example.toml`、`docs/manual.html`、`docs/manual.en.html` 与 `LICENSE`。运行前建议结合 `SHA256SUMS.txt` 校验完整性：

```bash
# macOS / Linux
sha256sum -c SHA256SUMS.txt

# Windows (PowerShell)
Get-FileHash .\nov-nas-back-windows-x86_64.zip -Algorithm SHA256
```

---

## 5 分钟快速上手

### 1. 离线生成 X25519 密钥对

```bash
nov-nas-back keygen --private-output /offline-usb/backup.key
# 自动生成：
#   /offline-usb/backup.key      (nvsec1:... 私钥：务必离线妥善保管！)
#   /offline-usb/backup.key.pub  (nvpub1:... 公钥：部署到备份机)
```

> [!CAUTION]
> **切勿将私钥（`nvsec1:...`）留在备份机或任何备份目标目录内。** 请通过密码管理器、加密 U 盘或纸质方式离线冷备私钥；私钥一旦丢失，加密备份将无法解密。

### 2. 创建 `config.toml`

复制 [`config.example.toml`](config.example.toml) 为 `config.toml`，备份机上**仅填写公钥**：

```toml
[global]
concurrency = 4
rate_limit_mbps = 20          # 全局限速（MB/s）；0 表示不限速
log_dir = "logs"
keep_snapshots = 7            # 保留快照数；0 表示不自动裁剪（裁剪后自动 GC）
preserve_deleted = true       # 新快照中保留源端已删文件（设为 false 则严格镜像）
change_rate_threshold = 0.3   # 已有文件修改超 30% 中止防勒索
min_changed_files = 100
verify = "sample"             # size | sample | full

[global.encryption]
enabled = true
public_key_file = 'C:\ProgramData\nov-nas-back\backup.pub'
# 或通过环境变量提供公钥（非空时优先于 public_key_file）：
# public_key_env = "NOV_NAS_BACK_PUBLIC_KEY"

[[jobs]]
name = "photo"
source = '\\192.168.1.10\photo'
dest   = 'D:\backup\photo'

[[jobs]]
name = "finance"
source = '\\192.168.1.10\finance'
dest   = 'D:\backup\finance'
# 可选：为高敏感目录指定独立公钥
# public_key_file = 'C:\ProgramData\nov-nas-back\finance.pub'

[[jobs]]
name = "movies"
source = '\\192.168.1.10\movies'
dest   = 'D:\backup\movies'
encrypt = false               # 单独关闭某目录加密
```

> Windows 路径在 TOML 中请用单引号包裹，避免反斜杠转义。

### 3. 预检与执行备份

```bash
# 校验 NAS 可达性、目标可写性与公钥有效性
nov-nas-back check --config config.toml

# 执行全部任务（或加 --job photo 仅备份单个任务）
nov-nas-back run --config config.toml
```

### 4. 查看、校验与灾难恢复

```bash
# 列出快照、文件数与加密状态（无需密钥）
nov-nas-back list --config config.toml

# 校验磁盘密文哈希与清单一致性（无需私钥）
nov-nas-back verify --config config.toml --all

# 深度校验全部密文分块 AEAD 认证标签（需离线私钥）
nov-nas-back verify --config config.toml --all --decrypt \
  --private-key-file /offline-usb/backup.key

# 恢复指定快照到目标目录（加密快照自动解密）
nov-nas-back restore --config config.toml \
  --job photo --snapshot 20261210-020000 --target D:\restore\photo \
  --private-key-file /offline-usb/backup.key
```

---

## 非对称公钥加密

```text
               nov-nas-back keygen（离线）
              /                          \
   公钥 (nvpub1:...)             私钥 (nvsec1:...)
          |                              |
   [备份机 · 无人值守]            [离线保险库 / U 盘]
   check / run / list / verify    restore / verify --decrypt
   （仅能单向加密，无法解密）       （按需解密 NVENC2 密文流）
```

- **前缀防呆**：把私钥（`nvsec1:`）误填到公钥位，或把公钥（`nvpub1:`）误传给 `restore`，程序会立即报错拦截。
- **一文件一密**：每个新增或修改的文件生成独立临时 X25519 密钥对，按 64 KiB 分块执行 XChaCha20-Poly1305 STREAM 加密，Header 绑定 AAD、末帧置 `FINAL` 防截断与块重排。
- **指纹防混密**：清单记录公钥指纹，防止误换密钥对导致同一快照混入不同密钥密文。

---

## 四层防勒索防护

1. **P0 · 原子版本快照**：备份先写入 `.in-progress-<时间戳>`，全部成功后原子提交；失败不覆盖也不裁剪历史快照。
2. **P1 · 变化率门禁**：拷贝前统计已有文件被修改比例，超过 `change_rate_threshold` 且达到 `min_changed_files` 时直接中止并报 `RansomwareSuspected`。
3. **P2 · 内容哈希复核**：`verify = "sample"`（头尾 4 KiB Keyed BLAKE3）或 `"full"` 捕获伪造大小与 `mtime` 的隐蔽篡改，且免解密本地密文。
4. **P3 · 清单与 AEAD 审计**：每快照原子写入 `manifest.json`；`verify` 并行核验哈希，`--decrypt` 单遍 I/O 同步核验全部 AEAD 标签。

---

## 三平台接入速览

| 平台 | NAS 源路径配置 | 推荐目标盘文件系统（支持硬链接） | 定时自动化 |
| :--- | :--- | :--- | :--- |
| **Windows** | 原生 UNC（`'\\192.168.1.10\share'`），复用 Windows 凭据管理器 | **NTFS** | 任务计划程序 (`taskschd.msc`) |
| **macOS** | 挂载 SMB 路径（`'/Volumes/share'`，Finder `⌘+K` 或 `mount_smbfs`） | **APFS** / HFS+ | `launchd` / `cron` |
| **Linux** | 挂载 CIFS/NFS 路径（`'/mnt/nas/share'`，`mount -t cifs`） | **ext4** / XFS / Btrfs | `systemd` timer / `cron` |

> 目标盘若为 **exFAT / FAT32**（不支持硬链接），工具会自动降级为普通拷贝不报错，但会失去跨快照零额外空间的去重效果。

---

## 完整手册与反馈

- **图文版 HTML 使用手册**：下载或打开仓库中的 [`docs/manual.html`](docs/manual.html)（简体中文）或 [`docs/manual.en.html`](docs/manual.en.html)（English），含 4 张架构图、三平台切换标签、命令一键复制与排障手册，离线可用。
- **问题与建议**：欢迎在 [GitHub Issues](https://github.com/wfirooooooo/nov-nas-back/issues) 提交反馈。

## License

文档与分发配置采用 [MIT License](LICENSE) 许可。
