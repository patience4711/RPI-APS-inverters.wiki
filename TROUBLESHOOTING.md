## pairing fails
The zigbee seem to work but pairing does not succeed.
- change the ecu-id to D8A3011B9780 , this has proven to work. 
## system seems slow.
Some pages need a lot of calculation before ready. This may slow down the reaction speed of the webinterface. This can be improved by installing 'zswap'. This patch uses the memory insteat of the sdcard for swapping, which makes it faster.<br>

ssh into your ecu, login als root. you are in the directory /root. Now:

_git clone https://github.com/foundObjects/zram-swap.git_<br>
_cd zram-swap && sudo ./install.sh_

edit /etc/sysctl.conf:

_nano /etc/sysctl.conf_

add at the end of the file:
# ****************** hansiart mods **********
vm.vfs_cache_pressure=500
vm.swappiness=100
vm.dirty_background_ratio=1
vm.dirty_ratio=50

than reboot or  _sysctl --system_
