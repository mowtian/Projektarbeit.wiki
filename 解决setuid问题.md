## 进入Ubuntu recover mode
> ```js  
> mount -o remount,rw /
> mount --all
> chown root:root /usr/bin/sudo
> chmod 4755 /usr/bin/sudo
> chmod 4755 /bin/su
> reboot
> ```