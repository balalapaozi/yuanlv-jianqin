# 原律键琴

原律键琴的 Windows 安装程序发布页。

## 下载

前往 [GitHub Releases](https://github.com/balalapaozi/yuanlv-jianqin/releases/latest) 下载最新版本。

当前版本：**1.0.0**

- 安装程序：`yuanlv-jianqin-installer-1.0.0.exe`（Releases 页面标签：`原律键琴-安装程序-1.0.0.exe`）
- 文件大小：43,797,109 字节（41.77 MiB）
- 适用系统：Windows

下载后运行安装程序，并按屏幕提示完成安装。

> 当前安装程序未进行商业代码签名，Windows 可能会提示“未知发布者”或显示 SmartScreen 警告。

> GitHub 将发布附件的下载文件名规范为 ASCII；Releases 页面仍使用原中文标签。

## 校验下载文件

发布页同时提供 `SHA256SUMS.txt`。安装程序的 SHA-256 为：

```text
F426EB51632E7C2F16A21F2063FCE29A5879CD6D4E908AA9207F6B09FEE2A237
```

在 PowerShell 中，切换到安装程序所在目录后运行：

```powershell
Get-FileHash -LiteralPath '.\yuanlv-jianqin-installer-1.0.0.exe' -Algorithm SHA256
```

输出中的 `Hash` 应与上面的值一致（不区分大小写）。
