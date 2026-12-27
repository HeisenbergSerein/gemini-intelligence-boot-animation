# Gemini Intelligence 开机动画（HyperOS 主题版）

1080×2400、60fps、420 帧。素材为 Pixel 原厂提取，离线解包着色，等比适配后左右边缘延展，无黑边、不裁切、不拉伸。包内零脚本。

## 两色区别

- **PPL 淡蓝紫**：`#bca2ff #bfc6fd #c1bdff #d0d5ff`，淡蓝紫点阵波。
- **GRN 绿**：`#fedb31 #b6b15e #dece54 #c4bf6a`，黄橄榄绿点阵波。

两色规格相同，只差配色。

## 下载哪个

Release 共 6 个资产：两色各有 JPEG 主题、PNG 主题、JPEG 内层动画。

- **JPEG 主题版（推荐）**：解码更快、更流畅，峰值帧更小。
- **PNG 主题版**：无损帧，体积和解码压力更大，波段可能掉帧。
- **JPEG 内层 `bootanimation.zip`**：给直接替换系统文件用，不是主题包。

## 主题导入方法（HyperOS 4）

1. 下载 `.mtz` 文件到手机。
2. 打开「主题壁纸」→「我的」→「主题」→「导入」，选择该文件。
3. 进入「混搭」→「开机动画」，选择对应颜色应用。
4. 重启查看效果。

提醒：第三方主题可能在数小时后被系统恢复默认，恢复后重新应用即可。想长期固定可用下面的直接替换方法。

## 直接替换方法（需 Root）

先确认分区可写：`/product` 若为 EROFS 则只读、无法直写，不要强行操作；为 ext4 才可替换。替换前务必备份原文件。

1. 把内层文件改名为 `bootanimation.zip` 放到 `/sdcard/Download/`。
2. 备份原文件：

```bash
mkdir -p /sdcard/bootanim-backup
cp /product/media/bootanimation.zip /sdcard/bootanim-backup/product-bootanimation.zip
```

3. 覆盖并恢复权限：

```bash
mount -o remount,rw /product
cp /sdcard/Download/bootanimation.zip /product/media/bootanimation.zip
chmod 644 /product/media/bootanimation.zip
chown root:root /product/media/bootanimation.zip
sync
mount -o remount,ro /product
```

4. 重启查看效果。异常时回滚：

```bash
mount -o remount,rw /product
cp /sdcard/bootanim-backup/product-bootanimation.zip /product/media/bootanimation.zip
chmod 644 /product/media/bootanimation.zip
sync
mount -o remount,ro /product
```

说明：播放器优先读取 `/product/media/bootanimation.zip`；直接替换是静态文件，无自启动、无常驻。增量 OTA 可能因文件哈希不一致失败，全量 OTA 会覆盖回原厂动画。

## 许可证

MITNC，见 [LICENSE](LICENSE)。
