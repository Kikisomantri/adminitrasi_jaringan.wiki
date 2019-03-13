Instalasi SSH Server

$ sudo apt-get install ssh

$ sudo nano /etc/ssh/sshd_config

sudah berhasil masuk ke ssh server, namun masih menggunakan port yang default (22), biasanya para administrator system mengubah no port yang agak susah untuk ditebak misalkan port 4012

Mengubah port default ssh server

nano /etc/ssh/sshd_config

Port 4012 #baris 5 PermitRootLogin no #baris 28

tujuan dari itu adalah supaya user root tidak diperbolehkan login pada ssh

kemudian restart ssh nya

/etc/init.d/ssh restart

setelah itu langsung dicoba dari sis klien