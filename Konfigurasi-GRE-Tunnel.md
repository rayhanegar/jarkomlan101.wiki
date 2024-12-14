Konfigurasi GRE tunnel pada routing lab ini dilakukan dengan melakukan konfigurasi pada router R12 dan router R33, yang masing-masing terhubung dengan host C11 (AS 100) dan host C33 (AS 300). Konfigurasi ini mensimulasikan kasus di mana C11 dan C33 terhubung dalam satu jaringan lokal secara virtual. Perlu diperhatikan jika konfigurasi GRE tunnel dilakukan di dalam container FRR dan bukan melalui virtual terminal `vtysh`

# Konfigurasi tunnel pada R12
## Masuk ke container R12
Pada terminal baru, jalankan command `./connect.sh R12 bash`.

## Membuat GRE tunnel baru
Di dalam container R12, definisikan tunnel baru bernama ‘gre1’ dengan command berikut. 
`ip tunnel add gre1 remote 10.30.1.6 local 10.100.1.2 ttl 255`

- Local address (ingress) berupa alamat IP interface ‘eth1’ R12 yang terhubung dengan R11, yaitu 10.100.1.2.
- Remote address (egress) berupa alamat IP interface ‘eth1’ R33 yang terhubung dengan R31, yaitu 10.30.1.6.
- Time-to-live yang digunakan menggunakan 255 hop.

## Menambahkan alamat IP pada interface GRE tunnel
Dikarenakan GRE tunnel akan membuat virtual interface baru, tambahkan alamat IP pada interface ‘gre1’ dengan menjalankan command berikut.
`ip address add 192.168.1.1/30 dev gre1`

- Digunakan jaringan 192.168.1.0/30 pada tunnel yang menghubungkan R12 dengan R33.
- Alamat IP pada R12 menggunakan 192.168.1.1/30.
- Alamat IP pada R33 menggunakan 192.168.1.2/30.


## Mengaktifkan GRE tunnel
Aktifkan link GRE tunnel pada container R12 dengan menjalankan command berikut.
`ip link set gre1 up`

## Mendefinisikan static routing menuju network C33
Arahkan traffic dari network C11 yang menuju network C33 (172.18.1.0/24) untuk melalui tunnel ‘gre1’ yang sudah dibuat dengan menjalankan command berikut.
`ip route add 172.18.1.0/24 dev gre1`

# Konfigurasi tunnel pada R33
## Masuk ke container R33
Pada terminal baru, jalankan command `./connect.sh R33 bash`.

## Membuat GRE tunnel baru
Di dalam container R33, definisikan tunnel baru bernama ‘gre1’ dengan command berikut. 
`ip tunnel add gre1 remote 10.100.1.2 local 10.30.1.6 ttl 255`

- Local address (ingress) berupa alamat IP interface ‘eth1’ R33 yang terhubung dengan R31, yaitu 10.30.1.6.
- Remote address (egress) berupa alamat IP interface ‘eth1’ R12 yang terhubung dengan R11, yaitu 10.100.1.2.
- Time-to-live yang digunakan menggunakan 255 hop.

## Menambahkan alamat IP pada interface GRE tunnel
Dikarenakan GRE tunnel akan membuat virtual interface baru, tambahkan alamat IP pada interface ‘gre1’ dengan menjalankan command berikut.
`ip address add 192.168.1.2/30 dev gre1`

- Digunakan jaringan 192.168.1.0/30 pada tunnel yang menghubungkan R12 dengan R33.
- Alamat IP pada R12 menggunakan 192.168.1.1/30.
- Alamat IP pada R33 menggunakan 192.168.1.2/30.


## Mengaktifkan GRE tunnel
Aktifkan link GRE tunnel pada container R33 dengan menjalankan command berikut.
`ip link set gre1 up`

## Mendefinisikan static routing menuju network C33
Arahkan traffic dari network C33 yang menuju network C11 (172.16.1.0/24) untuk melalui tunnel ‘gre1’ yang sudah dibuat dengan menjalankan command berikut.
`ip route add 172.18.1.0/24 dev gre1`

# Tes Traceroute C11-C33
![Tes Traceroute antar host](https://drive.google.com/file/d/1tDYY_2irS9r6z-nSRP31yscKikMEmLMB/view?usp=drive_link)

Sesuai dengan gambar di atas, traffic antara C11 dan C33 terlihat hanya melewati 2 hop: egress tunnel dan destination address. Hal ini berbeda dengan hasil traceroute antara C22 dengan C33 ataupun C11 dengan C22 yang melewati 5 hop.