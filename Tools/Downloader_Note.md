---
aliases: []
tags:
  - tools
  - download
  - downloader
  - aria2
  - motrix
  - rayburst
created: 2026-05-14 19:50:19
modified: 2026-11-29 02:27:49
---

# 下载器笔记

---

## Aria UI

### Motrix

[Motrix](https://motrix.app) 是一款开源的支持多平台的，基于 [aria2](#linux_network_command_downloader_aria2) 的下载工具。

它支持 HTTP、FTP、BT、磁力链、百度网盘等资源，界面简洁，开箱即用。

### AriaNg
[AiraNg](https://github.com/mayswind/AriaNg) 基于 Aria2 Web 前端。同样也是开源的。

![AriaNg screenshot](https://raw.githubusercontent.com/mayswind/AriaNg-WebSite/master/screenshots/desktop.png)

### Motrix Next

[Motrix-Next](https://github.com/AnInsomniacy/motrix-next) 可以看成是 [Motrix](#Motrix) 的升级版。

Motrix Next 使用 [aria2-next](../Linux/Linux_Note.md#linux_network_command_downloader_aria2next) 作为下载引擎。

Motrix Next 并且将底层框架换成 [Tauri 2](https://v2.tauri.app)，体积缩减明显。

![Motrix Next screenshot](https://github.com/AnInsomniacy/motrix-next/raw/main/docs/media/screenshot-dark.png)

### Rayburst

[Motrix Next](#Motrix%20Next) 更名为「Rayburst」。

#### 卸载旧版 Motrix-Net

先查找：

```Shell
sudo pacman -Qs motrix-next


```

```shell
local/motrix-next-bin 3.9.9-1
    A full-featured download manager rebuilt with Tauri 2, Vue 3, and Rust
```

卸载：

```shell
yay -R local/motrix-next-bin
```

清理配置文件或缓存等：

```shell
rm .local/share/applications/motrix-next-handler.desktop
```

```shell
rm -rf .config/com.motrix.next
```

```shell
rm -rf .local/share/com.motrix.next
```

---

## 相关笔记

* [工具笔记](Tools_Note.md)
* [Linux 笔记](../Linux/Linux_Note.md)
