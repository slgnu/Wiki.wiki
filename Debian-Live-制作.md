# 关于 live-build

live-build 是我在 Kali 的官方文档中首次见到，所以直接剽窃过来，Debian 提供的 live-build 的脚本可以对 Debian 系统进行定制和封装，通过 live-build 中的配置文件可以对 Debian 系统进行自定义配置，封装自定义的系统镜像，Debian 和 live-build 似乎没有提供全面可靠的官方文档可以参考，可以参考 Kali 的 live-build-config。

`git clone git://git.kali.org/live-build-config.git`

# 环境配置

安装 live-build: `apt-get install git live-build`

创建工作目录：切换到工作目录：初始化配置文件： live-build 文档：

> mkdir live-buile cd live-build

> lb config

> man live-build

注意：如果只需要一个纯净的 Debian 系统，则直接忽略以下所有步骤，直接执行 lb build 即可

# 调整系统架构

32 位系统下封装 64 位镜像需要开启多架构支持

dpkg –-add-architecture amd64 apt-get update

> 当前 live-build 目录结构（tree）

> +-- [4.0K] auto +-- [4.0K] config
> +-- [4.0K]  apt
> +-- [4.0K]  archives
> +-- [3.9K]  binary
> +-- [2.8K]  bootstrap
> +-- [ 189]  build
> +-- [ 894]  chroot
> +-- [2.7K]  common
> +-- [4.0K]  debian-installer
> +-- [4.0K]  hooks
> +-- [4.0K]  includes
> +-- [4.0K]  includes.binary
> +-- [4.0K]  includes.bootstrap
> +-- [4.0K]  includes.chroot
> +-- [4.0K]  includes.installer
> +-- [4.0K]  includes.source
> +-- [4.0K]  package-lists
> ¦	¦	+-- [	42]	live.list.chroot
> +-- [4.0K]  packages
> +-- [4.0K]  packages.binary
> +-- [4.0K]  packages.chroot
> +-- [4.0K]  preseed
> +-- [4.0K]  rootfs
>        +-- [ 205] source +-- [4.0K] local

> +-- [4.0K]  bin
> +-- [	0]	tree.log
> 20 directories, 28 files

# 系统配置文件定制

在生成镜像文件之前，可以修改 config 目录下的配置文件进行系统定制，通常在配置文件中会包含有注释，例如 package-lists/live.list.chroot 可以添加额外的软件包，即使文件为空，在创建镜像时只会下载安装基本的软件和程序，build 文件包含镜像的信息，hooks 目录下包含生成镜像过程中调用的脚本，可根据目录中默认包含的脚本文件编写自己的脚本文件。

# 开始封装

live-build 从 Debian 源中下载镜像需要的软件和程序，需要保证网络通畅和较快的网速


`lb config –-architecture amd64` # 配置生成的镜像为 64 位 lb config –-architecture i386

lb build #生成镜像文件


文档没什么用，基本就是 lb config 和 lb build，欢迎补充，可随意发布，无署名。