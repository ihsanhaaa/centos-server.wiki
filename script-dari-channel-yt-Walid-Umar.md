# #1 Instalasi

Download file iso di [https://wiki.centos.org/Download](https://wiki.centos.org/Download)

`service httpd start` untuk menjalankan web server

`service httpd restart` untuk memuat ulang web server

`service httpd stop` untuk memberhentikan web server

setting firewall untuk bisa akses ke web server, `firewall-cmd --add-service=http --permanent` dan `firewall-cmd --add-service=https --permanent`, kemudian restart firewall dengan perintah `systemctl restart firewalld`

# #2 yum, manajemen paket instalasi

`yum update`

`yum list nama_package`

`yup install nama_package`

#3 Konfigurasi IP Address dan SSH

`nano /etc/ssh/sshd_config` untuk mengatur pengaturan ssh

untuk membatasi user untuk masuk ke server menggunakan ssh, gunakan `AllowUsers user1 user2 root` , kemudian restart ssh dengan perintah `service sshd restart` atau `/bin/systemctl restart sshd.service`

`#4 Konfigurasi Layanan DHCP Server`

Skip

# #5 Konfigurasi Layanan DNS Server

perlu package tambahan, `yum install bind bind-utils`

Setting di `nano /etc/named.conf`

.....

`nano /var/named/forward.ihsanhaaa`

.....

`cp /var/named/forward.ihsanhaaa /var/named/reverse.ihsanhaaa`

....

`systemctl enable named`

`systemctl start named`

`systemctl status named`

`firewall-cmd --permanent --add-port=53/tcp`

`firewall-cmd --permanent --add-port=53/udp`

`firewall-cmd --reload`

`chgrp named -R /var/named/`

`chown -v root:named /etc/named.conf`

`restorecon -rv /var/named/`

`restorecon /etc/named.conf`

`named-checkconf /etc/named.conf`

`nano /etc/resolv.conf`

`systemctl restart network`

`nslookup alamat-ip-webserver`

`ping alamat-ip-webserver`




