ip a 
# example:  enp45s0
   
   
cd /etc/netplan/
ls
sudo vi 00-installer-config.yaml

```
network:
  version: 2
  renderer: networkd
  ethernets:
    enp45s0: 
      dhcp4: no
      addresses:
        - 192.168.50.102/24
      routes:
        - to: default
          via: 192.168.50.1 # 본인 네트워크의 게이트웨이(공유기) IP
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
```

sudo netplan try
sudo netplan apply
sudo reboot
