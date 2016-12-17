Centos安装BBR
方法一
1.先更新到7.3
yum -y update
查看下系统版本
cat /etc/redhat-release
结果显示应为：CentOS Linux release 7.3.1611 (Core)
2.安装elrepo内核
rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
## for CentOS 7
rpm -Uvh http://www.elrepo.org/elrepo-release-7.0-2.el7.elrepo.noarch.rpm
## for CentOS 6
rpm -Uvh http://www.elrepo.org/elrepo-release-6-6.el6.elrepo.noarch.rpm
然后查看已有内核完整名称执行rpm -qa |grep kernel
卸载旧的kernel-headers，kernel-tools, kernel-tools-libs，只保留内核
rpm -e 完整文件名 --nodeps 或 rpm -ev 完整文件名 --nodeps
然后安装elrepo正式版4.9内核
yum -y --enablerepo=elrepo-kernel install kernel-ml
再安装kernel-ml-headers、kernel-ml-tools和kernel-ml-tools-libs
yum -y --enablerepo=elrepo-kernel install kernel-ml-headers
yum -y --enablerepo=elrepo-kernel install kernel-ml-tools-libs
yum -y --enablerepo=elrepo-kernel install kernel-ml-tools
如果需要devel, 还可以安装下面这个:
yum -y --enablerepo=elrepo-kernel install kernel-ml-devel
3.然后配置Grub使用新内核
查看内核启动顺序
awk -F\' '$1=="menuentry " {print $2}' /etc/grub2.cfg

把kernel-ml 4.9设为默认
##For CentOS 6
vi /boot/grub/grub.conf 
default=0 # change default to 0 
fallback=1 # add this one

##For CentOS 7
grub2-set-default 0  ##grub2-set-default "CentOS Linux (4.9.0-1.el7.elrepo.x86_64) 7 (Core)"
grub2-mkconfig -o /boot/grub2/grub.cfg

4.重启
reboot
5.查看启动的内核版本
uname -r
结果应为：4.9.0-1.el7.elrepo.x86_64
6.开启bbr
先把/etc/sysctl.conf文件中关于net.ipv4.tcp_congestion_control的配置注释掉
vi /etc/sysctl.conf
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
或者使用如下命令添加：
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
sysctl -p 生效

7.验证安装结果
执行 sysctl net.ipv4.tcp_available_congestion_control
如果结果中有bbr, 则证明你的内核已开启bbr
执行lsmod | grep bbr, 看到有 tcp_bbr 模块即说明bbr已启动。

##在4.9内核启用BBR TCP:
/sbin/modprobe tcp_bbr

方法二
centos 7 测试成功。
先把/etc/sysctl.conf 文件中 关于 net.ipv4.tcp_congestion_control的配置注释掉。
内容如下：
wget http://mirrors.kernel.org/debian/pool/main/l/linux/linux-image-4.9.0-rc8-amd64-unsigned_4.9~rc8-1~exp1_amd64.deb
ar x linux-image-4.9.0-rc8-amd64-unsigned_4.9~rc8-1~exp1_amd64.deb
tar -Jxf data.tar.xz
install -m644 boot/vmlinuz-4.9.0-rc8-amd64 /boot/vmlinuz-4.9.0-rc8-amd64
cp -Rav lib/modules/4.9.0-rc8-amd64 /lib/modules/
depmod -a 4.9.0-rc8-amd64
dracut -f -v --hostonly -k '/lib/modules/4.9.0-rc8-amd64'  /boot/initramfs-4.9.0-rc8-amd64.img 4.9.0-rc8-amd64
grub2-mkconfig -o /boot/grub2/grub.cfg

#开启bbr
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf

#调整内核启动顺序
grub2-set-default "CentOS Linux (4.9.0-rc8-amd64) 7 (Core)"
grub2-editenv list
grub2-mkconfig -o /boot/grub2/grub.cfg

重启 reboot
