sudo rmmod cp210x

sudo nano blacklist.conf  (comentar o descomentar cp210x)

sudo insmod probe.ko

sudo update-initramfs -u (atualizad o kernel)

sudo dmesg -w

