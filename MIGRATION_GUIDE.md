# EasyTier 包迁移指南

> 从旧版单一 `easytier` 包迁移到新版分离包（`easytier` / `easytier-noweb`）

## 📖 概述

上游 EasyTier 已将包结构从单一 `easytier` 包（含可选 Web 控制台）拆分为两个独立包：

| 包名 | 包含组件 | 适用场景 |
|------|---------|---------|
| **`easytier`** | `easytier-core` + `easytier-cli` + `easytier-web` | 存储空间充足的设备，需要 Web 控制台 |
| **`easytier-noweb`** | `easytier-core` + `easytier-cli` | 小闪存设备，不需要 Web 控制台 |

`luci-app-easytier` 包保持不变，与上述任一核心包配合使用。

### 为什么要迁移？

- **空间节省**：`easytier-web` 体积较大（约 10MB+），小闪存路由器安装后空间不足甚至安装失败
- **灵活选择**：用户可根据设备存储情况选择是否需要 Web 控制台
- **稳定性**：避免因空间不足导致的 `Segmentation fault` 等问题
- **LuCI 替代**：`luci-app-easytier` 已提供完整的 Web 管理界面，`easytier-web` 并非必需

---

## 🔧 迁移前准备

### 1. 备份配置

> ⚠️ **重要**：虽然 `luci-app-easytier` 的 `prerm`/`postinst` 脚本会自动备份恢复配置，但建议手动额外备份以防万一。

```bash
# 备份 UCI 配置文件
cp -f /etc/config/easytier /tmp/easytier_backup_manual

# 备份 EasyTier 配置目录
cp -rf /etc/easytier /tmp/et_config_backup_manual
```

### 2. 确认当前版本和架构

```bash
# 查看当前安装的 easytier 包
opkg list-installed | grep easytier

# 查看设备架构
cat /etc/openwrt_release | grep ARCH
# 或
opkg print-architecture
```

### 3. 确认 tun 模块已加载

```bash
lsmod | grep tun
# 若无输出，手动加载：
opkg update
opkg install kmod-tun
```

### 4. 下载新版安装包

