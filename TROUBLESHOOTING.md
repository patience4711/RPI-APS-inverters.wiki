## Issues
When you run into troubles, please first check the issues before opening a new issue.
## forgot administrator password
If you type http://your_ecu_ip/recovery/recover.php you will enter a secret page where you can drop your wifi credentials. At reboot the accesspoint RadioAP is started. Now you can enter a new password.
## pairing fails
The zigbee seem to work but pairing does not succeed.
- change the ecu-id to D8A3011B9780 , this ID has proven to work. 
## system seems slow.
If you upgraded to version 3_2 or above, you may experience lower reaction speed in the webinterface. The reason is that there is more data displayed on some pages. These pages need much more calculation before ready. You can improve this by installing 'zram-swap'. This patch uses the memory insteat of the sdcard for swapping, which makes it a lot faster.<br>In addition, the SD card wears less.<br>
If you installed v3_3 via the sd image, zram is already installed so you don't need to do this.<br>
You can download this software patch here: [ecu_swupgrade_zram.tar](https://1drv.ms/u/s!AkMG5FvUwhedi2PFOUDRJR9RuR7y?e=URMg97) <br>
and install it via ****menu->system->update**** just like a normal software upgrade.

***OR*** burn sd-card image v3_3 or above (don't forget to backup your databases/settings)

***OR*** do the following:

ssh into your ecu, login als root. you are in the directory /root. Now:

_git clone https://github.com/foundObjects/zram-swap.git_<br>
_cd zram-swap && sudo ./install.sh_

edit /etc/sysctl.conf:

_nano /etc/sysctl.conf_

add at the end of the file:<br>
****************** hansiart mods **********<br>
vm.vfs_cache_pressure=500<br>
vm.swappiness=100<br>
vm.dirty_background_ratio=1<br>
vm.dirty_ratio=50<br><br>

than reboot or  _sysctl --system_<br>
test with _cat /proc/swaps_