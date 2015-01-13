~~~
beadm create branchname-2015-01-09_01
beadm mount branchname-2015-01-09_01 /tmp/newbe
cd /usr/src
make -s installworld installkernel KERNCONF=THE_KERNEL_CONF DESTDIR=/tmp/newbe
mergemaster -D /tmp/newbe
beadm umount branchname-2015-01-09_01
beadm activate branchname-2015-01-09_01
reboot
~~~