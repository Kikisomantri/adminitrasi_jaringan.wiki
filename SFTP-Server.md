Instalasi SFTP Server
sudo apt-get install proftpd

Pilih “stand alone” ketika muncul pilihan saat installasi.

Setelah terinstall, pastikan kita sudah masuk sebagai akun root, edit file /etc/proftpd/proftpd.conf

nano /etc/proftpd/proftpd.conf

Ubah ServerName dengan domain atau IP server.

ServerName "domain/IP"

Hilangkan # pada DefaultRoot

Save konfigurasinya

Konfgurasi SFTP Access With ProFTPd

Buat file konfigurasi untuk dapat mengaktifkan SFTP pada folder conf.d/ :

nano /etc/proftpd/conf.d/sftp.conf

Konfigurasinya hampir sama dengan Apache, kalau sudah terbiasa mengkonfigurasi Apache maka ini akan jadi sangat mudah, kalau belum pernah pun juga akan mudah.