# PVE-LXC-HomeBox
家庭网络与 LLM 测速工具箱,支持局域网调试,链路压测和 LLM 流式接口性能测试

版本: ![tag](https://badge.eu.org/github/tag/yakeing/PVE-LXC-HomeBox)

===== **仓库代码仅作为示范无生产能力请勿下载打包运行** =====

基于上游 [XGHeaven/homebox](https://github.com/XGHeaven/homebox) 制作Tar包,适合**PVE**系统**LXC**创建虚拟机运行


# 制作符合 OCI 规范的镜像布局
`XGHeaven/homebox` 是纯粹的单文件二进制包,LXC需要`Linux rootfs`环境否则无法直接运行,需要 `Debian`/`Ubuntu`/`Alpine`/`Linux` 等 模板创建完整 LXC 环境容器,再把 HomeBox 二进制放进目录配置参数才能正常运行,本仓使用OCI规范制作 Tar 包直接上传并简单配置即可运行

# 当前版本配置
[homebox v0.2.0](https://github.com/XGHeaven/homebox/releases/tag/v0.2.0)

`alpine-3.24-default_20261105_amd64`

# 下载文件
下载 `pve-lxc-homebox-linux-amd64-musl.tar` 传送门 [releases](https://github.com/yakeing/PVE-LXC-HomeBox/releases)

# LXC 系统镜像目录
PVE 存放 LXC 容器模板 (CT 模板) 的默认目录

**Web 上传:** 在 PVE 面板选 local 存储 -> CT Templates 上传文件到目录

**命令行(CLI)上传:** 把文件上传此 `/var/lib/vz/template/cache` 目录下

# 命令创建容器

```shell

pct create <CTID>
    /var/lib/vz/template/cache/pve-lxc-homebox-linux-amd64-musl.tar \
    --rootfs local:1 \
    --ostype unmanaged \
    --hostname HomeBox \
    --arch amd64 \
    --cores 1 \
    --memory 1024 \
    --swap 0 \
    -net0 bridge=vmbr0,name=eth0,ip=dhcp \
    --features keyctl=1,nesting=1

```
# 修改配置

在 PVE 面板选 -> 当前虚拟机 -> 选项

-> 入口点：./homebox-linux-amd64-musl serve --host 0.0.0.0 --port 80

-> 控制台模式：shell


也可以直接修改配置文件: nano /etc/pve/lxc/< CTID >.conf

```shell
entrypoint: ./homebox-linux-amd64-musl serve --host 0.0.0.0 --port 80
cmode: shell
```
--host :: (ipv6)

--host 0.0.0.0 (ipv4)

--port 80 (端口)

# 源码与许可
源码请从上游获取并遵守对应许可证