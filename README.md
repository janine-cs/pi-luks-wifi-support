# Raspberry Pi LUKS Encrypted Disk WiFi Support

**Ubuntu 24.04 LTS**

Clevis /Tang Network-based Disk Encryption

Follow this guide to connect using wifi (instead of LAN / wired) when booting a network-based encrypted disk.

Wifi and other network functions are normally loaded at the later stage of the bootloader. In this tutorial, we will add wpa_supplicant in intramfs to enable wifi pre-boot (early stages of booting) to allow internet connection to connect to the Tang server used in the LUKS network based encryption.


1. Connect your Raspberry Pi to the wifi. Settings → Wifi

or using the command line:
```
sudo nmcli d wifi connect <ssid> password <pw>
```
Remove the LAN cable. We will only use Wifi moving forward.

2. Check ip a  or ifconfig to find your wireless interface. The name starts with 'w'. Ex. wlan0

The wifi interface in this example is wlan0 and the ip is 172.30.1.6

This example uses the built-in Broadcom Wi-Fi driver for Raspberry Pi 4.

Please check if this path exists:
```
ls -l /lib/modules/$(uname -r)/kernel/drivers/net/wireless/broadcom/brcm80211/brcmfmac/
```
Your wireless driver may be different. Check sudo dmesg | grep brcmfmac or sudo lshw -C network

For Intel devices, it is iwlwifi.

3. Configure initramfs hooks

Download the initramfs-tools files in this repo or copy to
```
sudo nano /etc/initramfs-tools/scripts/init-premount/01-enable-wireless
sudo nano /etc/initramfs-tools/hooks/enable-wireless
sudo nano /etc/initramfs-tools/scripts/init-bottom/kill-wireless
sudo nano /etc/initramfs-tools/wpa_supplicant.conf
```

Change country to your country code. Change the ssid and password to your own setup.


Make the scripts executable
```
sudo chmod +x /etc/initramfs-tools/scripts/init-premount/01-enable-wireless
sudo chmod +x /etc/initramfs-tools/hooks/enable-wireless
sudo chmod +x /etc/initramfs-tools/scripts/init-bottom/kill-wireless
```

Update initramfs
```
sudo update-initramfs -u
```
When you update initramfs, it will add the wifi drivers and firmware specified in the hook scripts to the new image used in the pre-boot stage. It will recognize the wifi driver and connect using the ssid and password you provided in the wpa supplicant config file.

Reboot
```
sudo reboot
```

Your machine now boots with wifi.

You must know the Wifi SSID and password. If the values change, you need to update the file and update the initramfs.

References:

https://github.com/ViRb3/pi-encrypted-boot-ssh/blob/master/Wireless-Builtin.md

https://github.com/fangfufu/wifi-on-debian-initramfs

https://www.marcfargas.com/2017/12/enable-wireless-networks-in-debian-initramfs/

