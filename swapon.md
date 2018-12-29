dd if=/dev/zero of=/home/swap bs=2048 count=1048576
mkswap /home/swap
chmod 600 /home/swap
swapon /home/swap
https://www.cnblogs.com/Q--T/p/9083541.html