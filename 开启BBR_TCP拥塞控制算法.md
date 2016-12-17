开启BBR_TCP拥塞控制算法

目前最新版本的Linux内核（4.9）中集成了该算法。

开源地址：https://github.com/google/bbr

安装方式
Debian/Ubuntu系统一键脚本
wget -N --no-check-certificate https://soft.dou-bi.co/Bash/bbr.sh && chmod +x bbr.sh && bash bbr.sh

Debian8/Ubuntu14
下载最新内核,最新内核查看http://kernel.ubuntu.com/~kernel-ppa/mainline
wget http://kernel.ubuntu.com/~kernel-ppa/mainline/v4.9/linux-image-4.9.0-040900-generic_4.9.0-040900.201612111631_amd64.deb

安装内核
dpkg -i linux-image-4.9.0*.deb

删除旧内核(可选)
dpkg -l|grep linux-image
apt-get purge 旧内核全名
或
apt-get remove linux-image-[Tab补全] #删旧内核

更新 grub 系统引导文件并重启
update-grub
reboot

开启bbr
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
保存生效 sysctl -p

执行 sysctl net.ipv4.tcp_available_congestion_control
如果结果中有bbr, 则证明你的内核已开启bbr
执行lsmod | grep bbr, 看到有 tcp_bbr 模块即说明bbr已启动。

CentOS7

CentOS 6/7一键安装脚本
安装
wget -O- http://soft.wellphp.com/scripts/install_bbr_centos.sh | bash
重启
reboot
重启之后验证是否已经成功，验证：sysctl -a|grep tcp_congestion_control
如果结果中有bbr, 则证明你的内核已开启bbr
类似提示可以忽略：
reading key "net.ipv6.conf.all.stable_secret"
执行lsmod | grep bbr, 看到有 tcp_bbr 模块即说明bbr已启动


1）RMP安装（推荐）

先更新到7.3，再安装elrepo官方4.9正式版

yum -y update

更新完成后查看内核版本
cat /etc/redhat-release
结果应显示为：CentOS Linux release 7.3.1611 (Core)

安装elrepo内核

rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
rpm -Uvh http://www.elrepo.org/elrepo-release-7.0-2.el7.elrepo.noarch.rpm
然后查看已有内核以及依赖的完整包名称执行
rpm -qa | grep kernel
卸载删除旧的kernel-headers，kernel-tools, kernel-tools-libs，只保留内核(可选)
rpm -ev 完整包名称 --nodeps
或
rpm -e 完整包名称 --nodeps

安装elrepo正式版4.9内核
yum -y --enablerepo=elrepo-kernel install kernel-ml
查看内核是否安装成功

有一些devel、headers的包为了稳定点可以安装，需要注意的是有些和原依赖有冲突建议删除
安装kernel-ml-headers、kernel-ml-tools和kernel-ml-tools-libs
yum -y --enablerepo=elrepo-kernel install kernel-ml-headers
yum -y --enablerepo=elrepo-kernel install kernel-ml-tools-libs
yum -y --enablerepo=elrepo-kernel install kernel-ml-tools
如果需要devel, 还可以安装下面这个:
yum -y --enablerepo=elrepo-kernel install kernel-ml-devel

查看Grub系统内核的引导顺序，让新安装的内核作为默认内核。
egrep ^menuentry /etc/grub2.cfg | cut -f 2 -d \'
grub2-set-default 0  #default 0表示第一个内核设置为默认运行, 选择最新内核就对了
reboot
或者执行：
grub2-set-default "CentOS Linux (4.9.0-1.el7.elrepo.x86_64) 7 (Core)"

然后重启
reboot
重启后，查看内核是否安装成功，是不是内核4.9。
uname -r

开启bbr
先把/etc/sysctl.conf文件中关于net.ipv4.tcp_congestion_control的配置注释掉。
执行
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
或执行vi /etc/sysctl.conf
加两行：
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
保存生效 sysctl -p

执行 sysctl net.ipv4.tcp_available_congestion_control
如果结果中有bbr, 则证明你的内核已开启bbr
执行lsmod | grep bbr, 看到有 tcp_bbr 模块即说明bbr已启动。

CentOS6

1）一键安装（推荐）

安装脚本（开源地址：https://github.com/52fancy/GooGle-BBR）

wget --no-check-certificate https://github.com/52fancy/GooGle-BBR/raw/master/BBR.sh && sh BBR.sh
之后重启服务器即可

验证是否安装成功

lsmod | grep bbr
如果结果显示bbr安装成功。如果失败，请尝试RMP安装。

2）RMP安装(推荐)

RMP 地址：https://elrepo.org/linux/kernel/

rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
rpm -Uvh http://www.elrepo.org/elrepo-release-6-6.el6.elrepo.noarch.rpm
yum -y --enablerepo=elrepo-kernel install kernel-ml
或
yum install -y https://elrepo.org/linux/kernel/el7/x86_64/RPMS/kernel-ml-4.9.0-1.el7.elrepo.x86_64.rpm
查看内核是否安装成功
rpm -qa | grep kernel
删除旧内核(可选)
rpm -ev 旧内核
更新 grub 系统引导文件并重启
sed -i 's:default=.*:default=0:g' /etc/grub.conf
reboot

安装完成，修改启动引导。

vi /etc/grub.conf
修改成 default=0

保存然后重启

reboot

重启后，查看内核是否安装成功。

uname -r

开启bbr

先把/etc/sysctl.conf 文件中 关于 net.ipv4.tcp_congestion_control的配置注释掉。

echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf

保存生效 sysctl -p
执行 sysctl net.ipv4.tcp_available_congestion_control
如果结果中有bbr, 则证明你的内核已开启bbr
执行lsmod | grep bbr, 看到有 tcp_bbr 模块即说明bbr已启动。