从 [Releases](https://github.com/EasyTier/luci-app-easytier/releases) 下载对应架构的安装包，上传到设备 `/tmp` 目录：

- **小闪存设备**：下载 `easytier-noweb_*.ipk` + `luci-app-easytier_*.ipk`
- **普通设备**：下载 `easytier_*.ipk` + `luci-app-easytier_*.ipk`
- **（可选）** 如需更新中文翻译，同时下载 `luci-i18n-easytier-zh-cn_*.ipk`（`all` 架构，与设备架构无关）

---

## 🖥️ 设备1：小闪存 Kwrt 路由器迁移

**设备信息**：`aarch64_cortex-a53` / OpenWrt 23.05.5 (Kwrt)

### 步骤 1：停止服务

```bash
/etc/init.d/easytier stop
/etc/init.d/easytier disable
```

### 步骤 2：卸载旧版 easytier

旧版 `easytier` 可能因 `Segmentation fault` 无法正常卸载，需要强制移除：

```bash
# 尝试正常卸载
opkg remove easytier

# 如果报 Segmentation fault 错误，使用 --force-remove 强制卸载
opkg remove easytier --force-remove
```

> 💡 **只需卸载核心包**：本次迁移仅涉及核心包拆分（`easytier` → `easytier` / `easytier-noweb`）。`luci-app-easytier` 保持不变，无需卸载，直接在步骤 3 用新版 ipk 覆盖安装即可；`luci-i18n-easytier-zh-cn` 为独立包且与主包无依赖关系，同样无需卸载。

### 步骤 3：安装新版 easytier-noweb + luci-app-easytier

由于第三方固件（如 Kwrt）的内核哈希可能与官方包不一致，需要使用 `--force-depends` 跳过依赖校验：

```bash
# 安装 easytier-noweb（不含 Web 控制台，节省空间）
opkg install /tmp/easytier-noweb_*.ipk --force-depends

# 安装 luci-app-easytier（对已安装包执行 install 即为覆盖升级，无需先卸载）
opkg install /tmp/luci-app-easytier_*.ipk --force-depends

# （可选）更新中文语言包：如 Release 提供新版翻译
opkg install /tmp/luci-i18n-easytier-zh-cn_*.ipk --force-depends
```

> 💡 `--force-depends` 会忽略 `cannot find dependency kernel` 等内核哈希校验错误，不影响实际运行。

### 步骤 4：验证配置保留

```bash
# 检查 UCI 配置是否保留
cat /etc/config/easytier

# 检查 EasyTier 配置目录是否保留
ls -la /etc/easytier/

# 如果配置丢失，从手动备份恢复：
cp -f /tmp/easytier_backup_manual /etc/config/easytier
cp -rf /tmp/et_config_backup_manual /etc/easytier
```

### 步骤 5：启动并验证

```bash
/etc/init.d/easytier enable
/etc/init.d/easytier start

# 检查进程
ps | grep easytier-core

# 检查版本
easytier-core --version
```

### 步骤 6：关闭 Web 控制台选项

由于 `easytier-noweb` 不含 `easytier-web`，需确认 UCI 配置中 Web 控制台已关闭：

```bash
# 查看当前 Web 设置
uci get easytier.@easytier[0].web_enabled

# 如果为 1，改为 0
uci set easytier.@easytier[0].web_enabled='0'
uci commit easytier
/etc/init.d/easytier restart
```

---

## 💻 设备2：iStoreOS 虚拟机迁移

**设备信息**：`x86_64` / OpenWrt 22.03.7 (iStoreOS)

### 步骤 1：停止服务

```bash
/etc/init.d/easytier stop
/etc/init.d/easytier disable
```

### 步骤 2：卸载旧版 easytier

```bash
opkg remove easytier
```

> 💡 **只需卸载核心包**：`luci-app-easytier` 保持不变，无需卸载，直接在步骤 3 覆盖安装新版即可；`luci-i18n-easytier-zh-cn` 为独立包，同样无需卸载。

> 💡 如果之前使用官方发布版（非 ipk 安装），直接删除二进制文件即可：
> ```bash
> rm -f /usr/bin/easytier-core /usr/bin/easytier-cli /usr/bin/easytier-web
> ```

### 步骤 3：安装新版 easytier + luci-app-easytier

```bash
# 安装 easytier（含 Web 控制台）
opkg install /tmp/easytier_*.ipk

# 安装 luci-app-easytier（对已安装包执行 install 即为覆盖升级，无需先卸载）
opkg install /tmp/luci-app-easytier_*.ipk

# （可选）更新中文语言包：如 Release 提供新版翻译
opkg install /tmp/luci-i18n-easytier-zh-cn_*.ipk
```

> 💡 iStoreOS 虚拟机存储空间充足，无需 `--force-depends`。如遇内核依赖问题，同样可加 `--force-depends`。

### 步骤 4：验证配置保留

```bash
# 检查 UCI 配置是否保留
cat /etc/config/easytier

# 检查 EasyTier 配置目录是否保留
ls -la /etc/easytier/

# 如果配置丢失，从手动备份恢复：
cp -f /tmp/easytier_backup_manual /etc/config/easytier
cp -rf /tmp/et_config_backup_manual /etc/easytier
```

### 步骤 5：启动并验证

```bash
/etc/init.d/easytier enable
/etc/init.d/easytier start

# 检查进程
ps | grep easytier-core

# 检查版本
easytier-core --version

# 如需使用 Web 控制台，确认已启用
uci get easytier.@easytier[0].web_enabled
```

---

## ❓ 常见问题排查

### 1. 卸载时 `Segmentation fault`

**现象**：执行 `opkg remove easytier` 时报 `Segmentation fault`，无法正常卸载。

**原因**：旧版包的卸载脚本可能与当前环境不兼容。

**解决方案**：

```bash
opkg remove easytier --force-remove
```

如果仍然失败，手动删除：

```bash
rm -f /usr/bin/easytier-core /usr/bin/easytier-cli /usr/bin/easytier-web
# 从 opkg 数据库中移除记录
sed -i '/^Package: easytier$/,/^$/d' /usr/lib/opkg/status
```

> 💡 **卸载范围说明**：迁移时只需卸载旧版核心包 `easytier`。`luci-app-easytier` 无需卸载（直接覆盖安装新版即可）；`luci-i18n-easytier-zh-cn` 为独立包且与主包无依赖关系，同样无需卸载。如需彻底清除重装，可执行：
> ```bash
> opkg remove luci-app-easytier luci-i18n-easytier-zh-cn
> ```
> 卸载 `luci-app-easytier` 时其 `prerm` 脚本会自动备份配置到 `/tmp/`，重装后自动恢复（设备未重启的前提下）。

### 2. 安装时 `cannot find dependency kernel`

**现象**：执行 `opkg install` 时报 `cannot find dependency kernel` 或内核版本不匹配。

**原因**：第三方固件（Kwrt、iStoreOS 等）的内核哈希与官方 OpenWrt SDK 编译的 ipk 不一致。

**解决方案**：

```bash
opkg install /tmp/easytier-noweb_*.ipk --force-depends
opkg install /tmp/luci-app-easytier_*.ipk --force-depends
```

> ⚠️ `--force-depends` 仅跳过依赖校验，不会自动安装缺失的依赖。请确保 `kmod-tun` 已安装。

### 3. LuCI 界面未更新或显示异常

**现象**：安装新版后，浏览器中 LuCI 界面仍显示旧版内容或样式错乱。

**解决方案**：

1. **清除浏览器缓存**：按 `Ctrl+Shift+Delete` 或使用无痕模式访问
2. **重启 rpcd 服务**：
   ```bash
   /etc/init.d/rpcd restart
   ```
3. **清除 LuCI 缓存**：
   ```bash
   rm -rf /tmp/luci-*
   /etc/init.d/uhttpd restart
   ```
4. **彻底重装（可选）**：若以上方法无效，可卸载后重装（`prerm` 会自动备份配置，重装后自动恢复，前提是设备未重启）：
   ```bash
   opkg remove luci-app-easytier luci-i18n-easytier-zh-cn
   opkg install /tmp/luci-app-easytier_*.ipk
   opkg install /tmp/luci-i18n-easytier-zh-cn_*.ipk   # 如 Release 提供
   ```

### 4. `tun` 模块未加载

**现象**：EasyTier 启动失败，日志提示 TUN 设备相关错误。

**解决方案**：

```bash
# 检查 tun 模块
lsmod | grep tun

# 若未加载，安装并加载
opkg update
opkg install kmod-tun
modprobe tun

# 确认 /dev/net/tun 存在
ls -la /dev/net/tun
```

### 5. 配置丢失

**现象**：迁移后 `/etc/config/easytier` 或 `/etc/easytier/` 内容被重置。

**解决方案**：

`luci-app-easytier` 的 `prerm` 脚本会在卸载前自动备份配置到 `/tmp/`，`postinst` 脚本会在安装后自动恢复。如果自动恢复失败：

```bash
# 从自动备份恢复
cp -f /tmp/easytier_backup /etc/config/easytier
cp -rf /tmp/et_config_backup /etc/easytier

# 或从手动备份恢复
cp -f /tmp/easytier_backup_manual /etc/config/easytier
cp -rf /tmp/et_config_backup_manual /etc/easytier

# 重启服务
/etc/init.d/easytier restart
```

> ⚠️ 注意：`/tmp/` 目录在设备重启后会被清空。如果迁移过程中需要重启设备，请务必将备份文件保存到非易失性存储（如 `/etc/` 下的自定义路径）。

### 6. `easytier-web` 找不到

**现象**：安装 `easytier-noweb` 后，LuCI 界面中 Web 控制台功能不可用。

**原因**：`easytier-noweb` 不包含 `easytier-web` 二进制文件。

**解决方案**：

这是预期行为。`easytier-noweb` 专为小闪存设备设计，不提供 Web 控制台功能。LuCI 界面已提供等效的管理功能。请确认 UCI 配置中 `web_enabled` 已设为 `0`：

```bash
uci set easytier.@easytier[0].web_enabled='0'
uci commit easytier
```

---

## 📂 配置保留机制说明

### conffiles 机制

`luci-app-easytier` 在 Makefile 中通过 `conffiles` 声明了受保护的配置文件路径：

```makefile
define Package/$(PKG_NAME)/conffiles
/etc/config/easytier
/etc/easytier/
endef
```

这意味着在 `opkg upgrade` 或 `opkg remove` 时，opkg 会自动保留这些文件，不会随包一起删除。

### prerm / postinst 自动备份恢复

`luci-app-easytier` 定义了卸载前备份和安装后恢复的脚本：

| 阶段 | 脚本 | 操作 |
|------|------|------|
| **卸载前** (`prerm`) | 自动备份 | `/etc/config/easytier` → `/tmp/easytier_backup` |
| | | `/etc/easytier/` → `/tmp/et_config_backup/` |
| **安装后** (`postinst`) | 自动恢复 | `/tmp/easytier_backup` → `/etc/config/easytier` |
| | | `/tmp/et_config_backup/` → `/etc/easytier/` |
| | 设置权限 | `chmod +x /etc/init.d/easytier` |

> 💡 此机制确保在 `luci-app-easytier` 卸载重装过程中配置不丢失，**前提是设备未重启**（`/tmp/` 为 tmpfs）。

### 迁移流程中的配置安全

```mermaid
flowchart TD
    A[开始迁移] --> B[手动备份配置到 /tmp/]
    B --> C[停止 easytier 服务]
    C --> D[卸载旧版 easytier 包]
    D --> E{卸载是否成功?}
    E -- 否 --> F[使用 --force-remove 强制卸载]
    E -- 是 --> G[安装新版核心包]
    F --> G
    G --> H{安装是否成功?}
    H -- 报内核依赖错误 --> I[使用 --force-depends 重新安装]
    H -- 是 --> J[验证配置是否保留]
    I --> J
    J --> K{配置是否完整?}
    K -- 否 --> L[从备份恢复配置]
    K -- 是 --> M[启动服务并验证]
    L --> M
    M --> N[迁移完成 ✅]
```

---

## 📋 迁移检查清单

- [ ] 已备份 `/etc/config/easytier` 和 `/etc/easytier/`
- [ ] 已确认设备架构，下载了对应的安装包
- [ ] 已确认 `kmod-tun` 已安装并加载
- [ ] 已停止 EasyTier 服务
- [ ] 已卸载旧版 `easytier` 包
- [ ] 已安装新版核心包（`easytier` 或 `easytier-noweb`）
- [ ] 已安装 `luci-app-easytier`
- [ ] （可选）已更新 `luci-i18n-easytier-zh-cn` 中文语言包
- [ ] 已验证配置文件保留完整
- [ ] 已启动服务并确认运行正常
- [ ] 已清除浏览器缓存，LuCI 界面正常显示
- [ ] 小闪存设备：已确认 `web_enabled` 设为 `0`
