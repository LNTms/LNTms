# LNTms

LNTms 是专为校园私有云桌面开发的管理系统，面向学校机房的 Windows 10/11 x64 终端，集中管理机房、设备、操作系统模板、教学软件与终端运行环境。

本仓库发布正式版安装包与更新清单。已部署服务器上的管理命令读取本仓库 `main` 分支上的清单，发现新版本后从对应 Release 下载附件并校验安装。

## 仓库内容

| 文件 | 说明 |
| --- | --- |
| `README.md` | 本说明 |
| `RELEASE` | 当前正式版发布清单：版本号、组件信息、每个附件的大小与 SHA256 |
| `RELEASE.sig` | 对 `RELEASE` 的签名；管理命令验证通过后才会采用该清单 |

程序与安装包以 GitHub Release 附件形式发布，不存放在本仓库分支中。

## Release 附件

每个正式版（形如 `vX.Y.Z`）附带下列文件：

| 附件 | 内容 |
| --- | --- |
| `LNTms-vX.Y.Z-core.tar.gz` | Core（服务端程序、迁移、服务单元与管理命令） |
| `LNTms-vX.Y.Z-web.tar.gz` | Web（管理页面与 BFF） |
| `LNTms-vX.Y.Z-agent.tar.gz` | Agent（Windows 终端更新文件） |
| `LNTms-vX.Y.Z-boot.tar.gz` | Boot（启动环境更新、启动盘镜像与 U 盘制作工具） |
| `LNTms-vX.Y.Z.tar.gz` | 完整离线安装包（含上述四个组件） |

组件包与完整包解压后均为 `LNTms/` 目录，内含 `install.sh` 与校验文件。完整包用于全新安装；组件包供已部署服务器按需更新。

## 全新安装

1. 从 [Releases](https://github.com/LNTms/LNTms/releases) 下载完整离线包 `LNTms-vX.Y.Z.tar.gz`。
2. 在目标服务器（Debian 12+ / Ubuntu 24.04+，x86_64，systemd）上解压。
3. 进入解压得到的 `LNTms` 目录，以 root（或可 sudo）执行：

```sh
./install.sh
```

脚本使用包内已编译产物，重复执行会保留已有凭据、证书与配置，只替换程序。安装完成后，在服务器上输入 `LNTms` 打开管理界面（更新、回退、备份、自检等）。

也可将完整包装到已部署服务器的 `/data/LNTms.tar.gz`，再在管理命令中选择离线更新。

## 在线更新

已安装管理命令的服务器执行 `LNTms`，选择更新（或 `LNTms update`）：

1. 从多个地址读取本仓库 `main` 上的 `RELEASE` 与 `RELEASE.sig`。
2. 清单须通过签名验证；再取通过验证的最高版本。
3. 按所选组件下载对应附件，核对清单中的大小与 SHA256，并校验包内摘要。
4. 合并为安装目录后完成升级。

默认下载地址可在服务器上用 `/etc/lntms/update-mirrors.conf` 覆盖。

## 系统组成

| 组件 | 职责 |
| --- | --- |
| Core | 管理与设备接口、模板维护与发布、镜像分发、远程中继、审计与更新 |
| Web | 网页管理端 |
| Agent | Windows 终端服务与教师端 |
| Boot | 终端启动、部署与模板采纳 |

浏览器经 Nginx 访问 Web；终端通过 Core 接入管理与更新。日常运维请使用服务器上的 `LNTms` 管理命令。
